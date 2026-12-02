# databases/common

Prepares a host to run database containers with Podman. Every role under
`databases/` depends on it.

## Overview

Installs Podman, enables `podman-restart.service` (restarts containers that
have `restart_policy: always` after a reboot) and creates the base data
directory. It also provides a `firewall` task file that the database roles
call to open their ports.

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

## Configuration

### Variables

| Variable | Default | Description |
|---|---|---|
| `databases_base_dir` | `/opt/databases` | Parent directory; each database uses `<base>/<db>` |
| `databases_manage_firewall` | `true` | Open each database's ports in firewalld when firewalld is running |

### Behavior

- `tasks/main.yml`: installs `podman` with dnf, enables and starts
  `podman-restart.service`, creates `databases_base_dir`.
- `tasks/firewall.yml`: takes `databases_ports` (a list of TCP ports) and
  opens each one permanently and immediately. Skipped when
  `databases_manage_firewall` is false or firewalld is not running.

### Examples

Calling the firewall tasks from another role:

```yaml
- name: Open service ports
  ansible.builtin.include_role:
    name: databases/common
    tasks_from: firewall
  vars:
    databases_ports: [5432]
```

## Operational Notes

- The package step uses dnf, matching the RHEL-family hosts used by the
  rest of the project.
- Ports are opened to every source. Restrict sources with firewalld zones
  or rich rules if the hosts are reachable from untrusted networks.
