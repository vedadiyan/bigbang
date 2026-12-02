# seaweedfs/mount

FUSE-mounts the SeaweedFS filer on every selected node.

## Overview

A DaemonSet running `weed mount`. Each pod mounts the filer at a host path
(`/mnt/seaweedfs` by default) and propagates that mount back to the host.

## Purpose

It gives node processes and `hostPath` pods a POSIX-like shared file
system, without a CSI driver.

## References

- Project: https://github.com/seaweedfs/seaweedfs
- FUSE mount: https://github.com/seaweedfs/seaweedfs/wiki/FUSE-Mount
- Kubernetes mount propagation: https://kubernetes.io/docs/concepts/storage/volumes/#mount-propagation

## Quick Start

```bash
ansible-playbook playbooks/seaweedfs.yml --ask-vault-pass
# on any node
ls /mnt/seaweedfs
echo hello > /mnt/seaweedfs/hello.txt
```

Limit it to some nodes:

```yaml
seaweed_fs_mount_node_selector:
  storage-client: "true"
```

## Configuration

| Variable | Default | Description |
|---|---|---|
| `seaweed_fs_mount_name` | `seaweed-fs-mount` | DaemonSet name |
| `seaweed_fs_mount_path` | `/mnt/seaweedfs` | Mount point on the host |
| `seaweed_fs_mount_filer_path` | `/` | Filer directory to mount |
| `seaweed_fs_mount_cache_capacity_mb` | `1024` | Read cache per node (`emptyDir`) |
| `seaweed_fs_mount_node_selector` | `{}` | Nodes to run on |
| `seaweed_fs_mount_tolerations` | `[{operator: Exists}]` | Default tolerates all taints, so it runs on server nodes too |
| `seaweed_fs_mount_priority_class` | `""` | e.g. `system-node-critical` |
| `seaweed_fs_mount_extra_args` | `[]` | Extra `weed mount` flags |
| `seaweed_fs_mount_resources` | `{}` | Container resources |

### Behavior

- Runs **privileged and as root**: FUSE needs `/dev/fuse`, and
  `mountPropagation: Bidirectional` needs a privileged container. The image
  entrypoint is bypassed because it drops to an unprivileged user.
- Readiness checks `/proc/mounts` for the mount point.
- `preStop` lazily unmounts, so a restarting pod doesn't leave a stale
  mount on the host.

### Operational Notes

- Hosts need FUSE (`/dev/fuse`), which is present on RHEL by default.
- If a pod is killed abruptly, processes on the host may see
  `Transport endpoint is not connected` until the pod comes back. Run
  `umount -l /mnt/seaweedfs` on the host to clear it.
