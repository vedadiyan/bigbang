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

## Advanced Setup

Settings go in `inventory/group_vars/rke2_servers.yml`; passwords and keys
in the vault file. The play runs on the first RKE2 server.

### Single-Node Deployment

Everything with one replica, for a one-node cluster or a lab. No data is
replicated: losing the node's disk loses the data.

1. **Settings:**

   ```yaml
   seaweed_fs_storage_class: longhorn       # longhorn_replica_count: 1 on one node
   seaweed_fs_master_replicas: 1
   seaweed_fs_volume_replicas: 1
   seaweed_fs_volume_size: 50Gi
   seaweed_fs_master_default_replication: "000"   # one copy
   seaweed_fs_filer_replicas: 1                   # embedded LevelDB
   seaweed_fs_s3_replicas: 1
   seaweed_fs_mq_broker_replicas: 1
   seaweed_fs_admin_password: "{{ vault_seaweed_fs_admin_password }}"
   seaweed_fs_s3_config:
     identities:
       - name: admin
         credentials:
           - accessKey: "{{ vault_seaweed_s3_access_key }}"
             secretKey: "{{ vault_seaweed_s3_secret_key }}"
         actions: [Admin, Read, Write, List, Tagging]
   ```

2. **Deploy:** `ansible-playbook playbooks/seaweedfs.yml --ask-vault-pass`.
3. **Verify:**

   ```bash
   kubectl -n seaweedfs get pods            # every pod Running and Ready
   kubectl -n seaweedfs exec seaweed-fs-master-0 -- \
     sh -c 'echo "cluster.check" | weed shell -master=localhost:9333'
   ```

### Cluster Deployment

Highly available metadata (3 masters), replicated data, several filers
sharing a PostgreSQL store, and several S3 gateways.

**Plan.**
- At least 3 nodes, so the 3 masters and 3+ volume servers can be on
  different nodes.
- Data replication with `seaweed_fs_master_default_replication`: `"001"`
  keeps two copies on different volume servers (all servers share one
  rack label), so needs at least 2 volume servers; `"002"` keeps three.
- If the StorageClass already replicates (Longhorn with 3 replicas),
  SeaweedFS replication multiplies it. Use Longhorn with
  `longhorn_replica_count: 1` for volume servers, or SeaweedFS replication
  `"000"`, not both at full strength.
- Several filers need a shared metadata store. Use the off-cluster
  PostgreSQL from [`auxiliary/databases/relational/postgres`](../../../auxiliary/databases/relational/postgres/README.md).

1. **Filer database** on the PostgreSQL primary (it must allow the RKE2
   node network in `postgres_allowed_cidrs`):

   ```bash
   podman exec -i postgres psql -U postgres <<'SQL'
   CREATE ROLE seaweedfs LOGIN PASSWORD '<password>';
   CREATE DATABASE seaweedfs OWNER seaweedfs;
   SQL
   ```

2. **Settings:**

   ```yaml
   seaweed_fs_storage_class: longhorn
   seaweed_fs_master_replicas: 3
   seaweed_fs_master_default_replication: "001"
   seaweed_fs_volume_replicas: 4
   seaweed_fs_volume_size: 200Gi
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
   seaweed_fs_s3_replicas: 3
   seaweed_fs_s3_service_type: LoadBalancer      # through MetalLB
   seaweed_fs_mq_broker_replicas: 2
   seaweed_fs_worker_replicas: 2
   seaweed_fs_admin_password: "{{ vault_seaweed_fs_admin_password }}"
   seaweed_fs_s3_config:
     identities:
       - name: admin
         credentials:
           - accessKey: "{{ vault_seaweed_s3_access_key }}"
             secretKey: "{{ vault_seaweed_s3_secret_key }}"
         actions: [Admin, Read, Write, List, Tagging]
   ```

3. **Deploy:** `ansible-playbook playbooks/seaweedfs.yml --ask-vault-pass`.
4. **Verify:** three masters with one leader, every volume server
   registered, and no under-replicated volumes:

   ```bash
   kubectl -n seaweedfs get pods -o wide        # spread over the nodes
   kubectl -n seaweedfs exec seaweed-fs-master-0 -- \
     sh -c 'echo "cluster.raft.ps" | weed shell -master=localhost:9333'
   kubectl -n seaweedfs exec seaweed-fs-master-0 -- \
     sh -c 'echo "volume.list" | weed shell -master=localhost:9333' | head -30
   kubectl -n seaweedfs exec seaweed-fs-master-0 -- \
     sh -c 'echo "volume.fix.replication -n" | weed shell -master=localhost:9333'
   ```

   `volume.fix.replication -n` only reports; an empty report means every
   volume has its copies.

### Moving from Single Node to Cluster

- **Masters:** going from 1 to 3 changes the Raft peer set. Plan the
  cluster layout before storing data, or migrate with `weed filer.sync`
  or S3 copy tools into a new deployment.
- **Volume servers:** raising `seaweed_fs_volume_replicas` adds servers at
  any time; then run `lock`, `volume.balance -force`, `unlock` in
  `weed shell` to spread existing volumes.
- **Filers:** moving from LevelDB to a shared store needs a metadata copy
  (`weed filer.meta.backup` / `fs.meta.save` and `fs.meta.load`).
- **Replication:** a new default applies to new volumes only. Existing
  volumes are changed with `volume.configure.replication` and copied with
  `volume.fix.replication` (both after `lock` in `weed shell`).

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
