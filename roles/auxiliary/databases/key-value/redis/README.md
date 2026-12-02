# auxiliary/databases/key-value/redis

Runs Redis in Podman, as a single server or as a Redis Cluster with
replicas.

## Overview

[Redis](https://redis.io) is an in-memory data store used as a cache, a
message broker and a database. In cluster mode the role builds a
[Redis Cluster](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/):
the keyspace is split into 16384 hash slots spread across masters, each
master has `redis_cluster_replicas` replicas, and a replica takes over when
its master fails.

## Purpose

A cache and fast key-value store for applications in the cluster, on
dedicated hosts.

## References

- Project: https://github.com/redis/redis
- Documentation: https://redis.io/docs/latest/
- Redis Cluster tutorial: https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/
- Redis Cluster specification: https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/
- Configuration: https://redis.io/docs/latest/operate/oss_and_stack/management/config/
- Image: https://hub.docker.com/_/redis

## Quick Start

In an ansible-vault file:

```yaml
redis_password: "<openssl rand -hex 24>"
```

```bash
ansible-playbook playbooks/redis.yml --ask-vault-pass
REDISCLI_AUTH=<password> redis-cli -h <host> ping
```

For a cluster of three masters with one replica each, put six hosts in
`[redis]` and set `redis_mode: cluster` in `inventory/group_vars/redis.yml`.
Connect in cluster mode with `redis-cli -c`.

## Advanced Setup

Settings go in `inventory/group_vars/redis.yml`; secrets go in the vault
file (`inventory/group_vars/all/vault.yml`).

### Single-Node Deployment

1. **Inventory:** exactly one host.

   ```ini
   [redis]
   db-redis1 ansible_host=192.168.169.91 ansible_user=root
   ```

2. **Secrets:**

   ```yaml
   redis_password: "<openssl rand -hex 24>"
   ```

3. **Settings:**

   ```yaml
   redis_mode: single
   redis_maxmemory: 4gb
   redis_maxmemory_policy: noeviction    # allkeys-lru for a pure cache
   ```

4. **Deploy:**

   ```bash
   ansible-playbook playbooks/redis.yml --ask-vault-pass
   ```

5. **Verify** on the host (`--askpass` prompts for the password):

   ```bash
   podman exec -it redis redis-cli --askpass ping
   podman exec -it redis redis-cli --askpass info persistence
   ```

6. **Connect** clients to `192.168.169.91:6379` with the password.

### Cluster Deployment

A Redis Cluster: data is split across masters by hash slot, and each
master has replicas that take over if it fails.

**Plan.** Hosts = masters × (1 + `redis_cluster_replicas`), with at least 3
masters.

| Hosts | `redis_cluster_replicas` | Masters | Replicas per master |
|---|---|---|---|
| 3 | 0 | 3 | 0 (no failover; not recommended) |
| 6 | 1 | 3 | 1 |
| 9 | 2 | 3 | 2 |
| 8 | 1 | 4 | 1 |

`redis-cli --cluster create` places replicas on hosts different from their
master.

1. **Inventory:** cluster members must be IPv4 addresses
   (`database_address` or `ansible_host`).

   ```ini
   [redis]
   db-redis1 ansible_host=192.168.169.91 database_address=10.10.0.91
   db-redis2 ansible_host=192.168.169.92 database_address=10.10.0.92
   db-redis3 ansible_host=192.168.169.93 database_address=10.10.0.93
   db-redis4 ansible_host=192.168.169.94 database_address=10.10.0.94
   db-redis5 ansible_host=192.168.169.95 database_address=10.10.0.95
   db-redis6 ansible_host=192.168.169.96 database_address=10.10.0.96
   ```

2. **Secrets:** the same as single node. The password is also used between
   nodes (`masterauth`).

3. **Settings:**

   ```yaml
   redis_mode: cluster
   redis_cluster_replicas: 1
   redis_cluster_node_timeout: 5000
   redis_maxmemory: 4gb
   ```

4. **Deploy:**

   ```bash
   ansible-playbook playbooks/redis.yml --ask-vault-pass
   ```

   Every node starts in cluster mode; the first host creates the cluster,
   assigning the 16384 slots to the masters and a replica to each.

5. **Verify** on any node. Expect `cluster_state:ok`,
   `cluster_known_nodes:6` and `cluster_size:3`.

   ```bash
   podman exec -it redis redis-cli --askpass cluster info
   podman exec -it redis redis-cli --askpass --cluster check 127.0.0.1:6379
   ```

6. **Connect** with a cluster-aware client given a few node addresses
   (e.g. `10.10.0.91:6379,10.10.0.92:6379`), or `redis-cli -c`.

### Adding Nodes to a Running Cluster

Append the hosts to `[redis]`, keeping the count a multiple of
`redis_cluster_replicas + 1`, then run the playbook. The new nodes start
but stay outside the cluster (the run warns about them). Then add them on
an existing node:

```bash
# new master
podman exec -it redis redis-cli --askpass --cluster add-node 10.10.0.97:6379 10.10.0.91:6379
# its replica
podman exec -it redis redis-cli --askpass --cluster add-node 10.10.0.98:6379 10.10.0.91:6379 \
  --cluster-slave --cluster-master-id <id of 10.10.0.97 from 'cluster nodes'>
# move slots to the new master
podman exec -it redis redis-cli --askpass --cluster rebalance 10.10.0.91:6379 --cluster-use-empty-masters
```

### Moving from Single Node to Cluster

Not supported in place: a cluster can only be created from empty nodes,
and a standalone server's data is not in cluster format. Deploy the cluster
on a new group (see [Separate Deployments](../../README.md#separate-deployments)),
then copy the data, for example with `redis-cli --cluster import`:

```bash
podman exec -it redis redis-cli --askpass --cluster import 10.10.0.91:6379 \
  --cluster-from 192.168.169.90:6379 --cluster-from-askpass --cluster-copy
```

## Configuration

### Variables

| Variable | Default | Description |
|---|---|---|
| `redis_mode` | `single` | `single` (exactly 1 host) or `cluster` |
| `redis_group` | `redis` | Inventory group forming this deployment |
| `redis_image` | `docker.io/library/redis` | Image repository |
| `redis_version` | `"8.12.0"` | Image tag |
| `redis_container_name` | `redis` | Container name |
| `redis_port` | `6379` | Client port. Cluster mode also uses `redis_port + 10000` for the cluster bus |
| `redis_password` | `""` (required) | Password for clients and for replicas connecting to masters |
| `redis_cluster_replicas` | `1` | Replicas per master. Host count must be a multiple of `replicas + 1` with at least 3 masters |
| `redis_cluster_node_timeout` | `5000` | Milliseconds before an unreachable node is treated as failing |
| `redis_appendonly` | `true` | Append-only file persistence (in addition to RDB snapshots) |
| `redis_maxmemory` | `""` | Memory limit, e.g. `4gb`. Empty means no limit |
| `redis_maxmemory_policy` | `noeviction` | What to do at the limit, e.g. `allkeys-lru` for a cache |
| `redis_settings` | `{}` | Extra `redis.conf` directives, e.g. `{tcp-keepalive: 60}` |

### Behavior

- **Configuration.** `/opt/databases/redis/conf/redis.conf` (mode `0600`)
  is mounted read-only and passed to `redis-server`. It sets `requirepass`
  and `masterauth`, persistence and memory options, and in cluster mode
  `cluster-enabled`, `cluster-config-file` and the announced IP, port and
  bus port. A changed file restarts the container.
- **Cluster creation.** Every node first waits until it answers `PING`.
  If the first node knows only itself (it has never been in a cluster), it
  runs `redis-cli --cluster create ...
  --cluster-replicas <n> --cluster-yes` over all members. Later runs skip
  this. The run waits for `cluster_state:ok` and warns about any member not
  yet in the cluster.
- **Passwords** are passed to `redis-cli` through `REDISCLI_AUTH`, never as
  an argument.

### Examples

A cache with eviction:

```yaml
redis_maxmemory: 8gb
redis_maxmemory_policy: allkeys-lru
redis_appendonly: false
```

## Operational Notes

- Cluster members must be addressed by IP (`database_address` or
  `ansible_host`); Redis Cluster announces IP addresses only.
- Clients must support Redis Cluster (follow `MOVED`/`ASK` redirects).
  Multi-key commands work only when all keys hash to the same slot (use
  `{hash tags}`).
- **Adding nodes is manual.** After the new hosts are running, use
  `redis-cli --cluster add-node` and `redis-cli --cluster rebalance`. The
  role does not move slots on its own.
- Docker/Podman port mapping is not used (host networking), which Redis
  Cluster requires.
