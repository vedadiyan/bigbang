# auxiliary/database-tools/bytebase

Runs Bytebase in Podman: one server on the free Community licence, or
several replicas in HA mode with an Enterprise licence.

## Overview

[Bytebase](https://www.bytebase.com) is a database DevSecOps tool: reviewed
schema migrations, SQL review rules, a SQL editor with data access control,
and audit logs, across PostgreSQL, MySQL (and Vitess), MongoDB, Redis and
many more. It stores its own metadata in PostgreSQL: an embedded one by
default, or an external database.

**Licensing.** Community (free) is a single replica. Running several
replicas requires an Enterprise licence with HA enabled; Bytebase disables
its background runners when it sees more than one replica without it.

## Purpose

A controlled path for schema changes and data access to the off-cluster
databases in this project.

## References

- Project: https://github.com/bytebase/bytebase
- Documentation: https://docs.bytebase.com
- Self-host with Docker: https://docs.bytebase.com/get-started/self-host/deploy-with-docker
- External PostgreSQL: https://docs.bytebase.com/get-started/self-host/external-postgres
- High availability: https://docs.bytebase.com/get-started/self-host/high-availability
- Licences: https://docs.bytebase.com/administration/license
- Image: https://hub.docker.com/r/bytebase/bytebase

## Quick Start

```ini
[bytebase]
tools-bytebase1 ansible_host=192.168.169.181 ansible_user=root
```

```bash
ansible-playbook playbooks/bytebase.yml
# http://192.168.169.181:8080 : create the first admin account
```

## Advanced Setup

Settings go in `inventory/group_vars/bytebase.yml`; passwords in the vault
file.

### Single-Node Deployment

1. **Inventory:** exactly one host in `[bytebase]`.
2. **Metadata database.** Embedded is fine for trials. For production, use
   the off-cluster PostgreSQL (14 or later):

   ```bash
   podman exec -i postgres psql -U postgres <<'SQL'
   CREATE ROLE bytebase LOGIN PASSWORD '<password>';
   CREATE DATABASE bytebase OWNER bytebase;
   SQL
   ```

3. **Settings:**

   ```yaml
   bytebase_mode: single
   bytebase_external_url: https://bytebase.example.com
   bytebase_db_host: 10.10.0.51            # empty: embedded PostgreSQL
   bytebase_db_password: "{{ vault_bytebase_db_password }}"
   ```

4. **Deploy:** `ansible-playbook playbooks/bytebase.yml --ask-vault-pass`
5. **Verify:** `curl -s http://127.0.0.1:8080/healthz`, then open the
   external URL and create the admin account.

### Cluster Deployment (HA, Enterprise Licence)

1. **Requirements:** an Enterprise licence with HA, an external PostgreSQL
   (as above), a load balancer in front of all replicas, and the load
   balancer's URL as `bytebase_external_url`.
2. **Inventory:**

   ```ini
   [bytebase]
   tools-bytebase1 ansible_host=192.168.169.181
   tools-bytebase2 ansible_host=192.168.169.182
   ```

3. **Settings:**

   ```yaml
   bytebase_mode: cluster
   bytebase_external_url: https://bytebase.example.com
   bytebase_db_host: 10.10.0.51
   bytebase_db_password: "{{ vault_bytebase_db_password }}"
   ```

4. **First run:** `ansible-playbook playbooks/bytebase.yml --ask-vault-pass`
   starts **only the first replica** (with `--ha`). Open it, create the admin
   account and upload the licence in its subscription settings.
5. **Second run:** set `bytebase_ha_license_confirmed: true` and run the
   playbook again; the other replicas start.
6. **Verify:** each replica answers `/healthz`; the console's instance
   settings show the HA licence.

### Moving from Single Node to Cluster

Move the metadata to external PostgreSQL first (if embedded: `pg_dump` from
the embedded database, restore into the external one), then follow the
cluster steps; the existing host stays the first replica.

## Configuration

### Variables

| Variable | Default | Description |
|---|---|---|
| `bytebase_mode` | `single` | `single` (exactly 1 host) or `cluster` (2+ hosts, external PostgreSQL, HA licence) |
| `bytebase_group` | `bytebase` | Inventory group forming this deployment |
| `bytebase_image` | `docker.io/bytebase/bytebase` | Image repository |
| `bytebase_version` | `"3.25.0"` | Image tag |
| `bytebase_container_name` | `bytebase` | Container name |
| `bytebase_port` | `8080` | HTTP port |
| `bytebase_external_url` | `""` | URL users open; empty is `http://<first host>:<port>` |
| `bytebase_db_host` | `""` | External PostgreSQL host; empty uses the embedded database (single mode) |
| `bytebase_db_port` | `5432` | PostgreSQL port |
| `bytebase_db_name` | `bytebase` | Database name |
| `bytebase_db_user` | `bytebase` | Database user |
| `bytebase_db_password` | `""` | Database password |
| `bytebase_ha_license_confirmed` | `false` | Cluster mode: start the replicas beyond the first |

### Behavior

- **Container:** `bytebase --port … --data /var/opt/bytebase --external-url …`
  (plus `--ha` in cluster mode), with `--init` for signal handling. The data
  volume uses Podman's `:U` option, so it is owned by the image's user.
- **Metadata database:** `PG_URL` is built from the `bytebase_db_*`
  variables (URL-encoded) and passed in the environment, never as an
  argument.
- **Licence gate:** in cluster mode only the first replica runs until
  `bytebase_ha_license_confirmed` is true.
- **Verification** waits for `/healthz`.

## Operational Notes

- Bytebase serves HTTP; put TLS in front, and keep `bytebase_external_url`
  equal to the address users and webhooks use.
- Back up the metadata database (or `/opt/auxiliary/bytebase/data` when
  embedded).
- Upgrades: change `bytebase_version`; Bytebase migrates its metadata on
  start. Upgrade all replicas together.
