# auxiliary

Services that run outside the RKE2 cluster, on their own hosts, in Podman.

## Overview

Every role here sits in a group folder named after what it provides. New
services go into the matching group, or into a new group folder.

| Group | Roles | Purpose |
|---|---|---|
| [`common`](common/README.md) | — | Podman, reboot survival, firewall helper (with source restrictions) for every role below |
| [`registry`](registry/README.md) | [`quay`](registry/quay/README.md) | Container image registry for the cluster |
| [`databases`](databases/README.md) | relational: [`postgres`](databases/relational/postgres/README.md), [`vitess`](databases/relational/vitess/README.md); document: [`mongodb`](databases/document/mongodb/README.md), [`rethinkdb`](databases/document/rethinkdb/README.md), [`documentdb`](databases/document/documentdb/README.md); graph: [`dgraph`](databases/graph/dgraph/README.md); key-value: [`redis`](databases/key-value/redis/README.md), [`valkey`](databases/key-value/valkey/README.md), [`tikv`](databases/key-value/tikv/README.md), [`etcd`](databases/key-value/etcd/README.md); time-series: [`influxdb`](databases/time-series/influxdb/README.md) | Off-cluster databases, single node or cluster |
| [`security`](security/README.md) | [`vault`](security/vault/README.md) | Secrets management |
| [`observability`](observability/README.md) | [`loki`](observability/loki/README.md), [`grafana`](observability/grafana/README.md) | Log store and dashboards |
| [`database-tools`](database-tools/README.md) | [`bytebase`](database-tools/bytebase/README.md) | Schema changes and data access control |
| [`data-integration`](data-integration/README.md) | [`debezium`](data-integration/debezium/README.md) | Change data capture |

Every role runs as a single server or as a cluster (`<service>_mode`).
Some clusters need a commercial licence because the open-source edition is
single-node only: InfluxDB 3 Enterprise, Bytebase HA, and (in the cluster)
Feldera Enterprise. Those roles refuse cluster mode until the licence is
supplied.

### Addresses

Members and clients reach a host at `auxiliary_address` (non-database
roles) or `database_address` (database roles) if set, else `ansible_host`.

## Purpose

Keeps stateful services that the cluster depends on (images, data)
separate from the cluster's lifecycle: RKE2 can be rebuilt or upgraded
without touching them.

## Adding a Service

1. Pick or create the group folder, e.g. `roles/auxiliary/<group>/`.
2. Create the role inside it: `roles/auxiliary/<group>/<role>/` with
   `defaults/`, `tasks/`, `README.md`, and `meta/main.yml` depending on
   `auxiliary/common` (or `auxiliary/databases/common` for a database). Add a
   type folder under the group when it is organised by type, as `databases`
   is.
3. Refer to the role by its full path, e.g.
   `auxiliary/<group>/<role>`, in playbooks and `meta/main.yml`.
4. Add a playbook under `playbooks/` and an inventory group in
   `inventory/hosts.ini`, then list the role in this table.
