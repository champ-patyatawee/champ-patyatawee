---
title: "Redis HA on k3s: Operator-Managed Sentinel, Failover, and Data That Survives"
date: 2026-11-13
tags: [redis, kubernetes, k3s, sentinel, operator, ha, longhorn]
excerpt: "Run three Redis replicas plus three Sentinels with the OT-Container-Kit operator, then delete the master and prove Sentinel promotes a replica in about ten seconds without losing a write."
image: Redis-HA-with-Operator-and-Sentinel-on-k3s/og.jpg
lang: en
---

A single Redis pod is easy. A Redis pod that keeps serving after the node running it disappears is a different problem, and it is the point where most tutorials stop at "set `replicas: 3`" and call it high availability.

Three copies of a stateless web server behind a Service is HA. Three copies of Redis is not: only one of them accepts writes, the other two copy it, and something has to decide which one takes over when the first one dies. That something is Sentinel.

This lab runs three Redis nodes and three Sentinels on the four-node `k3s-lab` cluster, managed by the OT-Container-Kit Redis operator. Then it deletes the master pod twice and measures what actually happens: which Sentinel decision fires, how long it takes, whether the client service follows, and whether a key written before the failure is still readable afterwards.

Everything below ran for real. Two failovers were performed; both promoted a replica in about ten seconds, and the key survived both.

## What "HA" means with Sentinel

| Component | Role | Count |
|---|---|---|
| Redis master | Accepts reads and writes | 1 |
| Redis replicas | Copy the master, ready to be promoted | 2 |
| Sentinels | Monitor the master, agree it is down, elect a replica | 3 |
| Quorum | Sentinels that must agree before a failover | 2 |
| Client entry point | `redis-replication-master` Service | 1 |

Sentinel does not load-balance and does not shard. Every write still goes to one node, and every replica holds the whole dataset. That is why Sentinel is the right model for a few gigabytes and the wrong model for a dataset that no longer fits on one machine — that is Redis Cluster's job.

The failover is not instantaneous and it is not free. In this lab the gap between deleting the master and a new master being announced was about ten seconds. During that window, writes fail. Sentinel buys you survival, not zero downtime.

## Versions

| Component | Version |
|---|---|
| Kubernetes | k3s `v1.36.5+k3s1` |
| Operator chart | `ot-helm/redis-operator` `0.27.0` |
| Operator image | `quay.io/opstree/redis-operator:v0.27.0` |
| Redis image | `quay.io/opstree/redis:v8.8.2` |
| Sentinel image | `quay.io/opstree/redis-sentinel:v8.8.2` |
| Storage | Longhorn, `1Gi` per replica |
| Namespace | `redis-ha` |

## Choosing the operator

The obvious first candidate was the Spotahome `redis-operator`, which has a clean `RedisFailover` custom resource that creates Redis and Sentinel together. Its repository was archived in June 2026 and is read-only, so building a 2026 article on it would mean recommending an unmaintained component.

The Bitnami `redis` chart is the most widely deployed alternative, and its Sentinel mode is solid. The catch in this environment is the image supply chain: the free `bitnami/redis` repository no longer publishes version tags (requests for `8.10.3` return 404), only `latest` and digest tags, which makes a reproducible pinned lab awkward.

The OT-Container-Kit operator (`ot-helm/redis-operator`) is actively maintained, publishes versioned operator and Redis images, and models Redis and Sentinel as two custom resources that are each easy to inspect. That is what this article uses.

## Install the operator

```bash
helm repo add ot-helm https://ot-container-kit.github.io/helm-charts/
helm repo update

helm upgrade --install redis-operator ot-helm/redis-operator \
  --namespace ot-operators --create-namespace \
  --version 0.27.0
```

The chart installs four CRDs — `redis`, `redisclusters`, `redisreplications`, and `redissentinels` — and one Deployment. Confirm it is running before creating any custom resource:

```bash
sudo k3s kubectl -n ot-operators get pods
sudo k3s kubectl -n ot-operators get deploy redis-operator \
  -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
```

## The password, before anything else

The operator reads the password from a Secret and injects it into the Redis pods as `REDIS_PASSWORD`, which the image entrypoint turns into `requirepass` and `masterauth`. Generate it on the cluster, never in the manifest:

