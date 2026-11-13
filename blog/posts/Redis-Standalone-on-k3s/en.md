---
title: "Redis Standalone on k3s: Password Auth, Longhorn Persistence, and a Restart Proof"
date: 2026-11-13
tags: [redis, kubernetes, k3s, longhorn, storage, security]
excerpt: "Deploy a single-replica Redis on k3s with a required password, a Longhorn-backed PersistentVolumeClaim, and a restart test that proves the data actually survives on a different node."
image: Redis-Standalone-on-k3s/og.jpg
lang: en
---

Redis is usually the first stateful service a team puts on Kubernetes, and it is also the first one that quietly loses data when the pod is replaced. A Deployment that looks healthy says nothing about whether the volume is real, whether the password is enforced, or whether the process comes back with the same dataset.

This article does the boring version properly. One Redis pod, one password-protected port, one Longhorn volume, and three checks that matter: an unauthenticated client is rejected, a wrong password is rejected, and a key written before a pod deletion is still readable afterwards on a different node.

Everything below ran on the four-node `k3s-lab` cluster — one server plus three agents on Hyper-V, `v1.36.5+k3s1`, with Longhorn already installed. Commands are issued from the Linux master so the code blocks stay copyable.

## What "standalone" means here

| Component | Version / setting |
|---|---|
| Redis | `redis:8.8.4-alpine`, digest-pinned |
| Kubernetes | k3s `v1.36.5+k3s1` |
| Storage | Longhorn, `1Gi`, `ReadWriteOnce` |
| Namespace | `redis` |
| Replicas | 1 |
| Persistence | AOF, `appendfsync everysec` |
| Exposure | `ClusterIP` only |
| Authentication | Single `requirepass` from a Secret |

Standalone is a deliberate choice, not a shortcut: one process holds the dataset, there is no replica to fail over to, and a node outage is a Redis outage. What we gain is a small, understandable unit that proves the storage and auth path before anyone reaches for Sentinel or Cluster mode.

## The trap: two default StorageClasses

Longhorn installs on this lab alongside the k3s built-in local storage, and both are annotated as the cluster default:

```bash
sudo k3s kubectl get sc
```

```text
NAME                   PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
local-path (default)   rancher.io/local-path   Delete          WaitForFirstConsumer   false                  43h
longhorn (default)     driver.longhorn.io      Delete          Immediate              true                   42h
longhorn-static        driver.longhorn.io      Delete          Immediate              true                   42h
```

`local-path` also carries the `(default)` marker, so a PVC that omits `storageClassName` is not guaranteed to land on Longhorn. Worse, the failure is silent until you notice the volume is node-local and the pod cannot move.

The claim in this deployment therefore names the class explicitly:

```yaml
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: longhorn
  resources:
    requests:
      storage: 1Gi
```

If you ever wonder which class a bound claim used, `kubectl get pvc` shows it in the `STORAGECLASS` column. A claim that says `<unset>` is using whichever class the admission chain picked — which is exactly what you do not want in a lab with two defaults.

## Step 1: namespace and password first

The Deployment reads its password from a Secret, so the Secret has to exist before the pod is scheduled. Create both up front and generate the password on the machine that owns the cluster, never in the manifest:

```bash
sudo k3s kubectl create namespace redis --dry-run=client -o yaml | sudo k3s kubectl apply -f -

PW=$(openssl rand -hex 24)
sudo k3s kubectl -n redis create secret generic redis-auth \
  --from-literal=password="$PW" \
  --dry-run=client -o yaml | sudo k3s kubectl apply -f -
```

The `--dry-run=client | kubectl apply` pattern makes the command idempotent: re-running it updates the Secret instead of failing with `AlreadyExists`. Nothing prints the value, and nothing writes it to disk.

In a real cluster this Secret would come from External Secrets, Sealed Secrets, or Vault — the mechanism is deliberately out of scope here. What matters is that the password never appears in the repository.

## Step 2: the PersistentVolumeClaim

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: redis-data
  namespace: redis
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: longhorn
  resources:
    requests:
      storage: 1Gi
```

`ReadWriteOnce` is the correct mode for a single Redis process. It means the volume can be mounted read-write by one node at a time, which is exactly the guarantee that stops two Redis pods from writing to the same append-only file during a rolling update.

## Step 3: a Deployment that cannot corrupt its own data

```yaml
spec:
  replicas: 1
  strategy:
    type: Recreate
  template:
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 999
        runAsGroup: 999
        fsGroup: 999
      containers:
        - name: redis
          image: redis:8.8.4-alpine@sha256:1273af45b299d2b8b60d0e400d90aa6c2c5b1794f01d6a7ca60ff3ba6e65efb5
          args:
            - redis-server
            - --appendonly
            - "yes"
            - --appendfsync
            - everysec
            - --requirepass
            - "$(REDIS_PASSWORD)"
