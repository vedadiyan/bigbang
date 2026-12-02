# auxiliary/databases/common

Prepares a host to run database containers with Podman. Every role under
`databases/` depends on it; it builds on [`auxiliary/common`](../../common/README.md).

## Overview

Through its dependency on `auxiliary/common`: installs Podman and enables
`podman-restart.service` (restarts containers that have
`restart_policy: always` after a reboot). Itself: creates the base data
directory, and provides a `firewall` task file that the database roles call
to open their ports.

## Purpose

Keeps host preparation in one place so each database role only deals with
its own containers.

## References

- Podman: https://podman.io — https://docs.podman.io
- `podman-restart.service`: https://docs.podman.io/en/latest/markdown/podman-start.1.html
- `ansible.posix.firewalld`: https://docs.ansible.com/ansible/latest/collections/ansible/posix/firewalld_module.html

## Quick Start

Not run on its own: it runs as a dependency of the database roles.

```bash
ansible-playbook playbooks/databases.yml --ask-vault-pass
```

## Advanced Setup

### Data on a Dedicated Disk

Mount the data disk before the first run and point `databases_base_dir`
at it, in `inventory/group_vars/databases.yml` (all database hosts) or in
a host's variables:

```yaml
databases_base_dir: /data/databases
```

With SELinux enforcing, the roles mount volumes with `:Z`, so Podman
relabels the directories; no manual `semanage` step is needed.

### Firewall Managed Elsewhere

If firewalld rules come from another tool, or the hosts use a different
firewall, turn this off and open the ports yourself (each database README
lists its ports):

```yaml
databases_manage_firewall: false
```

### Restricting Sources

By default the ports are open to every source. To allow only specific
networks, list them; each port then gets one firewalld rich rule per
network:

```yaml
# inventory/group_vars/databases.yml
databases_firewall_sources:
  - 10.42.0.0/16          # RKE2 pods (as seen through the nodes)
  - 192.168.169.0/24      # RKE2 nodes and admins
  - 10.10.0.0/24          # database replication network
```

Ports opened earlier to everyone stay open; remove them with
`firewall-cmd --permanent --remove-port=<port>/tcp && firewall-cmd --reload`.

## Configuration

### Variables

| Variable | Default | Description |
|---|---|---|
| `databases_base_dir` | `/opt/databases` | Parent directory; each database uses `<base>/<db>` |
| `databases_manage_firewall` | `true` | Open each database's ports in firewalld when firewalld is running |
| `databases_firewall_sources` | `[]` | Networks allowed to reach database ports; empty opens them to every source (rich rules otherwise) |

### Behavior

- `meta/main.yml`: depends on `auxiliary/common` (Podman,
  `podman-restart.service`).
- `tasks/main.yml`: creates `databases_base_dir`.
- `tasks/firewall.yml`: takes `databases_ports` (`5432` means TCP,
  `"7946/udp"` for UDP) and passes them, with `databases_manage_firewall`
  and `databases_firewall_sources`, to `auxiliary/common`'s firewall tasks.

### Examples

Calling the firewall tasks from another role:

```yaml
- name: Open service ports
  ansible.builtin.include_role:
    name: auxiliary/databases/common
    tasks_from: firewall
  vars:
    databases_ports: [5432]
```

## Operational Notes

- The package step uses dnf, matching the RHEL-family hosts used by the
  rest of the project.
- Ports are opened to every source unless `databases_firewall_sources` is
  set. Set it whenever the hosts are reachable from untrusted networks.
