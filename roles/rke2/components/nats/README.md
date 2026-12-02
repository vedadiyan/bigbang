# rke2/components/nats

Deploys a NATS server cluster with JetStream persistence on the RKE2
cluster.

## Overview

[NATS](https://nats.io) is a high-performance messaging system (a CNCF
project). Core NATS provides publish/subscribe, request/reply and queue
groups with at-most-once delivery. JetStream, built into the same server,
adds persistent streams, at-least-once and exactly-once delivery,
replay, and key-value and object stores.

## Purpose

A messaging backbone for services on the platform: event distribution,
service-to-service request/reply, work queues and durable streams. It runs
alongside SeaweedFS's own message queue, which is tied to SeaweedFS storage.

## References

- Project: https://github.com/nats-io/nats-server
- Documentation: https://docs.nats.io
- Server configuration: https://docs.nats.io/running-a-nats-service/configuration
- Clustering: https://docs.nats.io/running-a-nats-service/configuration/clustering
- JetStream: https://docs.nats.io/nats-concepts/jetstream
- Lame duck mode: https://docs.nats.io/running-a-nats-service/nats_admin/lame_duck_mode
- Monitoring and `/healthz`: https://docs.nats.io/running-a-nats-service/nats_admin/monitoring
- Official Helm chart (reference for probes and shutdown): https://github.com/nats-io/k8s/tree/main/helm/charts/nats

## Quick Start

Variables (password in ansible-vault):

```yaml
nats_storage_class: longhorn        # or "" for the default (Longhorn, when installed)
nats_password: "<openssl rand -hex 24>"
```

```bash
ansible-playbook playbooks/nats.yml --ask-vault-pass
kubectl -n nats get pods
```

Publish and subscribe from inside the cluster with the `nats` CLI:

```bash
kubectl -n nats run nats-box --rm -it --image=docker.io/natsio/nats-box --restart=Never -- sh
# inside the pod
nats -s nats://nats:<password>@nats:4222 sub demo &
nats -s nats://nats:<password>@nats:4222 pub demo hello
nats -s nats://nats:<password>@nats:4222 stream add ORDERS --subjects 'orders.>' --replicas 3 --defaults
```

Applications in the cluster connect to `nats://nats.nats.svc:4222`.

## Advanced Setup

Settings go in `inventory/group_vars/rke2_servers.yml`; `nats_password` in
the vault file.

### Single-Server Deployment

One NATS server. For development, or where streams do not need
replication. JetStream streams must use `--replicas 1`.

```yaml
nats_replicas: 1
nats_jetstream_volume_size: 5Gi
nats_storage_class: longhorn
```

```bash
ansible-playbook playbooks/nats.yml --ask-vault-pass
kubectl -n nats get pods                 # nats-0 Running
```

### Cluster Deployment

Three (or five) servers in one NATS cluster with a JetStream Raft
meta-group. Streams with `--replicas 3` survive the loss of one server.

1. **Settings:**

   ```yaml
   nats_replicas: 3
   nats_jetstream_volume_size: 50Gi
   nats_storage_class: longhorn
   nats_resources:
     requests: {cpu: 500m, memory: 1Gi}
     limits: {memory: 2Gi}
   ```

   Servers are spread across nodes when possible (preferred
   anti-affinity). Use at least `nats_replicas` schedulable nodes, or two
   servers may share a node and fail together.

2. **Deploy:** `ansible-playbook playbooks/nats.yml --ask-vault-pass`.
3. **Verify** from a `nats-box` pod (see Quick Start):

   ```bash
   nats -s nats://nats:<password>@nats:4222 server list      # 3 servers
   nats -s nats://nats:<password>@nats:4222 server report jetstream
   ```

   The JetStream report shows all servers and one meta leader.

### Moving from One Server to Three

Set `nats_replicas: 3` and run the playbook. Existing streams stay at one
replica; raise them with `nats stream edit <name> --replicas 3`.

### Clients Outside the Cluster

```yaml
nats_service_type: LoadBalancer
nats_service_annotations:
  metallb.io/loadBalancerIPs: 192.168.169.205
```

Clients then use `nats://nats:<password>@192.168.169.205:4222`. Add TLS
(`nats_extra_config`) before exposing it beyond a trusted network.

## Configuration

### Variables

