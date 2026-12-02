# auxiliary/databases/document/rethinkdb

Runs RethinkDB in Podman, as a single server or as several servers joined
into one cluster.

## Overview

[RethinkDB](https://rethinkdb.com) is a document database built around
realtime change feeds: clients can subscribe to a query and receive changes
as they happen. Servers join into one cluster; tables are sharded and
replicated across the servers according to each table's settings.

## Purpose

A realtime document store for applications in the cluster, on dedicated
hosts.

## References

- Project: https://github.com/rethinkdb/rethinkdb
- Documentation: https://rethinkdb.com/docs/
- Configuration file: https://rethinkdb.com/docs/config-file/
- Clustering: https://rethinkdb.com/docs/start-a-server/#a-rethinkdb-cluster-using-multiple-machines
- Permissions and accounts: https://rethinkdb.com/docs/permissions-and-accounts/
- Image: https://hub.docker.com/_/rethinkdb

## Quick Start

In an ansible-vault file:

```yaml
rethinkdb_admin_password: "<openssl rand -hex 24>"
```

```bash
ansible-playbook playbooks/rethinkdb.yml --ask-vault-pass
```

Clients connect to port 28015 as `admin`. The web console listens on
`127.0.0.1:8080`; reach it through an SSH tunnel:

```bash
ssh -L 8080:127.0.0.1:8080 <host>
```

For a cluster, put the hosts in `[rethinkdb]` and set
`rethinkdb_mode: cluster` in `inventory/group_vars/rethinkdb.yml`.

## Advanced Setup

Settings go in `inventory/group_vars/rethinkdb.yml`; secrets go in the vault
file (`inventory/group_vars/all/vault.yml`).

### Single-Node Deployment

1. **Inventory:** exactly one host.

   ```ini
   [rethinkdb]
   db-rethink1 ansible_host=192.168.169.81 ansible_user=root
   ```

2. **Secrets:**

   ```yaml
   rethinkdb_admin_password: "<openssl rand -hex 24>"
   ```

3. **Settings:**

   ```yaml
   rethinkdb_mode: single
   rethinkdb_cache_size_mb: 4096       # optional
   ```

4. **Deploy:**

   ```bash
   ansible-playbook playbooks/rethinkdb.yml --ask-vault-pass
   ```

5. **Verify** through the web console:

   ```bash
   ssh -L 8080:127.0.0.1:8080 root@192.168.169.81
   ```

   Open http://localhost:8080. The dashboard shows 1 server connected. In
   **Data Explorer**, run:

   ```js
   r.db('rethinkdb').table('server_status').pluck('name', 'network')
   ```

6. **Connect** clients to `192.168.169.81:28015` as user `admin`.

### Cluster Deployment

**Plan.** Any number of servers from 2 up. Tables choose their own shard
and replica counts, so 3 servers allow 3 replicas of each table and keep a
majority if one fails. Use 3 or more for production.

1. **Inventory:**

   ```ini
   [rethinkdb]
   db-rethink1 ansible_host=192.168.169.81 database_address=10.10.0.81
   db-rethink2 ansible_host=192.168.169.82 database_address=10.10.0.82
   db-rethink3 ansible_host=192.168.169.83 database_address=10.10.0.83
   ```

2. **Secrets:** the same as single node. Only the first server applies the
   password; the others take it from the cluster.

3. **Settings:**

   ```yaml
   rethinkdb_mode: cluster
   rethinkdb_cache_size_mb: 4096
   ```

4. **Deploy:**

   ```bash
   ansible-playbook playbooks/rethinkdb.yml --ask-vault-pass
   ```

   Each server is configured to join all the others, so the order they
   start in does not matter.

5. **Verify:** the console dashboard shows 3 servers connected, or in
   Data Explorer:

   ```js
   r.db('rethinkdb').table('server_status').count()
   ```

6. **Replicate tables.** Joining servers does not copy existing data. Set
   replication per table, for example:

   ```js
   r.db('app').table('events').reconfigure({shards: 1, replicas: 3})
   // or every table in a database
   r.db('app').reconfigure({shards: 1, replicas: 3})
   ```

7. **Connect** clients to any server's driver port (28015). For failover,
   use a driver connection pool or a TCP load balancer across all servers.

### Moving from Single Node to Cluster

1. Append the new hosts after the existing one.
2. Set `rethinkdb_mode: cluster`.
3. Run the playbook. The existing server keeps its data and the new ones
   join it.
4. Run `reconfigure` on the tables (step 6 above) to replicate them.

## Configuration

### Variables

| Variable | Default | Description |
|---|---|---|
| `rethinkdb_mode` | `single` | `single` (exactly 1 host) or `cluster` (2 or more hosts) |
| `rethinkdb_group` | `rethinkdb` | Inventory group forming this deployment |
| `rethinkdb_image` | `docker.io/library/rethinkdb` | Image repository |
| `rethinkdb_version` | `2.4.4-bookworm-slim` | Image tag |
| `rethinkdb_container_name` | `rethinkdb` | Container name |
| `rethinkdb_driver_port` | `28015` | Client driver port |
| `rethinkdb_cluster_port` | `29015` | Port servers use to talk to each other |
| `rethinkdb_http_port` | `8080` | Web console port |
| `rethinkdb_admin_password` | `""` (required) | Password for `admin`. Must not contain `#` or a newline, or start or end with a space |
| `rethinkdb_http_bind` | `127.0.0.1` | Web console bind address. `all` exposes it, which is not recommended |
| `rethinkdb_cache_size_mb` | `""` | Page cache size. Empty uses RethinkDB's default (about half of free memory) |
| `rethinkdb_settings` | `{}` | Extra config-file options, e.g. `{cores: 4}` |

### Behavior

- **Configuration file.** `/opt/databases/rethinkdb/conf/rethinkdb.conf`
  (mode `0600`) is mounted read-only; the container runs
  `rethinkdb --config-file /etc/rethinkdb/rethinkdb.conf`. Update checks
  are turned off.
- **Server names** are the inventory names with characters other than
  letters, digits and `_` replaced by `_`.
- **Admin password.** The first server sets it with
  `initial-password=<password>`. The other servers use
  `initial-password=auto` and take it from the cluster when they join.
  `initial-password` only applies to a new data directory.
- **Joining.** In cluster mode each server lists every other member as a
  `join` address, so a server can start while one member is down.
- **Firewall.** Opens the driver port, plus the cluster port in cluster
  mode. The web console port is opened only when `rethinkdb_http_bind`
  is not `127.0.0.1`.

## Operational Notes

- Joining servers does not change existing tables. Set shards and replicas
  per table (`r.table('t').reconfigure({shards: 2, replicas: 3})`) after
  adding servers.
- Changing `rethinkdb_admin_password` after the first run has no effect;
  change it with ReQL:
  `r.db('rethinkdb').table('users').get('admin').update({password: '...'})`.
- Removing a server: move its table replicas away with `reconfigure`, then
  stop it and remove the host from the group.
