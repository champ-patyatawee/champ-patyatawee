---
title: "Kubernetes NetworkPolicy in Practice: Default Deny, DNS, and Least-Privilege Access"
date: 2026-12-10
tags: [kubernetes, networkpolicy, network-security, k3s, cni, zero-trust]
excerpt: "Build a real four-pod k3s lab and watch Kubernetes NetworkPolicy move from default allow to default deny, restore DNS explicitly, and allow only the traffic you actually intend."
image: Kubernetes-Network-Policy-Default-Deny/og.jpg
lang: en
---

A new Kubernetes namespace is not a security boundary. Pods can usually talk to every other pod, Service, and external address until a CNI enforces something different.

Kubernetes NetworkPolicy is that control. It is a namespace-scoped firewall expressed with pod labels, namespace labels, ports, and CIDR blocks. The API object is portable, but enforcement is not. A cluster can accept a perfectly valid NetworkPolicy and still send every packet through, because the CNI plugin is responsible for making the rules real.

That difference between "the policy exists" and "the traffic is blocked" is the reason I built this lab.

![A client reaches api and db while an intruder is blocked and DNS remains available](../image/blog/Kubernetes-Network-Policy-Default-Deny/network-policy-lab.svg)

The lab ran on the existing four-node k3s cluster: one control-plane node and three agents on Hyper-V, all on `v1.36.5+k3s1`. I created four pods in an isolated `netpol-lab` namespace, tested default allow, applied default deny in both directions, restored DNS with an explicit egress rule, and then allowed only one application path.

The most useful result was not the final YAML. It was the sequence:

1. Before any policy, every source reached every destination.
2. Default deny blocked the application traffic and DNS.
3. Allowing DNS restored name resolution but not application access.
4. Allowing the client required both source egress and destination ingress.
5. The intruder could send packets toward `api`, but the destination ingress rule still rejected them.
6. External egress stayed blocked even after DNS returned.

That is the operational mental model I want to keep.

## What the lab built

| Component | Version / setting |
|---|---|
| Kubernetes | k3s `v1.36.5+k3s1` |
| Namespace | `netpol-lab` |
| API server workload | `hashicorp/http-echo:1.0` |
| Database-shaped workload | `hashicorp/http-echo:1.0` |
| Client and intruder | `alpine:3.20` |
| Service API | `api:80` to pod port `8080` |
| Service DB | `db:80` to pod port `8080` |
| Storage | No persistent volumes required |
| CNI | k3s Flannel installation with its built-in NetworkPolicy controller |

The image IDs resolved in the cluster were:

```text
hashicorp/http-echo:1.0
docker.io/hashicorp/http-echo@sha256:fcb75f691c8b0414d670ae570240cbf95502cc18a9ba57e982ecac589760a186

alpine:3.20
docker.io/library/alpine@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc
```

The four application identities were:

| Pod label | Role |
|---|---|
| `app=client` | Trusted frontend traffic source |
| `app=api` | Service that should accept client traffic |
| `app=db` | Second service that should accept client traffic |
| `app=intruder` | Untrusted source used to prove ingress denial |

## Understand the policy model before writing YAML

NetworkPolicy has a small API surface, but several behaviors are easy to misread.

### A policy selects pods, not namespaces

Every policy lives in one namespace. Its `podSelector` selects pods in that same namespace. An empty selector selects every pod in the namespace:

```yaml
podSelector: {}
```

That selector is the basis for a namespace-wide default deny.

### A pod is isolated only for the directions in `policyTypes`

If a policy selects a pod and includes `Ingress`, ingress traffic to that pod is isolated. If it includes `Egress`, outbound traffic from that pod is isolated.

Once isolated:

- a direction with no matching rules is denied;
- a direction with matching rules is allowed only for the declared peers and ports.

The following policy isolates both directions and intentionally declares no rules at all:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: netpol-lab
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

This is a powerful object. It is also why DNS disappears immediately.

### Rules are additive

Multiple policies that select the same pod do not replace each other. The allowed set is the union of every matching rule.

That means a DNS policy can select all pods in the namespace, while an application policy selects only `app=client`. The client receives both sets of permissions.

### Both source egress and destination ingress can be evaluated

If the source pod is selected by an egress policy and the destination pod is selected by an ingress policy, both directions must allow the connection.

This is the part that surprises people. A rule on `api` does not help if `client` still has default-deny egress. A rule on `client` does not help if `api` still has default-deny ingress.

### Service ports and pod ports are different

The client requested:

```text
http://api.netpol-lab.svc.cluster.local
```

