# seaweedfs/worker

SeaweedFS maintenance workers.

## Overview

`weed worker` connects to the [admin](../admin/README.md) server over gRPC,
receives the maintenance jobs it schedules, and runs them.

## Purpose

Without workers, maintenance jobs are scheduled in the admin UI but never
run. Workers carry out:

- **Erasure coding**: converts warm volumes to EC shards, using less disk
  than full replicas.
- **Vacuum**: reclaims space from deleted files.
- **Balance**: spreads volumes (and EC shards) evenly across servers.

Split light and heavy work across worker groups if you like: deploy
this role twice with different `seaweed_fs_worker_name` and `job_type`.

## References

- Project: https://github.com/seaweedfs/seaweedfs
- Worker: https://github.com/seaweedfs/seaweedfs/wiki/Worker
- Scheduling: https://github.com/seaweedfs/seaweedfs/wiki/Plugin-Worker-Scheduling
- Erasure coding: https://github.com/seaweedfs/seaweedfs/wiki/Erasure-Coding-for-warm-storage

## Quick Start

Deploy after `admin`; no settings are required. Workers show up in the
admin UI.

## Advanced Setup

### Throughput

More workers, or more jobs per worker, finish maintenance faster:

```yaml
seaweed_fs_worker_replicas: 3
seaweed_fs_worker_max_execute: 2
seaweed_fs_worker_work_dir_size_limit: 50Gi     # scratch space for EC encoding
seaweed_fs_worker_resources:
  requests: {cpu: "1", memory: 2Gi}
  limits: {memory: 4Gi}
```

### Light Jobs Only

On small clusters, skip the heavy jobs (erasure-coding encode) that read
and rewrite whole volumes:

```yaml
seaweed_fs_worker_job_type: default
```

Watch running and finished jobs in the admin UI (*Maintenance*).

## Configuration

| Variable | Default | Description |
|---|---|---|
| `seaweed_fs_worker_name` | `seaweed-fs-worker` | Deployment name |
| `seaweed_fs_worker_replicas` | `1` | Number of workers |
| `seaweed_fs_worker_job_type` | `all` | `all`; `default` (light jobs: `vacuum`, `volume_balance`, `ec_balance`, `admin_script`); `heavy` (`erasure_coding`); or a comma-separated list of those names |
| `seaweed_fs_worker_max_execute` | `4` | Jobs run at the same time per worker |
| `seaweed_fs_worker_work_dir_size_limit` | `""` | Size limit for the scratch `emptyDir`; `""` = none |
| `seaweed_fs_worker_extra_args` | `[]` | Extra `weed worker` flags |
| `seaweed_fs_worker_resources` | `{}` | Container resources |

### Operational Notes

- Workers connect to `<admin service>:12535`, and the gRPC connection goes
  to port 22535 (HTTP port + 10000).
- Erasure coding copies whole volumes into `/work`, so give workers enough
  node disk, or set a size limit sized to `volumeSizeLimitMB` x
  `max_execute`.
