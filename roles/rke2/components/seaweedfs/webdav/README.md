# seaweedfs/webdav

WebDAV gateway for SeaweedFS.

## Overview

A gateway that serves a filer directory over WebDAV (HTTP-based file
access).

## Purpose

Mounting SeaweedFS as a network drive from macOS Finder, Windows Explorer,
Linux file managers or `rclone`, without FUSE on the client.

## References

- Project: https://github.com/seaweedfs/seaweedfs
- WebDAV: https://github.com/seaweedfs/seaweedfs/wiki/WebDAV

## Quick Start

```bash
kubectl -n seaweedfs port-forward svc/seaweed-fs-webdav-service 7333
# connect a WebDAV client to http://localhost:7333/
curl -T README.md http://localhost:7333/README.md
```

## Advanced Setup

### Exposing a Directory to Clients

```yaml
seaweed_fs_webdav_filer_path: /shared
seaweed_fs_webdav_service_type: LoadBalancer
seaweed_fs_webdav_service_annotations:
  metallb.io/loadBalancerIPs: 192.168.169.211
```

The WebDAV gateway has no authentication of its own. Expose it only on a
trusted network, or behind a proxy that authenticates.

Mount it from a Linux client:

```bash
dnf install -y davfs2
mount -t davfs http://192.168.169.211:7333/ /mnt/dav
```

### Several Gateways

`seaweed_fs_webdav_replicas: 2` runs two gateways behind the Service. WebDAV
locks are held per gateway, so clients that rely on locking should stick to
one gateway (`sessionAffinity: ClientIP` through a Service patch).

## Configuration

| Variable | Default | Description |
|---|---|---|
| `seaweed_fs_webdav_name` | `seaweed-fs-webdav` | Deployment name |
| `seaweed_fs_webdav_service_name` | `seaweed-fs-webdav-service` | Service name |
| `seaweed_fs_webdav_replicas` | `1` | Gateway pods |
| `seaweed_fs_webdav_port` | `7333` | WebDAV port |
| `seaweed_fs_webdav_service_type` | `ClusterIP` | Service type |
| `seaweed_fs_webdav_service_annotations` | `{}` | Service annotations |
| `seaweed_fs_webdav_filer_path` | `/` | Filer directory to expose |
| `seaweed_fs_webdav_extra_args` | `[]` | Extra `weed webdav` flags (e.g. `-collection`, `-replication`) |
| `seaweed_fs_webdav_resources` | `{}` | Container resources |

### Operational Notes

- WebDAV here has **no authentication**. Keep the service `ClusterIP`, or
  put an authenticating proxy in front before exposing it.
- Chunk cache lives in an `emptyDir` at `/cache`.
- For TLS, pass `-cert.file` and `-key.file` in extra args with a mounted
  Secret, or terminate TLS at an ingress.
