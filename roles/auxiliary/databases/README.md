# auxiliary/databases

Off-cluster databases, each running in Podman on dedicated hosts outside
the RKE2 cluster.

## Overview

| Role | Database | Single mode | Cluster mode |
|---|---|---|---|
| [`auxiliary/databases/relational/postgres`](relational/postgres/README.md) | PostgreSQL 18 | One primary | One primary plus streaming-replication hot standbys |
| [`auxiliary/databases/document/mongodb`](document/mongodb/README.md) | MongoDB 9.0 | One-member replica set | Replica set, odd number of members (at least 3) |
| [`auxiliary/databases/graph/dgraph`](graph/dgraph/README.md) | Dgraph v25 | One Zero and one Alpha | Odd number of Zeros, Alpha groups of `dgraph_replicas` |
| [`auxiliary/databases/document/rethinkdb`](document/rethinkdb/README.md) | RethinkDB 2.4 | One server | Servers joined into one cluster |
| [`auxiliary/databases/key-value/redis`](key-value/redis/README.md) | Redis 8 | One server | Redis Cluster (at least 3 masters, each with replicas) |
| [`auxiliary/databases/key-value/valkey`](key-value/valkey/README.md) | Valkey 9 | One server | Valkey Cluster (at least 3 masters, each with replicas) |
| [`auxiliary/databases/key-value/etcd`](key-value/etcd/README.md) | etcd 3.7 | One member | Raft cluster, odd number of members (at least 3) |
| [`auxiliary/databases/key-value/tikv`](key-value/tikv/README.md) | TiKV 8.5 | One PD, one store, 1 copy | PD servers on the first hosts, a store per host, `tikv_max_replicas` copies |
| [`auxiliary/databases/relational/vitess`](relational/vitess/README.md) | Vitess 24 (MySQL 8.4) | One tablet per shard | A tablet per shard on every host (primary + replicas), VTOrc failover |
| [`auxiliary/databases/document/documentdb`](document/documentdb/README.md) | DocumentDB on PostgreSQL 17 | One server + gateway | Primary plus streaming standbys, a gateway on each |
| [`auxiliary/databases/time-series/influxdb`](time-series/influxdb/README.md) | InfluxDB 3 | Core (open source) | Enterprise (licence), nodes sharing an S3 bucket |
| [`auxiliary/databases/common`](common/README.md) | — | Shared Podman, firewall and directory setup | — |

### Layout

Roles are grouped by data model; add new databases to the matching folder,
or create a new one:

```
auxiliary/databases/
  common/                 shared Podman, firewall and directory setup
  relational/             SQL databases           postgres, vitess
  document/               document stores         mongodb, rethinkdb, documentdb
  graph/                  graph databases         dgraph
  key-value/              key-value stores        redis, valkey, tikv, etcd
  time-series/            time series databases   influxdb
```

## Purpose

Stateful data stays on hosts whose lifecycle is separate from the
Kubernetes cluster: the cluster can be rebuilt without touching the data,
and the databases get dedicated disks and memory.

## References

- Podman: https://podman.io — https://docs.podman.io
- `containers.podman` collection: https://docs.ansible.com/ansible/latest/collections/containers/podman/
- `ansible.posix.firewalld`: https://docs.ansible.com/ansible/latest/collections/ansible/posix/firewalld_module.html

## Quick Start

1. Put hosts in the database's inventory group (`[postgres]`, `[mongodb]`,
   `[dgraph]`, `[rethinkdb]`, `[redis]`, `[valkey]`, `[etcd]`, `[vitess]`,
   `[documentdb]`, `[tikv]`, `[influxdb]`).
2. Set the required secrets in an ansible-vault file (each role's README
   lists them).
3. For more than one host, set `<db>_mode: cluster` in that group's
   `group_vars`.
4. Run one database or all of them:

```bash
ansible-playbook playbooks/postgres.yml --ask-vault-pass
ansible-playbook playbooks/databases.yml --ask-vault-pass
```

## Advanced Setup