```bash
sudo k3s kubectl create namespace redis-ha --dry-run=client -o yaml | sudo k3s kubectl apply -f -

PW=$(openssl rand -hex 24)
sudo k3s kubectl -n redis-ha create secret generic redis-ha-auth \
  --from-literal=password="$PW" \
  --dry-run=client -o yaml | sudo k3s kubectl apply -f -
```

The same Secret is referenced twice: once by the Redis resource (so the server requires the password) and once by the Sentinel resource (so Sentinel can authenticate when it reconfigures replicas). One Secret, two consumers, no plaintext in the CR.

## The Redis and Sentinel resources

A ConfigMap carries the extra Redis settings. `additionalRedisConfig` takes a **ConfigMap name**, not inline text — the operator mounts it at `/etc/redis/external.conf.d` and Redis includes every `*.conf` file in that directory.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: redis-extra-config
  namespace: redis-ha
data:
  redis.conf: |
    appendonly yes
    appendfsync everysec
---
apiVersion: redis.redis.opstreelabs.in/v1beta2
kind: RedisReplication
metadata:
  name: redis-replication
  namespace: redis-ha
spec:
  clusterSize: 3
  kubernetesConfig:
    image: quay.io/opstree/redis:v8.8.2
    imagePullPolicy: IfNotPresent
    redisSecret:
      name: redis-ha-auth
      key: password
    resources:
      requests:
        cpu: 100m
        memory: 128Mi
      limits:
        cpu: 500m
        memory: 512Mi
    service:
      serviceType: ClusterIP
  redisConfig:
    additionalRedisConfig: redis-extra-config
  podSecurityContext:
    runAsUser: 1000
    runAsGroup: 1000
    fsGroup: 1000
  storage:
    volumeClaimTemplate:
      spec:
        accessModes:
          - ReadWriteOnce
        storageClassName: longhorn
        resources:
          requests:
            storage: 1Gi
  affinity:
    podAntiAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100
          podAffinityTerm:
            topologyKey: kubernetes.io/hostname
            labelSelector:
              matchLabels:
                app: redis-replication
---
apiVersion: redis.redis.opstreelabs.in/v1beta2
kind: RedisSentinel
metadata:
  name: redis-sentinel
  namespace: redis-ha
spec:
  clusterSize: 3
  kubernetesConfig:
    image: quay.io/opstree/redis-sentinel:v8.8.2
    imagePullPolicy: IfNotPresent
    resources:
      requests:
        cpu: 50m
        memory: 64Mi
      limits:
        cpu: 200m
        memory: 128Mi
    service:
      serviceType: ClusterIP
  redisSentinelConfig:
    redisReplicationName: redis-replication
    masterGroupName: mymaster
    quorum: "2"
    downAfterMilliseconds: "5000"
    failoverTimeout: "10000"
    redisReplicationPassword:
      secretKeyRef:
        name: redis-ha-auth
        key: password
  securityContext:
    allowPrivilegeEscalation: false
    capabilities:
      drop:
        - ALL
  affinity:
    podAntiAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100
          podAffinityTerm:
            topologyKey: kubernetes.io/hostname
            labelSelector:
              matchLabels:
                app: redis-sentinel
```

Four things in that manifest are load-bearing:

- `runAsUser: 1000` matches the `redis` user inside the image. The entrypoint rewrites `/etc/redis/redis.conf` at startup; running as any other UID fails with `Permission denied` and Redis comes up with no password at all.
- `storageClassName: longhorn` is explicit because both `local-path` and `longhorn` are marked default in this cluster.
- `downAfterMilliseconds: "5000"` is how long Sentinel waits before declaring the master subjectively down. Two seconds would flap under load; thirty seconds feels like an outage.
- `quorum: "2"` of three Sentinels means one Sentinel can be unavailable and the cluster can still fail over, but one Sentinel alone can never trigger it.

## Apply and inspect

```bash
sudo k3s kubectl apply -f redis-ha.yaml
sudo k3s kubectl -n redis-ha get redisreplication,redissentinel
sudo k3s kubectl -n redis-ha get pods -o wide
```

![Operator, both custom resources, six pods spread across four nodes, and the two Services](../image/blog/Redis-HA-with-Operator-and-Sentinel-on-k3s/01-topology.png)

Six pods: three Redis and three Sentinel. The operator spreads them with preferred anti-affinity, so they land on four different nodes rather than stacking on one.

Two Services matter to an application:

| Service | Port | Purpose |
|---|---|---|
| `redis-replication-master` | 6379 | Always points at the current master |
| `redis-sentinel-sentinel` | 26379 | Sentinel API for sentinel-aware clients |

`redis-replication-replica`, `redis-replication`, and the headless variants also exist, but applications that want automatic promotion should talk to the master Service or ask Sentinel directly.

## Prove Sentinel agrees on the topology

Ask a Sentinel what it believes, rather than inferring it from pod names:

```bash
sudo k3s kubectl -n redis-ha exec redis-sentinel-sentinel-0 -- \
  redis-cli -p 26379 SENTINEL get-master-addr-by-name mymaster
