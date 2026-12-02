# bigbang

## Overview

Ansible automation that builds a small, self-hosted platform on RHEL-family
servers:

| Stack | What you get | Playbook |
|---|---|---|
| **Quay** | A private container registry (Quay + PostgreSQL + Redis on Podman); the RKE2 nodes pull from it through `rke2/registries` | `playbooks/quay.yml`, `playbooks/registries.yml` |
| **Databases** | PostgreSQL, Vitess, MongoDB, RethinkDB, DocumentDB, Dgraph, Redis, Valkey, TiKV, etcd and InfluxDB on dedicated hosts outside the cluster, in Podman; each runs as a single server or as a cluster | `playbooks/databases.yml` (or one playbook per database) |
| **Vault** | HashiCorp Vault with Raft storage, initialised and unsealed | `playbooks/vault.yml` |
| **Observability** | Loki (logs) and Grafana outside the cluster; Fluent Bit in the cluster ships logs to Loki | `playbooks/observability.yml`, `playbooks/fluent-bit.yml` |
| **Bytebase** | Database schema changes, SQL review and data access control | `playbooks/bytebase.yml` |
| **Debezium** | Change data capture from the databases into NATS and other sinks | `playbooks/debezium.yml` |
| **Feldera** | Incremental SQL views over streams, in the cluster, with its state in the off-cluster PostgreSQL | `playbooks/feldera.yml` |
| **RKE2** | A Kubernetes cluster (Rancher's RKE2) with server and worker nodes, MetalLB load balancing, Knative Serving and the Kubescape CLI | `playbooks/rke2.yml` |
| **Longhorn** | Replicated block storage and the cluster's default StorageClass | `playbooks/longhorn.yml` |
| **SeaweedFS** | Distributed storage on the cluster: S3, WebDAV, a FUSE mount, a message queue and an admin UI | `playbooks/seaweedfs.yml` |
| **NATS** | A NATS messaging cluster with JetStream persistence | `playbooks/nats.yml` |
| **Argo CD** | GitOps continuous delivery for the cluster | `playbooks/argocd.yml` |
| **Prometheus** | Monitoring: Prometheus, Alertmanager, Grafana and exporters (kube-prometheus-stack) | `playbooks/prometheus.yml` |
| **Kubewarden** | Admission policies (WebAssembly) with a recommended security baseline | `playbooks/kubewarden.yml` |
| **Confidential Containers** | Kata runtimes that run pods in TEE-protected VMs (Intel TDX, AMD SEV-SNP) on selected nodes | `playbooks/confidential-containers.yml` |

`playbooks/site.yml` runs them all in dependency order (Confidential
Containers only when the `coco_nodes` group has hosts; Fluent Bit only when
Loki is configured; Feldera only when `feldera_db_host` is set). Every
off-cluster service runs as a single server or as a cluster; InfluxDB,
Bytebase and Feldera clusters need their vendors' commercial licences (see
[roles/auxiliary](roles/auxiliary/README.md)).

## Quick Start

Requirements on the machine you run Ansible from (the *controller*):

- Ansible core 2.16 or newer
- The collections in `requirements.yml`

Target hosts: RHEL 9 or a compatible distribution (Rocky, Alma, Oracle Linux),
reachable over SSH as root or a sudo user.

```bash
# 1. Install the collections
ansible-galaxy collection install -r requirements.yml

# 2. Edit inventory/hosts.ini: put your hosts in [web], [rke2_servers], [rke2_workers]
#    and the database groups you need ([postgres], [mongodb], [dgraph], [rethinkdb], [redis])

# 3. Put secrets in an encrypted vars file (see "Secrets Management" below)
ansible-vault create inventory/group_vars/all/vault.yml

# 4. Run everything, or one stack at a time
ansible-playbook playbooks/site.yml --ask-vault-pass
ansible-playbook playbooks/rke2.yml --ask-vault-pass
```

Run `ansible-playbook` from the repository root so `ansible.cfg` is picked up.

## Repository Structure

