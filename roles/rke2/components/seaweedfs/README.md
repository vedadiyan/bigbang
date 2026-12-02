# rke2/components/seaweedfs

Deploys SeaweedFS on the RKE2 cluster, one Ansible role per component.

## Overview

[SeaweedFS](https://github.com/seaweedfs/seaweedfs) is a distributed storage
system for blobs, objects, files and streams. It stores data in volumes
spread across volume servers, tracks them with a small set of master
servers, and layers a file system (the filer) on top, which then powers S3,
WebDAV, FUSE mounts and a message queue.

## Purpose

Cluster storage for this platform: an S3-compatible object store (for
example as Quay's storage backend), shared file storage mounted on every
node, WebDAV access, and a lightweight message queue.

## References

- Project: https://github.com/seaweedfs/seaweedfs
- Wiki (documentation): https://github.com/seaweedfs/seaweedfs/wiki
- Components overview: https://github.com/seaweedfs/seaweedfs/wiki/Components
- Production setup: https://github.com/seaweedfs/seaweedfs/wiki/Production-Setup
- Kubernetes notes: https://github.com/seaweedfs/seaweedfs/wiki/Deployment-to-Kubernetes-and-Minikube

## Components

| Role | Kubernetes object | What it does |
|---|---|---|
| [`common`](common/README.md) | Namespace | Shared settings, namespace |
| [`master`](master/README.md) | StatefulSet (3) | Cluster metadata, volume placement, raft leader election |
| [`volume`](volume/README.md) | StatefulSet (3) | Stores the actual data |
| [`filer`](filer/README.md) | StatefulSet (1) | Directories and file names on top of volumes |
| [`s3`](s3/README.md) | Deployment (2) | S3-compatible API |
| [`webdav`](webdav/README.md) | Deployment (1) | WebDAV API |
| [`mq-broker`](mq-broker/README.md) | StatefulSet (2) | Message queue brokers (SeaweedMQ) |
| [`mq-agent`](mq-agent/README.md) | Deployment (1) | Simplified gRPC client endpoint for the MQ |
| [`admin`](admin/README.md) | StatefulSet (1) | Web admin UI and maintenance scheduler |
| [`worker`](worker/README.md) | Deployment (1) | Runs maintenance jobs (EC encoding, vacuum, balance) |
| [`mount`](mount/README.md) | DaemonSet | FUSE-mounts the filer at `/mnt/seaweedfs` on every node |

```
          clients (S3 / WebDAV / FUSE / MQ)
                       │
   s3 ── webdav ── mount ── mq-agent ── mq-broker
                       │                   │
                     filer ◄───────────────┘
                       │
        master (raft x3) ◄── admin ◄── worker
                       │
                 volume servers
```

## Quick Start

Minimal variables (put the password in ansible-vault):

```yaml
seaweed_fs_storage_class: longhorn          # or "" for the default (Longhorn, when installed)
seaweed_fs_admin_password: "<openssl rand -hex 24>"
```

```bash
ansible-playbook playbooks/seaweedfs.yml --ask-vault-pass
kubectl -n seaweedfs get pods
```

Try S3 from inside the cluster:

```bash
kubectl -n seaweedfs run awscli --rm -it --image=amazon/aws-cli --restart=Never -- \
  --endpoint-url http://seaweed-fs-s3-service:8333 s3 mb s3://test
```

Open the admin UI:

```bash
kubectl -n seaweedfs port-forward svc/seaweed-fs-admin-service 12535
# http://localhost:12535  (user: admin, password: seaweed_fs_admin_password)
```

## Configuration

### Selective Deployment

`playbooks/seaweedfs.yml` lists the roles in dependency order. Remove the
ones you don't need. `master`, `volume` and `filer` are always required,
and `worker` needs `admin`.

### Design

- Every component role depends on [`common`](common/README.md) (through
  `meta/main.yml`), which holds the shared settings and the names and ports
  components use to find each other.
- Each role renders one multi-document template and applies it with
  `kubernetes.core.k8s` (`apply: true`), then waits for it to be ready
  (`seaweed_fs_wait`).
- Defaults are plain literals: no variable refers to another variable.
  Derived values (gRPC ports, address lists, the storage-class fallback)
  are computed inside the templates, so everything renders in a single pass.
- gRPC ports are always the HTTP port + 10000. SeaweedFS clients derive
  them this way.
- Servers that register with the master (master, volume, filer, MQ broker)
  run as StatefulSets behind headless services, so each pod advertises a
  stable DNS name.

### Shared Configuration

See [`common`](common/README.md) for the namespace, image, version, storage
class and wait behaviour.

### Security Considerations

- Set `seaweed_fs_admin_password` (required).
- Configure S3 identities (`seaweed_fs_s3_config`). Without them, S3
  allows anonymous access.
- Services are `ClusterIP` by default. Expose them deliberately, for
  example with MetalLB (`*_service_type: LoadBalancer`).
- For mTLS between components, see
  https://github.com/seaweedfs/seaweedfs/wiki/Security-Configuration
