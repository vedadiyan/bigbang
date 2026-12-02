# auxiliary/databases/key-value/etcd

Runs etcd in Podman, as a single member or as a Raft cluster.

## Overview

[etcd](https://etcd.io) is a strongly consistent, distributed key-value store
(a CNCF project), used for configuration, service discovery and coordination.
Members replicate every write with the Raft consensus algorithm; the cluster
stays available while a majority of members is up.

## Purpose

The topology service for [Vitess](../../relational/vitess/README.md), and a
general coordination store for applications, kept outside the RKE2 cluster
(whose own etcd is internal to Kubernetes).

## References

- Project: https://github.com/etcd-io/etcd
- Documentation: https://etcd.io/docs/v3.7/
- Clustering guide: https://etcd.io/docs/v3.7/op-guide/clustering/
- Runtime reconfiguration (adding members): https://etcd.io/docs/v3.7/op-guide/runtime-configuration/
- Configuration file: https://etcd.io/docs/v3.7/op-guide/configuration/
- Image: `quay.io/coreos/etcd` (also `gcr.io/etcd-development/etcd`)

## Quick Start

```ini
[etcd]
db-etcd1 ansible_host=192.168.169.101 ansible_user=root
```

```bash
ansible-playbook playbooks/etcd.yml
podman exec etcd /usr/local/bin/etcdctl endpoint health
```

No secrets are needed: this role runs etcd without authentication or TLS
(Vitess connects without credentials). Restrict the ports with
`databases_firewall_sources` (see Operational Notes).

## Advanced Setup

Settings go in `inventory/group_vars/etcd.yml`.

### Single-Node Deployment

1. **Inventory:** exactly one host in `[etcd]`.
2. **Settings:**

   ```yaml
   etcd_mode: single
   etcd_quota_backend_bytes: 4294967296     # optional: 4 GiB instead of 2 GiB
   databases_firewall_sources: [192.168.169.0/24]
   ```

3. **Deploy:** `ansible-playbook playbooks/etcd.yml`
4. **Verify:**

   ```bash
   podman exec etcd /usr/local/bin/etcdctl endpoint status -w table
   podman exec etcd /usr/local/bin/etcdctl put hello world
   podman exec etcd /usr/local/bin/etcdctl get hello
   ```

### Cluster Deployment

**Plan.** Use an odd number of members: 3 survive the loss of 1, 5 survive
the loss of 2. More members make writes slower; 3 or 5 is typical. Put them
in different failure domains, with low latency between them.

1. **Inventory:**

   ```ini
   [etcd]
   db-etcd1 ansible_host=192.168.169.101 database_address=10.10.0.101
   db-etcd2 ansible_host=192.168.169.102 database_address=10.10.0.102
   db-etcd3 ansible_host=192.168.169.103 database_address=10.10.0.103
   ```

   Members advertise `database_address` (or `ansible_host`); clients and
   peers must reach those addresses.

2. **Settings:**

   ```yaml
   etcd_mode: cluster
   etcd_cluster_token: prod-etcd              # unique per cluster
   databases_firewall_sources: [10.10.0.0/24, 192.168.169.0/24]
   ```

3. **Deploy:** `ansible-playbook playbooks/etcd.yml`. All members bootstrap
   together.
4. **Verify:** three members, one leader.

   ```bash
   podman exec etcd /usr/local/bin/etcdctl member list -w table
   podman exec etcd /usr/local/bin/etcdctl \
     --endpoints 10.10.0.101:2379,10.10.0.102:2379,10.10.0.103:2379 endpoint status -w table
   ```

### Growing the Cluster

Append hosts to `[etcd]` (keeping the count odd, e.g. 3 to 5) and run the
playbook. For each new host the role runs `etcdctl member add` on an
existing member, then starts the new member with
`initial-cluster-state: existing`, one at a time. Existing members get the
new member list in their configuration and restart one at a time.

### Moving from Single Node to Cluster

Append two hosts after the existing one, set `etcd_mode: cluster` and run the
playbook: the existing member keeps its data and the two new members join
it.

## Configuration

### Variables

| Variable | Default | Description |
|---|---|---|
| `etcd_mode` | `single` | `single` (exactly 1 host) or `cluster` (odd number, at least 3) |
| `etcd_group` | `etcd` | Inventory group forming this deployment |
| `etcd_image` | `quay.io/coreos/etcd` | Image repository |
| `etcd_version` | `v3.7.4` | Image tag |
| `etcd_container_name` | `etcd` | Container name |
| `etcd_client_port` | `2379` | Client port |
| `etcd_peer_port` | `2380` | Port members use to talk to each other |
| `etcd_cluster_token` | `bigbang-etcd` | Bootstrap token; keep it unique per cluster |
| `etcd_quota_backend_bytes` | `""` | Backend size limit in bytes; empty uses etcd's default (2 GiB) |
| `etcd_auto_compaction_retention` | `"1h"` | Revision history kept (periodic compaction) |
| `etcd_settings` | `{}` | Extra configuration-file settings, e.g. `{snapshot-count: 50000}` |

### Behavior

- **Configuration file.** `/opt/databases/etcd/conf/etcd.conf.yml` holds all
  settings; the container runs `etcd --config-file`. Keeping the member list
  in the file, rather than in arguments, means a membership change does not
  recreate the containers.
- **Restarts.** A changed configuration restarts members one at a time,
  waiting until each is healthy, so the cluster keeps its majority.
- **Bootstrap or join.** If no member has data, all start together with
  `initial-cluster-state: new`. Otherwise hosts without data are added with
  `member add` and start with `existing` (their member list holds the
  existing members plus themselves, as etcd requires).
- **Verification.** The run ends by checking that `member list` has one
  started member per host.

## Operational Notes

- **No authentication or TLS.** Anyone who reaches port 2379 can read and
  write. Set `databases_firewall_sources` to the networks that need it.
- **Removing a member:** `etcdctl member remove <id>` on a healthy member,
  then remove the host from `[etcd]` and its data directory. Keep the count
  odd.
- **Backups:** `podman exec etcd /usr/local/bin/etcdctl snapshot save /var/lib/etcd/backup.db`
  writes into `/opt/databases/etcd/data/` on the host; copy it off the host.
- **Disk:** etcd is sensitive to disk latency; use SSDs and avoid sharing
  the disk with heavy writers.
