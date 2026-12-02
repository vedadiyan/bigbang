# rke2/common

Shared settings, host prerequisites and the installer for every RKE2 node,
servers and workers alike.

## Overview

A dependency role. [`rke2/init-master`](../init-master/README.md) and
[`rke2/init-worker`](../init-worker/README.md) both list it in
`meta/main.yml`, so its defaults apply to both node types and its
prerequisite tasks run before either one is configured. It also provides
`tasks/install.yml`, which installs RKE2 as a server or an agent.

## Purpose

- It keeps the settings that must match across the cluster (version, token,
  registration address) in one place.
- It applies RKE2's documented host prerequisites the same way on every
  node.

## References

- Project: https://github.com/rancher/rke2
- Documentation: https://docs.rke2.io
- Known issues (NetworkManager, firewalld, nm-cloud-setup): https://docs.rke2.io/known_issues
- Install script options: https://docs.rke2.io/install/configuration#configuring-the-linux-installation-script
- Ansible role dependencies: https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse_roles.html#using-role-dependencies

## Quick Start

Nothing to call directly. Set the shared values once for all RKE2 nodes, in
`inventory/group_vars/rke2.yml` (the `[rke2:children]` group covers servers
and workers):

```yaml
rke2_domain: rke.example.com
rke2_version: v1.36.4+rke2r1
```

and the token in an ansible-vault file:

```yaml
rke2_token: "<openssl rand -hex 32>"
```

## Configuration

### Variables

| Variable | Default | Description |
|---|---|---|
| `rke2_token` | `""` (required) | Shared cluster secret; identical on every node |
| `rke2_domain` | `rke.local` | Server address nodes register with (DNS name, VIP or load balancer); also in the API certificate |
| `rke2_supervisor_port` | `9345` | Registration port on the servers |
| `rke2_version` | `""` | Exact version such as `v1.36.4+rke2r1`. Empty = newest in `rke2_channel` |
| `rke2_channel` | `stable` | Release channel used when no version is pinned |
| `rke2_configure_networkmanager` | `true` | Stop NetworkManager from managing CNI interfaces |
| `rke2_disable_firewalld` | `true` | Stop and disable firewalld |
| `rke2_disable_nm_cloud_setup` | `true` | Stop and disable nm-cloud-setup |
| `rke2_expose_control_plane_metrics` | `false` | Serve etcd, controller-manager, scheduler and kube-proxy metrics on the node address, for Prometheus |
| `rke2_wait_timeout` | `600` | Seconds to wait for services to come up |

### Behavior

`tasks/main.yml` (runs automatically as a dependency):

1. Checks that `rke2_token` and `rke2_domain` are set.
2. Adds `/etc/NetworkManager/conf.d/rke2-canal.conf`, so NetworkManager
   ignores Canal's interfaces, and reloads NetworkManager.
3. Stops and disables firewalld and nm-cloud-setup when present. Both
   break pod networking.
4. Creates `/etc/rancher/rke2`.

`tasks/install.yml` (called by the node roles with `rke2_install_type`
set to `server` or `agent`):

1. Skips the install if the `rke2-<type>` systemd unit already exists
   (`/usr/lib/systemd/system` for RPM installs, `/usr/local/lib/systemd/system`
   for tarball installs).
2. Otherwise runs the official installer with `INSTALL_RKE2_TYPE`, the
   channel and, when set, the pinned version. `pipefail` makes a failed
   download fail the task. On RHEL-family hosts the installer uses RPMs,
   including the SELinux policy.

### Operational Notes

- Keep `rke2_version` identical across servers and workers. Kubernetes
  allows workers to lag servers by a limited number of minor versions, but
  never to be newer.
- `rke2_expose_control_plane_metrics` makes etcd (2381) and kube-proxy
  (10249) metrics reachable on the node network without authentication.
  Controller-manager and scheduler metrics still require a token. It's
  used together with `prometheus_scrape_rke2_control_plane` in
  [`rke2/components/prometheus`](../components/prometheus/README.md).
- If the NetworkManager rule is added to a node that already runs RKE2,
  reboot the node (a reload isn't enough at that point, per RKE2's docs).