```

![Sentinel reports the master, two replicas, two peer Sentinels, and a healthy quorum](../image/blog/Redis-HA-with-Operator-and-Sentinel-on-k3s/02-sentinel.png)

```text
10.42.1.36
6379

2      # replicas known to this Sentinel
2      # other Sentinels known to this Sentinel
OK 3 usable Sentinels. Quorum and failover authorization can be reached
```

The last line is the one to keep. A deployment can look healthy while Sentinel considers the quorum unreachable — for example when two Sentinels share a node that is about to fail. `SENTINEL ckquorum` answers that directly.

## Prove authentication is enforced

One trap here: the operator injects `REDISCLI_AUTH` into the Redis pods, so a bare `redis-cli ping` authenticates by itself and returns `PONG`. To see the unauthenticated behaviour, unset it:

```bash
sudo k3s kubectl -n redis-ha exec redis-replication-1 -- \
  env -u REDISCLI_AUTH redis-cli ping

sudo k3s kubectl -n redis-ha exec redis-replication-1 -- \
  env REDISCLI_AUTH=wrong redis-cli ping

P=$(sudo k3s kubectl -n redis-ha get secret redis-ha-auth -o jsonpath='{.data.password}' | base64 -d)
sudo k3s kubectl -n redis-ha exec redis-replication-1 -- \
  env REDISCLI_AUTH="$P" redis-cli ping
```

![NOAUTH without a password, WRONGPASS with a bad one, PONG with the Secret value](../image/blog/Redis-HA-with-Operator-and-Sentinel-on-k3s/03-auth.png)

```text
NOAUTH Authentication required.

AUTH failed: WRONGPASS invalid username-password pair or user is disabled.
NOAUTH Authentication required.

PONG
```

The same call also confirms replication is live: `role:master`, `connected_slaves:2`, both links `online` at the same offset. A replica at a lower offset is a replica that would lose writes if it were promoted right now.

## Delete the master and measure the failover

Write a key to the master, delete the master pod, then poll Sentinel until it names a different address:

```bash
P=$(sudo k3s kubectl -n redis-ha get secret redis-ha-auth -o jsonpath='{.data.password}' | base64 -d)

sudo k3s kubectl -n redis-ha exec redis-replication-2 -- \
  env REDISCLI_AUTH="$P" redis-cli set ha:again survives-2

sudo k3s kubectl -n redis-ha delete pod redis-replication-2

for i in $(seq 1 24); do
  sudo k3s kubectl -n redis-ha exec redis-sentinel-sentinel-1 -- \
    redis-cli -p 26379 SENTINEL get-master-addr-by-name mymaster | head -1
  sleep 3
done
```

![Failover timeline: master deleted at 08:30:23, Sentinel announces a new master at 08:30:33, key still readable](../image/blog/Redis-HA-with-Operator-and-Sentinel-on-k3s/04-failover.png)

```text
[08:30:21] current master pod=redis-replication-2 ip=10.42.2.25
[08:30:23] deleting master pod redis-replication-2
[08:30:24] sentinel sees master=10.42.2.25
[08:30:27] sentinel sees master=10.42.2.25
[08:30:30] sentinel sees master=10.42.2.25
[08:30:33] sentinel sees master=10.42.1.36
[08:30:33] promoted master ip=10.42.1.36

-- redis-replication-1 -- role:master  connected_slaves:1

