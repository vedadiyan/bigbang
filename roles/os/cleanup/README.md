# os/cleanup

Removes the tooling that [`os/init`](../init/README.md) installed only for
Ansible's sake.

## Overview

A teardown role for hosts that no longer need to be managed by the
`kubernetes.core` modules, for example after the cluster is built and handed
over.

## Purpose

It removes the Python `kubernetes` package, then pip itself, so a production
host keeps fewer packages than it needs to run.

## References

- Ansible `pip` module: https://docs.ansible.com/ansible/latest/collections/ansible/builtin/pip_module.html
- Ansible `dnf` module: https://docs.ansible.com/ansible/latest/collections/ansible/builtin/dnf_module.html

## Quick Start

```yaml
- hosts: rke2_servers
  become: true
  roles:
    - os/cleanup
```

## Configuration

| Variable | Default | Description |
|---|---|---|
| `os_cleanup_pip_packages` | `kubernetes` | Python packages to remove |
| `os_cleanup_packages` | `python3-pip` | OS packages to remove |

### Operational Notes

- Order matters: Python packages are removed **before** pip, because
  Ansible's pip module needs pip to run.
- After this role runs, the Kubernetes roles (MetalLB, Knative, SeaweedFS)
  can't run against the host until `os/init` runs again.
- System Python libraries such as PyYAML are left alone; the OS needs them.
