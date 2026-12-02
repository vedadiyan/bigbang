# os/init

Prepares a RHEL-family host for the other roles in this project.

## Overview

A small base role that updates the operating system and installs the
packages and Python libraries the rest of the project depends on.

## Purpose

- **RKE2** needs extra kernel modules (`kernel-modules-extra`) for its
  container networking.
- **Quay** needs `setfacl` (`acl`) to give the Quay user access to its
  storage directory.
- The **`kubernetes.core`** Ansible modules run on the target host and need
  Python's `kubernetes` package there.

## References

- Ansible `dnf` module: https://docs.ansible.com/ansible/latest/collections/ansible/builtin/dnf_module.html
- Ansible `pip` module: https://docs.ansible.com/ansible/latest/collections/ansible/builtin/pip_module.html
- `kubernetes.core` requirements: https://docs.ansible.com/ansible/latest/collections/kubernetes/core/docsite/kubernetes_scenarios/k8s_intro.html

## Quick Start

```yaml
- hosts: all
  become: true
  roles:
    - os/init
```

## Advanced Setup

### Separate Update Windows

Skip package upgrades during regular runs and apply them in a maintenance
window instead:

```yaml
# inventory/group_vars/all.yml
os_init_upgrade_packages: false
```

```bash
# maintenance window: one host at a time, reboot if a new kernel came in
ansible rke2 -b -f 1 -m ansible.builtin.dnf -a "name=* state=latest"
ansible rke2 -b -f 1 -m ansible.builtin.reboot
```

### Extra Packages

Add packages for every host, or only for a group:

```yaml
# inventory/group_vars/rke2.yml
os_init_packages:
  - kernel-modules-extra
  - acl
  - python3-pip
  - iscsi-initiator-utils      # Longhorn
  - nfs-utils                  # Longhorn backups to NFS
```

Keep the defaults in the list: the other roles rely on them.

## Configuration

| Variable | Default | Description |
|---|---|---|
| `os_init_upgrade_packages` | `true` | Upgrade every installed package (`dnf upgrade`) on each run |
| `os_init_packages` | `kernel-modules-extra`, `acl`, `python3-pip` | OS packages to install |
| `os_init_pip_packages` | `kubernetes` | Python packages to install with pip |

### Operational Notes

- A package upgrade can install a new kernel. This role doesn't reboot. Check with
  `dnf needs-restarting -r` and reboot when convenient, or set
  `os_init_upgrade_packages: false` to manage updates separately.
- PyYAML isn't installed through pip: the OS package `python3-pyyaml`
  already provides it, and changing it with pip can break system tools.
- To undo the Python changes later, use [`os/cleanup`](../cleanup/README.md).
