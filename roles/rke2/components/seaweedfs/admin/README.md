# seaweedfs/admin

The SeaweedFS admin web UI and maintenance scheduler.

## Overview

`weed admin` is a web interface for the whole cluster: topology and
volumes, metrics, a file browser, and configuration of maintenance tasks. It also runs the gRPC endpoint that
maintenance [workers](../worker/README.md) connect to.

## Purpose

Day-to-day operation without `weed shell`, and scheduling of maintenance
(erasure coding, vacuum, balancing), which the workers then carry out.

## References

- Project: https://github.com/seaweedfs/seaweedfs
- Admin UI: https://github.com/seaweedfs/seaweedfs/wiki/Admin-UI
- OIDC login: https://github.com/seaweedfs/seaweedfs/wiki/Admin-UI-OIDC

## Quick Start

```yaml
seaweed_fs_admin_password: "<openssl rand -hex 24>"   # ansible-vault
```

```bash
kubectl -n seaweedfs port-forward svc/seaweed-fs-admin-service 12535
# http://localhost:12535
```

## Advanced Setup

### Exposing the UI

The admin UI has a login (`seaweed_fs_admin_user` and
`seaweed_fs_admin_password`) but no TLS. Expose it through MetalLB on a
trusted network only:

```yaml
seaweed_fs_admin_service_type: LoadBalancer
seaweed_fs_admin_service_annotations:
  metallb.io/loadBalancerIPs: 192.168.169.212
```

Behind a reverse proxy at a sub-path, add the prefix:

```yaml
seaweed_fs_admin_extra_args: ["-urlPrefix=/seaweedfs"]
```

### Changing the Password

Update `seaweed_fs_admin_password` in the vault file and run the playbook;
the pod restarts with the new password.

The admin server runs as a single replica; workers reconnect to it after a
restart.

## Configuration

Name, service name and port are in [`common`](../common/README.md).

| Variable | Default | Description |
|---|---|---|
| `seaweed_fs_admin_user` | `admin` | Login user |
| `seaweed_fs_admin_password` | `""` (required) | Login password |
| `seaweed_fs_admin_service_type` | `ClusterIP` | Service type |
| `seaweed_fs_admin_service_annotations` | `{}` | Service annotations |
| `seaweed_fs_admin_volume_size` | `1Gi` | PVC for admin state (`-dataDir`) |
| `seaweed_fs_admin_storage_class` | `""` | `""` inherits `seaweed_fs_storage_class` |
| `seaweed_fs_admin_extra_args` | `[]` | Extra `weed admin` flags (e.g. `-urlPrefix`) |
| `seaweed_fs_admin_resources` | `{}` | Container resources |

### Behavior

- Credentials go into Secret `seaweed-fs-admin-credentials` and reach the
  process as `WEED_ADMIN_USER` / `WEED_ADMIN_PASSWORD`, so the password
  isn't on the command line. Changing them restarts the pod.
- `weed admin` refuses to listen on a non-loopback address without a
  password, so the role stops early if the password is empty.
- `-ip=0.0.0.0` exposes both the UI (12535) and the worker gRPC port
  (22535) on the pod network. The pre-4.x legacy port is turned off.
- One replica only: its state lives in `-dataDir` on a PVC.
