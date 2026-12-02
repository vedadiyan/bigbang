# seaweedfs/master

SeaweedFS master servers.

## Overview

Masters manage the cluster topology: which volume servers exist, which
volumes live where, and where new writes go. Several masters use Raft to
elect a leader; the others forward to it.

## Purpose

Every other component talks to the masters first: volume servers send
heartbeats to them, and the filer, admin and MQ brokers discover the
cluster through them. Losing a majority of masters stops new writes.

## References

- Project: https://github.com/seaweedfs/seaweedfs
- Master server API: https://github.com/seaweedfs/seaweedfs/wiki/Master-Server-API
- Replication settings: https://github.com/seaweedfs/seaweedfs/wiki/Replication
- Production setup: https://github.com/seaweedfs/seaweedfs/wiki/Production-Setup

## Quick Start

```yaml
- hosts: rke2_servers[0]
  become: true
  roles:
    - rke2/components/seaweedfs/master
```

```bash
kubectl -n seaweedfs exec seaweed-fs-master-0 -- wget -qO- localhost:9333/cluster/status
```

## Advanced Setup

### Single Master

```yaml
seaweed_fs_master_replicas: 1
```

The whole deployment stops accepting writes while the master pod restarts.

### Three Masters (High Availability)

```yaml
seaweed_fs_master_replicas: 3          # 1, 3 or 5; must be odd
seaweed_fs_master_volume_size: 2Gi
```

The masters elect a leader with Raft and the cluster keeps working with
one master down. Verify:

```bash
kubectl -n seaweedfs exec seaweed-fs-master-0 -- \
  sh -c 'echo "cluster.raft.ps" | weed shell -master=localhost:9333'
```

Choose the count before storing data; changing it later changes the Raft
peer set (see the [overview](../README.md#moving-from-single-node-to-cluster)).

### Replication and Volume Size

```yaml
seaweed_fs_master_default_replication: "001"   # two copies, different servers
seaweed_fs_master_volume_size_limit_mb: 30000  # fewer, larger volumes
```

Replication `xyz`: `x` copies in other data centers, `y` in other racks,
`z` on other servers in the same rack. All volume servers in this
deployment share one data center and rack label, so only `z` applies.

## Configuration

Name, service, port and replica count are in [`common`](../common/README.md).

| Variable | Default | Description |
|---|---|---|
| `seaweed_fs_master_volume_size` | `2Gi` | PVC size for Raft and metadata state |
| `seaweed_fs_master_storage_class` | `""` | `""` inherits `seaweed_fs_storage_class` |
| `seaweed_fs_master_volume_size_limit_mb` | `1024` | Size at which a volume stops taking writes |
| `seaweed_fs_master_default_replication` | `"000"` | Default replica placement (`xyz` = other DC / other rack / same rack) |
| `seaweed_fs_master_telemetry` | `false` | Anonymous usage reporting to the SeaweedFS project |
| `seaweed_fs_master_extra_args` | `[]` | Extra `weed master` flags |
| `seaweed_fs_master_resources` | `{}` | Container resources |

### Kubernetes Resources

- Headless Service with `publishNotReadyAddresses`, so masters can find
  each other before they're ready.
- PodDisruptionBudget that keeps a Raft majority up.
- StatefulSet with `podManagementPolicy: Parallel`, pod anti-affinity
  across nodes, and readiness on `/readyz` (ready once a leader is known).

Each master advertises `-ip=<pod>.<service>.<namespace>`, and `-peers`
lists the same names. They must match exactly, because Raft uses them as
node IDs. With `seaweed_fs_master_replicas: 1` the role passes
`-peers=none` (single-master mode).

### Operational Notes

- Use 3 masters in production; 1 for tests. Even numbers are rejected.
- Changing the replica count of an existing cluster changes the Raft
  membership. Follow the SeaweedFS docs before doing that.
- With `defaultReplication: "000"` each file has a single copy. Use `001`
  or higher to survive the loss of a volume server.
