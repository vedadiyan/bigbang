# auxiliary/data-integration

Moving data between systems, outside the RKE2 cluster, in Podman.

## Overview

| Role | Service | Playbook |
|---|---|---|
| [`debezium`](debezium/README.md) | Debezium Server: change data capture into NATS and other sinks | `playbooks/debezium.yml` |

Every role supports single-node and cluster mode; see its **Advanced Setup**.
