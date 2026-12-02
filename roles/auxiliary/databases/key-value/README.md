# auxiliary/databases/key-value

Key-value stores and caches, running in Podman outside the RKE2 cluster.

## Overview

| Role | Database | Playbook |
|---|---|---|
| [`redis`](redis/README.md) | Redis | `playbooks/redis.yml` |
| [`valkey`](valkey/README.md) | Valkey | `playbooks/valkey.yml` |
| [`tikv`](tikv/README.md) | TiKV with PD | `playbooks/tikv.yml` |
| [`etcd`](etcd/README.md) | etcd (also Vitess's topology store) | `playbooks/etcd.yml` |

Every role supports single-node and cluster mode; see each role's
**Advanced Setup**, and the [databases overview](../README.md) for the
conventions they share.
