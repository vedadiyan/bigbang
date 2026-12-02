# rke2/components/argocd

Installs Argo CD on the RKE2 cluster, from the official manifests for a
pinned release.

## Overview

[Argo CD](https://argo-cd.readthedocs.io) is a declarative GitOps
continuous-delivery tool for Kubernetes (a CNCF graduated project). It
watches Git repositories (plain manifests, Kustomize or Helm) and keeps the
cluster in sync with them. It reports drift, and can roll back and sync
automatically.

## Purpose

Application deployment on the platform from Git: the desired state of
every workload lives in a repository, and Argo CD applies it, instead of
running `kubectl apply` by hand or from CI.

## References

- Project: https://github.com/argoproj/argo-cd
- Documentation: https://argo-cd.readthedocs.io
- Installation: https://argo-cd.readthedocs.io/en/stable/operator-manual/installation/
- High availability: https://argo-cd.readthedocs.io/en/stable/operator-manual/high_availability/
- Ingress configuration (Traefik): https://argo-cd.readthedocs.io/en/stable/operator-manual/ingress/
- User management and the admin account: https://argo-cd.readthedocs.io/en/stable/operator-manual/user-management/
- CLI: https://argo-cd.readthedocs.io/en/stable/cli_installation/

## Quick Start

```bash
ansible-playbook playbooks/argocd.yml
```

Get the generated admin password and open the UI:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo
kubectl -n argocd port-forward svc/argocd-server 8080:443
# https://localhost:8080  (user: admin)
```

To serve it at a hostname through RKE2's Traefik, with your own admin
password (hash in ansible-vault):

```yaml
argocd_ingress_enabled: true
argocd_hostname: argocd.example.com
argocd_admin_password_bcrypt: "$2a$10$..."   # argocd account bcrypt --password '<password>'
```

```bash
argocd login argocd.example.com --grpc-web
```

Deploy a first application:

```bash
argocd app create guestbook \
  --repo https://github.com/argoproj/argocd-example-apps.git --path guestbook \
  --dest-server https://kubernetes.default.svc --dest-namespace default
argocd app sync guestbook
```

## Advanced Setup

### Standard Deployment

One replica of each component. Suits clusters with fewer than three
worker-capable nodes.

```yaml
# inventory/group_vars/rke2_servers.yml
argocd_ha: false
argocd_ingress_enabled: true
argocd_hostname: argocd.example.com
```

### High-Availability Deployment

Argo CD's HA manifests run several replicas of the API server and repo
server, and Redis with Sentinel. They need at least three schedulable
nodes, because replicas are spread across nodes.

1. **Admin password.** Generate a bcrypt hash and put it in the vault file:

   ```bash
   argocd account bcrypt --password '<password>'
   # or: htpasswd -nbBC 10 "" '<password>' | tr -d ':\n' | sed 's/$2y/$2a/'
   ```

   ```yaml
   argocd_admin_password_bcrypt: "$2a$10$..."
   ```

2. **TLS certificate** for the hostname, as a Secret in `argocd`:

   ```bash
   kubectl create namespace argocd --dry-run=client -o yaml | kubectl apply -f -
   kubectl -n argocd create secret tls argocd-tls --cert=argocd.crt --key=argocd.key
   ```

3. **Settings:**

   ```yaml
   argocd_ha: true
   argocd_ingress_enabled: true
   argocd_hostname: argocd.example.com
   argocd_ingress_tls_secret: argocd-tls
   ```

4. **Deploy:** `ansible-playbook playbooks/argocd.yml --ask-vault-pass`.
5. **Verify:**

   ```bash
   kubectl -n argocd get pods -o wide        # replicas on different nodes
   argocd login argocd.example.com --grpc-web
   argocd cluster list
   ```

### Connecting Private Repositories

```bash
# HTTPS with a token
argocd repo add https://git.example.com/platform/apps.git \
  --username deploy --password '<token>'
# SSH
argocd repo add git@git.example.com:platform/apps.git \
  --ssh-private-key-path ~/.ssh/argocd_deploy
```

### Images from the Project's Quay

Workloads deployed by Argo CD pull through the nodes' registry settings,
so images in Quay need only an entry in
[`rke2/registries`](../../registries/README.md).

## Configuration

### Variables

| Variable | Default | Description |
|---|---|---|
| `argocd_version` | `v3.6.4` | Argo CD release; manifests come from this tag |
| `argocd_kubeconfig` | `/etc/rancher/rke2/rke2.yaml` | Kubeconfig on the target |
| `argocd_ha` | `false` | Use the HA manifests (needs at least 3 schedulable nodes) |
| `argocd_admin_password_bcrypt` | `""` | bcrypt hash of the admin password. Empty = keep the generated one |
| `argocd_ingress_enabled` | `false` | Create an Ingress on RKE2's Traefik |
| `argocd_hostname` | `""` | Hostname for the Ingress and Argo CD's external `url` |
| `argocd_ingress_class` | `traefik` | IngressClass (RKE2's Traefik registers `traefik`) |
| `argocd_ingress_tls_secret` | `""` | TLS Secret in `argocd` for the hostname. `""` = Traefik's default certificate |
| `argocd_server_service_type` | `ClusterIP` | `LoadBalancer` exposes the API/UI through MetalLB instead |
| `argocd_server_service_annotations` | `{}` | Annotations on the `argocd-server` Service |
| `argocd_wait_timeout` | `600` | Seconds to wait for each component |

The namespace is always `argocd`: the upstream manifests bind their
service accounts in that namespace by name.

### Behavior

1. **Install**: applies `manifests/install.yaml` (or `manifests/ha/install.yaml`)
   from the `argocd_version` tag with **server-side apply**. Server-side
   apply is required: the `applicationsets` CRD (about 1.5 MB) is too large
   for client-side apply's `last-applied-configuration` annotation.
   Re-running with a new `argocd_version` upgrades in place.
2. **Settings and exposure**: applies a few partial objects (server-side,
   under a separate field manager, so they don't fight the upstream
   manifest):
   - `argocd-cmd-params-cm`: `server.insecure` is `true` only when the
     Ingress is enabled. Traefik then terminates TLS and passes plain HTTP
     to `argocd-server`.
   - `argocd-cm`: `url: https://<argocd_hostname>`, when a hostname is set.
   - `argocd-server` Service: type and annotations.
   - Ingress `argocd-server`, when enabled. It's removed again when you
     disable it.

   Removing a setting from the variables removes it from the cluster on the
   next run. `argocd-server` restarts when these settings change, because it
   reads `server.insecure` only at startup.
3. **Admin password**: when `argocd_admin_password_bcrypt` is set and
   differs from the stored hash, writes it and `admin.passwordMtime` to
   `argocd-secret` (which signs out existing sessions), and deletes
   `argocd-initial-admin-secret`. It does nothing when the hash is
   unchanged.
4. **Readiness**: waits for `argocd-server`, `argocd-repo-server`,
   `argocd-applicationset-controller`, `argocd-dex-server`,
   `argocd-notifications-controller` and the `argocd-application-controller`
   StatefulSet.

### Examples

Expose with MetalLB instead of an Ingress (Argo CD keeps its own
self-signed TLS):

```yaml
argocd_server_service_type: LoadBalancer
```

HA on a cluster with at least three nodes:

```yaml
argocd_ha: true
```

Generate the admin hash without the Argo CD CLI:

```bash
htpasswd -nbBC 10 "" '<password>' | tr -d ':\n'
```

### Operational Notes

- **CLI through Traefik**: use `--grpc-web`. The plain Ingress forwards
  HTTP/1.1 and HTTP/2 over TLS, but not native gRPC to an insecure
  backend. For native gRPC, see the Traefik section of Argo CD's ingress
  docs (an IngressRoute with an `h2c` service).
- **Hostname DNS**: point `argocd_hostname` at the nodes running Traefik, or
  at Traefik's MetalLB address if it's a LoadBalancer.
- **Upgrades**: read the upgrade notes between versions
  (https://argo-cd.readthedocs.io/en/stable/operator-manual/upgrading/overview/)
  before changing `argocd_version`. Minor versions can carry breaking
  changes.
- **Managing Argo CD with Argo CD**: once it's running, you can hand the
  rest of the platform's manifests to Argo CD Applications. Keep this role
  as the bootstrap.
- **SSO**: add Dex or OIDC settings to `argocd-cm` (see the user-management
  docs). `url` must be set first, so set `argocd_hostname`.
