# auxiliary/registry

Container image registries that run outside the RKE2 cluster.

## Overview

| Role | Registry | Playbook |
|---|---|---|
| [`quay`](quay/README.md) | Project Quay, with PostgreSQL and Redis, in Podman | `playbooks/quay.yml` |

RKE2 nodes are pointed at a registry with
[`rke2/registries`](../../rke2/registries/README.md).