```

Three details are doing real work:

- `strategy: Recreate` — the default `RollingUpdate` would start the new pod before the old one releases the RWO volume. The new pod would sit in `ContainerCreating` until the old one exits, which looks like a broken rollout. `Recreate` makes the ordering explicit.
- `runAsNonRoot` with UID/GID `999` — the Alpine image ships a `redis` user at that UID. Running as root would let a compromised process rewrite the volume, and Kubernetes would have no reason to complain.
- `fsGroup: 999` — without it the mounted Longhorn volume is owned by root, and Redis cannot create `appendonlydir`. This is the single most common cause of a Redis pod that starts and immediately crash-loops on `/data`.

The probes use the same password from the environment, so a pod that cannot authenticate fails readiness instead of silently accepting no traffic:

```yaml
readinessProbe:
  exec:
    command:
      - sh
      - -c
      - redis-cli -a "$REDIS_PASSWORD" ping | grep -q PONG
```

The container's `securityContext` also drops all capabilities and disables privilege escalation, because a Redis process needs neither.

## Step 4: a ClusterIP Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: redis
  namespace: redis
spec:
  type: ClusterIP
  selector:
    app: redis
  ports:
    - name: redis
      port: 6379
      targetPort: redis
```

Redis speaks a binary TCP protocol, not HTTP. There is no `Ingress` here on purpose: an HTTP ingress controller cannot proxy it, and exposing port 6379 to the internet is how unauthenticated Redis instances end up in breach reports. Reach it with `kubectl port-forward` from a trusted workstation when you need a client.

## Apply and check

```bash
sudo k3s kubectl apply -f /tmp/redis.yaml
sudo k3s kubectl -n redis get pvc,pod,svc
sudo k3s kubectl -n redis rollout status deploy/redis
```

<figure>
  <img src="../image/blog/Redis-Standalone-on-k3s/01-deploy-status.png" alt="Deployment on the k3s master: the PVC is Bound to Longhorn, the pod is 1/1 Running, and the ClusterIP Service exists.">
  <figcaption>Deployment on the k3s master: the PVC is Bound to Longhorn, the pod is 1/1 Running, and the ClusterIP Service exists.</figcaption>
</figure>

The first apply produced a short burst of scheduling warnings — `pod has unbound immediate PersistentVolumeClaims` — because Longhorn uses `Immediate` binding and the claim had not finished provisioning when the scheduler looked at it. Nothing was wrong; the claim bound within seconds and the pod started. If a claim stays `Pending` for more than a minute, look at the Longhorn manager logs and the volume's replica scheduling, not at the Deployment.

## Step 5: prove authentication is enforced

Three cases, in the same pod:

```bash
# no credentials
sudo k3s kubectl -n redis exec deploy/redis -- redis-cli ping

# wrong credentials
sudo k3s kubectl -n redis exec deploy/redis -- env REDISCLI_AUTH=wrong-password redis-cli ping

# real credentials, read from the Secret at runtime
P=$(sudo k3s kubectl -n redis get secret redis-auth -o jsonpath='{.data.password}' | base64 -d)
sudo k3s kubectl -n redis exec deploy/redis -- env REDISCLI_AUTH="$P" redis-cli ping
```

<figure>
  <img src="../image/blog/Redis-Standalone-on-k3s/02-auth-tests.png" alt="Three authentication cases: no credentials gives NOAUTH, a wrong password gives WRONGPASS, and the Secret value gives PONG.">
  <figcaption>Three authentication cases: no credentials gives NOAUTH, a wrong password gives WRONGPASS, and the Secret value gives PONG.</figcaption>
</figure>

```text
NOAUTH Authentication required.

AUTH failed: WRONGPASS invalid username-password pair or user is disabled.
NOAUTH Authentication required.

PONG
```

The `REDISCLI_AUTH` environment variable exists specifically so the password does not appear in the container's process list. Passing `-a` on the command line works, but it is visible to anyone who can read `/proc` inside the container — acceptable for a probe, not for an operator workflow.

## Step 6: prove the data survives a new pod

Write a key, confirm AOF is enabled, delete the pod, wait for the replacement, then read the key back:

```bash
P=$(sudo k3s kubectl -n redis get secret redis-auth -o jsonpath='{.data.password}' | base64 -d)

sudo k3s kubectl -n redis exec deploy/redis -- env REDISCLI_AUTH="$P" redis-cli set demo:key survives
sudo k3s kubectl -n redis exec deploy/redis -- env REDISCLI_AUTH="$P" redis-cli info persistence | grep -E 'aof_enabled|aof_last_write_status'

sudo k3s kubectl -n redis delete pod -l app=redis
sudo k3s kubectl -n redis rollout status deploy/redis

sudo k3s kubectl -n redis get pod -o wide
sudo k3s kubectl -n redis exec deploy/redis -- env REDISCLI_AUTH="$P" redis-cli get demo:key
```

<figure>
  <img src="../image/blog/Redis-Standalone-on-k3s/03-persistence-restart.png" alt="AOF is enabled before the pod is deleted; the replacement lands on another node and still returns the key.">
  <figcaption>AOF is enabled before the pod is deleted; the replacement lands on another node and still returns the key.</figcaption>
</figure>