[08:30:34] read back ha:again: survives-2
```

Ten seconds, and the write made just before the failure is still there. Three things happen in that window:

1. Sentinels stop hearing from the master and, after `down-after-milliseconds`, mark it subjectively down.
2. Once the quorum agrees, one Sentinel is elected to run the failover and promotes the replica with the highest replication offset.
3. The remaining replicas are reconfigured to follow the new master, and the operator updates `status.masterNode` plus the `redis-replication-master` Service endpoints.

That last step is worth checking explicitly, because a Sentinel failover and a Kubernetes Service update are two different systems:

```bash
sudo k3s kubectl -n redis-ha get redisreplication redis-replication \
  -o jsonpath='{.status.masterNode}{"\n"}'
sudo k3s kubectl -n redis-ha get endpoints redis-replication-master
```

After the second failover, `status.masterNode` moved from `redis-replication-2` to `redis-replication-1` and the Service endpoint followed to `10.42.1.36:6379`.

The deleted pod is not gone forever. The operator recreates it, and it rejoins as a replica of the new master — which is what makes the next failover possible. After the first failure, the old master (`redis-replication-0`) came back with `role:slave`, `master_host` pointing at the promoted pod, and `master_link_status:up`.

## What HA does not give you

| Gap | Reality | Fix |
|---|---|---|
| Writes during failover | Fails for ~10 seconds | Retry with backoff, or a proxy that buffers |
| Client discovery | Clients must use Sentinel or the master Service | Sentinel-aware client, or an operator-managed Service |
| Dataset size | Every node stores everything | Redis Cluster for sharding |
| Network partitions | A partitioned old master can accept writes briefly | `min-replicas-to-write`, careful timeouts |
| Backups | Replication is not a backup | Longhorn snapshots or `BGSAVE` shipped off-cluster |
| Image security | Operator images expect to run as UID 1000 and write their own config | Build a hardened image, or accept the tradeoff |

The partition row deserves attention. Sentinel reduces availability during a partition on purpose: it prefers consistency, and a minority partition loses its master. If your application cannot tolerate that, the answer is not a longer timeout — it is a different consistency model.

## Troubleshooting

**Pods stuck in `ContainerCreating`, PVC `Pending`.** Longhorn creates the volume before scheduling with `Immediate` binding. Check `kubectl -n longhorn-system get volumes.longhorn.io` and the Longhorn manager logs.

**Redis starts with no password.** The entrypoint could not write `/etc/redis/redis.conf`, usually because `runAsUser` does not match the image's `redis` user (1000). It logs `Permission denied` and then `protected-mode no`; the fix is the UID, not the Secret.

**`additionalRedisConfig` fails with `configmap "appendonly yes..." not found`.** The field takes a ConfigMap name. The operator literally uses the string as the volume's ConfigMap.

**Sentinel crash-loops with `sentinel.conf: Permission denied`.** Same class of problem: the sentinel entrypoint writes into `/etc/redis`. Do not force a different UID on the Sentinel pod.

**`redis-cli ping` returns `PONG` on a password-protected server.** The pod has `REDISCLI_AUTH` in its environment. Use `env -u REDISCLI_AUTH` to test the unauthenticated path.

**Failover never happens.** Check `SENTINEL ckquorum mymaster` and that Sentinels can reach each other on port 26379. With two Sentinels on one node, losing that node also loses the quorum.

## Cleanup

```bash
sudo k3s kubectl delete namespace redis-ha
helm uninstall redis-operator -n ot-operators
```

Deleting the namespace removes the StatefulSets, Services, Secrets, and Longhorn volumes. The CRDs stay because they are cluster-scoped; remove them with `kubectl delete crd` only if nothing else uses the operator.

## Takeaways

- Three Redis Pods are not HA. Sentinel is what turns replicas into a failover plan.
- Pin the operator, both images, and the storage class; the defaults in this stack are not reproducible.
- `runAsUser` must match the image's user, because these entrypoints rewrite their own config files at startup.
- Prove failover by deleting the master and watching the timeline, not by reading `kubectl get pods`.
- Verify the Service endpoint moved too — Sentinel and Kubernetes update different objects.
- Sentinel survives a node; it does not survive a partition without losing availability, and it is not a backup.

## References

- [OT-Container-Kit Redis operator](https://github.com/OT-CONTAINER-KIT/redis-operator)
- [Redis Sentinel documentation](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/)
- [Redis replication](https://redis.io/docs/latest/operate/oss_and_stack/management/replication/)
- [Kubernetes StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
- [Longhorn volumes](https://longhorn.io/docs/latest/concepts/volumes/)