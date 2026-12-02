# rke2/init-master

Installs and configures RKE2 Kubernetes server (control-plane) nodes:
creates a new cluster on the seed server and joins the other servers to it.
Worker nodes are handled by [`rke2/init-worker`](../init-worker/README.md).

## Overview

[RKE2](https://docs.rke2.io) is Rancher's Kubernetes distribution. It's
security-focused and CIS-hardened by default, and ships containerd, a CNI
(Canal), CoreDNS, an ingress controller and metrics-server.

## Purpose

Servers run the control plane (etcd, API server, scheduler, controller
manager) and can also run workloads. They provide the Kubernetes cluster that
MetalLB, Knative, Kubescape and SeaweedFS run on.

## References

- Project: https://github.com/rancher/rke2
- Documentation: https://docs.rke2.io
- Quick start: https://docs.rke2.io/install/quickstart
- High availability: https://docs.rke2.io/install/ha
- Server configuration options: https://docs.rke2.io/reference/server_config
- Known issues (NetworkManager, firewalld): https://docs.rke2.io/known_issues
- Shared settings and prerequisites: [`rke2/common`](../common/README.md)

## Quick Start

Inventory (seed server first):

```ini
[rke2_servers]
rke01 ansible_host=10.0.0.11 rke2_seed_server=true
rke02 ansible_host=10.0.0.12
rke03 ansible_host=10.0.0.13

[rke2:children]
rke2_servers
```

Shared variables, in `inventory/group_vars/rke2.yml` (token in ansible-vault):

```yaml
rke2_domain: rke.example.com      # resolves to rke01, or to a VIP / load balancer
rke2_token: "<openssl rand -hex 32>"
```

```bash
ansible-playbook playbooks/rke2.yml --ask-vault-pass
```

Check the cluster on any server:

```bash
kubectl get nodes      # KUBECONFIG and PATH are set in root's .bashrc
```

## Advanced Setup

Shared settings (`rke2_domain`, `rke2_version`) go in
`inventory/group_vars/rke2.yml`, server-only settings in
`inventory/group_vars/rke2_servers.yml`, and `rke2_token` in the vault file.

### Single-Server Deployment

One server runs etcd, the control plane and workloads. Suitable for labs
and small sites; if it fails, the cluster is down until it is restored.

1. **Inventory:**

   ```ini
   [rke2_servers]
   rke01 ansible_host=10.0.0.11 rke2_seed_server=true

   [rke2_workers]
   # optional

   [rke2:children]
   rke2_servers
   rke2_workers
   ```

2. **Settings** (`inventory/group_vars/rke2.yml`):

   ```yaml
   rke2_domain: rke01.example.com      # DNS name of the server (or its IP)
   rke2_version: v1.36.4+rke2r1
   ```

3. **Secret** (vault): `rke2_token: "<openssl rand -hex 32>"`

4. **Deploy:**

   ```bash
   ansible-playbook playbooks/rke2.yml --ask-vault-pass
   ```

5. **Verify** on the server:

   ```bash
   kubectl get nodes -o wide
   kubectl get pods -A
   ```

### High-Availability Deployment (Three Servers)

Three servers share etcd and the control plane; the cluster keeps working
with any one of them down.

1. **Registration address.** Create a load balancer or VIP (or a DNS name
   with all three addresses) for TCP 9345 and 6443 on the three servers,
   e.g. `rke.example.com`. It must resolve before the run.

2. **Inventory:** exactly one seed server, listed first.

   ```ini
   [rke2_servers]
   rke01 ansible_host=10.0.0.11 rke2_seed_server=true
   rke02 ansible_host=10.0.0.12
   rke03 ansible_host=10.0.0.13

   [rke2_workers]
   wrk01 ansible_host=10.0.0.21
   wrk02 ansible_host=10.0.0.22

   [rke2:children]
   rke2_servers
   rke2_workers
   ```

3. **Settings:**

   ```yaml
   # inventory/group_vars/rke2.yml
   rke2_domain: rke.example.com
   rke2_version: v1.36.4+rke2r1

   # inventory/group_vars/rke2_servers.yml: keep workloads on the workers
   rke2_config_extra:
     node-taint: ["CriticalAddonsOnly=true:NoExecute"]
   ```

4. **Deploy:**

   ```bash
   ansible-playbook playbooks/rke2.yml --ask-vault-pass
   ```

   Servers are installed one at a time, the seed first; each joining server
   registers through `rke2_domain`. Workers follow.

5. **Verify:** three `control-plane,etcd` nodes, all `Ready`, and three
   healthy etcd members.

   ```bash
   kubectl get nodes
   kubectl -n kube-system get pods -l component=etcd
   ```

### Growing from One Server to Three

1. Put a load balancer or DNS name in front of the existing server and set
   `rke2_domain` to it. It must already be in the certificate: if the
   original `rke2_domain` was the server's own name, first add the new name
   while keeping the old one (this list replaces the generated one), run
   the playbook on the existing server, then change `rke2_domain`:

   ```yaml
   rke2_config_extra:
     tls-san: [rke01.example.com, rke.example.com]
   ```
2. Add two servers to `[rke2_servers]` (no `rke2_seed_server`).
3. Run `ansible-playbook playbooks/rke2.yml --limit rke2_servers --ask-vault-pass`.

Always go from 1 to 3 servers, never 2: etcd needs a majority.

## Configuration

Version, token, registration address and host prerequisites are shared with
worker nodes and documented in [`rke2/common`](../common/README.md).

### Variables

| Variable | Default | Description |
|---|---|---|
| `rke2_seed_server` | `false` | `true` on exactly one server, the one that creates the cluster |
| `rke2_ingress_controller` | `[]` | e.g. `[traefik]`. Empty means RKE2's default (Traefik from v1.36, ingress-nginx before) |
| `rke2_config_extra` | `{}` | Extra keys for the server's `/etc/rancher/rke2/config.yaml`. These replace generated keys with the same name |

### Behavior

1. **Prerequisites** (from `rke2/common`): NetworkManager rule, firewalld
   and nm-cloud-setup turned off, config directory.
2. **Install**: runs the official installer with `INSTALL_RKE2_TYPE=server`,
   once. On RHEL-family hosts this installs the `rke2-server` RPM, including
   the SELinux policy.
3. **Configure**: writes `/etc/rancher/rke2/config.yaml` with the token,
   `tls-san`, kubeconfig mode `0600` and, on joining servers, the `server:`
   URL. With `rke2_expose_control_plane_metrics` it also adds
   `etcd-expose-metrics` and the metrics bind addresses for
   controller-manager, scheduler and kube-proxy. Keys in
   `rke2_config_extra` with the same name replace these. A config change
   restarts `rke2-server`.
4. **Start and wait**: enables `rke2-server` and waits until the API answers
   `/readyz`.
5. **Shell convenience**: adds `KUBECONFIG` and RKE2's `bin` directory to
   root's `.bashrc`.

### Examples

Pin a version and use Cilium instead of Canal:

```yaml
rke2_version: v1.36.4+rke2r1
rke2_config_extra:
  cni: cilium
```

Use Traefik on a cluster older than v1.36 (needed by the Knative role):

```yaml
rke2_ingress_controller: [traefik]
```

### Operational Notes

- Use 1 or 3 servers. etcd needs a majority, so 2 servers are less
  available than 1. Add capacity with worker nodes instead.
- Workloads can also run on servers. To keep them off, add
  `node-taint: ["CriticalAddonsOnly=true:NoExecute"]` through
  `rke2_config_extra` and make sure you have worker nodes.
- Upgrades: change `rke2_version`. The role doesn't re-run the installer on
  a host that already has RKE2; use RKE2's upgrade procedure
  (https://docs.rke2.io/upgrades/manual_upgrade).