That Service listens on port `80` and forwards to pod port `8080`.

The NetworkPolicy allowed port `8080`, not port `80`. Policies ultimately select the destination pod and its port after Service translation. Confusing these two ports is a common reason a policy looks correct but blocks the traffic.

## Step 1: Deploy a deliberately open demo

Create the namespace and four small workloads:

```bash
sudo k3s kubectl create namespace netpol-lab
```

Save the following as `netpol-lab.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: netpol-lab
spec:
  replicas: 1
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
        - name: api
          image: hashicorp/http-echo:1.0
          args:
            - "-listen=:8080"
            - "-text=hello from api"
          ports:
            - name: http
              containerPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: api
  namespace: netpol-lab
spec:
  selector:
    app: api
  ports:
    - name: http
      port: 80
      targetPort: 8080
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: db
  namespace: netpol-lab
spec:
  replicas: 1
  selector:
    matchLabels:
      app: db
  template:
    metadata:
      labels:
        app: db
    spec:
      containers:
        - name: db
          image: hashicorp/http-echo:1.0
          args:
            - "-listen=:8080"
            - "-text=hello from db"
          ports:
            - name: http
              containerPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: db
  namespace: netpol-lab
spec:
  selector:
    app: db
  ports:
    - name: http
      port: 80
      targetPort: 8080
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: client
  namespace: netpol-lab
spec:
  replicas: 1
  selector:
    matchLabels:
      app: client
  template:
    metadata:
      labels:
        app: client
        role: frontend
    spec:
      containers:
        - name: client
          image: alpine:3.20
          command:
            - /bin/sh
            - -c
            - sleep 3600
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: intruder
  namespace: netpol-lab
spec:
  replicas: 1
  selector:
    matchLabels:
      app: intruder
  template:
    metadata:
      labels:
        app: intruder
        role: untrusted
    spec:
      containers:
        - name: intruder
          image: alpine:3.20
          command:
            - /bin/sh
            - -c
            - sleep 3600
```

Apply it and wait for the Deployments:

```bash
sudo k3s kubectl apply -f netpol-lab.yaml
sudo k3s kubectl -n netpol-lab rollout status deployment/api deployment/db deployment/client deployment/intruder --timeout=180s
sudo k3s kubectl -n netpol-lab get pods -o wide
```

The pods landed on multiple nodes:

```text
NAME                       READY   STATUS    IP           NODE
api-67ff7bd499-db62v       1/1     Running   10.42.3.80   k3s-agent-2
client-6b768bb4f5-wr2xf    1/1     Running   10.42.3.82   k3s-agent-2
db-554bf47ffc-fbsb4        1/1     Running   10.42.0.69   k3s-server
intruder-cc6f4d455-h9llw   1/1     Running   10.42.3.81   k3s-agent-2
```

This matters because the policy is enforced for pod-to-pod traffic across nodes. It is not a same-node-only demonstration.

## Step 2: Prove the cluster starts in default allow

Before adding a policy, query both Services from both source pods:

```bash
sudo k3s kubectl -n netpol-lab exec deploy/client -- \
  wget -qO- -T 3 http://api.netpol-lab.svc.cluster.local

sudo k3s kubectl -n netpol-lab exec deploy/client -- \
  wget -qO- -T 3 http://db.netpol-lab.svc.cluster.local

sudo k3s kubectl -n netpol-lab exec deploy/intruder -- \
  wget -qO- -T 3 http://api.netpol-lab.svc.cluster.local

sudo k3s kubectl -n netpol-lab exec deploy/intruder -- \
  wget -qO- -T 3 http://db.netpol-lab.svc.cluster.local
```

All four requests succeeded:

```text
hello from api
hello from db
hello from api
hello from db
```

That is default allow. No NetworkPolicy selected these pods, so both ingress and egress were unrestricted.

A Namespace alone did not isolate them. Names provide naming, RBAC scope, quota scope, and policy scope. They do not create packet filtering by themselves.

## Step 3: Add default deny and watch DNS disappear

Apply the default-deny policy:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: netpol-lab
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

```bash
sudo k3s kubectl apply -f default-deny.yaml
sudo k3s kubectl -n netpol-lab get networkpolicy
```

```text
NAME           POD-SELECTOR   AGE
default-deny   <none>         14s
```

The next client request did not get a timeout from the API. It failed earlier:

```text
wget: bad address 'api.netpol-lab.svc.cluster.local'
```

A direct DNS query failed as well:

```text
;; connection timed out; no servers could be reached
nslookup: write to '10.43.0.10': Connection refused
```

