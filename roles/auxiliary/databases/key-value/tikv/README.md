# auxiliary/databases/key-value/tikv

Runs TiKV and its Placement Driver (PD) in Podman, as a single store or as a
replicated cluster.

## Overview

[TiKV](https://tikv.org) is a distributed, transactional key-value database
(a CNCF graduated project) built on Raft. Data is split into Regions; each
Region is replicated to `tikv_max_replicas` stores. **PD** (Placement
Driver) keeps the cluster metadata, hands out timestamps and decides where
Regions live. Clients talk to PD first, then directly to the stores.

## Purpose

A scalable, strongly consistent key-value store (raw or transactional API)
for applications, and the storage layer for TiDB if you add it later.

## References

- Project: https://github.com/tikv/tikv — PD: https://github.com/tikv/pd
- Documentation: https://tikv.org/docs/latest/
- Deploy manually (binary flags): https://tikv.org/docs/latest/deploy/install/install/
- PD configuration: https://tikv.org/docs/latest/deploy/configure/pd-configuration-file/
- TiKV configuration: https://tikv.org/docs/latest/deploy/configure/tikv-configuration-file/
- PD HTTP API: https://docs.pingcap.com/tidb/stable/pd-control
- Images: `docker.io/pingcap/pd`, `docker.io/pingcap/tikv`

## Quick Start

```ini
[tikv]
db-tikv1 ansible_host=192.168.169.131 ansible_user=root
```

```bash
ansible-playbook playbooks/tikv.yml
curl -s http://192.168.169.131:2379/pd/api/v1/stores | python3 -m json.tool | grep state_name
```

Clients connect to PD at `192.168.169.131:2379` (e.g. the Go client
`tikv/client-go`, `tikv-client` for Rust/Java/Python).

## Advanced Setup

Settings go in `inventory/group_vars/tikv.yml`.

### Single-Node Deployment

One PD server and one TiKV store; Regions have one copy.

1. **Inventory:** exactly one host in `[tikv]`.
2. **Settings:**

   ```yaml
   tikv_mode: single
   tikv_block_cache_capacity: 4GiB      # optional; default 45% of memory
   databases_firewall_sources: [192.168.169.0/24]
   ```

3. **Deploy:** `ansible-playbook playbooks/tikv.yml`
4. **Verify:**

   ```bash
   curl -s http://127.0.0.1:2379/pd/api/v1/health
   curl -s http://127.0.0.1:2379/pd/api/v1/stores | python3 -m json.tool
   curl -s http://127.0.0.1:2379/pd/api/v1/config/replicate   # max-replicas: 1
   ```

### Cluster Deployment

**Plan.**
- At least 3 hosts; every host runs a TiKV store.
- PD runs on the first `tikv_pd_count` hosts (odd: 3 or 5).
- `tikv_max_replicas` copies of each Region (3 survives one store down; 5
  survives two). It must not exceed the number of stores.

| Hosts | `tikv_pd_count` | `tikv_max_replicas` | Survives |
|---|---|---|---|
| 3 | 3 | 3 | 1 host down |
| 5 | 3 | 3 | 1 host down, more capacity |
| 5 | 5 | 5 | 2 hosts down |

1. **Inventory:** order matters (PD runs on the first hosts).

   ```ini
   [tikv]
   db-tikv1 ansible_host=192.168.169.131 database_address=10.10.0.131
   db-tikv2 ansible_host=192.168.169.132 database_address=10.10.0.132
   db-tikv3 ansible_host=192.168.169.133 database_address=10.10.0.133
   ```

2. **Settings:**

   ```yaml
   tikv_mode: cluster
   tikv_pd_count: 3
   tikv_max_replicas: 3
   tikv_reserve_space: 10GB
   databases_firewall_sources: [10.10.0.0/24, 192.168.169.0/24]
   ```

3. **Deploy:** `ansible-playbook playbooks/tikv.yml`. PD servers bootstrap
   together, the replica count is set through PD's API, and the run waits
   until every store is `Up`.
4. **Verify:**

   ```bash
   curl -s http://10.10.0.131:2379/pd/api/v1/members | python3 -m json.tool | grep -E '"name"|leader'
   curl -s http://10.10.0.131:2379/pd/api/v1/stores | python3 -m json.tool | grep -E 'address|state_name'
   ```

   Or with pd-ctl from the PD container:
   `podman exec tikv-pd /pd-ctl -u http://127.0.0.1:2379 store`.

### Adding Stores

Append hosts to `[tikv]` and run the playbook: new TiKV stores register with
PD and Regions rebalance onto them automatically.

### Moving from Single Node to Cluster

Append two or more hosts, set `tikv_mode: cluster` and run the playbook.
The existing PD server stays; PD servers on new hosts (up to
`tikv_pd_count`) join it with `--join`; the replica count is raised to
`tikv_max_replicas` and PD copies Regions to the new stores. Add PD servers
one run at a time.

## Configuration

### Variables

| Variable | Default | Description |
|---|---|---|
| `tikv_mode` | `single` | `single` (exactly 1 host) or `cluster` (3 or more hosts) |
| `tikv_group` | `tikv` | Inventory group forming this deployment |
| `tikv_pd_image` | `docker.io/pingcap/pd` | PD image repository |
| `tikv_image` | `docker.io/pingcap/tikv` | TiKV image repository |
| `tikv_version` | `v8.5.8` | Tag for both images (PD and TiKV must match) |
| `tikv_pd_count` | `3` | Cluster mode: PD servers on the first hosts; odd, at most the host count |
| `tikv_max_replicas` | `3` | Cluster mode: copies of each Region; 3 up to the host count |
| `tikv_pd_client_port` | `2379` | PD client port (also the HTTP API) |
| `tikv_pd_peer_port` | `2380` | PD peer port |
| `tikv_port` | `20160` | TiKV gRPC port |
| `tikv_status_port` | `20180` | TiKV status and metrics port |
| `tikv_block_cache_capacity` | `""` | Shared block cache, e.g. `8GiB`; empty uses TiKV's default (45% of memory) |
| `tikv_reserve_space` | `""` | Disk space kept free, e.g. `5GB`; empty uses TiKV's default |
| `tikv_pd_extra_args` | `[]` | Extra `pd-server` arguments |
| `tikv_extra_args` | `[]` | Extra `tikv-server` arguments |

### Behavior

- **PD** (`tikv-pd` container) reads `/opt/databases/tikv/conf/pd.toml`.
  Servers that find no data and no running PD cluster bootstrap with
  `initial-cluster`; once PD has data elsewhere, new servers use `join`. A
  changed `pd.toml` restarts PD servers one at a time.
- **Replica count.** `max-replicas` in `pd.toml` only applies when the
  cluster is created; the role also sets it on every run through
  `POST /pd/api/v1/config/replicate`.
- **TiKV** (`tikv` container) gets its addresses on the command line and
  storage settings from `tikv.toml`; it runs with `nofile=1000000`
  (TiKV refuses to start below 82920 open files).
- **Verification.** The run waits for PD health, each store's `/status`,
  and every store `Up` in PD.

## Operational Notes

- **No authentication.** PD and TiKV accept any client that reaches them.
  Set `databases_firewall_sources`. TLS between clients, PD and TiKV needs
  `[security]` settings in both configuration files, which this role does
  not manage (see the TiKV security docs).
- **Port clash with etcd.** PD uses 2379/2380 like etcd. Don't put
  `[tikv]` and `[etcd]` on the same host, or change one set of ports.
- **Removing a store:** `pd-ctl store delete <id>`, wait until the store is
  `Tombstone` (its Regions moved), then remove the host.
- **Upgrades:** change `tikv_version` and run the playbook; read the release
  notes first, and upgrade PD before TiKV for major versions.
- **Backups:** use TiKV's BR tool (`br backup raw`) to S3-compatible storage.
