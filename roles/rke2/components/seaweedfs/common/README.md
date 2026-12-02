# seaweedfs/common

Shared settings for every SeaweedFS component role, and the namespace they
run in.

## Overview

A dependency role: each component lists it in `meta/main.yml`, so its
defaults are visible to all of them and its single task (create the
namespace) runs once per play.

## Purpose

It keeps the cross-component settings in one place: image and version,
storage class, waiting behaviour, and the names, ports and replica counts
components use to reach each other.

## References

- SeaweedFS: https://github.com/seaweedfs/seaweedfs
- Ansible role dependencies: https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse_roles.html#using-role-dependencies

## Quick Start

Nothing to call directly; any component role pulls it in. Typical
overrides, in `inventory/group_vars/rke2_servers.yml`:

```yaml
seaweed_fs_storage_class: longhorn
seaweed_fs_version: "4.56"
```

## Configuration

| Variable | Default | Description |
|---|---|---|
| `seaweed_fs_namespace` | `seaweedfs` | Namespace for all components |
| `seaweed_fs_kubeconfig` | `/etc/rancher/rke2/rke2.yaml` | Kubeconfig on the target host |
| `seaweed_fs_image` | `chrislusf/seaweedfs` | Container image |
| `seaweed_fs_version` | `"4.56"` | Image tag |
| `seaweed_fs_image_pull_policy` | `IfNotPresent` | Pull policy |
| `seaweed_fs_storage_class` | `""` | StorageClass for all PVCs; `""` means the cluster default (Longhorn's `longhorn` when [rke2/components/longhorn](../../longhorn/README.md) is installed; RKE2 ships none) |
| `seaweed_fs_wait` | `true` | Wait for each component to become ready |
| `seaweed_fs_wait_timeout` | `600` | Seconds to wait |
| `seaweed_fs_master_name` | `seaweed-fs-master` | Master StatefulSet name |
| `seaweed_fs_master_service_name` | `seaweed-fs-master-service` | Master headless service |
| `seaweed_fs_master_port` | `9333` | Master HTTP port (gRPC +10000) |
| `seaweed_fs_master_replicas` | `3` | Masters; must be 1 or odd |
| `seaweed_fs_filer_name` | `seaweed-fs-filer` | Filer StatefulSet name |
| `seaweed_fs_filer_service_name` | `seaweed-fs-filer-service` | Filer client service |
| `seaweed_fs_filer_headless_service_name` | `seaweed-fs-filer-headless` | Filer per-pod DNS service |
| `seaweed_fs_filer_port` | `8888` | Filer HTTP port (gRPC +10000) |
| `seaweed_fs_admin_name` | `seaweed-fs-admin` | Admin StatefulSet name |
| `seaweed_fs_admin_service_name` | `seaweed-fs-admin-service` | Admin service |
| `seaweed_fs_admin_port` | `12535` | Admin HTTP port (worker gRPC +10000) |
| `seaweed_fs_mq_broker_name` | `seaweed-fs-mq-broker` | MQ broker StatefulSet name |
| `seaweed_fs_mq_broker_service_name` | `seaweed-fs-mq-broker-headless` | MQ broker per-pod DNS service |
| `seaweed_fs_mq_broker_port` | `17777` | MQ broker gRPC port |
| `seaweed_fs_mq_broker_replicas` | `2` | MQ brokers |

Each component's own role can set its storage class separately
(`seaweed_fs_<component>_storage_class`). Leave it empty to inherit
`seaweed_fs_storage_class`.