This is not a DNS bug. The pods are now isolated for egress, and the policy has no egress rules. Queries to CoreDNS are blocked like every other outbound packet.

This is the first operational lesson: **default deny without an explicit DNS allow will break service discovery.**

## Step 4: Restore DNS with a narrow egress rule

Add a policy that selects every pod in `netpol-lab` and allows port 53 only to the CoreDNS pods in `kube-system`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns-egress
  namespace: netpol-lab
spec:
  podSelector: {}
  policyTypes:
    - Egress
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

```bash
sudo k3s kubectl apply -f dns-egress.yaml
```

The `namespaceSelector` and `podSelector` are in the same list item, so they are combined with AND:

```text
namespace = kube-system
AND
pod label k8s-app = kube-dns
```

That is narrower than putting them in separate list items. Separate items are ORed and would allow either every pod in `kube-system` or every `kube-dns` pod in any selected namespace, depending on the exact rule.

DNS came back:

```text
Server:         10.43.0.10
Address:        10.43.0.10:53

Name:   api.netpol-lab.svc.cluster.local
Address: 10.43.54.194
```

Application traffic was still blocked:

```text
wget: can't connect to remote host (10.43.54.194): Connection refused
```

This is the correct intermediate state. Name resolution works. Network access does not.

## Step 5: Allow one application path in both directions

The client needs permission to leave `netpol-lab`, and `api` and `db` need permission to receive that traffic.

This policy allows client egress to the selected application pods:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-client-egress
  namespace: netpol-lab
spec:
  podSelector:
    matchLabels:
      app: client
  policyTypes:
    - Egress
  egress:
    - to:
        - podSelector:
            matchExpressions:
              - key: app
                operator: In
                values:
                  - api
                  - db
      ports:
        - protocol: TCP
          port: 8080
```

This policy allows ingress to `api` and `db`, but only from `client` on the same pod port:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-client-ingress
  namespace: netpol-lab
spec:
  podSelector:
    matchExpressions:
      - key: app
        operator: In
        values:
          - api
          - db
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: client
      ports:
        - protocol: TCP
          port: 8080
```

Apply both:

```bash
sudo k3s kubectl apply -f allow-client.yaml
```

The trusted client reached both Services:

```text
hello from api
hello from db
```

The `8080` value is the pod port, not the Service port. The browser or test client can keep using `http://api`, but the policy speaks in terms of the destination workload.

## Step 6: Prove that ingress policy still blocks the intruder

At this point the intruder has default-deny egress, so a failed request would not prove much. I added an egress policy that lets the intruder send traffic to `api`.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-intruder-probe
  namespace: netpol-lab
spec:
  podSelector:
    matchLabels:
      app: intruder
  policyTypes:
    - Egress
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: api
      ports:
        - protocol: TCP
          port: 8080
```

```bash
sudo k3s kubectl apply -f intruder-probe.yaml
```

The intruder could now resolve and send toward `api`, but the destination ingress policy still rejected the connection:

```text
wget: can't connect to remote host (10.43.54.194): Connection refused
command terminated with exit code 1
```

The intruder rule allowed egress to `api`. It did not grant access to `db`:

```text
wget: can't connect to remote host (10.43.202.131): Connection refused
command terminated with exit code 1
```

This is the useful proof. The allowed path is narrow in both directions:

```text
client -> api:8080   allowed
client -> db:8080    allowed
intruder -> api      source egress allowed, destination ingress denied
intruder -> db       source egress denied
```

The final policy inventory was:

```text
NAME                   POD-SELECTOR
allow-client-egress    app=client
allow-client-ingress   app in (api,db)
allow-dns-egress       <none>
allow-intruder-probe   app=intruder
default-deny           <none>
```

Several policies selected the same pods. That is expected. NetworkPolicy is additive, and the effective permission is the union of all matching rules.

## Step 7: External egress is still denied

DNS allowance does not imply internet access. The client could resolve `example.com`, but the outbound TCP connection was refused:

```text
wget: can't connect to remote host (104.20.23.154): Connection refused
command terminated with exit code 1
```

That is the desired default. If a workload must call a fixed external endpoint, add an `ipBlock` rule with a destination CIDR and port:

```yaml
egress:
  - to:
      - ipBlock:
          cidr: 203.0.113.10/32
    ports:
      - protocol: TCP
        port: 443
```

For a range:

```yaml
egress:
  - to:
      - ipBlock:
          cidr: 198.51.100.0/24
          except:
            - 198.51.100.128/25
    ports:
      - protocol: TCP
        port: 443