```
ansible.cfg                     inventory path, roles path
requirements.yml                Ansible collections needed on the controller
inventory/hosts.ini             hosts and groups
playbooks/
  site.yml                      imports the playbooks below, in this order
  quay.yml                      [web] -> os/init, auxiliary/registry/quay
  databases.yml                 imports the database playbooks below (etcd before Vitess)
  postgres.yml                  [postgres] -> auxiliary/databases/relational/postgres
  vitess.yml                    [vitess] -> auxiliary/databases/relational/vitess
  mongodb.yml                   [mongodb] -> auxiliary/databases/document/mongodb
  rethinkdb.yml                 [rethinkdb] -> auxiliary/databases/document/rethinkdb
  documentdb.yml                [documentdb] -> auxiliary/databases/document/documentdb
  dgraph.yml                    [dgraph] -> auxiliary/databases/graph/dgraph
  redis.yml                     [redis] -> auxiliary/databases/key-value/redis
  valkey.yml                    [valkey] -> auxiliary/databases/key-value/valkey
  tikv.yml                      [tikv] -> auxiliary/databases/key-value/tikv
  etcd.yml                      [etcd] -> auxiliary/databases/key-value/etcd
  influxdb.yml                  [influxdb] -> auxiliary/databases/time-series/influxdb
  vault.yml                     [vault] -> auxiliary/security/vault
  observability.yml             imports loki.yml ([loki]) and grafana.yml ([grafana])
  bytebase.yml                  [bytebase] -> auxiliary/database-tools/bytebase
  debezium.yml                  [debezium] -> auxiliary/data-integration/debezium
  rke2.yml                      [rke2_servers] -> os/init, rke2/registries, rke2/init-master
                                [rke2_workers] -> os/init, rke2/registries, rke2/init-worker
                                [rke2_servers][0] -> metallb, knative, kubescape
  longhorn.yml                  [rke2] -> node prerequisites; [rke2_servers][0] -> longhorn
  prometheus.yml                [rke2_servers][0] -> prometheus
  seaweedfs.yml                 [rke2_servers][0] -> all SeaweedFS components
  nats.yml                      [rke2_servers][0] -> nats
  argocd.yml                    [rke2_servers][0] -> argocd
  confidential-containers.yml   [coco_nodes] -> node checks and labels;
                                [rke2_servers][0] -> confidential-containers
  kubewarden.yml                [rke2_servers][0] -> kubewarden
  fluent-bit.yml                [rke2_servers][0] -> fluent-bit
  feldera.yml                   [rke2_servers][0] -> feldera
  registries.yml                [rke2_servers], then [rke2_workers], one node at a time
                                -> rke2/registries (registry changes on a running cluster)
roles/
  os/init                       base packages and Python libraries
  os/cleanup                    removes what os/init installed for Ansible
  auxiliary/                    services outside the RKE2 cluster, one folder per group:
    registry/
      quay                      standalone Quay registry on Podman
    common                      Podman, podman-restart.service, firewall helper (all groups)
    databases/                  databases in Podman (single or cluster mode), by data model:
      common                    base directory and database firewall settings
      relational/postgres       PostgreSQL with streaming-replication standbys
      relational/vitess         Vitess: sharded MySQL with VTOrc failover
      document/mongodb          MongoDB replica set
      document/rethinkdb        RethinkDB cluster
      document/documentdb       DocumentDB (on PostgreSQL) with a MongoDB gateway
      graph/dgraph              Dgraph Zeros and Alpha groups
      key-value/redis           Redis or Redis Cluster
      key-value/valkey          Valkey or Valkey Cluster
      key-value/tikv            TiKV stores with PD
      key-value/etcd            etcd (also Vitess's topology)
      time-series/influxdb      InfluxDB 3 Core, or Enterprise cluster
    security/vault              HashiCorp Vault (Raft)
    observability/loki          Grafana Loki
    observability/grafana       Grafana
    database-tools/bytebase     Bytebase
    data-integration/debezium   Debezium Server pipelines
  rke2/common                   shared RKE2 settings, prerequisites, installer
  rke2/init-master              RKE2 server (control-plane) nodes
  rke2/init-worker              RKE2 worker (agent) nodes
  rke2/registries               container registries for RKE2 nodes (Quay, mirrors, CAs)
  rke2/components/              cluster components, installed from the first server:
    metallb                     LoadBalancer IPs for bare metal
    knative                     Knative Serving behind RKE2's Traefik
    kubescape                   Kubescape security scanner CLI
    longhorn                    Longhorn distributed block storage
    prometheus                  Prometheus monitoring (kube-prometheus-stack)
    seaweedfs/*                 SeaweedFS, one role per component
    nats                        NATS cluster with JetStream
    argocd                      Argo CD (GitOps)
    confidential-containers     Confidential Containers (Kata + TEE)
    kubewarden                  Kubewarden admission controller and policies
    fluent-bit                  Fluent Bit log shipping to Loki
    feldera                     Feldera (open source, or Enterprise)
```

