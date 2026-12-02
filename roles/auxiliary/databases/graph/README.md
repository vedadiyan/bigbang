# auxiliary/databases/graph

Graph databases storing nodes and relationships, running in Podman outside the RKE2 cluster.

## Overview

| Role | Database | Playbook |
|---|---|---|
| [`dgraph`](dgraph/README.md) | Dgraph | `playbooks/dgraph.yml` |

Every role supports single-node and cluster mode; see each role's
**Advanced Setup**, and the [databases overview](../README.md) for the
conventions they share.
