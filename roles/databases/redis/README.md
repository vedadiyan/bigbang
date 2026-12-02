# databases/redis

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
