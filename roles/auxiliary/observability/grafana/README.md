# auxiliary/observability/grafana

Runs Grafana in Podman, as a single server or as several servers sharing a
PostgreSQL database.

## Overview

[Grafana](https://grafana.com/oss/grafana/) (AGPLv3) is the dashboard and
alerting front end for metrics, logs and traces. This instance sits outside
the RKE2 cluster, next to [Loki](../loki/README.md), and gets a Loki data
source automatically. (The Prometheus stack inside the cluster has its own
Grafana; this one survives cluster rebuilds.)

In cluster mode every server shares one PostgreSQL database (users,
dashboards, alert rules), and alerting runs in HA mode: the servers gossip
alert state so each notification is sent once.

## Purpose

A Grafana for platform-wide logs and external data sources that does not
depend on the cluster being up.

## References

- Project: https://github.com/grafana/grafana
- Documentation: https://grafana.com/docs/grafana/latest/
- Configuration and `GF_*` variables: https://grafana.com/docs/grafana/latest/setup-grafana/configure-grafana/
- High availability: https://grafana.com/docs/grafana/latest/setup-grafana/set-up-for-high-availability/
- Alerting HA: https://grafana.com/docs/grafana/latest/alerting/set-up/configure-high-availability/
- Data source provisioning: https://grafana.com/docs/grafana/latest/administration/provisioning/#data-sources
- Image: https://hub.docker.com/r/grafana/grafana

## Quick Start

In an ansible-vault file:

```yaml
grafana_admin_password: "<openssl rand -hex 16>"
grafana_secret_key: "<openssl rand -hex 32>"
```

```bash
ansible-playbook playbooks/grafana.yml --ask-vault-pass
# http://<host>:3000  (admin / grafana_admin_password)
```

## Advanced Setup

Settings go in `inventory/group_vars/grafana.yml`; secrets in the vault
file.

### Single-Node Deployment

1. **Inventory:** exactly one host in `[grafana]`.
2. **Secrets:** `grafana_admin_password`, `grafana_secret_key`.
3. **Settings:**

   ```yaml
   grafana_mode: single                  # SQLite on local disk
   grafana_root_url: https://grafana.example.com/
   grafana_plugins: [grafana-clock-panel]
   ```

4. **Deploy:** `ansible-playbook playbooks/grafana.yml --ask-vault-pass`
5. **Verify:** `curl -s http://127.0.0.1:3000/api/health`, then log in;
   *Connections → Data sources* lists Loki.

### Cluster Deployment

**Plan.** Two or more servers behind a load balancer (sticky sessions are
not required), one PostgreSQL database for all of them, and the same
`grafana_secret_key` everywhere.

1. **Database** on the off-cluster PostgreSQL primary:

   ```bash
   podman exec -i postgres psql -U postgres <<'SQL'
   CREATE ROLE grafana LOGIN PASSWORD '<password>';
   CREATE DATABASE grafana OWNER grafana;
   SQL
   ```

2. **Inventory:**

   ```ini
   [grafana]
   obs-grafana1 ansible_host=192.168.169.171
   obs-grafana2 ansible_host=192.168.169.172
   ```

3. **Settings:**

   ```yaml
   grafana_mode: cluster
   grafana_root_url: https://grafana.example.com/   # the load balancer
   grafana_db_host: 10.10.0.51
   grafana_db_password: "{{ vault_grafana_db_password }}"
   ```

4. **Deploy:** `ansible-playbook playbooks/grafana.yml --ask-vault-pass`
5. **Verify:** `curl -s http://<each host>:3000/api/health` reports
   `"database": "ok"`; a dashboard saved on one server appears on the other.

### Adding Data Sources

```yaml
grafana_datasources:
  - name: InfluxDB
    type: influxdb
    url: http://192.168.169.141:8181
    jsonData: {version: SQL, dbName: sensors, insecureGrpc: true}
    secureJsonData: {token: "{{ vault_influxdb_admin_token }}"}
```

### Moving from Single Node to Cluster

SQLite data does not move to PostgreSQL automatically. Export dashboards
(or use the Grafana API) before switching, or start clustered with an empty
database.

## Configuration

### Variables

| Variable | Default | Description |
|---|---|---|
| `grafana_mode` | `single` | `single` (exactly 1 host) or `cluster` (2+ hosts, PostgreSQL required) |
| `grafana_group` | `grafana` | Inventory group forming this deployment |
| `grafana_image` | `docker.io/grafana/grafana` | Image repository |
| `grafana_version` | `"13.3.2"` | Image tag |
| `grafana_container_name` | `grafana` | Container name |
| `grafana_port` | `3000` | HTTP port |
| `grafana_alerting_ha_port` | `9094` | Cluster mode: alert state gossip (TCP and UDP) |
| `grafana_admin_user` | `admin` | Admin user, created with the database |
| `grafana_admin_password` | `""` (required) | Admin password, applied when the database is created |
| `grafana_secret_key` | `""` (required) | Encrypts secrets in the database; 16+ characters, the same everywhere, never changed |
| `grafana_root_url` | `""` | Public URL; empty is `http://<host>:<port>/` |
| `grafana_db_host` | `""` | PostgreSQL host; empty uses SQLite (single mode only) |
| `grafana_db_port` | `5432` | PostgreSQL port |
| `grafana_db_name` | `grafana` | Database name |
| `grafana_db_user` | `grafana` | Database user |
| `grafana_db_password` | `""` | Database password |
| `grafana_db_ssl_mode` | `disable` | `disable`, `require` or `verify-full` |
| `grafana_loki_datasource` | `true` | Provision a Loki data source |
| `grafana_loki_group` | `loki` | Group whose first host is the Loki URL |
| `grafana_datasources` | `[]` | More data sources in provisioning format |
| `grafana_plugins` | `[]` | Plugins installed at start |
| `grafana_env` | `{}` | More `GF_*` settings |

### Behavior

- **Settings** are passed as `GF_*` environment variables (no `grafana.ini`):
  admin user, secret key, root URL, database, alerting HA peers, plugins;
  usage reporting and update checks are off.
- **Data sources** are provisioned from
  `/opt/auxiliary/grafana/provisioning/datasources/bigbang.yaml`; a change
  restarts Grafana.
- **Data** (SQLite, plugins) is in `/opt/auxiliary/grafana/data`, owned by
  472 (the image's `grafana` user).
- **Verification** waits for `/api/health`.

## Operational Notes

- The admin password variable only applies when the database is created.
  Change it later with
  `podman exec grafana grafana cli admin reset-admin-password '<new>'`.
- Put TLS in front (load balancer or reverse proxy); Grafana serves HTTP.
- With a Loki cluster, set the Loki data source to the load balancer by
  setting `grafana_loki_datasource: false` and adding it in
  `grafana_datasources`.
