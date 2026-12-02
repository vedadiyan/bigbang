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
