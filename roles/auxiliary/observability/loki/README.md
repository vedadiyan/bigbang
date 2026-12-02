# auxiliary/observability/loki

Runs Grafana Loki in Podman, as a single server or as a replicated cluster
on shared object storage.

## Overview

[Loki](https://grafana.com/oss/loki/) (AGPLv3) is a log aggregation system.
It indexes only a few labels per log stream (namespace, pod, job) and keeps
the log lines in compressed chunks, which makes it cheap to run. Logs are
queried with LogQL, usually from Grafana.

This role runs Loki in **monolithic mode** (`-target=all`, every component
in one process). In cluster mode the servers form a ring with memberlist,
each log line is written to `loki_replication_factor` servers, and chunks
and index live in S3, so any server can answer any query.

## Purpose

The log store for the platform: [Fluent Bit](../../../rke2/components/fluent-bit/README.md)
in the RKE2 cluster ships container and RKE2 logs here, and
[Grafana](../grafana/README.md) queries them.

## References

- Project: https://github.com/grafana/loki
- Documentation: https://grafana.com/docs/loki/latest/
- Deployment modes: https://grafana.com/docs/loki/latest/get-started/deployment-modes/
- Configuration: https://grafana.com/docs/loki/latest/configure/
- Storage (TSDB, S3): https://grafana.com/docs/loki/latest/configure/storage/
- Retention: https://grafana.com/docs/loki/latest/operations/storage/retention/
- Image: https://hub.docker.com/r/grafana/loki

## Quick Start

```ini
[loki]
obs-loki1 ansible_host=192.168.169.161 ansible_user=root
```

```bash
ansible-playbook playbooks/loki.yml
curl -s http://192.168.169.161:3100/ready
```

Then install [Fluent Bit](../../../rke2/components/fluent-bit/README.md)
(`playbooks/fluent-bit.yml`) to send the cluster's logs here.

## Advanced Setup

Settings go in `inventory/group_vars/loki.yml`; S3 keys in the vault file.

### Single-Node Deployment

1. **Inventory:** exactly one host in `[loki]`, with a disk sized for the
   retention period.
2. **Settings:**

   ```yaml
   loki_mode: single
   loki_object_store: filesystem        # or s3
   loki_retention_period: 336h          # 14 days
   auxiliary_firewall_sources:          # Loki has no authentication
     - 192.168.169.0/24                 # RKE2 nodes (Fluent Bit) and Grafana
   ```

3. **Deploy:** `ansible-playbook playbooks/loki.yml`
4. **Verify:**

   ```bash
   curl -s http://127.0.0.1:3100/ready
   curl -s http://127.0.0.1:3100/loki/api/v1/labels      # labels once logs arrive
   ```

### Cluster Deployment

**Plan.** At least 3 servers with `loki_replication_factor: 3`; one server
can fail without losing logs that are not yet in S3. A shared S3 bucket is
required (the SeaweedFS S3 gateway works). Fluent Bit and Grafana need one
address for all servers: a load balancer or DNS name in front of port 3100.

1. **Bucket and keys:** create a bucket (e.g. `loki`) and an access key with
   read/write on it.
2. **Inventory:**

   ```ini
   [loki]
   obs-loki1 ansible_host=192.168.169.161
   obs-loki2 ansible_host=192.168.169.162
   obs-loki3 ansible_host=192.168.169.163
   ```

3. **Settings** (keys in the vault file):

   ```yaml
   loki_mode: cluster
   loki_replication_factor: 3
   loki_object_store: s3
   loki_s3_bucket: loki
   loki_s3_endpoint: 10.0.0.210:8333    # host:port, no scheme
   loki_s3_insecure: true               # plain HTTP to SeaweedFS
   loki_s3_access_key: "{{ vault_loki_s3_access_key }}"
   loki_s3_secret_key: "{{ vault_loki_s3_secret_key }}"
   auxiliary_firewall_sources: [192.168.169.0/24]
   ```

4. **Deploy:** `ansible-playbook playbooks/loki.yml`
5. **Verify:** every server lists the others as `ACTIVE`:

   ```bash
   curl -s http://192.168.169.161:3100/ring | grep -c ACTIVE
   curl -s http://192.168.169.161:3100/memberlist
   ```

6. **Point Fluent Bit and Grafana at the load balancer:**
   `fluent_bit_loki_host` and a Grafana data source with that URL.

### Moving from Single Node to Cluster

A filesystem-backed server's chunks cannot be shared. Start the cluster on
S3 (a new deployment, or switch the single server to S3 first) and let old
logs age out of the single server.

## Configuration

### Variables

| Variable | Default | Description |
|---|---|---|
| `loki_mode` | `single` | `single` (exactly 1 host) or `cluster` (3+ hosts, S3 required) |
| `loki_group` | `loki` | Inventory group forming this deployment |
| `loki_image` | `docker.io/grafana/loki` | Image repository |
| `loki_version` | `"3.7.11"` | Image tag |
| `loki_container_name` | `loki` | Container name |
| `loki_http_port` | `3100` | HTTP port (push, query, health) |
| `loki_grpc_port` | `9095` | gRPC port between servers |
| `loki_memberlist_port` | `7946` | Memberlist gossip (TCP and UDP), cluster mode |
| `loki_replication_factor` | `3` | Cluster mode: servers each log line is written to |
| `loki_retention_period` | `744h` | How long logs are kept; `0s` keeps them forever |
| `loki_object_store` | `filesystem` | `filesystem` (single mode) or `s3` |
| `loki_s3_bucket` | `""` | Bucket name |
| `loki_s3_endpoint` | `""` | `host:port` of an S3-compatible service; empty for AWS |
| `loki_s3_region` | `us-east-1` | Region |
| `loki_s3_insecure` | `false` | Plain HTTP to the endpoint |
| `loki_s3_access_key` | `""` | Access key |
| `loki_s3_secret_key` | `""` | Secret key |
| `loki_settings` | `{}` | Extra configuration, deep-merged over the generated file |

### Behavior

- **Configuration.** The role renders `loki.yaml` from a template (TSDB
  index, schema v13, retention through the compactor, usage reporting off),
  merges `loki_settings` over it and writes
  `/opt/auxiliary/loki/config/loki.yaml` (mode `0600`, it holds the S3
  keys). A change restarts the servers one at a time.
- **Ring.** Single mode uses an in-memory ring; cluster mode joins every
  server through memberlist, each advertising its own address.
- **Data** lives in `/opt/auxiliary/loki/data` (owner 10001, the image's
  `loki` user): WAL, index cache, and chunks in filesystem mode.
- **Verification** waits for `/ready`.

## Operational Notes

- **No authentication** (`auth_enabled: false`, single tenant). Anyone who
  reaches port 3100 can push and read logs; set `auxiliary_firewall_sources`
  or put an authenticating proxy in front.
- The storage type in `schema_config` must not change for existing data. To
  move to S3 later, add a new `schema_config` entry starting at a future
  date through `loki_settings`.
- Retention needs the compactor; it is enabled, with deletes stored in the
  same object store.
