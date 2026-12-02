# rke2/components/longhorn

Installs Longhorn distributed block storage on the RKE2 cluster and makes
it the default StorageClass.

## Overview

[Longhorn](https://longhorn.io) is a cloud-native distributed block
storage system for Kubernetes (a CNCF incubating project). It turns the
local disks of the cluster nodes into replicated volumes: each volume is
synchronously replicated across several nodes, so it survives the loss of
a node. Features include snapshots, backups to S3 or NFS, volume
expansion, encryption and ReadWriteMany volumes over NFS.

## Purpose

RKE2 ships without a storage provisioner, so PersistentVolumeClaims stay
`Pending`. Longhorn provides the `longhorn` StorageClass that the
stateful components of this platform use: SeaweedFS, NATS JetStream,
Prometheus, Alertmanager and Grafana. Install it before them.

## References

- Project: https://github.com/longhorn/longhorn
- Documentation: https://longhorn.io/docs/1.13.0/
- Installation requirements: https://longhorn.io/docs/1.13.0/deploy/install/
- Helm chart: https://github.com/longhorn/longhorn/tree/master/chart
- Backups: https://longhorn.io/docs/1.13.0/snapshots-and-backups/backup-and-restore/
- Uninstalling: https://longhorn.io/docs/1.13.0/deploy/uninstall/
- RKE2 Helm integration (HelmChart resources): https://docs.rke2.io/add-ons/helm

## Quick Start

```bash
ansible-playbook playbooks/longhorn.yml
kubectl -n longhorn-system get pods
kubectl get storageclass
```

Point the other components at it, e.g. in `inventory/group_vars/rke2_servers.yml`:

```yaml
seaweed_fs_storage_class: longhorn
nats_storage_class: longhorn
prometheus_storage_class: longhorn
```

(With `longhorn_default_storage_class: true`, leaving them empty also uses
Longhorn.)

Open the UI:

```bash
kubectl -n longhorn-system port-forward svc/longhorn-frontend 8080:80
# http://localhost:8080
```

## Configuration

### Variables

| Variable | Default | Description |
|---|---|---|
| `longhorn_chart_version` | `1.13.0` | Longhorn chart and release version |
| `longhorn_chart_repo` | `https://charts.longhorn.io` | Helm repository |
| `longhorn_kubeconfig` | `/etc/rancher/rke2/rke2.yaml` | Kubeconfig on the target |
| `longhorn_default_storage_class` | `true` | Make `longhorn` the cluster's default StorageClass |
| `longhorn_replica_count` | `3` | Replicas per volume (StorageClass). Must not exceed the node count |
| `longhorn_reclaim_policy` | `Delete` | `Retain` keeps the volume when its PVC is deleted |
| `longhorn_fs_type` | `ext4` | Filesystem for new volumes (`ext4` or `xfs`) |
| `longhorn_data_path` | `/var/lib/longhorn/` | Directory for replica data on every node |
| `longhorn_minimal_available_percentage` | `25` | Free space each disk keeps before it stops taking replicas |
| `longhorn_backup_target` | `""` | `s3://bucket@region/` or `nfs://server:/export`; `""` = none |
| `longhorn_backup_target_secret` | `""` | Secret in `longhorn-system` with S3 credentials |
| `longhorn_hostname` | `""` | UI Ingress host through Traefik; `""` = none |
| `longhorn_ingress_class` | `traefik` | IngressClass for the UI |
| `longhorn_packages` | `iscsi-initiator-utils`, `nfs-utils`, `cryptsetup`, `device-mapper` | Host packages |
| `longhorn_kernel_modules` | `iscsi_tcp`, `dm_crypt` | Kernel modules loaded now and at boot |
| `longhorn_multipath_blacklist` | `false` | Blacklist `sd*` devices for multipathd (see Operational Notes) |
| `longhorn_values_extra` | `{}` | Extra chart values, deep-merged over the generated ones |
| `longhorn_wait_timeout` | `900` | Seconds for the Helm install and each readiness check |

The namespace is always `longhorn-system`.

### Behavior

`playbooks/longhorn.yml` runs two plays:

1. **Every RKE2 node** (`tasks/prerequisites.yml`), following Longhorn's
   installation requirements:
   - Installs the iSCSI initiator, NFSv4 client, cryptsetup and
     device-mapper.
   - Makes sure the node has a unique iSCSI initiator name.
   - Loads `iscsi_tcp` and `dm_crypt` now and at boot.
   - Enables and starts `iscsid`.
   - Optionally blacklists `sd*` devices for multipathd.
2. **First server** (`tasks/main.yml`):
   - Checks that the replica count fits the number of RKE2 nodes in the
     inventory.
   - Applies a `HelmChart` in `kube-system` for RKE2's helm-controller, with
     `failurePolicy: abort`. A failed upgrade is left for inspection instead
     of the default uninstall and reinstall, which would detach every
     volume.
   - Waits for the `longhorn-manager` and `longhorn-csi-plugin` DaemonSets
     on every node, and for the `longhorn` StorageClass.

### Examples

Data on a dedicated disk, two replicas, nightly backups to the SeaweedFS
S3 gateway:

```yaml
longhorn_data_path: /mnt/data/longhorn/
longhorn_replica_count: 2
longhorn_backup_target: s3://longhorn-backups@us-east-1/
longhorn_backup_target_secret: longhorn-s3
longhorn_values_extra:
  defaultSettings:
    replicaSoftAntiAffinity: false
```

The Secret (in `longhorn-system`) holds `AWS_ACCESS_KEY_ID`,
`AWS_SECRET_ACCESS_KEY` and, for a non-AWS endpoint, `AWS_ENDPOINTS`.

### Operational Notes

- **Replicas and nodes**: each replica of a volume must sit on a different
  node, so a 3-replica volume needs 3 nodes with Longhorn disks. On a
  single-node test cluster set `longhorn_replica_count: 1`.
- **Disks**: put `longhorn_data_path` on a dedicated XFS or ext4
  filesystem. Filling the OS disk takes the node down with it.
- **multipathd**: if it runs on the nodes, it can claim Longhorn's iSCSI
  devices and make volumes fail to mount. `longhorn_multipath_blacklist`
  blacklists every `sd*` device for multipath. Don't use it on hosts that
  rely on multipath for SAN storage; blacklist Longhorn's devices
  specifically there.
- **open-iscsi**: Longhorn's docs warn against open-iscsi 2.1.12.
  RHEL-family `iscsi-initiator-utils` uses its own version numbering, so
  check your distribution's advisories when upgrading it.
- **UI**: no authentication, and it can delete volumes. Keep
  `longhorn_hostname` empty unless an authenticating proxy is in front.
- **Upgrades**: change `longhorn_chart_version` one minor version at a
  time, as Longhorn requires. Read the release notes first.
- **Uninstalling**: Longhorn refuses to uninstall unless the
  `deleting-confirmation-flag` setting is `true`. This protects against
  removing the HelmChart by accident, which would delete all volumes.
- **Verify a node**: Longhorn's `longhornctl check preflight` checks the
  same requirements this role installs.
