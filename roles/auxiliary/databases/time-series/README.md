# auxiliary/databases/time-series

Time series databases, running in Podman outside the RKE2 cluster.

## Overview

| Role | Database | Playbook |
|---|---|---|
| [`influxdb`](influxdb/README.md) | InfluxDB 3 (Core single node; Enterprise cluster) | `playbooks/influxdb.yml` |

Every role supports single-node and cluster mode; see each role's
**Advanced Setup**, and the [databases overview](../README.md) for the
conventions they share.
