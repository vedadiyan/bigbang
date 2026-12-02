# databases/postgres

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
