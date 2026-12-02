# rke2/components/metallb

Installs MetalLB so `LoadBalancer` services get real IP addresses on bare
metal.

## Overview

[MetalLB](https://metallb.io) is a load-balancer implementation for
Kubernetes clusters that don't run on a cloud provider. It assigns IPs from
a pool you define and announces them on your network, using either
Layer 2 (ARP/NDP) or BGP.

## Purpose

Without it, `type: LoadBalancer` services (Traefik, or SeaweedFS S3 if you
expose it) stay in `<pending>` on RKE2.

## References

- Project: https://github.com/metallb/metallb
- Documentation: https://metallb.io
- Installation: https://metallb.io/installation/
- Configuration (pools, L2, BGP): https://metallb.io/configuration/

## Quick Start

Pick a free range on the servers' network (outside your DHCP scope):

```yaml
metallb_addresses:
  - 192.168.169.200-192.168.169.220
```

```bash
ansible-playbook playbooks/rke2.yml --ask-vault-pass
kubectl get ipaddresspools,l2advertisements -n metallb-system
```

## Configuration

| Variable | Default | Description |
|---|---|---|
| `metallb_version` | `v0.16.2` | MetalLB release |
| `metallb_addresses` | `[]` (required) | Ranges or CIDRs to hand out |
| `metallb_pool_name` | `default-pool` | Name of the IPAddressPool |
| `metallb_auto_assign` | `true` | Assign from this pool automatically |
| `metallb_l2_enabled` | `true` | Announce with Layer 2 (ARP/NDP); no router changes needed |
| `metallb_bgp_enabled` | `false` | Announce with BGP to your routers |
| `metallb_bgp_my_asn` | `64512` | The cluster's AS number |
| `metallb_bgp_peers` | `[]` | `name`, `peer_address`, `peer_asn` for each router |
| `metallb_kubeconfig` | `/etc/rancher/rke2/rke2.yaml` | Kubeconfig on the target |
| `metallb_namespace` | `metallb-system` | Namespace from the upstream manifest |
| `metallb_wait_timeout` | `300` | Seconds to wait for the controller |

### Behavior

1. Applies the upstream `metallb-native.yaml` for `metallb_version`.
2. Waits for the `controller` Deployment to be Available.
3. Applies the pool and advertisements on **every** run, so a rebuilt or
   hand-edited configuration is put back. The apply is retried while
   MetalLB's validating webhook is still starting.

### BGP Configuration Example

```yaml
metallb_l2_enabled: false
metallb_bgp_enabled: true
metallb_bgp_my_asn: 64512
metallb_bgp_peers:
  - name: tor1
    peer_address: 192.168.169.1
    peer_asn: 64513
```

### Operational Notes

- Layer 2 mode: one node answers for each service IP, so throughput for a
  single service is limited to that node. Failover takes a few seconds.
- The range must not overlap DHCP or any statically assigned host.
