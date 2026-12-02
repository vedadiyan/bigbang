# rke2/components/kubescape

Installs the Kubescape CLI on the first RKE2 server.

## Overview

[Kubescape](https://kubescape.io) is an open-source Kubernetes security
scanner (a CNCF project). It checks clusters, manifests and Helm charts
against frameworks such as NSA-CISA, MITRE ATT&CK and the CIS Benchmark,
and scans images for vulnerabilities.

## Purpose

Auditing the RKE2 cluster and the workloads deployed by this project for
misconfigurations.

## References

- Project: https://github.com/kubescape/kubescape
- Documentation: https://kubescape.io/docs/
- CLI installation guide: https://kubescape.io/docs/install-cli/

## Quick Start

```bash
ansible-playbook playbooks/rke2.yml --ask-vault-pass

# on the server, as root
kubescape scan                       # all default frameworks
kubescape scan framework nsa         # one framework
kubescape scan framework cis-v1.10.0 --verbose
```

## Configuration

| Variable | Default | Description |
|---|---|---|
| `kubescape_version` | `v4.0.21` | Release to install |

### Behavior

1. Runs `kubescape version` to see what's installed.
2. If the CLI is missing or a different version, runs the official
   `install.sh` **from the same release tag**, with `-v <version>`. The
   script verifies the binary's checksum and, as root, installs it to
   `/usr/local/bin/kubescape`.

Changing `kubescape_version` upgrades (or downgrades) on the next run.

### Operational Notes

- The CLI uses `KUBECONFIG`, which `rke2/init-master` sets in root's
  `.bashrc`. In other shells, pass `--kubeconfig /etc/rancher/rke2/rke2.yaml`.
- For continuous in-cluster scanning, see the Kubescape operator:
  https://kubescape.io/docs/install-operator/
