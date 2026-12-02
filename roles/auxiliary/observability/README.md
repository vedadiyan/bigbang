# auxiliary/observability

Log storage and dashboards outside the RKE2 cluster, in Podman.

## Overview

| Role | Service | Playbook |
|---|---|---|
| [`loki`](loki/README.md) | Grafana Loki: log store (Fluent Bit in the cluster ships to it) | `playbooks/loki.yml` |
| [`grafana`](grafana/README.md) | Grafana: dashboards and alerting over Loki and other sources | `playbooks/grafana.yml` |

Every role supports single-node and cluster mode; see its **Advanced Setup**.

`playbooks/observability.yml` runs both, Loki first.
