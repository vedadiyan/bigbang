# auxiliary/databases/relational

SQL databases with schemas and transactions, running in Podman outside the RKE2 cluster.

## Overview

| Role | Database | Playbook |
|---|---|---|
| [`postgres`](postgres/README.md) | PostgreSQL | `playbooks/postgres.yml` |
| [`vitess`](vitess/README.md) | Vitess (sharded MySQL; needs etcd) | `playbooks/vitess.yml` |

Every role supports single-node and cluster mode; see each role's
**Advanced Setup**, and the [databases overview](../README.md) for the
conventions they share.