Each database README has step-by-step **Single-Node Deployment** and
**Cluster Deployment** guides:
[PostgreSQL](relational/postgres/README.md#advanced-setup),
[MongoDB](document/mongodb/README.md#advanced-setup),
[Dgraph](graph/dgraph/README.md#advanced-setup),
[RethinkDB](document/rethinkdb/README.md#advanced-setup),
[Redis](key-value/redis/README.md#advanced-setup),
[Valkey](key-value/valkey/README.md#advanced-setup),
[etcd](key-value/etcd/README.md#advanced-setup),
[TiKV](key-value/tikv/README.md#advanced-setup),
[Vitess](relational/vitess/README.md#advanced-setup),
[DocumentDB](document/documentdb/README.md#advanced-setup),
[InfluxDB](time-series/influxdb/README.md#advanced-setup).

### Choosing a Mode

| Database | Hosts in single mode | Hosts in cluster mode | Single to cluster later |
|---|---|---|---|
| PostgreSQL | 1 | 2 or more (3 recommended) | Yes: append hosts, set `postgres_mode: cluster` |
| MongoDB | 1 | Odd, 3 or more | Yes: append hosts, set `mongodb_mode: cluster` |
| Dgraph | 1 | 3 or more, a multiple of `dgraph_replicas` | Yes (export first) |
| RethinkDB | 1 | 2 or more (3 recommended) | Yes; then `reconfigure` tables |
| Redis | 1 | masters × (1 + `redis_cluster_replicas`), 3 or more masters | No: build a new cluster and import |
| Valkey | 1 | masters × (1 + `valkey_cluster_replicas`), 3 or more masters | No: build a new cluster and import |
| etcd | 1 | Odd, 3 or more | Yes: append hosts; new members are added with `member add` |
| TiKV | 1 | 3 or more | Yes: append hosts, set `tikv_mode: cluster` |
| Vitess | 1 | 2 or more (3 recommended); needs etcd | Yes: append hosts (use S3 backups for existing data) |
| DocumentDB | 1 | 2 or more (3 recommended) | Yes: append hosts, set `documentdb_mode: cluster` |
| InfluxDB | 1 (Core) | 2 or more (Enterprise licence, S3) | Via S3 storage and a licence |

### Layout of the Vars Files

```
inventory/
  hosts.ini                     [postgres], [mongodb], ... with the hosts
  group_vars/
    all/vault.yml               every database secret (ansible-vault)
    postgres.yml                postgres_mode and other PostgreSQL settings
    mongodb.yml
    dgraph.yml
    rethinkdb.yml
    redis.yml
    valkey.yml, etcd.yml, vitess.yml, documentdb.yml, tikv.yml, influxdb.yml
    databases.yml               settings for all database hosts, e.g. databases_base_dir
```

### Separate Deployments

To run a second, independent deployment of the same database (for example
a Redis cache next to a Redis store), give it its own group and playbook
and point `<db>_group` at that group:

```ini
# inventory/hosts.ini
[redis_cache]
db-cache1 ansible_host=192.168.169.101
db-cache2 ansible_host=192.168.169.102
db-cache3 ansible_host=192.168.169.103
```

```yaml
# playbooks/redis-cache.yml
- name: Install the Redis cache
  hosts: redis_cache
  become: true
  roles:
    - role: auxiliary/databases/key-value/redis
      vars:
        redis_group: redis_cache
        redis_mode: cluster
        redis_cluster_replicas: 0
        redis_password: "{{ redis_cache_password }}"
```

Keep separate deployments on separate hosts. Two deployments on one host
would also need different `databases_base_dir`, ports and container names,
and Dgraph's container names are fixed.

## Configuration

### Conventions shared by every role

- **Mode.** `<db>_mode` is `single` (the group must hold exactly one host)
  or `cluster` (each role states its minimum and shape). The role checks
  this before changing anything.
- **Group.** `<db>_group` names the inventory group that forms one
  deployment. Point it at another group to run a second, separate
  deployment.
- **Address.** Each host is reached by other members at `database_address`
  if set, else `ansible_host`, else the inventory name. Set
  `database_address` when database traffic should use a different network
  from SSH.
- **Podman.** Containers use host networking (members advertise the host's
  own address) and `restart_policy: always`; `podman-restart.service` is
  enabled so they come back after a reboot.
- **Data.** Everything lives under `databases_base_dir/<db>` (default
  `/opt/databases/<db>`), owned by the image's database user.
- **Secrets.** Passwords are passed through environment variables or
  standard input, never on a command line, and tasks that handle them use
  `no_log`.
- **Firewall.** Each role opens only its own ports, and only when firewalld
  is running. Set `databases_firewall_sources` to limit them to listed
  networks; do this for etcd and TiKV, which have no authentication.
- **Growing a cluster.** Append hosts to the end of the group and run the
  playbook again. Removing hosts or changing the first host is a manual
  operation (see each README).

## Operational Notes

- Pin versions. Each role pins an image tag; change `<db>_version`
  deliberately and read the upstream upgrade notes first, especially for a
  major version.
- The roles do not configure backups. Use each database's tooling
  (`pg_dump`/`pg_basebackup`, `mongodump`, Dgraph export, `rethinkdb dump`,
  Redis/Valkey RDB/AOF copies, `etcdctl snapshot save`, TiKV BR, Vitess
  backups to S3) from a scheduled job.
- Traffic between members is not encrypted by these roles. Keep database
  hosts on a private network.