```text
OK
aof_enabled:1
aof_rewrite_in_progress:0
aof_last_write_status:ok

pod "redis-7d595944f7-cmc42" deleted from redis namespace
deployment "redis" successfully rolled out

NAME                     READY   STATUS    RESTARTS   AGE   IP           NODE
redis-7d595944f7-dfl7c   1/1     Running   0          43s   10.42.2.21   k3s-agent-1

survives
```

The replacement landed on a different node than the pod it replaced. That is the part a `local-path` volume cannot do: the data lived on the Longhorn volume, not on the node's disk, so the scheduler was free to place the new pod wherever it fit.

`appendfsync everysec` is a deliberate compromise. Redis appends each write to the AOF buffer and flushes to disk once per second, so an unclean node crash can lose up to one second of writes. `always` removes that window at a large throughput cost; `no` gives the operating system full control and is not appropriate for anything you care about.

## Where the data actually lives

```bash
sudo k3s kubectl -n redis get pvc
sudo k3s kubectl -n longhorn-system get volumes.longhorn.io
```

<figure>
  <img src="../image/blog/Redis-Standalone-on-k3s/04-storage-endpoints.png" alt="The claim is bound to a Longhorn volume that reports attached and healthy, and the Service has one live endpoint.">
  <figcaption>The claim is bound to a Longhorn volume that reports attached and healthy, and the Service has one live endpoint.</figcaption>
</figure>

```text
NAME         STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS
redis-data   Bound    pvc-107d35f2-a71b-4b39-a1d3-95fea9ef3d40   1Gi        RWO            longhorn

NAME                                       DATA ENGINE   STATE      ROBUSTNESS   SIZE         NODE
pvc-107d35f2-a71b-4b39-a1d3-95fea9ef3d40   v1            attached   healthy      1073741824   k3s-agent-1
```

`attached` means a node currently has the volume mapped, and `healthy` means every scheduled replica is in sync. If Redis is running but this object is `degraded` or `faulted`, the pod is talking to a volume that Longhorn does not consider safe — fix that before trusting the data.

## What this deployment is not

| Gap | Consequence | Fix when it matters |
|---|---|---|
| One replica | Node loss means downtime | Sentinel or Redis Cluster |
| No TLS | Traffic is plaintext inside the cluster | `tls-port`, cert-manager certificates, client CA |
| Password in container args | Readable from the pod spec and `/proc` | `redis.conf` from a mounted Secret, or ACL file |
| No backup | PVC deletion destroys the data | Longhorn backups to S3/NFS, or `BGSAVE` snapshots shipped off-cluster |
| Single shared password | No per-user audit trail | Redis ACL users, one per application |
| No memory limit tuning | `OOMKilled` under load | `maxmemory` plus an eviction policy |

The last row is the one that bites first in practice. A Redis container with a 512 MiB limit and no `maxmemory` setting will be killed by the kernel before Redis ever considers evicting a key. Set `--maxmemory` below the container limit and choose `allkeys-lru` or `noeviction` deliberately.

## Troubleshooting

**Pod stuck in `ContainerCreating`, PVC `Pending`.** With `Immediate` binding the volume is provisioned before scheduling. Check `kubectl -n longhorn-system get volumes.longhorn.io` and the Longhorn manager logs; on a lab this usually means a node is missing `iscsid` or is out of disk.

**Pod crash-loops with `Permission denied` on `/data`.** `fsGroup` is missing or does not match the UID Redis runs as. `kubectl exec` into the pod as root is not possible by design here; inspect `kubectl -n redis describe pod` and the `Security Context` section instead.

**`NOAUTH` from your own client.** The password was not passed. Use `REDISCLI_AUTH` or a `redis-cli -a` invocation, and remember that `redis-cli` prints a warning when `-a` is used.

**Rollout hangs on `Waiting for deployment ... 0 of 1 updated replicas are available`.** The old pod has not released the RWO volume. Confirm `strategy: Recreate` is still in the manifest rather than `RollingUpdate`.

## Cleanup

```bash
sudo k3s kubectl delete namespace redis
```

Because the StorageClass reclaim policy is `Delete`, removing the namespace also removes the PVC, the PV, and the Longhorn volume. That is convenient in a lab and dangerous anywhere else — on a real cluster you want `Retain` plus a tested restore path before you run that command.

## What to take away

- Name the StorageClass explicitly when more than one class is marked default.
- Create the Secret before the Deployment, and never put the password in the manifest.
- `Recreate` plus `ReadWriteOnce` is the correct pair for a single-writer stateful pod.
- Prove auth with three cases, not one: no password, wrong password, correct password.
- A restart test that lands on a different node is the only convincing proof that storage is actually shared.
- Standalone Redis is a fine lab and a poor production default; the gaps are known and each one has a named fix.

## References

- [Redis persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
- [Redis security and ACLs](https://redis.io/docs/latest/operate/oss_and_stack/management/security/)
- [Kubernetes Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Longhorn volumes](https://longhorn.io/docs/latest/concepts/volumes/)
- [k3s storage](https://docs.k3s.io/storage)