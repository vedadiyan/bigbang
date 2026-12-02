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

## Advanced Setup

### Scanning Workloads and Manifests

```bash
# One namespace
kubescape scan --include-namespaces production

# Manifests or Helm charts before they are deployed
kubescape scan ./manifests/
kubescape scan ./charts/myapp/
```

### Reports and CI Gates

```bash
# Machine-readable results
kubescape scan framework nsa --format json --output /root/nsa.json

# Fail (non-zero exit) when compliance is under 80%
kubescape scan framework nsa --compliance-threshold 80
```

### Scheduled Scans

For a nightly report on the first server, add a cron entry:

```bash
cat > /etc/cron.d/kubescape <<'CRON'
0 2 * * * root KUBECONFIG=/etc/rancher/rke2/rke2.yaml /usr/local/bin/kubescape scan --format json --output /var/log/kubescape-$(date +\%F).json >/dev/null 2>&1
CRON
```

For continuous scanning inside the cluster, use the Kubescape operator
instead (see Operational Notes).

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
