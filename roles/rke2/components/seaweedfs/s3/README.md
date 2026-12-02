# seaweedfs/s3

S3-compatible API gateway for SeaweedFS.

## Overview

A stateless gateway that translates the Amazon S3 API into filer
operations. Buckets are directories under `/buckets` in the filer.

## Purpose

Any S3 client (AWS CLI, SDKs, restic, Quay, Velero, …) can use SeaweedFS
as object storage.

## References

- Project: https://github.com/seaweedfs/seaweedfs
- S3 API support: https://github.com/seaweedfs/seaweedfs/wiki/Amazon-S3-API
- Credentials and identities: https://github.com/seaweedfs/seaweedfs/wiki/S3-Credentials

## Quick Start

Define at least one identity (keys in ansible-vault):

```yaml
seaweed_fs_s3_config:
  identities:
    - name: admin
      credentials:
        - accessKey: "<access key>"
          secretKey: "<secret key>"
      actions: [Admin, Read, List, Tagging, Write]
```

```bash
kubectl -n seaweedfs port-forward svc/seaweed-fs-s3-service 8333
aws --endpoint-url http://localhost:8333 s3 mb s3://demo
aws --endpoint-url http://localhost:8333 s3 cp README.md s3://demo/
```

## Configuration

| Variable | Default | Description |
|---|---|---|
| `seaweed_fs_s3_name` | `seaweed-fs-s3` | Deployment name |
| `seaweed_fs_s3_service_name` | `seaweed-fs-s3-service` | Service name |
| `seaweed_fs_s3_replicas` | `2` | Gateway pods (stateless) |
| `seaweed_fs_s3_port` | `8333` | S3 port |
| `seaweed_fs_s3_service_type` | `ClusterIP` | Use `LoadBalancer` to expose through MetalLB |
| `seaweed_fs_s3_service_annotations` | `{}` | Service annotations |
| `seaweed_fs_s3_config` | `{}` | `s3.json` contents (identities, actions) |
| `seaweed_fs_s3_extra_args` | `[]` | Extra `weed s3` flags |
| `seaweed_fs_s3_resources` | `{}` | Container resources |

### Behavior

- With `seaweed_fs_s3_config` set: stores it as JSON in Secret
  `seaweed-fs-s3-config`, mounts it and passes `-config`. The gateway reads
  it only at startup, so the role restarts the pods when only the config
  changes.
- Deployment with readiness on `/healthz`, plus a Service.

### Operational Notes

- **Without identities, S3 allows anonymous access.** Set
  `seaweed_fs_s3_config` before exposing the service.
- Path-style URLs work out of the box. Virtual-host style needs
  `-domainName` in `seaweed_fs_s3_extra_args` and matching DNS.
