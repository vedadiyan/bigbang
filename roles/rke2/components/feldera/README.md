# rke2/components/feldera

Runs Feldera in the RKE2 cluster, with its state database in PostgreSQL
outside the cluster: the open-source pipeline manager as one pod, or
Feldera Enterprise for multi-node, fault-tolerant pipelines.

## Overview

[Feldera](https://www.feldera.com) is an incremental computation engine:
you define tables and SQL views, and Feldera keeps the views up to date as
changes arrive, processing only what changed (based on DBSP). Pipelines read
from and write to Kafka, NATS-fed services, HTTP, databases and files.

| Mode | Edition | Shape |
|---|---|---|
| `single` | Open source (MIT) | One pod runs the API, web console, compiler and every pipeline |
| `cluster` | Feldera Enterprise (licence) | Control plane plus one pod per pipeline, restarted on another node after a failure |

Both use an **off-cluster PostgreSQL** (the
[postgres role](../../../auxiliary/databases/relational/postgres/README.md))
for API state: the "in-cluster + auxiliary" layout.

## Purpose

Real-time views over change streams, e.g. from
[Debezium](../../../auxiliary/data-integration/debezium/README.md).

## References

- Project: https://github.com/feldera/feldera
- Documentation: https://docs.feldera.com
- Docker / open-source deployment: https://docs.feldera.com/get-started/docker/
- Enterprise Helm guide: https://docs.feldera.com/get-started/enterprise/helm-guide/
- Enterprise chart values: https://docs.feldera.com/get-started/enterprise/helm-chart-reference/
- Image: `images.feldera.com/feldera/pipeline-manager`

## Quick Start

Create the state database on the off-cluster PostgreSQL primary:

```bash
podman exec -i postgres psql -U postgres <<'SQL'
CREATE ROLE feldera LOGIN PASSWORD '<password>';
CREATE DATABASE feldera OWNER feldera;
SQL
```

```yaml
# inventory/group_vars/rke2_servers.yml (password in the vault file)
feldera_db_host: 10.10.0.51
feldera_db_password: "{{ vault_feldera_db_password }}"
```

```bash
ansible-playbook playbooks/feldera.yml --ask-vault-pass
kubectl -n feldera port-forward svc/feldera 8080
# http://localhost:8080
```

`postgres_allowed_cidrs` on the PostgreSQL role must include the RKE2 node
network (pods reach it through the nodes).

## Advanced Setup

### Single-Instance Deployment (Open Source)

1. **Database** as in Quick Start.
2. **Settings:**

   ```yaml
   feldera_mode: single
   feldera_storage_class: longhorn
   feldera_volume_size: 100Gi
   feldera_resources:
     requests: {cpu: "8", memory: 16Gi}
     limits: {memory: 32Gi}
   feldera_hostname: feldera.example.com       # Ingress through Traefik
   ```

3. **Authentication.** The open-source API is open by default. Put it
   behind OIDC:

   ```yaml
   feldera_auth_provider: generic-oidc
   feldera_auth_issuer: https://idp.example.com/realms/platform
   feldera_auth_client_id: feldera
   ```

   or keep `feldera_hostname` empty and use `kubectl port-forward`.
4. **Deploy:** `ansible-playbook playbooks/feldera.yml --ask-vault-pass`
5. **Verify:**

   ```bash
   kubectl -n feldera get pods
   kubectl -n feldera exec feldera-0 -- curl -s localhost:8080/healthz
   ```

### Cluster Deployment (Feldera Enterprise)

1. **Licence:** a Feldera Enterprise account ID and licence key (from
   Feldera).
2. **Settings** (key and ID in the vault file):

   ```yaml
   feldera_mode: cluster
   feldera_enterprise_account_id: "{{ vault_feldera_account_id }}"
   feldera_enterprise_license_key: "{{ vault_feldera_license_key }}"
   feldera_storage_class: longhorn
   feldera_enterprise_values_extra:
     allowedOrigins: ["https://feldera.example.com"]
   ```

3. **Deploy:** `ansible-playbook playbooks/feldera.yml --ask-vault-pass`.
   The run refuses cluster mode without the licence values.
4. **Verify:** `kubectl -n feldera get pods`; check the runner's log for
   licence errors: `kubectl -n feldera logs deploy/feldera-kubernetes-runner`.
5. **Ingress:** the Enterprise chart has no Ingress of its own; add one for
   its API service, or set `httpsSecretRef` through the extra values.

## Configuration

### Variables

| Variable | Default | Description |
|---|---|---|
| `feldera_mode` | `single` | `single` (open source, one pod) or `cluster` (Enterprise, licence required) |
| `feldera_namespace` | `feldera` | Namespace |
| `feldera_kubeconfig` | `/etc/rancher/rke2/rke2.yaml` | Kubeconfig on the target |
| `feldera_image` | `images.feldera.com/feldera/pipeline-manager` | Open-source image |
| `feldera_version` | `"0.393.0"` | Image tag, and Enterprise chart version |
| `feldera_db_host` | `""` (required) | PostgreSQL host outside the cluster |
| `feldera_db_port` | `5432` | PostgreSQL port |
| `feldera_db_name` | `feldera` | Database name |
| `feldera_db_user` | `feldera` | Database user |
| `feldera_db_password` | `""` (required) | Database password |
| `feldera_storage_class` | `""` | StorageClass for the pod volume / pipeline storage; `""` = default |
| `feldera_volume_size` | `50Gi` | Single mode: volume for compiled programs and pipeline state |
| `feldera_resources` | 4 CPU / 8Gi request, 16Gi limit | Single mode: pod resources (compiling Rust is heavy) |
| `feldera_hostname` | `""` | Single mode: Ingress host through Traefik |
| `feldera_ingress_class` | `traefik` | IngressClass |
| `feldera_auth_provider` | `none` | `none` or `generic-oidc` |
| `feldera_auth_issuer` | `""` | OIDC issuer URL |
| `feldera_auth_client_id` | `""` | OIDC client ID |
| `feldera_enterprise_chart` | `oci://public.ecr.aws/feldera/feldera-chart` | Enterprise chart |
| `feldera_enterprise_account_id` | `""` | Enterprise account ID (cluster mode) |
| `feldera_enterprise_license_key` | `""` | Enterprise licence key (cluster mode) |
| `feldera_enterprise_values_extra` | `{}` | Extra Enterprise chart values |
| `feldera_wait_timeout` | `900` | Seconds to wait for readiness |

### Behavior

- **Database URL** is built from the `feldera_db_*` variables
  (URL-encoded) into Secret `feldera-db` (`connection_url`).
- **Single mode:** a StatefulSet (one replica) runs the image's entrypoint
  with `--db-connection-string=$(FELDERA_DB_URL)`; Kubernetes fills the
  variable from the Secret, so the password is not in the manifest. Its
  volume is mounted at `/home/ubuntu/.feldera` (uid 1000). Readiness and
  liveness use `/healthz`. Optional Ingress.
- **Cluster mode:** Secret `feldera-license` (`account-id`, `license-key`)
  and a `HelmChart` for the Enterprise OCI chart with
  `postgresExternal: true`, `felderaDatabaseSecretRef: feldera-db` and
  `cloudSecretRef: feldera-license`.

## Operational Notes

- The open-source edition is a single pod: while it restarts, pipelines
  stop. That is the edition's design; multi-node operation is Enterprise.
- Pipelines compile to native code inside the pod; the first compile of a
  program takes minutes and needs the CPU and memory above.
- Back up the `feldera` database (programs and pipeline definitions); the
  volume holds compiled binaries and checkpoints.
