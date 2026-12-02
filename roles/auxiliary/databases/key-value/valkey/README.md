# auxiliary/databases/key-value/valkey

Runs Valkey in Podman, as a single server or as a Valkey Cluster with
replicas.

## Overview

[Valkey](https://valkey.io) is an open-source (BSD-licensed) in-memory data
store, forked from Redis 7.2.4 under the Linux Foundation when Redis changed
its licence. It speaks the Redis protocol, so Redis clients work unchanged.
In cluster mode the role builds a Valkey Cluster: the keyspace is split into
16384 hash slots spread across masters, each master has
`valkey_cluster_replicas` replicas, and a replica takes over when its master
fails.

## Purpose

A cache and fast key-value store with a permissive licence, next to (or
instead of) [Redis](../redis/README.md).

## References

- Project: https://github.com/valkey-io/valkey
- Documentation: https://valkey.io/docs/
- Cluster tutorial: https://valkey.io/topics/cluster-tutorial/
- Cluster specification: https://valkey.io/topics/cluster-spec/
- Configuration: https://valkey.io/topics/valkey.conf/
- Image: https://hub.docker.com/r/valkey/valkey (built from https://github.com/valkey-io/valkey-container)

## Quick Start

In an ansible-vault file:

```yaml
valkey_password: "<openssl rand -hex 24>"
```

```bash
ansible-playbook playbooks/valkey.yml --ask-vault-pass
VALKEYCLI_AUTH=<password> valkey-cli -h <host> ping
```

For a cluster of three masters with one replica each, put six hosts in
`[valkey]` and set `valkey_mode: cluster` in `inventory/group_vars/valkey.yml`.
Connect in cluster mode with `valkey-cli -c`.

## Advanced Setup

Settings go in `inventory/group_vars/valkey.yml`; secrets go in the vault
file (`inventory/group_vars/all/vault.yml`).

### Single-Node Deployment

1. **Inventory:** exactly one host.

   ```ini
   [valkey]
   db-valkey1 ansible_host=192.168.169.91 ansible_user=root
   ```

2. **Secrets:**

   ```yaml
   valkey_password: "<openssl rand -hex 24>"
   ```

3. **Settings:**

   ```yaml
   valkey_mode: single
   valkey_maxmemory: 4gb
   valkey_maxmemory_policy: noeviction    # allkeys-lru for a pure cache
   ```

4. **Deploy:**

   ```bash
   ansible-playbook playbooks/valkey.yml --ask-vault-pass
   ```

5. **Verify** on the host (`--askpass` prompts for the password):

   ```bash
   podman exec -it valkey valkey-cli --askpass ping
   podman exec -it valkey valkey-cli --askpass info persistence
   ```

6. **Connect** clients to `192.168.169.91:6379` with the password.

### Cluster Deployment

A Valkey Cluster: data is split across masters by hash slot, and each
master has replicas that take over if it fails.

**Plan.** Hosts = masters × (1 + `valkey_cluster_replicas`), with at least 3
masters.

| Hosts | `valkey_cluster_replicas` | Masters | Replicas per master |
|---|---|---|---|
| 3 | 0 | 3 | 0 (no failover; not recommended) |
| 6 | 1 | 3 | 1 |
| 9 | 2 | 3 | 2 |
| 8 | 1 | 4 | 1 |

`valkey-cli --cluster create` places replicas on hosts different from their
master.

1. **Inventory:** cluster members must be IPv4 addresses
   (`database_address` or `ansible_host`).

   ```ini
   [valkey]
   db-valkey1 ansible_host=192.168.169.91 database_address=10.10.0.91
   db-valkey2 ansible_host=192.168.169.92 database_address=10.10.0.92
   db-valkey3 ansible_host=192.168.169.93 database_address=10.10.0.93
   db-valkey4 ansible_host=192.168.169.94 database_address=10.10.0.94
   db-valkey5 ansible_host=192.168.169.95 database_address=10.10.0.95
   db-valkey6 ansible_host=192.168.169.96 database_address=10.10.0.96
   ```

2. **Secrets:** the same as single node. The password is also used between
   nodes (`masterauth`).

3. **Settings:**

   ```yaml
   valkey_mode: cluster
   valkey_cluster_replicas: 1
   valkey_cluster_node_timeout: 5000
   valkey_maxmemory: 4gb
   ```

4. **Deploy:**

   ```bash
   ansible-playbook playbooks/valkey.yml --ask-vault-pass
   ```

   Every node starts in cluster mode; the first host creates the cluster,
   assigning the 16384 slots to the masters and a replica to each.

5. **Verify** on any node. Expect `cluster_state:ok`,
   `cluster_known_nodes:6` and `cluster_size:3`.

   ```bash
   podman exec -it valkey valkey-cli --askpass cluster info
   podman exec -it valkey valkey-cli --askpass --cluster check 127.0.0.1:6379
   ```

6. **Connect** with a cluster-aware client given a few node addresses
   (e.g. `10.10.0.91:6379,10.10.0.92:6379`), or `valkey-cli -c`.

### Adding Nodes to a Running Cluster

Append the hosts to `[valkey]`, keeping the count a multiple of
`valkey_cluster_replicas + 1`, then run the playbook. The new nodes start
but stay outside the cluster (the run warns about them). Then add them on
an existing node:

```bash
# new master
podman exec -it valkey valkey-cli --askpass --cluster add-node 10.10.0.97:6379 10.10.0.91:6379
# its replica
podman exec -it valkey valkey-cli --askpass --cluster add-node 10.10.0.98:6379 10.10.0.91:6379 \
  --cluster-slave --cluster-master-id <id of 10.10.0.97 from 'cluster nodes'>
# move slots to the new master
podman exec -it valkey valkey-cli --askpass --cluster rebalance 10.10.0.91:6379 --cluster-use-empty-masters
```

### Moving from Single Node to Cluster

Not supported in place: a cluster can only be created from empty nodes,
and a standalone server's data is not in cluster format. Deploy the cluster
on a new group (see [Separate Deployments](../../README.md#separate-deployments)),
then copy the data, for example with `valkey-cli --cluster import`:

```bash
podman exec -it valkey valkey-cli --askpass --cluster import 10.10.0.91:6379 \
  --cluster-from 192.168.169.90:6379 --cluster-from-askpass --cluster-copy
```

## Configuration

### Variables

| Variable | Default | Description |
|---|---|---|
| `valkey_mode` | `single` | `single` (exactly 1 host) or `cluster` |
| `valkey_group` | `valkey` | Inventory group forming this deployment |
| `valkey_image` | `docker.io/valkey/valkey` | Image repository |
| `valkey_version` | `"9.2.1"` | Image tag |
| `valkey_container_name` | `valkey` | Container name |
| `valkey_port` | `6379` | Client port. Cluster mode also uses `valkey_port + 10000` for the cluster bus |
| `valkey_password` | `""` (required) | Password for clients and for replicas connecting to masters |
| `valkey_cluster_replicas` | `1` | Replicas per master. Host count must be a multiple of `replicas + 1` with at least 3 masters |
| `valkey_cluster_node_timeout` | `5000` | Milliseconds before an unreachable node is treated as failing |
| `valkey_appendonly` | `true` | Append-only file persistence (in addition to RDB snapshots) |
| `valkey_maxmemory` | `""` | Memory limit, e.g. `4gb`. Empty means no limit |
| `valkey_maxmemory_policy` | `noeviction` | What to do at the limit, e.g. `allkeys-lru` for a cache |
| `valkey_settings` | `{}` | Extra `valkey.conf` directives, e.g. `{tcp-keepalive: 60}` |

### Behavior

- **Configuration.** `/opt/databases/valkey/conf/valkey.conf` (mode `0600`)
  is mounted read-only and passed to `valkey-server`. It sets `requirepass`
  and `masterauth`, persistence and memory options, and in cluster mode
  `cluster-enabled`, `cluster-config-file` and the announced IP, port and
  bus port. A changed file restarts the container.
- **Cluster creation.** Every node first waits until it answers `PING`.
  If the first node knows only itself (it has never been in a cluster), it
  runs `valkey-cli --cluster create ...
  --cluster-replicas <n> --cluster-yes` over all members. Later runs skip
  this. The run waits for `cluster_state:ok` and warns about any member not
  yet in the cluster.
- **Passwords** are passed to `valkey-cli` through `VALKEYCLI_AUTH`, never as
  an argument.

### Examples

A cache with eviction:

```yaml
valkey_maxmemory: 8gb
valkey_maxmemory_policy: allkeys-lru
valkey_appendonly: false
```

## Operational Notes

- Cluster members must be addressed by IP (`database_address` or
  `ansible_host`); Valkey Cluster announces IP addresses only.
- Clients must support Redis/Valkey Cluster (follow `MOVED`/`ASK` redirects).
  Multi-key commands work only when all keys hash to the same slot (use
  `{hash tags}`).
- **Adding nodes is manual.** After the new hosts are running, use
  `valkey-cli --cluster add-node` and `valkey-cli --cluster rebalance`. The
  role does not move slots on its own.
- Docker/Podman port mapping is not used (host networking), which Valkey
  Cluster requires.
