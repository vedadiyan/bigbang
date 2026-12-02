# bigbang

## Overview

Ansible automation that builds a small, self-hosted platform on RHEL-family
servers:

| Stack | What you get | Playbook |
|---|---|---|
| **Quay** | A private container registry (Quay + PostgreSQL + Redis on Podman); the RKE2 nodes pull from it through `rke2/registries` | `playbooks/quay.yml`, `playbooks/registries.yml` |
| **Databases** | PostgreSQL, MongoDB, Dgraph, RethinkDB and Redis on dedicated hosts outside the cluster, in Podman; each runs as a single server or as a cluster | `playbooks/databases.yml` (or `postgres.yml`, `mongodb.yml`, `dgraph.yml`, `rethinkdb.yml`, `redis.yml`) |
| **RKE2** | A Kubernetes cluster (Rancher's RKE2) with server and worker nodes, MetalLB load balancing, Knative Serving and the Kubescape CLI | `playbooks/rke2.yml` |
| **Longhorn** | Replicated block storage and the cluster's default StorageClass | `playbooks/longhorn.yml` |
| **SeaweedFS** | Distributed storage on the cluster: S3, WebDAV, a FUSE mount, a message queue and an admin UI | `playbooks/seaweedfs.yml` |
| **NATS** | A NATS messaging cluster with JetStream persistence | `playbooks/nats.yml` |
| **Argo CD** | GitOps continuous delivery for the cluster | `playbooks/argocd.yml` |
| **Prometheus** | Monitoring: Prometheus, Alertmanager, Grafana and exporters (kube-prometheus-stack) | `playbooks/prometheus.yml` |
| **Kubewarden** | Admission policies (WebAssembly) with a recommended security baseline | `playbooks/kubewarden.yml` |
| **Confidential Containers** | Kata runtimes that run pods in TEE-protected VMs (Intel TDX, AMD SEV-SNP) on selected nodes | `playbooks/confidential-containers.yml` |

`playbooks/site.yml` runs them all in dependency order (Confidential
Containers only when the `coco_nodes` group has hosts).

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
  quay.yml                      [web] -> os/init, auxiliary/quay
  databases.yml                 imports the five database playbooks below
  postgres.yml                  [postgres] -> databases/postgres
  mongodb.yml                   [mongodb] -> databases/mongodb
  dgraph.yml                    [dgraph] -> databases/dgraph
  rethinkdb.yml                 [rethinkdb] -> databases/rethinkdb
  redis.yml                     [redis] -> databases/redis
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
  registries.yml                [rke2_servers], then [rke2_workers], one node at a time
                                -> rke2/registries (registry changes on a running cluster)
roles/
  os/init                       base packages and Python libraries
  os/cleanup                    removes what os/init installed for Ansible
  auxiliary/quay                standalone Quay registry on Podman
  databases/                    off-cluster databases in Podman (single or cluster mode):
    common                      Podman, podman-restart.service, firewall helper
    postgres                    PostgreSQL with streaming-replication standbys
    mongodb                     MongoDB replica set
    dgraph                      Dgraph Zeros and Alpha groups
    rethinkdb                   RethinkDB cluster
    redis                       Redis or Redis Cluster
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
```

Every role has its own `README.md` with an overview, a quick start, all
variables, its behavior and operational notes.

## Configuration

### Inventory

`inventory/hosts.ini` defines these groups:

- **`[web]`**: hosts that run the Quay registry.
- **`[postgres]`, `[mongodb]`, `[dgraph]`, `[rethinkdb]`, `[redis]`**:
  database hosts, outside the RKE2 cluster. One host per group runs a single
  server; for more, set `<db>_mode: cluster` in the group's `group_vars`
  (see [roles/databases](roles/databases/README.md) for each database's
  cluster rules). `[databases:children]` contains all five. Set
  `database_address` on a host to make members talk over a different
  network from SSH.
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
| `quay_server_hostname`, `quay_image` | auxiliary/quay | Registry hostname and the image for your CPU architecture |
| `postgres_mode`, `mongodb_mode`, `dgraph_mode`, `rethinkdb_mode`, `redis_mode` | databases/* | `single` or `cluster` for each database |
| `databases_base_dir` | databases/common | Where database data lives on the hosts (`/opt/databases`) |

Put settings shared by all RKE2 nodes in `inventory/group_vars/rke2.yml`,
server-only settings in `inventory/group_vars/rke2_servers.yml`, and
registry settings in `inventory/group_vars/web.yml`. Database settings go in
`inventory/group_vars/<db>.yml` (for example `postgres.yml`).

### Execution Order

`playbooks/site.yml`:

1. **Quay**: `os/init` and the registry on the `[web]` hosts.
2. **Databases**: PostgreSQL, MongoDB, Dgraph, RethinkDB and Redis on
   their own hosts, each playbook skipped when its group is empty. They
   come before the cluster so applications find them ready.
3. **RKE2**: `os/init` on every node (OS update, Python `kubernetes`
   package for the Kubernetes modules) and `rke2/registries` (registry
   settings in place before RKE2 first starts), servers one at a time
   (`serial: 1`, seed first), then workers in parallel. MetalLB, Knative
   and Kubescape are installed from the first server.
4. **Longhorn**: node prerequisites on every RKE2 node, then the chart. It
   comes before everything that requests volumes.
5. **Prometheus**, **SeaweedFS**, **NATS**, **Argo CD**: each installed
   from the first server, and each waits until its components are ready.
6. **Confidential Containers**: only when `[coco_nodes]` has hosts. It
   checks and labels those nodes, then installs the runtimes.
7. **Kubewarden**: last, so its baseline policies (monitor mode by
   default) see the finished platform.

All roles are idempotent: re-running a playbook converges the hosts back to
the configured state.

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
