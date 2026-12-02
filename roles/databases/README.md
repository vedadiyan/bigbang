# databases

Off-cluster databases, each running in Podman on dedicated hosts outside
the RKE2 cluster.

## Overview

| Role | Database | Single mode | Cluster mode |
|---|---|---|---|
| [`databases/postgres`](postgres/README.md) | PostgreSQL 18 | One primary | One primary plus streaming-replication hot standbys |
| [`databases/mongodb`](mongodb/README.md) | MongoDB 9.0 | One-member replica set | Replica set, odd number of members (at least 3) |
| [`databases/dgraph`](dgraph/README.md) | Dgraph v25 | One Zero and one Alpha | Odd number of Zeros, Alpha groups of `dgraph_replicas` |
| [`databases/rethinkdb`](rethinkdb/README.md) | RethinkDB 2.4 | One server | Servers joined into one cluster |
| [`databases/redis`](redis/README.md) | Redis 8 | One server | Redis Cluster (at least 3 masters, each with replicas) |
| [`databases/common`](common/README.md) | — | Shared Podman, firewall and directory setup | — |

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
   `[dgraph]`, `[rethinkdb]`, `[redis]`).
2. Set the required secrets in an ansible-vault file (each role's README
   lists them).
3. For more than one host, set `<db>_mode: cluster` in that group's
   `group_vars`.
4. Run one database or all of them:

```bash
ansible-playbook playbooks/postgres.yml --ask-vault-pass
ansible-playbook playbooks/databases.yml --ask-vault-pass
```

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
  is running.
- **Growing a cluster.** Append hosts to the end of the group and run the
  playbook again. Removing hosts or changing the first host is a manual
  operation (see each README).

## Operational Notes

- Pin versions. Each role pins an image tag; change `<db>_version`
  deliberately and read the upstream upgrade notes first, especially for a
  major version.
- The roles do not configure backups. Use each database's tooling
  (`pg_dump`/`pg_basebackup`, `mongodump`, Dgraph export, `rethinkdb dump`,
  Redis RDB/AOF copies) from a scheduled job.
- Traffic between members is not encrypted by these roles. Keep database
  hosts on a private network.