```

Avoid treating `0.0.0.0/0` on all ports as an egress policy. It is explicit, but it is not restrictive. A policy that allows every destination can create false confidence because the manifest now looks security-conscious while the workload still has the same reachability as before.

## Why it worked on this k3s cluster

NetworkPolicy is part of the Kubernetes API, but the CNI performs enforcement. The official documentation repeats this distinction because it matters:

- The API server validates and stores the policy.
- The controller and CNI translate the policy into packet filtering.
- An unsupported CNI can leave the object present and the traffic open.

This lab used the k3s installation on the four-node Hyper-V cluster. The built-in controller enforced the policies across pods on different nodes, which the test output demonstrated.

Do not generalize from that result to every cluster. Verify the actual CNI in use:

```bash
sudo k3s kubectl -n kube-system get pods
sudo k3s kubectl get nodes -o wide
sudo k3s kubectl get pods -A -o wide | grep -E 'calico|cilium|flannel|network'
```

The important question is not "does the API accept the YAML?" It is "does a request that should fail actually fail?"

## What NetworkPolicy does not do

NetworkPolicy is a useful control, but it is not a complete security boundary.

- It does not encrypt traffic. Use mTLS or a service mesh when transport identity matters.
- It does not authenticate users or applications.
- It is not an L7 firewall. It cannot inspect HTTP paths, methods, gRPC services, or Kafka topics.
- It does not replace RBAC, admission control, Pod Security, image scanning, or runtime detection.
- It does not automatically discover the correct allow list for an existing application.
- It does not guarantee how host-networked pods or traffic on some node and CNI paths will be treated.
- It does not make a policy effective if the CNI does not enforce it.

The right framing is defense in depth. NetworkPolicy limits reachability. It does not prove that an allowed caller is trustworthy.

## A production rollout plan

The safe rollout is incremental and observable:

1. Inventory namespace traffic before blocking anything. Identify service dependencies, DNS, metrics, ingress controllers, and external endpoints.
2. Confirm that the CNI enforces NetworkPolicy with a known-good allow/deny test.
3. Start in a non-production namespace with default deny in both directions.
4. Add DNS egress to the cluster DNS pods on UDP and TCP port 53.
5. Add source egress and destination ingress for each required path.
6. Test positive and negative cases from real pods, not only from your workstation.
7. Add observability for dropped flows where the CNI supports it.
8. Move namespace by namespace, with an explicit rollback patch.
9. Keep the policies in Git and test them in CI or a disposable lab.

The positive test proves the application still works. The negative test proves the policy is doing something.

## Troubleshooting checklist

| Symptom | Check |
|---|---|
| Policy exists but nothing changes | Confirm the CNI actually enforces NetworkPolicy |
| DNS breaks after default deny | Add egress to `kube-system/kube-dns` on UDP and TCP 53 |
| A client to Service still fails | Allow both source egress and destination ingress |
| The policy allows port 80 but traffic still fails | Allow the Service `targetPort`, such as pod port 8080 |
| Only one namespace can reach the service | Use a `namespaceSelector` with the correct namespace label |
| A rule is broader than expected | Put selector fields in the same list item for AND, separate items for OR |
| Pods on one node behave differently | Test cross-node traffic and inspect the CNI's host-network behavior |
| External endpoint fails after DNS is allowed | Add an explicit `ipBlock` egress rule for the destination CIDR and port |
| Traffic still fails after adding `ipBlock` | Remember that ClusterIP Services resolve to selected pods, not to a policy peer named after the Service |

## Clean up the lab

Delete the entire namespace when the evidence is captured:

```bash
sudo k3s kubectl delete namespace netpol-lab
```

Check that the namespace is gone:

```bash
sudo k3s kubectl get namespace netpol-lab
```

The second command should return `NotFound`. The article's tests and screenshots should be committed; the disposable namespace should not be left behind.

## Takeaway

The useful NetworkPolicy workflow is:

```text
default allow
  -> default deny
  -> explicit DNS
  -> explicit source egress
  -> explicit destination ingress
  -> positive and negative tests
```

The YAML is small. The reasoning is the product: know which pods are selected, which direction is isolated, which port the policy sees, and whether the CNI actually enforces the rule.

Default allow is not a strategy. Default deny plus a tested allow list is a much better starting point.

## References

- [Kubernetes: Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [Kubernetes: Declare Network Policy](https://kubernetes.io/docs/tasks/administer-cluster/declare-network-policy/)
- [Kubernetes: Network Plugins](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/)
- [K3s networking and network policy](https://docs.k3s.io/networking)
