# auxiliary/common

Prepares a host to run services in Podman outside the RKE2 cluster. Every
role under `auxiliary/` (except Quay, which predates it) depends on it,
including [`databases/common`](../databases/common/README.md).

## Overview

Installs Podman, enables `podman-restart.service` (starts containers with
`restart_policy: always` after a reboot) and creates the base directory. Its
`firewall` task file opens a service's ports in firewalld, either to every
source or only to listed networks.

## Purpose

One place for host preparation and firewall handling, so service roles deal
only with their own containers.

## References

- Podman: https://podman.io — https://docs.podman.io
- `ansible.posix.firewalld`: https://docs.ansible.com/ansible/latest/collections/ansible/posix/firewalld_module.html
- firewalld rich rules: https://firewalld.org/documentation/man-pages/firewalld.richlanguage.html

## Quick Start

Not run on its own; it runs as a dependency of the service roles.

## Advanced Setup

### Restricting Who Can Connect

Loki, etcd and TiKV have no authentication of their own, so limit their
ports to the networks that need them. In `inventory/group_vars/auxiliary.yml`
(or a single group's file):

```yaml
auxiliary_firewall_sources:        # non-database services
  - 10.42.0.0/16                   # RKE2 pods (as seen through the nodes)
  - 192.168.169.0/24               # RKE2 nodes and admins
databases_firewall_sources:        # roles under auxiliary/databases
  - 192.168.169.0/24
```

With a list set, each port gets one rich rule per network instead of being
opened to everyone. Rules added earlier for an empty list stay in place;
remove them with `firewall-cmd --permanent --remove-port=<port>/tcp`.

### Firewall Managed Elsewhere

```yaml
auxiliary_manage_firewall: false
```

## Configuration

### Variables

| Variable | Default | Description |
|---|---|---|
| `auxiliary_base_dir` | `/opt/auxiliary` | Parent directory; each service uses `<base>/<service>` |
| `auxiliary_manage_firewall` | `true` | Open service ports in firewalld when firewalld is running |
| `auxiliary_firewall_sources` | `[]` | Networks allowed to connect; empty opens the ports to every source |

### Behavior

- `tasks/main.yml`: installs `podman` with dnf, enables
  `podman-restart.service`, creates `auxiliary_base_dir`.
- `tasks/firewall.yml`: takes `auxiliary_ports` (`8080` means TCP;
  `"7946/udp"` for UDP) and opens them permanently and immediately, or adds
  rich rules for each network in `auxiliary_firewall_sources`.

## Operational Notes

- Every service runs with host networking, so its ports are the host's
  ports; two services on one host must not share a port.
