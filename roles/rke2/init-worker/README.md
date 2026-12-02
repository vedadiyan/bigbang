# rke2/init-worker

Installs RKE2 worker nodes (RKE2 *agents*) and joins them to an existing
cluster.

## Overview

An RKE2 agent runs the kubelet, containerd, kube-proxy and the CNI, but no
control-plane components (no etcd, API server, scheduler or controller
manager). It registers with a server through the supervisor port (9345)
using the cluster token.

## Purpose

Worker nodes add capacity for application workloads without adding
control-plane load. They keep etcd small (1 or 3 servers) while the
cluster grows.

## References

- Project: https://github.com/rancher/rke2
- Documentation: https://docs.rke2.io
- Agent (worker) installation: https://docs.rke2.io/install/quickstart#linux-agent-worker-node-installation
- Agent configuration options: https://docs.rke2.io/reference/linux_agent_config
- Shared settings and prerequisites: [`rke2/common`](../common/README.md)

## Quick Start

Inventory:

```ini
[rke2_servers]
rke01 ansible_host=10.0.0.11 rke2_seed_server=true

[rke2_workers]
wrk01 ansible_host=10.0.0.21
wrk02 ansible_host=10.0.0.22

[rke2:children]
rke2_servers
rke2_workers
```

Shared variables (`inventory/group_vars/rke2.yml`, token in ansible-vault):

```yaml
rke2_domain: rke.example.com
rke2_token: "<same token as the servers>"
```

```bash
ansible-playbook playbooks/rke2.yml --ask-vault-pass
kubectl get nodes      # on a server
```

To add workers later, add them to `[rke2_workers]` and run:

```bash
ansible-playbook playbooks/rke2.yml --limit rke2_workers --ask-vault-pass
```

## Advanced Setup

### Adding Workers to a Running Cluster

1. Add the hosts to `[rke2_workers]`.
2. Prepare and join only the new hosts:

   ```bash
   ansible-playbook playbooks/rke2.yml --limit wrk03,wrk04 --ask-vault-pass
   ```

   `--limit` must include only the new workers. The play still reads the
   first server from the inventory to confirm the nodes are `Ready`; if
   that check cannot reach the server, set `rke2_worker_server_group: ""`.

### Dedicated Worker Pools

Group workers by role in the inventory and give each group labels and
taints. These apply when the node first registers.

```ini
[rke2_workers]
wrk01 ansible_host=10.0.0.21
wrk02 ansible_host=10.0.0.22
gpu01 ansible_host=10.0.0.31

[gpu_workers]
gpu01
```

```yaml
# inventory/group_vars/gpu_workers.yml
rke2_worker_node_labels:
  - node-role.kubernetes.io/gpu=true
rke2_worker_node_taints:
  - nvidia.com/gpu=true:NoSchedule
```

Pods for that pool need a matching `nodeSelector` and toleration.

### Custom Agent Settings

Anything RKE2's agent accepts can go in `rke2_worker_config_extra`, for
example kubelet reservations on large nodes:

```yaml
rke2_worker_config_extra:
  kubelet-arg:
    - system-reserved=cpu=500m,memory=1Gi
    - kube-reserved=cpu=500m,memory=1Gi
    - max-pods=200
```

See https://docs.rke2.io/reference/linux_agent_config for every option.

## Configuration

Version, token, registration address and host prerequisites are shared with
the servers and documented in [`rke2/common`](../common/README.md).

### Variables

| Variable | Default | Description |
|---|---|---|
| `rke2_worker_node_name` | `""` | Kubernetes node name. Empty = the host's hostname |
| `rke2_worker_node_labels` | `[]` | Labels applied at registration, e.g. `["storage=fast"]` |
| `rke2_worker_node_taints` | `[]` | Taints applied at registration, e.g. `["dedicated=gpu:NoSchedule"]` |
| `rke2_worker_config_extra` | `{}` | Extra keys for the agent's `/etc/rancher/rke2/config.yaml`. These replace generated keys with the same name |
| `rke2_worker_server_group` | `rke2_servers` | Inventory group whose first host is used to confirm the node is Ready. Empty = skip |

### Behavior

1. **Prerequisites** (from `rke2/common`): NetworkManager rule, firewalld
   and nm-cloud-setup turned off, config directory.
2. **Install**: runs the official installer with `INSTALL_RKE2_TYPE=agent`,
   once. On RHEL-family hosts this installs the `rke2-agent` RPM.
3. **Configure**: writes `/etc/rancher/rke2/config.yaml` with `server:`
   (`https://<rke2_domain>:<rke2_supervisor_port>`), the token, and any
   node name, labels, taints and extra keys. With
   `rke2_expose_control_plane_metrics` it also binds kube-proxy metrics to
   the node address (`kube-proxy-arg`; a `kube-proxy-arg` in
   `rke2_worker_config_extra` replaces it). A config change restarts
   `rke2-agent`.
4. **Start**: enables and starts `rke2-agent`. The first start returns once
   the agent has registered with a server.
5. **Verify**: waits for the local kubelet health check
   (`127.0.0.1:10248/healthz`), then, from the first server, for the node
   to report `Ready`.

### Example

A storage worker that only accepts pods that tolerate it:

```yaml
# inventory/host_vars/wrk03.yml
rke2_worker_node_labels:
  - node-role.kubernetes.io/storage=true
rke2_worker_node_taints:
  - storage=true:NoSchedule
```

### Operational Notes

- Workers register through `rke2_domain`, so the servers must be up and
  that name must resolve from the workers. The playbook installs servers
  first.
- RKE2 applies `node-label` and `node-taint` only when a node first
  registers. To change them on an existing node, use `kubectl label` /
  `kubectl taint`.
- The kubelet health port (10248) is the Kubernetes default. If you
  change it through `rke2_worker_config_extra`, the verification step will
  time out.
- Removing a worker: drain it (`kubectl drain <node> --ignore-daemonsets`),
  run `/usr/bin/rke2-uninstall.sh` (or `/usr/local/bin/…` for tarball
  installs) on it, then `kubectl delete node <node>`.
