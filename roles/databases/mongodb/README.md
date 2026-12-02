# databases/mongodb

Runs MongoDB in Podman as a replica set: one member in single mode, three or
more in cluster mode.

## Overview

[MongoDB](https://www.mongodb.com) is a document database. The role uses the
official `mongo` image, enables authentication with a root user, and
authenticates members to each other with a shared keyfile.

## Purpose

A document store for applications in the cluster. Even a single server runs
as a one-member replica set, so change streams and transactions work, and
the deployment can later grow into a full replica set.

## References

- Project: https://www.mongodb.com — https://github.com/mongodb/mongo
- Documentation: https://www.mongodb.com/docs/manual/
- Replication: https://www.mongodb.com/docs/manual/replication/
- Keyfile authentication: https://www.mongodb.com/docs/manual/core/security-internal-authentication/
- Image: https://hub.docker.com/_/mongo

## Quick Start

In an ansible-vault file:

```yaml
mongodb_root_password: "<openssl rand -hex 24>"
mongodb_keyfile_content: "<openssl rand -base64 756 | tr -d '\n'>"
```

```bash
ansible-playbook playbooks/mongodb.yml --ask-vault-pass
mongosh "mongodb://root:<password>@<host>:27017/?replicaSet=rs0&authSource=admin"
```

For a three-member set, put three hosts in `[mongodb]` and set
`mongodb_mode: cluster` in `inventory/group_vars/mongodb.yml`.

## Configuration

### Variables

| Variable | Default | Description |
|---|---|---|
| `mongodb_mode` | `single` | `single` (exactly 1 host) or `cluster` (odd number, at least 3) |
| `mongodb_group` | `mongodb` | Inventory group forming this deployment |
| `mongodb_image` | `docker.io/library/mongo` | Image repository |
| `mongodb_version` | `"9.0.8"` | Image tag |
| `mongodb_container_name` | `mongodb` | Container name |
| `mongodb_port` | `27017` | Listen port |
| `mongodb_replica_set` | `rs0` | Replica set name. Fixed after the first run |
| `mongodb_root_username` | `root` | Root user created on first start |
| `mongodb_root_password` | `""` (required) | Root user password |
| `mongodb_keyfile_content` | `""` (required) | Shared member key: 6–1024 base64 characters, same on every member |
| `mongodb_cache_size_gb` | `""` | WiredTiger cache size. Empty uses MongoDB's default (50% of RAM minus 1 GB) |
| `mongodb_extra_args` | `[]` | Extra `mongod` arguments, e.g. `['--setParameter', 'maxTransactionLifetimeLimitSeconds=120']` |

### Behavior

- **Keyfile.** Written to `/opt/databases/mongodb/keyfile` with mode `0400`
  and owner `999` (the image's `mongodb` user), as `mongod` requires.
- **Root user.** Only the first member gets `MONGO_INITDB_ROOT_*`; the
  image's entrypoint creates the user on an empty data directory. The
  replica set copies it to the other members.
- **Server.** `mongod --replSet <name> --keyFile ... --bind_ip_all --port`.
- **Replica set.** A mongosh script, fed on standard input to the first
  member, initiates the set when it is not yet initiated. On later runs it
  connects to the current primary and adds any members missing from the
  configuration, one at a time (MongoDB allows only one voting change per
  reconfiguration).
- **Verification.** The run waits until a primary is elected and every
  member is in the set.

## Operational Notes

- Clients should use the replica set connection string (all members and
  `replicaSet=<name>`) so they follow the primary after an election.
- Members advertise `database_address`/`ansible_host`; clients must be able
  to resolve and reach those addresses.
- Removing a member: `rs.remove("<host>:27017")` on the primary, then remove
  the host from the group. Keep the member count odd.
- Rotating the keyfile requires a rolling restart with both keys; see the
  MongoDB documentation.