| Variable | Default | Description |
|---|---|---|
| `nats_kubeconfig` | `/etc/rancher/rke2/rke2.yaml` | Kubeconfig on the target |
| `nats_namespace` | `nats` | Namespace (created by the role) |
| `nats_image` | `docker.io/library/nats` | Container image |
| `nats_version` | `2.15.3-alpine` | Image tag. Keep the Alpine variant: the preStop hook needs `nats-server` on `PATH` |
| `nats_image_pull_policy` | `IfNotPresent` | Pull policy |
| `nats_name` | `nats` | StatefulSet name (pods `nats-0`, `nats-1`, …) |
| `nats_service_name` | `nats` | Client Service |
| `nats_headless_service_name` | `nats-headless` | Per-pod DNS for cluster routes |
| `nats_replicas` | `3` | Servers; 1 or an odd number |
| `nats_client_port` | `4222` | Client port |
| `nats_cluster_port` | `6222` | Route port between servers |
| `nats_monitor_port` | `8222` | HTTP monitoring and health checks |
| `nats_service_type` | `ClusterIP` | Use `LoadBalancer` to expose clients through MetalLB |
| `nats_service_annotations` | `{}` | Client Service annotations |
| `nats_jetstream_enabled` | `true` | Enable JetStream persistence |
| `nats_jetstream_volume_size` | `10Gi` | PVC per server; also the file-store cap (`max_file_store`) |
| `nats_storage_class` | `""` | StorageClass for JetStream PVCs; `""` = cluster default |
| `nats_jetstream_max_memory` | `"0"` | Memory-store cap, e.g. `1Gi`. `0` disables memory-backed streams |
| `nats_auth_enabled` | `true` | Require a user and password from clients |
| `nats_user` | `nats` | Client user |
| `nats_password` | `""` (required when auth is on) | Client password |
| `nats_lame_duck_grace_period` | `10s` | Wait before lame duck mode starts moving clients |
| `nats_lame_duck_duration` | `30s` | Time over which clients are moved away (NATS minimum: 30s) |
| `nats_extra_config` | `""` | Raw `nats.conf` text appended verbatim |
| `nats_resources` | `{}` | Container resources |
| `nats_wait` | `true` | Wait for the servers to become ready |
| `nats_wait_timeout` | `600` | Seconds to wait |

### Kubernetes Resources

- **ConfigMap `nats-config`** with `nats.conf`. The config holds no
  secrets. Its hash is a pod annotation, so a config change rolls the
  servers.
- **Secret `nats-auth`**, when auth is enabled, with `NATS_USER` and
  `NATS_PASSWORD`. `nats.conf` references them as `$NATS_USER` and
  `$NATS_PASSWORD`. NATS parses such environment values as config values,
  so they're stored pre-quoted. Otherwise a password such as `123` would
  turn into a number, and a space would break parsing.
- **Headless Service `nats-headless`**: stable per-pod names
  (`nats-0.nats-headless`) used in the cluster `routes`.
- **Service `nats`**: client endpoint on port 4222.
- **PodDisruptionBudget**: at most one server down at a time.
- **StatefulSet `nats`** with one JetStream PVC per server.

### Behavior

1. Checks the replica count and the credentials.
2. Creates the namespace and, when auth is on, the credentials Secret.
3. Applies the manifests and waits until every server is ready.
4. If only the credentials changed, restarts the servers so they load the
   new values.

Each server:

- Takes its `server_name` from the pod name, and joins the others through
  `routes` (when `nats_replicas > 1`).
- Uses the probe endpoints of the official Helm chart: startup on
  `/healthz`, readiness on `/healthz?js-server-only=true`, liveness on
  `/healthz?js-enabled-only=true`.
- Enters lame duck mode on shutdown (preStop sends `ldm` via the pid
  file), so clients reconnect to other servers before it exits. The
  termination grace period (60s) covers grace period + duration +
  shutdown.

### Examples

Expose NATS outside the cluster through MetalLB:

```yaml
nats_service_type: LoadBalancer
```

Enable WebSocket and MQTT clients:

```yaml
nats_extra_config: |
  websocket {
    port: 8080
    no_tls: true
  }
  mqtt {
    port: 1883
  }
```

Ports added this way are reachable on the pods, but not through the
Services, which only expose the client port. Add a Service of your own if
clients outside the namespace need them.

### Operational Notes

- Use 3 servers for production. JetStream streams with `--replicas 3`
  survive the loss of one server; a cluster of 2 can't keep a majority.
- The single user is in NATS's default account, with JetStream enabled.
  For multi-tenant setups (accounts, per-subject permissions, NKeys or
  decentralized JWT auth), replace the `authorization` block through
  `nats_extra_config` and set `nats_auth_enabled: false`. See
  https://docs.nats.io/running-a-nats-service/configuration/securing_nats
- Route traffic between servers is unauthenticated and unencrypted, and
  relies on the cluster network. Add `cluster.tls` through the NATS docs if
  the network isn't trusted.
- Sizes use NATS units: `Gi`/`GiB` are binary, `G` is decimal, matching
  Kubernetes quantities. Use whole numbers.
- Shrinking `nats_replicas` doesn't move JetStream data. Remove peers with
  `nats server raft peer-remove` first.
