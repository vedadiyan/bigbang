# rke2/components/fluent-bit

Installs Fluent Bit as a DaemonSet in the RKE2 cluster and ships container
and RKE2 service logs to Loki outside the cluster.

## Overview

[Fluent Bit](https://fluentbit.io) (Apache 2.0, a CNCF graduated project) is
a lightweight log processor. One pod per node tails
`/var/log/containers/*.log` (CRI format), adds Kubernetes metadata
(namespace, pod, container, labels) and pushes the lines to
[Loki](../../../auxiliary/observability/loki/README.md). It also reads the
`rke2-server` / `rke2-agent` units from journald.

| Stream | Loki labels |
|---|---|
| Container logs | `job="kubernetes"`, `cluster`, `namespace_name`, `pod_name`, `container_name` |
| RKE2 service logs | `job="rke2"`, `cluster`, `_HOSTNAME`, `_SYSTEMD_UNIT` |

## Purpose

Cluster logs survive pod and node loss and are searchable from Grafana.

## References

- Project: https://github.com/fluent/fluent-bit
- Documentation: https://docs.fluentbit.io/manual/
- Kubernetes filter: https://docs.fluentbit.io/manual/pipeline/filters/kubernetes
- Loki output: https://docs.fluentbit.io/manual/pipeline/outputs/loki
- Helm chart: https://github.com/fluent/helm-charts/tree/main/charts/fluent-bit

## Quick Start

With Loki deployed (`[loki]` group):

```bash
ansible-playbook playbooks/fluent-bit.yml
kubectl -n logging get pods -o wide        # one per node
```

In Grafana's Explore, query `{job="kubernetes", namespace_name="kube-system"}`.

## Advanced Setup

Settings go in `inventory/group_vars/rke2_servers.yml`.

### Single Loki Server

Nothing to set: the first host of `[loki]` is used.

### Loki Cluster

Point Fluent Bit at one address in front of every Loki server (a load
balancer or a DNS name with all of them) so a Loki failure does not stop
log shipping:

```yaml
fluent_bit_loki_host: loki.example.com
fluent_bit_loki_port: 3100
```

### Several Clusters

Give each RKE2 cluster its own name so their logs can be told apart:

```yaml
fluent_bit_cluster_name: prod-eu1
```

### Kubewarden

The DaemonSet mounts `/var/log` from the host. `logging` is in Kubewarden's
default exemptions; keep it there if you customise
`kubewarden_skip_namespaces`.

### Excluding Noisy Pods

Annotate a pod with `fluentbit.io/exclude: "true"` (the filter honours it),
or filter by namespace through `fluent_bit_values_extra` (replace
`config.filters` with your own, including the kubernetes filter).

## Configuration

### Variables

| Variable | Default | Description |
|---|---|---|
| `fluent_bit_chart_version` | `"0.59.0"` | Chart version (Fluent Bit 5.2.1) |
| `fluent_bit_chart_repo` | `https://fluent.github.io/helm-charts` | Helm repository |
| `fluent_bit_release` | `fluent-bit` | Release and DaemonSet name |
| `fluent_bit_namespace` | `logging` | Target namespace |
| `fluent_bit_kubeconfig` | `/etc/rancher/rke2/rke2.yaml` | Kubeconfig on the target |
| `fluent_bit_loki_group` | `loki` | Inventory group whose first host receives logs |
| `fluent_bit_loki_host` | `""` | Explicit Loki host (load balancer); overrides the group |
| `fluent_bit_loki_port` | `3100` | Loki HTTP port |
| `fluent_bit_cluster_name` | `rke2` | `cluster` label on every stream |
| `fluent_bit_collect_rke2_logs` | `true` | Ship `rke2-server`/`rke2-agent` logs from journald |
| `fluent_bit_resources` | 50m CPU / 64Mi request, 256Mi limit | Pod resources |
| `fluent_bit_values_extra` | `{}` | Extra chart values, deep-merged over the generated ones |
| `fluent_bit_wait_timeout` | `600` | Seconds for the install and rollout |

### Behavior

- Applies a `HelmChart` in `kube-system` for RKE2's helm-controller
  (`failurePolicy: abort`).
- Generated values: DaemonSet tolerating every taint (so servers are
  covered), `/var/log` and `/etc/machine-id` mounted, a tail input with a
  position database at `/var/log/fluent-bit-containers.db` (no duplicates
  after restarts), the kubernetes filter, and Loki outputs.
- Waits until the DaemonSet is ready and updated on every node.

## Operational Notes

- Journald logs are read from `/var/log/journal`; on hosts with volatile
  journals (`/run/log/journal`) set `Storage=persistent` in
  `/etc/systemd/journald.conf` or turn `fluent_bit_collect_rke2_logs` off.
- Loki has no authentication in this project; restrict it with
  `auxiliary_firewall_sources` to the RKE2 node network.
- Pod metrics: the chart exposes `:2020/api/v2/metrics/prometheus`; enable
  `serviceMonitor` in `fluent_bit_values_extra` for Prometheus.