Every role has its own `README.md` with an overview, a quick start, all
variables, its behavior and operational notes.

## Advanced Setup

Every role's README has an **Advanced Setup** section after its Quick Start.
The step-by-step guides for single-node and clustered deployments are:

| Component | Guide |
|---|---|
| RKE2 (one server or three-server HA) | [rke2/init-master](roles/rke2/init-master/README.md#advanced-setup), [rke2/init-worker](roles/rke2/init-worker/README.md#advanced-setup) |
| Databases (all of them; single node or cluster) | [databases overview](roles/auxiliary/databases/README.md#advanced-setup) |
| PostgreSQL | [Single node, cluster, failover](roles/auxiliary/databases/relational/postgres/README.md#advanced-setup) |
| MongoDB | [Single node, replica set](roles/auxiliary/databases/document/mongodb/README.md#advanced-setup) |
| Dgraph | [Single node, Zero/Alpha cluster](roles/auxiliary/databases/graph/dgraph/README.md#advanced-setup) |
| RethinkDB | [Single node, cluster](roles/auxiliary/databases/document/rethinkdb/README.md#advanced-setup) |
| Redis | [Single node, Redis Cluster](roles/auxiliary/databases/key-value/redis/README.md#advanced-setup) |
| Valkey | [Single node, Valkey Cluster](roles/auxiliary/databases/key-value/valkey/README.md#advanced-setup) |
| etcd | [Single member, Raft cluster](roles/auxiliary/databases/key-value/etcd/README.md#advanced-setup) |
| TiKV | [Single store, replicated cluster](roles/auxiliary/databases/key-value/tikv/README.md#advanced-setup) |
| Vitess | [Single node, replicated shards](roles/auxiliary/databases/relational/vitess/README.md#advanced-setup) |
| DocumentDB | [Single node, primary and standbys](roles/auxiliary/databases/document/documentdb/README.md#advanced-setup) |
| InfluxDB | [Core single node, Enterprise cluster](roles/auxiliary/databases/time-series/influxdb/README.md#advanced-setup) |
| Vault | [Single server, Raft cluster](roles/auxiliary/security/vault/README.md#advanced-setup) |
| Loki | [Single server, cluster on S3](roles/auxiliary/observability/loki/README.md#advanced-setup) |
| Grafana | [Single server, shared-database cluster](roles/auxiliary/observability/grafana/README.md#advanced-setup) |
| Bytebase | [Single server, HA (licence)](roles/auxiliary/database-tools/bytebase/README.md#advanced-setup) |
| Debezium | [One host, pipelines spread over hosts](roles/auxiliary/data-integration/debezium/README.md#advanced-setup) |
| Fluent Bit | [Single Loki, Loki cluster](roles/rke2/components/fluent-bit/README.md#advanced-setup) |
| Feldera | [Open source, Enterprise](roles/rke2/components/feldera/README.md#advanced-setup) |
| SeaweedFS | [Single node, cluster](roles/rke2/components/seaweedfs/README.md#advanced-setup) |
| NATS | [One server, three-server cluster](roles/rke2/components/nats/README.md#advanced-setup) |
| Argo CD | [Standard, HA](roles/rke2/components/argocd/README.md#advanced-setup) |
| Prometheus | [Standard, HA](roles/rke2/components/prometheus/README.md#advanced-setup) |
| Longhorn | [Single node, multi-node](roles/rke2/components/longhorn/README.md#advanced-setup) |

## Configuration

### Inventory

`inventory/hosts.ini` defines these groups:

- **`[web]`**: hosts that run the Quay registry.
- **`[postgres]`, `[mongodb]`, `[dgraph]`, `[rethinkdb]`, `[redis]`**:
  database hosts, outside the RKE2 cluster. One host per group runs a single
  server; for more, set `<db>_mode: cluster` in the group's `group_vars`
  (see [auxiliary/databases](roles/auxiliary/databases/README.md) for each database's
  cluster rules). Also `[valkey]`, `[etcd]`, `[vitess]`, `[documentdb]`,
  `[tikv]`, `[influxdb]`; `[databases:children]` contains all of them. Set
  `database_address` on a host to make members talk over a different
  network from SSH. Vitess needs `[etcd]`.
- **`[vault]`, `[loki]`, `[grafana]`, `[bytebase]`, `[debezium]`**: other
  services outside the cluster (`[auxiliary:children]` contains them and the
  databases). The per-host address variable is `auxiliary_address`.
- **`[rke2_servers]`**: RKE2 server (control-plane) nodes. List the seed
  server first and give it `rke2_seed_server=true`. Cluster add-ons,
  SeaweedFS, NATS, Argo CD and Prometheus are installed from the first host
  in this group.
- **`[rke2_workers]`**: RKE2 worker (agent) nodes. Optional; add as many as
  you need.
- **`[rke2:children]`**: every RKE2 node. Settings that must match across
  the cluster go in `inventory/group_vars/rke2.yml`.
- **`[coco_nodes]`**: RKE2 nodes that run Confidential Containers.
  Optional; leave it empty to skip that stack.

Use 1 or 3 servers (etcd needs an odd number for quorum), and scale with
workers.

### Secrets Management

Nothing secret is stored in the repository. Each role checks that its
required secrets are set and stops with a clear message if they're not.
Put them in an ansible-vault file, for example
`inventory/group_vars/all/vault.yml`:

```yaml
# SSH (only if you don't use keys)
ansible_password: ...

# RKE2: same token on every server and worker
rke2_token: ...

# Quay
quay_db_password: ...
quay_redis_password: ...
quay_database_secret_key: ...   # never change after the first run
quay_secret_key: ...

# Databases (only for the ones you deploy)
postgres_superuser_password: ...
postgres_replication_password: ...   # cluster mode
mongodb_root_password: ...
mongodb_keyfile_content: ...         # openssl rand -base64 756 | tr -d '\n'
dgraph_acl_secret: ...               # 32+ characters
dgraph_admin_password: ...           # password for the groot user
rethinkdb_admin_password: ...
redis_password: ...
valkey_password: ...
vitess_repl_password: ...
vitess_mysql_users: [{user: app, password: ...}]
documentdb_superuser_password: ...
documentdb_replication_password: ... # cluster mode
influxdb_admin_token: ...            # apiv3_ + random characters
influxdb_license_file_content: ...   # cluster mode (Enterprise)

# Vault (TLS and, after the first run, the unseal keys)
vault_tls_cert: ...
vault_tls_key: ...
vault_unseal_keys: [...]

# Loki S3 (cluster mode), Grafana, Bytebase, Feldera
loki_s3_access_key: ...
loki_s3_secret_key: ...
grafana_admin_password: ...
grafana_secret_key: ...              # never change after the first run
bytebase_db_password: ...
feldera_db_password: ...

# SeaweedFS admin UI
seaweed_fs_admin_password: ...

# NATS clients
nats_password: ...

# Argo CD admin (bcrypt hash, optional)
argocd_admin_password_bcrypt: ...

# Grafana admin
prometheus_grafana_admin_password: ...
```

Generate random values with `openssl rand -hex 32`.

### Key Variables

| Variable | Role | Why |
|---|---|---|
| `rke2_domain` | rke2/common | Name or VIP that joining servers and workers register with |
| `rke2_version` | rke2/common | Pin the Kubernetes version (same on all nodes) |
| `metallb_addresses` | metallb | IP range MetalLB hands out |
| `knative_domain` | knative | Base DNS domain for Knative services |
| `seaweed_fs_storage_class` | seaweedfs/common | StorageClass for SeaweedFS volumes (empty = default, i.e. Longhorn) |
| `nats_storage_class` | nats | StorageClass for JetStream volumes |
| `argocd_hostname` | argocd | Hostname for the Argo CD UI through Traefik |
| `prometheus_storage_class` | prometheus | StorageClass for Prometheus, Alertmanager and Grafana |
| `longhorn_replica_count`, `longhorn_data_path` | longhorn | Copies per volume, and where nodes store them |
| `kubewarden_policy_mode` | kubewarden | `monitor` (report) or `protect` (enforce) the baseline policies |
| `coco_shims` | confidential-containers | Which TEE runtimes to install |
| `rke2_registries` | rke2/registries | Private registries (e.g. the Quay registry) and mirrors for every node |
| `rke2_expose_control_plane_metrics` | rke2/common | Let Prometheus scrape etcd, scheduler, controller-manager and kube-proxy |
| `quay_server_hostname`, `quay_image` | auxiliary/registry/quay | Registry hostname and the image for your CPU architecture |
| `postgres_mode`, `mongodb_mode`, `dgraph_mode`, `rethinkdb_mode`, `redis_mode` | auxiliary/databases/* | `single` or `cluster` for each database |
| `databases_base_dir` | auxiliary/databases/common | Where database data lives on the hosts (`/opt/databases`) |
| `valkey_mode`, `etcd_mode`, `vitess_mode`, `documentdb_mode`, `tikv_mode`, `influxdb_mode` | auxiliary/databases/* | `single` or `cluster` for the newer databases |
| `vault_mode`, `loki_mode`, `grafana_mode`, `bytebase_mode`, `debezium_mode` | auxiliary/* | `single` or `cluster` for the other off-cluster services |
| `databases_firewall_sources`, `auxiliary_firewall_sources` | auxiliary/databases/common, auxiliary/common | Limit service ports to listed networks (etcd, TiKV and Loki have no authentication) |
| `vitess_keyspaces` | auxiliary/databases/relational/vitess | Keyspaces and shards |
| `debezium_pipelines` | auxiliary/data-integration/debezium | Change data capture pipelines |
| `feldera_db_host`, `feldera_mode` | feldera | Feldera's database, and open source or Enterprise |

Put settings shared by all RKE2 nodes in `inventory/group_vars/rke2.yml`,
server-only settings in `inventory/group_vars/rke2_servers.yml`, and
registry settings in `inventory/group_vars/web.yml`. Database settings go in
`inventory/group_vars/<db>.yml` (for example `postgres.yml`).

### Execution Order

`playbooks/site.yml`:

1. **Quay**: `os/init` and the registry on the `[web]` hosts.
2. **Databases**: every database on its own hosts, each playbook skipped
   when its group is empty; etcd comes before Vitess, which keeps its
   topology there. They come before the cluster so applications find them
   ready.
3. **Vault**, then **Loki and Grafana**, then **Bytebase** (it can keep its
   metadata in the off-cluster PostgreSQL).
4. **RKE2**: `os/init` on every node (OS update, Python `kubernetes`
   package for the Kubernetes modules) and `rke2/registries` (registry
   settings in place before RKE2 first starts), servers one at a time
   (`serial: 1`, seed first), then workers in parallel. MetalLB, Knative
   and Kubescape are installed from the first server.
5. **Longhorn**: node prerequisites on every RKE2 node, then the chart. It
   comes before everything that requests volumes.
6. **Prometheus**, **SeaweedFS**, **NATS**, **Argo CD**: each installed
   from the first server, and each waits until its components are ready.
7. **Confidential Containers**: only when `[coco_nodes]` has hosts. It
   checks and labels those nodes, then installs the runtimes.
8. **Kubewarden**: after the core platform, so its baseline policies (monitor mode by
   default) see the finished platform.
9. **Fluent Bit** (when Loki is configured) and **Feldera** (when
   `feldera_db_host` is set).
10. **Debezium**: last, because its pipelines may write into services in
    the cluster, such as NATS.

All roles are idempotent: re-running a playbook converges the hosts back to
the configured state.

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
