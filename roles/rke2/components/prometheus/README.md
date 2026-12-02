# rke2/components/prometheus

Deploys cluster monitoring with Prometheus: the kube-prometheus-stack Helm
chart, installed by RKE2's built-in helm-controller.

## Overview

[Prometheus](https://prometheus.io) is a time-series database and
monitoring system (a CNCF graduated project) that scrapes metrics over
HTTP and evaluates alerting rules. The
[kube-prometheus-stack](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack)
chart packages a complete Kubernetes monitoring setup:

- **Prometheus Operator**: manages Prometheus and Alertmanager through
  `Prometheus`, `ServiceMonitor`, `PodMonitor` and `PrometheusRule` resources.
- **Prometheus**: collects and stores metrics.
- **Alertmanager**: groups and routes alerts (email, Slack, PagerDuty, …).
- **Grafana**: dashboards, preloaded for the cluster.
- **node-exporter** and **kube-state-metrics**: node and object metrics.
- A curated set of alerting rules and dashboards for Kubernetes.

## Purpose

Visibility into the RKE2 cluster and the workloads on it: resource usage,
health, capacity trends and alerts. Other components on the platform can
be monitored by adding a `ServiceMonitor` or `PodMonitor`, which this
Prometheus discovers in every namespace.

## References

- Prometheus: https://prometheus.io/docs/
- Prometheus Operator: https://prometheus-operator.dev/docs/
- kube-prometheus-stack chart: https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack
- Alertmanager configuration: https://prometheus.io/docs/alerting/latest/configuration/
- Grafana: https://grafana.com/docs/grafana/latest/
- RKE2 Helm integration (HelmChart resources): https://docs.rke2.io/add-ons/helm

## Quick Start

Variables (password in ansible-vault):

```yaml
prometheus_storage_class: longhorn              # or "" for the default (Longhorn, when installed)
prometheus_grafana_admin_password: "<openssl rand -hex 16>"
```

```bash
ansible-playbook playbooks/prometheus.yml --ask-vault-pass
kubectl -n monitoring get pods
```

Open Grafana and Prometheus:

```bash
kubectl -n monitoring port-forward svc/kube-prometheus-stack-grafana 3000:80
# http://localhost:3000  (admin / prometheus_grafana_admin_password)

kubectl -n monitoring port-forward svc/kube-prometheus-stack-prometheus 9090
# http://localhost:9090
```

Or serve Grafana through Traefik:

```yaml
prometheus_grafana_hostname: grafana.example.com
```

## Advanced Setup

Settings go in `inventory/group_vars/rke2_servers.yml`; the Grafana
password in the vault file.

### Standard Deployment

One Prometheus, one Alertmanager and Grafana:

```yaml
prometheus_storage_class: longhorn
prometheus_retention: 15d
prometheus_volume_size: 50Gi
prometheus_retention_size: 45GiB
prometheus_grafana_hostname: grafana.example.com
```

### High-Availability Deployment

Two Prometheus replicas scrape the same targets independently, so metrics
keep flowing when one is down. Each keeps a full copy, so storage doubles.

```yaml
prometheus_replicas: 2
prometheus_volume_size: 100Gi
prometheus_retention_size: 90GiB
prometheus_values_extra:
  alertmanager:
    alertmanagerSpec:
      replicas: 3                 # Alertmanagers form a cluster and deduplicate
```

Run `ansible-playbook playbooks/prometheus.yml --ask-vault-pass`, then:

```bash
kubectl -n monitoring get pods -l app.kubernetes.io/name=prometheus      # 2 pods
kubectl -n monitoring get pods -l app.kubernetes.io/name=alertmanager    # 3 pods
```

### Scraping the RKE2 Control Plane

1. On all RKE2 nodes, set `rke2_expose_control_plane_metrics: true`
   (`inventory/group_vars/rke2.yml`) and run `playbooks/rke2.yml`. RKE2
   restarts on each node with metrics bound to the node address.
2. Set `prometheus_scrape_rke2_control_plane: true` and run
   `playbooks/prometheus.yml`.
3. In Prometheus, *Status → Targets*: the etcd, kube-controller-manager,
   kube-scheduler and kube-proxy targets are `UP`.

### Sending Alerts

Alertmanager's configuration goes through `prometheus_values_extra`. Keep
the chart's `null` receiver, which its default route uses for the
`Watchdog` alert:

```yaml
prometheus_values_extra:
  alertmanager:
    config:
      route:
        receiver: team-email
        group_by: [alertname, namespace]
      receivers:
        - name: "null"
        - name: team-email
          email_configs:
            - to: ops@example.com
              from: alertmanager@example.com
              smarthost: smtp.example.com:587
              auth_username: alertmanager@example.com
              auth_password: "{{ vault_smtp_password }}"
```

### Monitoring Your Own Services

Prometheus picks up every ServiceMonitor and PodMonitor in any namespace
(no label needed):

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: myapp
  namespace: myapp
spec:
  selector:
    matchLabels: {app: myapp}
  endpoints:
    - port: metrics
      interval: 30s
```

## Configuration

### Variables

| Variable | Default | Description |
|---|---|---|
| `prometheus_chart_version` | `94.4.0` | kube-prometheus-stack chart version |
| `prometheus_chart_repo` | `https://prometheus-community.github.io/helm-charts` | Helm repository |
| `prometheus_release` | `kube-prometheus-stack` | Release name; prefixes every object name |
| `prometheus_namespace` | `monitoring` | Target namespace |
| `prometheus_kubeconfig` | `/etc/rancher/rke2/rke2.yaml` | Kubeconfig on the target |
| `prometheus_storage_class` | `""` | StorageClass for all volumes; `""` = cluster default |
| `prometheus_replicas` | `1` | Prometheus replicas (each keeps a full copy of the data) |
| `prometheus_retention` | `15d` | How long to keep metrics |
| `prometheus_retention_size` | `""` | Size cap such as `45GiB`; keep it below the volume size |
| `prometheus_volume_size` | `50Gi` | Volume per Prometheus replica |
| `prometheus_alertmanager_enabled` | `true` | Deploy Alertmanager |
| `prometheus_alertmanager_volume_size` | `2Gi` | Alertmanager volume (silences, notification state) |
| `prometheus_grafana_enabled` | `true` | Deploy Grafana |
| `prometheus_grafana_admin_user` | `admin` | Grafana admin user |
| `prometheus_grafana_admin_password` | `""` (required with Grafana) | Grafana admin password |
| `prometheus_grafana_volume_size` | `5Gi` | Grafana volume (users, saved dashboards) |
| `prometheus_ingress_class` | `traefik` | IngressClass for the hostnames below |
| `prometheus_grafana_hostname` | `""` | Grafana Ingress host; `""` = none |
| `prometheus_prometheus_hostname` | `""` | Prometheus UI Ingress host; `""` = none |
| `prometheus_alertmanager_hostname` | `""` | Alertmanager UI Ingress host; `""` = none |
| `prometheus_scrape_rke2_control_plane` | `false` | Scrape etcd, controller-manager, scheduler and kube-proxy (see below) |
| `prometheus_values_extra` | `{}` | Extra chart values, deep-merged over the generated ones |
| `prometheus_wait_timeout` | `900` | Seconds for the Helm install and for each readiness check |

### Behavior

1. Checks the Grafana password, creates the namespace, and stores the
   Grafana admin credentials in Secret `<release>-grafana-admin` (the chart
   reads them from there, so they never appear in the chart values).
2. Applies a `HelmChart` resource in `kube-system`. RKE2's helm-controller
   runs the install or upgrade in a job. The resource sets:
   - `failurePolicy: abort`. A failed upgrade is left in place for
     inspection instead of the default uninstall and reinstall, which RKE2
     warns can delete a chart's CRDs and with them every object of those
     kinds.
   - The chart values: storage for every component, retention, Ingresses,
     the control-plane scrape settings, and
     `*SelectorNilUsesHelmValues: false`, so Prometheus picks up
     ServiceMonitors, PodMonitors, rules and probes from **all** namespaces,
     not only ones labelled for this release.
3. Waits until the chart's Deployments are Available, then until the
   `Prometheus` (and `Alertmanager`) resources report `Available`.

### RKE2 Control-Plane Metrics

RKE2 runs etcd, kube-controller-manager, kube-scheduler and kube-proxy with
their metrics on `127.0.0.1`. Scraped as the chart does by default, they
would show as down and fire alerts. This role therefore disables those four
targets unless you turn both of these on:

```yaml
# inventory/group_vars/rke2.yml  (servers and workers)
rke2_expose_control_plane_metrics: true

# for this role
prometheus_scrape_rke2_control_plane: true
```

The first makes RKE2 serve these metrics on the node address (etcd
`etcd-expose-metrics`, `bind-address=0.0.0.0` for controller-manager and
scheduler, `metrics-bind-address=0.0.0.0:10249` for kube-proxy). It
restarts RKE2 on each node when you run `playbooks/rke2.yml`. The second
enables the targets and points the kube-proxy Service at RKE2's pod label
(`component: kube-proxy`). The chart's default `k8s-app: kube-proxy`
doesn't exist on RKE2.

### Examples

Keep 30 days, capped by size:

```yaml
prometheus_retention: 30d
prometheus_retention_size: 90GiB
prometheus_volume_size: 100Gi
```

Send alerts to Slack (chart values):

```yaml
prometheus_values_extra:
  alertmanager:
    config:
      route:
        receiver: slack
      receivers:
        - name: slack
          slack_configs:
            - api_url: https://hooks.slack.com/services/...
              channel: "#alerts"
        - name: "null"
```

Monitor an application: create a `ServiceMonitor` next to it:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: my-app
  namespace: my-app
spec:
  selector:
    matchLabels:
      app: my-app
  endpoints:
    - port: metrics
```

### Operational Notes

- **Grafana password**: Grafana applies the admin password from the Secret
  only when its database is first created. To change it later, run
  `kubectl -n monitoring exec deploy/kube-prometheus-stack-grafana -c grafana -- grafana cli admin reset-admin-password '<new>'`
  and update the variable to match.
- **No login on Prometheus or Alertmanager**: their UIs and APIs are open
  to anyone who can reach them. Only set `prometheus_prometheus_hostname` or
  `prometheus_alertmanager_hostname` on trusted networks, or put
  authentication in front (for example a Traefik basic-auth middleware).
- **Upgrades**: change `prometheus_chart_version`. The chart upgrades its
  CRDs with a pre-upgrade job (`crds.enabled`). Read the chart's upgrade
  notes for major versions first.
- **Install progress or failures**:
  `kubectl -n kube-system logs job/helm-install-kube-prometheus-stack`.
  With `failurePolicy: abort`, fix the cause, then re-run the playbook.
- **Other components on the platform**: NATS exposes `/varz` and related
  endpoints on port 8222 but needs the NATS Prometheus exporter for
  Prometheus format. SeaweedFS components take `-metricsPort` in their
  `extra_args`. Add a ServiceMonitor or PodMonitor for each.
