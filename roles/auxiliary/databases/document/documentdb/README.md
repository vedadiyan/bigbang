# auxiliary/databases/document/documentdb

Runs DocumentDB, the open-source MongoDB-compatible engine built on
PostgreSQL, in Podman: one server, or a primary with streaming-replication
standbys.

## Overview

[DocumentDB](https://github.com/documentdb/documentdb) (MIT licence, a Linux
Foundation project started by Microsoft) stores BSON documents in PostgreSQL
through the `documentdb` extension. Applications use ordinary MongoDB drivers
and tools against a gateway that translates the MongoDB wire protocol.

Each host runs two containers:

| Container | Image | Role |
|---|---|---|
| `documentdb-postgres` | `ghcr.io/ferretdb/postgres-documentdb` | PostgreSQL 17 with the DocumentDB extension |
| `documentdb-gateway` | `ghcr.io/ferretdb/ferretdb` | MongoDB wire-protocol gateway (FerretDB) on port 27017 |

**Why these images.** The DocumentDB project publishes only
`documentdb-local`, a development image with PostgreSQL and its gateway in
one container (its packaging notes defer production images). The FerretDB
project builds DocumentDB into the official PostgreSQL image, which supports
streaming replication like any PostgreSQL, and FerretDB is the gateway
designed for it. The storage engine is DocumentDB either way.

## Purpose

A MongoDB-compatible document store under a permissive licence, with
PostgreSQL's replication and tooling underneath.

## References

- DocumentDB: https://github.com/documentdb/documentdb — https://documentdb.io
- FerretDB (gateway and images): https://github.com/FerretDB/FerretDB — https://docs.ferretdb.io
- FerretDB with the DocumentDB extension: https://docs.ferretdb.io/installation/ferretdb/docker/
- Replication with FerretDB: https://docs.ferretdb.io/guides/replication/
- PostgreSQL streaming replication: https://www.postgresql.org/docs/17/warm-standby.html

## Quick Start

In an ansible-vault file:

```yaml
documentdb_superuser_password: "<openssl rand -hex 24>"
```

```bash
ansible-playbook playbooks/documentdb.yml --ask-vault-pass
mongosh "mongodb://postgres:<password>@<host>:27017/"
```

## Advanced Setup

