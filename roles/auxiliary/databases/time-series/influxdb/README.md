# auxiliary/databases/time-series/influxdb

Runs InfluxDB 3 in Podman: InfluxDB 3 Core on a single node, or InfluxDB 3
Enterprise as a multi-node cluster.

## Overview

[InfluxDB](https://www.influxdata.com) is a time series database. Version 3
is written in Rust on Apache Arrow, DataFusion and Parquet, and is queried
with SQL or InfluxQL. It comes in two editions:

- **InfluxDB 3 Core**: open source (MIT/Apache 2.0), **single node only**.
- **InfluxDB 3 Enterprise**: commercial; adds multi-node clusters with high
  availability, read replicas and compaction for long-range queries. It
  needs a licence (InfluxData offers trial and free "home" licences).

## Purpose

Metrics, events and sensor data for applications, on dedicated hosts.

## References

- Project: https://github.com/influxdata/influxdb
- Core documentation: https://docs.influxdata.com/influxdb3/core/
- Enterprise documentation: https://docs.influxdata.com/influxdb3/enterprise/
- Which edition: https://docs.influxdata.com/influxdb3/which-influxdb-3/
- Clustering (Enterprise): https://docs.influxdata.com/influxdb3/enterprise/admin/clustering/
- Configuration options: https://docs.influxdata.com/influxdb3/enterprise/reference/config-options/
- Preconfigured admin token: https://docs.influxdata.com/influxdb3/core/admin/tokens/admin/preconfigured/
- Image: https://hub.docker.com/_/influxdb (`<version>-core`, `<version>-enterprise`)

## Quick Start

In an ansible-vault file:

```yaml
influxdb_admin_token: "apiv3_<output of: openssl rand -base64 32 | tr -d '=+/'>"
```

```bash
ansible-playbook playbooks/influxdb.yml --ask-vault-pass
curl -s -H "Authorization: Bearer <token>" http://<host>:8181/health
```

Create a database and write a point:

```bash
curl -s -X POST "http://<host>:8181/api/v3/write_lp?db=sensors" \
  -H "Authorization: Bearer <token>" --data-binary 'temp,room=lab value=21.5'
curl -s "http://<host>:8181/api/v3/query_sql?db=sensors&q=SELECT+*+FROM+temp" \
  -H "Authorization: Bearer <token>"
```

## Advanced Setup

Settings go in `inventory/group_vars/influxdb.yml`; secrets in the vault
file.

### Single-Node Deployment (InfluxDB 3 Core)

1. **Inventory:** exactly one host in `[influxdb]`.
2. **Secrets:** `influxdb_admin_token` as in Quick Start.
3. **Settings:** local disk (default), or S3 for diskless storage:

   ```yaml
   influxdb_mode: single
   influxdb_object_store: file          # or s3 (set the influxdb_s3_* variables)
   ```

4. **Deploy:** `ansible-playbook playbooks/influxdb.yml --ask-vault-pass`
5. **Verify:**

   ```bash
   podman logs influxdb | tail -5
   curl -s -H "Authorization: Bearer <token>" http://127.0.0.1:8181/health
   ```

### Cluster Deployment (InfluxDB 3 Enterprise)

**Requirements.**
- An Enterprise licence file from InfluxData (commercial, trial or home).
- A shared S3-compatible bucket: cluster nodes keep no shared local state;
  they share data and the catalog through object storage. The SeaweedFS S3
  gateway works.
- Two or more hosts. Every node runs `ingest,query`; exactly one also runs
  `compact` (only one compactor per cluster).

1. **Inventory:**

   ```ini
   [influxdb]
   db-influx1 ansible_host=192.168.169.141
   db-influx2 ansible_host=192.168.169.142
   db-influx3 ansible_host=192.168.169.143
   ```

2. **Secrets** (vault):

   ```yaml
   influxdb_admin_token: "apiv3_..."
   influxdb_license_file_content: "{{ lookup('file', 'files/influxdb-license.jwt') }}"
   influxdb_s3_access_key: "..."
   influxdb_s3_secret_key: "..."
   ```

3. **Settings:**

   ```yaml
   influxdb_mode: cluster
   influxdb_cluster_id: prod-influxdb
   influxdb_object_store: s3
   influxdb_s3_bucket: influxdb
   influxdb_s3_endpoint: http://10.0.0.210:8333    # SeaweedFS S3 through MetalLB
   influxdb_s3_allow_http: true
   influxdb_compactor_host: db-influx1
   ```

4. **Deploy:** `ansible-playbook playbooks/influxdb.yml --ask-vault-pass`.
   The run refuses cluster mode without a licence or without S3.
5. **Verify:** each node answers `/health`; put a load balancer in front of
   the nodes for writes and queries.

   ```bash
   for h in 192.168.169.141 192.168.169.142 192.168.169.143; do
     curl -s -o /dev/null -w "$h %{http_code}\n" -H "Authorization: Bearer <token>" http://$h:8181/health
   done
   ```

### Moving from Single Node to Cluster

Core and Enterprise share the storage format. Move a Core server to S3
first (copy its data into the bucket, then switch `influxdb_object_store`),
then switch to cluster mode with a licence. Read InfluxData's upgrade guide
before doing this on real data.

## Configuration

### Variables

| Variable | Default | Description |
|---|---|---|
| `influxdb_mode` | `single` | `single` (Core, exactly 1 host) or `cluster` (Enterprise, 2+ hosts, licence and S3 required) |
| `influxdb_group` | `influxdb` | Inventory group forming this deployment |
| `influxdb_image` | `docker.io/library/influxdb` | Image repository |
| `influxdb_version` | `"3.12.3"` | Version; the tag is `<version>-core` or `<version>-enterprise` |
| `influxdb_container_name` | `influxdb` | Container name |
| `influxdb_port` | `8181` | HTTP API port |
| `influxdb_admin_token` | `""` (required) | Admin token created on first start: `apiv3_` + random characters |
| `influxdb_license_file_content` | `""` | Enterprise licence file contents (cluster mode) |
| `influxdb_cluster_id` | `bigbang-influxdb` | Enterprise cluster ID, shared by all nodes; must differ from node IDs |
| `influxdb_object_store` | `file` | `file` (local disk, single mode only) or `s3` |
| `influxdb_s3_bucket` | `""` | Bucket name (s3) |
| `influxdb_s3_endpoint` | `""` | S3-compatible endpoint URL; empty for AWS |
| `influxdb_s3_region` | `us-east-1` | Region |
| `influxdb_s3_allow_http` | `false` | Allow plain HTTP to the endpoint |
| `influxdb_s3_access_key` | `""` | S3 access key |
| `influxdb_s3_secret_key` | `""` | S3 secret key |
| `influxdb_compactor_host` | `""` | Cluster mode: the host that runs the compactor; empty is the first host |
| `influxdb_extra_args` | `[]` | Extra `influxdb3 serve` arguments |

### Behavior

- **Admin token.** Written to `/opt/databases/influxdb/secrets/admin-token.json`
  (mode `0600`, owner 1500 = `influxdb3` in the image) and passed with
  `--admin-token-file`; InfluxDB creates it only if no admin token exists.
- **Node ID** is the inventory name; with S3 it prefixes the node's paths in
  the bucket.
- **Secrets stay out of arguments.** S3 keys go in `AWS_ACCESS_KEY_ID` /
  `AWS_SECRET_ACCESS_KEY`; the licence and token are files. The image's
  entrypoint runs `envsubst` over arguments, so the role rejects `$` in them.
- **Telemetry** upload is turned off (`--disable-telemetry-upload`).
- **Verification:** waits for `/health` with the admin token.

## Operational Notes

- The licence file is read at start; after replacing it run
  `podman restart influxdb` on each node.
- Changing `influxdb_admin_token` later has no effect (a token already
  exists); manage tokens with `influxdb3 create token` / `delete token`.
- **Backups:** with S3, back up the bucket; with `file`, back up
  `/opt/databases/influxdb/data` while the server is stopped, or use S3.
- InfluxDB 3 Enterprise licence terms are InfluxData's; the role does not
  check what your licence allows.
