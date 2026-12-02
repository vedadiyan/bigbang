# auxiliary/databases/document

Document stores holding JSON-like records, running in Podman outside the RKE2 cluster.

## Overview

| Role | Database | Playbook |
|---|---|---|
| [`mongodb`](mongodb/README.md) | MongoDB | `playbooks/mongodb.yml` |
| [`rethinkdb`](rethinkdb/README.md) | RethinkDB | `playbooks/rethinkdb.yml` |
| [`documentdb`](documentdb/README.md) | DocumentDB (MongoDB-compatible, on PostgreSQL) | `playbooks/documentdb.yml` |

Every role supports single-node and cluster mode; see each role's
**Advanced Setup**, and the [databases overview](../README.md) for the
conventions they share.
