# seaweedfs/volume

SeaweedFS volume servers: where the data is stored.

## Overview

A volume server stores files in large volume files (1 GiB by default) on
local disk, and serves reads and writes directly to clients after the
master tells them which server holds which volume.

## Purpose

All data written through S3, WebDAV, FUSE or the MQ ends up on these
servers. Capacity and throughput scale with the number of volume servers.

## References

- Project: https://github.com/seaweedfs/seaweedfs
- Volume server API: https://github.com/seaweedfs/seaweedfs/wiki/Volume-Server-API
- Volume management: https://github.com/seaweedfs/seaweedfs/wiki/Volume-Management
- Replication and rack awareness: https://github.com/seaweedfs/seaweedfs/wiki/Replication

## Quick Start

```yaml
seaweed_fs_volume_replicas: 3
seaweed_fs_volume_size: 100Gi
```

```bash
kubectl -n seaweedfs get pods -l app=seaweed-fs-volume
kubectl -n seaweedfs exec seaweed-fs-master-0 -- wget -qO- localhost:9333/dir/status
```

## Advanced Setup

### Sizing

Capacity is `seaweed_fs_volume_replicas × seaweed_fs_volume_size`, divided
by the number of copies (`seaweed_fs_master_default_replication`).

```yaml
seaweed_fs_volume_replicas: 4
seaweed_fs_volume_size: 500Gi
seaweed_fs_volume_min_free_space: "10"      # stop writing at 10% free
seaweed_fs_volume_index: leveldb            # many small files: index on disk, not in RAM
seaweed_fs_volume_resources:
  requests: {cpu: 500m, memory: 1Gi}
  limits: {memory: 4Gi}
```

### Single Server vs Several

- **One server** (`seaweed_fs_volume_replicas: 1`): only replication
  `"000"` works.
- **Several servers**: replication `"001"` needs 2, `"002"` needs 3.

### Adding Servers

Raise `seaweed_fs_volume_replicas` and run the playbook. New volumes go to
the new servers; to move existing ones:

```bash
kubectl -n seaweedfs exec seaweed-fs-master-0 -- \
  sh -c 'echo "lock; volume.balance -force; unlock" | weed shell -master=localhost:9333'
```

Reducing the count removes the highest-numbered pods; move their volumes
first with `volume.server.evacuate`.

## Configuration

| Variable | Default | Description |
|---|---|---|
| `seaweed_fs_volume_name` | `seaweed-fs-volume` | StatefulSet name |
| `seaweed_fs_volume_service_name` | `seaweed-fs-volume-headless` | Headless service (per-pod DNS) |
| `seaweed_fs_volume_replicas` | `3` | Number of volume servers |
| `seaweed_fs_volume_port` | `8080` | HTTP port (gRPC is +10000) |
| `seaweed_fs_volume_size` | `10Gi` | PVC size per server |
| `seaweed_fs_volume_storage_class` | `""` | `""` inherits `seaweed_fs_storage_class` |
| `seaweed_fs_volume_max` | `0` | Max volumes per server; `0` = free space divided by volume size |
| `seaweed_fs_volume_min_free_space` | `"5"` | Free-space floor: `<=100` is a percentage, otherwise e.g. `10GiB`. Below it the server turns read-only |
| `seaweed_fs_volume_data_center` | `dc1` | Data center label used for replica placement |
| `seaweed_fs_volume_rack` | `rack1` | Rack label used for replica placement |
| `seaweed_fs_volume_index` | `memory` | Needle index: `memory`, `leveldb`, `leveldbMedium`, `leveldbLarge` |
| `seaweed_fs_volume_extra_args` | `[]` | Extra `weed volume` flags |
| `seaweed_fs_volume_resources` | `{}` | Container resources |

### Kubernetes Resources

- Headless Service, so each pod advertises a stable
  `<pod>.<service>.<namespace>` address to the master.
- PodDisruptionBudget (`maxUnavailable: 1`).
- StatefulSet with one PVC per pod, pod anti-affinity across nodes, and
  readiness on `/healthz` (ready once it's heartbeating to the master).

### Operational Notes

- All pods share one rack label. For rack-aware replication (`010`),
  deploy several copies of this role with different names and racks, or
  pass `-rack` in `seaweed_fs_volume_extra_args`.
- `leveldb` indexes use far less memory than `memory` on servers with many
  small files.
