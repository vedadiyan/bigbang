# auxiliary/databases/relational/postgres

Runs PostgreSQL in Podman, as a single server or as a primary with
streaming-replication hot standbys.

## Overview

[PostgreSQL](https://www.postgresql.org) is an open-source relational
database. The role uses the official `postgres` image and PostgreSQL's
built-in physical (streaming) replication: standbys copy the primary with
`pg_basebackup` and then follow its write-ahead log through a replication
slot.

## Purpose

A relational database for applications in the cluster, kept on dedicated
hosts outside it. Cluster mode adds read-only hot standbys and a ready copy
for failover.

## References

- Project: https://www.postgresql.org
- Documentation: https://www.postgresql.org/docs/18/
- Streaming replication: https://www.postgresql.org/docs/18/warm-standby.html#STREAMING-REPLICATION
- `pg_basebackup`: https://www.postgresql.org/docs/18/app-pgbasebackup.html
- Image: https://hub.docker.com/_/postgres

## Quick Start

In an ansible-vault file:

```yaml
postgres_superuser_password: "<openssl rand -hex 24>"
postgres_replication_password: "<openssl rand -hex 24>"   # cluster mode only
```

Single server (`[postgres]` holds one host):

```bash
ansible-playbook playbooks/postgres.yml --ask-vault-pass
psql "host=<host> user=postgres"
```

Primary plus two standbys (`[postgres]` holds three hosts), in
`inventory/group_vars/postgres.yml`:

```yaml
postgres_mode: cluster
```

## Advanced Setup

Settings go in `inventory/group_vars/postgres.yml`; secrets go in the
vault file (`inventory/group_vars/all/vault.yml`, created with
`ansible-vault create`).

### Single-Node Deployment

One PostgreSQL server, no replication.

1. **Inventory** (`inventory/hosts.ini`): exactly one host in the group.

   ```ini
   [postgres]
   db-pg1 ansible_host=192.168.169.51 ansible_user=root
   ```

2. **Secrets** (vault file):

   ```yaml
   postgres_superuser_password: "<openssl rand -hex 24>"
   ```

3. **Settings** (`inventory/group_vars/postgres.yml`). `single` is the
   default; list it anyway so the intent is clear.

   ```yaml
   postgres_mode: single
   postgres_allowed_cidrs:
     - 10.42.0.0/16          # RKE2 pod network
     - 192.168.169.0/24      # node network
   postgres_settings:
     max_connections: 200
     shared_buffers: 2GB     # about 25% of the host's RAM
   ```

4. **Deploy:**

   ```bash
   ansible-playbook playbooks/postgres.yml --ask-vault-pass
   ```

5. **Verify** on the host:

   ```bash
   podman ps --filter name=postgres
   podman exec postgres psql -U postgres -c 'SELECT version()'
   ```

   And from a client machine:

   ```bash
   psql "host=192.168.169.51 port=5432 user=postgres dbname=postgres"
   ```

### Cluster Deployment

One primary plus one or more hot standbys using streaming replication.

**Plan.** Use at least 2 hosts. With 3 (one primary and two standbys), one
standby can be lost or promoted while another copy remains. All hosts
should have the same disk and memory size, because any standby may become
the primary.

1. **Inventory**: the first host is the primary unless `postgres_primary`
   says otherwise. Set `database_address` when replication should use a
   separate network from SSH.

   ```ini
   [postgres]
   db-pg1 ansible_host=192.168.169.51 database_address=10.10.0.51
   db-pg2 ansible_host=192.168.169.52 database_address=10.10.0.52
   db-pg3 ansible_host=192.168.169.53 database_address=10.10.0.53
   ```

2. **Secrets:**

   ```yaml
   postgres_superuser_password: "<openssl rand -hex 24>"
   postgres_replication_password: "<openssl rand -hex 24>"
   ```

3. **Settings:**

   ```yaml
   postgres_mode: cluster
   # postgres_primary: db-pg1                 # default: first host
   # Wait for one standby to confirm each commit (no data loss if the
   # primary dies, at the cost of commit latency). Leave empty for async.
   postgres_synchronous_standby_names: "ANY 1 (*)"
   postgres_allowed_cidrs: [10.42.0.0/16, 192.168.169.0/24]
   postgres_settings:
     max_connections: 200
     shared_buffers: 2GB
   ```

   With synchronous replication and only one standby, writes stop while
   that standby is down. Use at least two standbys with `ANY 1 (*)`.

4. **Deploy:**

   ```bash
   ansible-playbook playbooks/postgres.yml --ask-vault-pass
   ```

   The run starts the primary, takes a base backup onto each standby,
   starts the standbys and waits until all of them are streaming.

5. **Verify.** On the primary, each standby should show `streaming`:

   ```bash
   podman exec postgres psql -U postgres -c \
     "SELECT client_addr, state, sync_state FROM pg_stat_replication"
   podman exec postgres psql -U postgres -c \
     "SELECT slot_name, active FROM pg_replication_slots"
   ```

   On a standby, `pg_is_in_recovery()` should return `t`:

   ```bash
   podman exec postgres psql -U postgres -c "SELECT pg_is_in_recovery()"
   ```

6. **Connect applications** to the primary for writes. Standbys accept
   read-only queries. Libpq-based clients can list every host and pick the
   writable one:

   ```
   postgresql://app@10.10.0.51,10.10.0.52,10.10.0.53/appdb?target_session_attrs=read-write
   ```

### Moving from Single Node to Cluster

1. Add the new hosts **after** the existing one in `[postgres]`.
2. Add `postgres_replication_password` to the vault and set
   `postgres_mode: cluster`.
3. Run the playbook. The existing server stays the primary with its data;
   the new hosts are copied from it.

### Failover

1. Promote a standby, for example `db-pg2`:

   ```bash
   podman exec postgres psql -U postgres -c "SELECT pg_promote()"
   ```

2. Point applications at it.
3. Set `postgres_primary: db-pg2`.
4. On the old primary, if it still runs: `podman rm -f postgres` and empty
   `/opt/databases/postgres/data`.
5. Run the playbook. The old primary is rebuilt as a standby of `db-pg2`.

## Configuration

### Variables

| Variable | Default | Description |
|---|---|---|
| `postgres_mode` | `single` | `single` (exactly 1 host) or `cluster` (2 or more hosts) |
| `postgres_group` | `postgres` | Inventory group forming this deployment |
| `postgres_image` | `docker.io/library/postgres` | Image repository |
| `postgres_version` | `"18.7"` | Image tag. Changing the major version needs a manual upgrade |
| `postgres_container_name` | `postgres` | Container name |
| `postgres_port` | `5432` | Listen port |
| `postgres_shm_size` | `256m` | Container `/dev/shm`; Podman's 64m default is too small for parallel queries |
| `postgres_superuser_password` | `""` (required) | Password for the `postgres` superuser |
| `postgres_replication_user` | `replicator` | Role the standbys connect as |
| `postgres_replication_password` | `""` (required in cluster mode) | Password for the replication role |
| `postgres_primary` | `""` | Inventory name of the primary. Empty means the first host of the group |
| `postgres_synchronous_standby_names` | `""` | Empty for asynchronous replication, e.g. `ANY 1 (*)` for synchronous |
| `postgres_allowed_cidrs` | `[0.0.0.0/0]` | Networks allowed to log in with a password (`pg_hba.conf`) |
| `postgres_settings` | `{}` | Extra server settings, e.g. `{max_connections: 300, shared_buffers: 2GB}` |

### Behavior

- **Settings.** Every setting is passed as `--name=value` on the server
  command line, so no `postgresql.conf` is templated. The role sets
  `listen_addresses`, `port`, `hba_file`, `password_encryption=scram-sha-256`,
  `wal_level=replica`, `max_wal_senders=10`, `max_replication_slots=10`,
  `hot_standby=on`, `max_slot_wal_keep_size=10GB` and
  `synchronous_standby_names`; `postgres_settings` overrides any of them.
- **Authentication.** `pg_hba.conf` trusts local socket connections inside
  the container, requires scram-sha-256 from `postgres_allowed_cidrs`, and
  allows replication only for the replication role from member addresses.
  Changes are applied with `pg_reload_conf()` without a restart.
- **Primary.** Starts the container, waits for `pg_isready`, then sets the
  superuser password, creates or updates the replication role, and creates
  one physical replication slot per standby.
- **Standbys.** If the data directory is empty, a one-off container runs
  `pg_basebackup --write-recovery-conf --wal-method stream --slot <slot>`
  against the primary, then the standby container starts in recovery. A
  standby that already has data is left as it is.
- **Verification.** The run ends by waiting until the primary reports every
  standby as `streaming` in `pg_stat_replication`.
- **Data layout.** PostgreSQL 18 images keep data under
  `/var/lib/postgresql/18/docker`; the role mounts
  `/opt/databases/postgres/data` at `/var/lib/postgresql` and handles
  older layouts too.

### Examples

Synchronous replication to at least one standby, with tuning:

```yaml
postgres_mode: cluster
postgres_synchronous_standby_names: "ANY 1 (*)"
postgres_allowed_cidrs: [10.42.0.0/16, 192.168.169.0/24]
postgres_settings:
  max_connections: 300
  shared_buffers: 4GB
  effective_cache_size: 12GB
```

## Operational Notes

- **Failover is manual.** On the standby to promote:
  `podman exec -u postgres postgres psql -c "SELECT pg_promote()"`. Then set
  `postgres_primary` to that host, wipe the old primary's data directory and
  run the playbook so it rejoins as a standby. Use Patroni or similar if
  automatic failover is needed.
- **Adding a standby.** Append the host to the group and run the playbook;
  a slot and a base backup are created for it.
- **Removing a standby.** Drop its slot on the primary
  (`SELECT pg_drop_replication_slot('<host>')`); otherwise WAL is kept for
  it up to `max_slot_wal_keep_size`.
- **Major upgrades** (e.g. 18 to 19) need `pg_upgrade` or dump and restore;
  changing `postgres_version` alone will not start on old data.