Settings go in `inventory/group_vars/documentdb.yml`; passwords in the
vault file. Replication works exactly as in the
[PostgreSQL role](../../relational/postgres/README.md#advanced-setup), which
this role is built from.

### Single-Node Deployment

1. **Inventory:** exactly one host in `[documentdb]`.

   ```ini
   [documentdb]
   db-docdb1 ansible_host=192.168.169.121 ansible_user=root
   ```

2. **Secrets:** `documentdb_superuser_password`.
3. **Settings:**

   ```yaml
   documentdb_mode: single
   documentdb_allowed_cidrs: [192.168.169.0/24]   # direct PostgreSQL logins
   ```

4. **Deploy:** `ansible-playbook playbooks/documentdb.yml --ask-vault-pass`
5. **Verify:**

   ```bash
   podman exec documentdb-postgres psql -U postgres -c '\dx documentdb*'
   mongosh "mongodb://postgres:<password>@192.168.169.121:27017/" --eval 'db.runCommand({ping: 1})'
   ```

### Cluster Deployment

One primary and streaming-replication standbys; each host runs a gateway
on top of its local PostgreSQL (read-write on the primary, read-only on
standbys).

1. **Inventory:**

   ```ini
   [documentdb]
   db-docdb1 ansible_host=192.168.169.121 database_address=10.10.0.121
   db-docdb2 ansible_host=192.168.169.122 database_address=10.10.0.122
   db-docdb3 ansible_host=192.168.169.123 database_address=10.10.0.123
   ```

2. **Secrets:**

   ```yaml
   documentdb_superuser_password: "<openssl rand -hex 24>"
   documentdb_replication_password: "<openssl rand -hex 24>"
   ```

3. **Settings:**

   ```yaml
   documentdb_mode: cluster
   documentdb_synchronous_standby_names: "ANY 1 (*)"   # optional
   ```

4. **Deploy:** `ansible-playbook playbooks/documentdb.yml --ask-vault-pass`
5. **Verify:**

   ```bash
   podman exec documentdb-postgres psql -U postgres -c \
     "SELECT client_addr, state FROM pg_stat_replication"
   ```

6. **Connect applications to the primary's gateway** for writes
   (`mongodb://…@10.10.0.121:27017/`); standby gateways serve reads.

### Failover

As for PostgreSQL: promote a standby
(`podman exec documentdb-postgres psql -U postgres -c "SELECT pg_promote()"`),
set `documentdb_primary` to it, clear the old primary's data directory and
run the playbook. Point applications at the new primary's gateway.

## Configuration

### Variables

| Variable | Default | Description |
|---|---|---|
| `documentdb_mode` | `single` | `single` (exactly 1 host) or `cluster` (2 or more hosts) |
| `documentdb_group` | `documentdb` | Inventory group forming this deployment |
| `documentdb_image` | `ghcr.io/ferretdb/postgres-documentdb` | PostgreSQL with the DocumentDB extension |
| `documentdb_version` | `"17-0.107.0-ferretdb-2.7.0"` | Image tag (PostgreSQL major, DocumentDB version, FerretDB version) |
| `documentdb_postgres_major` | `17` | PostgreSQL major version inside the image (sets the data path) |
| `documentdb_container_name` | `documentdb-postgres` | PostgreSQL container name |
| `documentdb_port` | `5432` | PostgreSQL port |
| `documentdb_shm_size` | `256m` | Container `/dev/shm` |
| `documentdb_gateway_image` | `ghcr.io/ferretdb/ferretdb` | Gateway image |
| `documentdb_gateway_version` | `"2.7.0"` | Gateway tag; must match the FerretDB version in `documentdb_version` |
| `documentdb_gateway_container_name` | `documentdb-gateway` | Gateway container name |
| `documentdb_gateway_port` | `27017` | MongoDB wire-protocol port |
| `documentdb_superuser_password` | `""` (required) | Password of PostgreSQL's `postgres` user, also the first MongoDB login |
| `documentdb_replication_user` | `replicator` | Role the standbys connect as |
| `documentdb_replication_password` | `""` (required in cluster mode) | Its password |
| `documentdb_primary` | `""` | Inventory name of the primary; empty is the first host |
| `documentdb_synchronous_standby_names` | `""` | Empty for asynchronous replication, e.g. `ANY 1 (*)` |
| `documentdb_allowed_cidrs` | `[0.0.0.0/0]` | Networks allowed to log in to PostgreSQL directly with a password |
| `documentdb_settings` | `{}` | Extra PostgreSQL settings (not `shared_preload_libraries`) |

### Behavior

- **PostgreSQL** behaves as in the PostgreSQL role: settings on the command
  line, `pg_hba.conf` from a template, primary first, standbys cloned with
  `pg_basebackup`, replication slots, a wait until every standby streams.
- **Extension setup.** On first start the image's init scripts add
  `shared_preload_libraries = 'pg_cron,pg_documentdb_core,pg_documentdb'`
  to `postgresql.conf` and run `CREATE EXTENSION documentdb CASCADE`.
  Standbys copy that file with the base backup, so the role never sets
  `shared_preload_libraries` itself.
- **Gateway.** `FERRETDB_POSTGRESQL_URL` points at the local PostgreSQL over
  127.0.0.1 (password URL-encoded, passed in the environment); telemetry is
  off.
- **Users.** MongoDB clients authenticate as PostgreSQL users; create more
  with `db.createUser()` through the gateway or `CREATE ROLE` in PostgreSQL.

## Operational Notes

- Clients should connect to the primary's gateway; a write sent to a
  standby gateway fails because its PostgreSQL is read-only.
- Back up with `pg_dump`/`pg_basebackup` (PostgreSQL level) or
  `mongodump` through the gateway.
- When upgrading, change `documentdb_version` and `documentdb_gateway_version`
  together (FerretDB pairs each gateway release with one extension build);
  extension upgrades may need `ALTER EXTENSION documentdb UPDATE`.
- DocumentDB is not MongoDB: check FerretDB's compatibility notes for the
  commands your application uses.
