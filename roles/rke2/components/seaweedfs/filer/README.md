# seaweedfs/filer

The SeaweedFS filer: directories and file names on top of volume storage.

## Overview

The filer keeps file metadata (paths, attributes, chunk lists) in a
metadata store and the contents on volume servers. It serves an HTTP file
API and a gRPC API.

## Purpose

S3, WebDAV, the FUSE mount and the MQ brokers all work through the filer.
Without it, SeaweedFS is a blob store addressed by file IDs only.

## References

- Project: https://github.com/seaweedfs/seaweedfs
- Filer setup: https://github.com/seaweedfs/seaweedfs/wiki/Filer-Setup
- Filer stores (PostgreSQL, Redis, …): https://github.com/seaweedfs/seaweedfs/wiki/Filer-Stores
- Filer HTTP API: https://github.com/seaweedfs/seaweedfs/wiki/Filer-Server-API

## Quick Start

The defaults use an embedded LevelDB store on the filer's PVC:

```bash
kubectl -n seaweedfs port-forward svc/seaweed-fs-filer-service 8888
curl -F file=@README.md http://localhost:8888/docs/
curl http://localhost:8888/docs/?pretty=y
```

## Advanced Setup

### Single Filer (Embedded LevelDB)

The default. Metadata lives on the filer's PVC; back it up with the PVC.

```yaml
seaweed_fs_filer_replicas: 1
seaweed_fs_filer_volume_size: 20Gi
```

### Several Filers (Shared Store)

Each filer with LevelDB would keep its own metadata, so more than one
filer needs a shared store. Using the off-cluster
[`auxiliary/databases/relational/postgres`](../../../../auxiliary/databases/relational/postgres/README.md):

1. Create the database on the PostgreSQL primary, and make sure
   `postgres_allowed_cidrs` includes the RKE2 node network:

   ```bash
   podman exec -i postgres psql -U postgres <<'SQL'
   CREATE ROLE seaweedfs LOGIN PASSWORD '<password>';
   CREATE DATABASE seaweedfs OWNER seaweedfs;
   SQL
   ```

2. Settings:

   ```yaml
   seaweed_fs_filer_replicas: 2
   seaweed_fs_filer_toml: |
     [postgres2]
     enabled = true
     hostname = "10.10.0.51"
     port = 5432
     username = "seaweedfs"
     password = "{{ vault_seaweed_filer_db_password }}"
     database = "seaweedfs"
     sslmode = "disable"
   ```

3. Run the playbook and check that both filers list the same tree:

   ```bash
   kubectl -n seaweedfs exec seaweed-fs-filer-0 -- wget -qO- 'http://localhost:8888/?pretty=y'
   kubectl -n seaweedfs exec seaweed-fs-filer-1 -- wget -qO- 'http://localhost:8888/?pretty=y'
   ```

With a PostgreSQL cluster, point `hostname` at the primary and update it
after a failover.

## Configuration

Name, service names and port are in [`common`](../common/README.md).

| Variable | Default | Description |
|---|---|---|
| `seaweed_fs_filer_replicas` | `1` | Number of filers |
| `seaweed_fs_filer_volume_size` | `10Gi` | PVC for the embedded store |
| `seaweed_fs_filer_storage_class` | `""` | `""` inherits `seaweed_fs_storage_class` |
| `seaweed_fs_filer_service_type` | `ClusterIP` | Client-facing Service type |
| `seaweed_fs_filer_service_annotations` | `{}` | e.g. MetalLB annotations |
| `seaweed_fs_filer_toml` | `""` | Contents of `filer.toml`. Empty = embedded LevelDB |
| `seaweed_fs_filer_extra_args` | `[]` | Extra `weed filer` flags |
| `seaweed_fs_filer_resources` | `{}` | Container resources |

### External Metadata Store

For several filers, or for easier backups, use a shared database:

```yaml
seaweed_fs_filer_replicas: 2
seaweed_fs_filer_toml: |
  [postgres2]
  enabled = true
  hostname = "postgres.db.svc"
  port = 5432
  username = "seaweedfs"
  password = "CHANGE_ME"
  database = "seaweedfs"
  sslmode = "disable"
```

The TOML is stored in a Secret (it usually contains credentials) and
mounted at `/etc/seaweedfs/filer.toml`. The filer reads it only at startup,
so the role restarts the filer when only the TOML changes.

### Kubernetes Resources

- Headless Service (per-pod DNS for registration with the master) and a
  client Service (`seaweed-fs-filer-service`).
- StatefulSet with readiness on `/healthz`.
- Secret `seaweed-fs-filer-config`, only when `seaweed_fs_filer_toml` is set.
