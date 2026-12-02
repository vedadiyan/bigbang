# rke2/components/confidential-containers

Installs Confidential Containers (CoCo) on selected RKE2 nodes: Kata
Containers runtimes that run pods inside hardware-isolated, attestable
virtual machines.

## Overview

[Confidential Containers](https://confidentialcontainers.org) (a CNCF
sandbox project) runs each pod in a lightweight VM backed by a Trusted
Execution Environment (TEE): Intel TDX or AMD SEV-SNP. The VM's memory is
encrypted by the CPU, so neither the host, the hypervisor nor the
cluster administrator can read or tamper with the workload. Container
images are pulled inside the VM, not on the host. With attestation (the
Trustee service, not installed by this role), secrets and image keys are
released only to workloads that prove they run in a genuine TEE.

Pods opt in by setting a `runtimeClassName`; everything else on the node
keeps using the normal runtime.

## Purpose

Running sensitive workloads (keys, regulated data, models) on the platform
without trusting the node operators or a compromised host. On nodes
without TEE hardware, the `kata-qemu-coco-dev` runtime provides the same
workflow for development and testing, without the confidentiality
guarantees.

## References

- Project: https://github.com/confidential-containers/confidential-containers
- Documentation and quick start: https://github.com/confidential-containers/confidential-containers/blob/main/quickstart.md
- Helm chart: https://github.com/confidential-containers/charts
- Running a workload without TEE hardware: https://github.com/confidential-containers/confidential-containers/blob/main/guides/coco-dev.md
- Troubleshooting: https://github.com/confidential-containers/confidential-containers/blob/main/guides/troubleshooting.md
- Release notes: https://github.com/confidential-containers/confidential-containers/tree/main/releases
- Trustee (attestation and key broker): https://github.com/confidential-containers/trustee
- Kata Containers: https://katacontainers.io

## Quick Start

Choose the nodes, in `inventory/hosts.ini`:

```ini
[coco_nodes]
wrk01
```

```bash
ansible-playbook playbooks/confidential-containers.yml
kubectl get runtimeclass
```

Run a pod in a confidential VM. On a node without TEE hardware, use the dev
runtime:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-coco
spec:
  runtimeClassName: kata-qemu-coco-dev     # kata-qemu-tdx / kata-qemu-snp on TEE hardware
  containers:
    - name: nginx
      image: docker.io/library/nginx:stable
```

The image is pulled inside the VM: `crictl images` on the node won't list
it.

## Advanced Setup

### Development Deployment (No TEE Hardware)

Runs the full Confidential Containers workflow (pods in Kata VMs, image
pull inside the guest) without memory encryption. Useful for building and
testing workloads.

1. Any worker with KVM (`ls /dev/kvm`) in `[coco_nodes]`.
2. Install only the dev runtimes:

   ```yaml
   # inventory/group_vars/rke2_servers.yml
   coco_shims: [qemu-coco-dev]
   ```

3. `ansible-playbook playbooks/confidential-containers.yml`
4. Run the Quick Start pod with `runtimeClassName: kata-qemu-coco-dev`.

### Production Deployment (Intel TDX or AMD SEV-SNP)

1. **Prepare the hosts** following the vendor guide (BIOS settings, host
   kernel and firmware). Confirm on each node:

   ```bash
   dmesg | grep -i tdx          # Intel: TDX module initialization messages
   dmesg | grep -i sev          # AMD: SEV-SNP enabled messages
   ```

2. **Dedicated nodes.** Put only those nodes in `[coco_nodes]`, and taint
   them so ordinary pods stay off:

   ```ini
   [coco_nodes]
   tee01
   tee02
   ```

   ```yaml
   # inventory/host_vars/tee01.yml (and tee02)
   rke2_worker_node_taints: ["confidential=true:NoSchedule"]
   ```

3. **Runtimes** for your hardware only:

   ```yaml
   coco_shims: [qemu-tdx]       # or [qemu-snp]
   ```

   If the nodes enforce SELinux and the runtime needs it, set
   `coco_selinux_permissive: true` (see Operational Notes).

4. **Deploy:** `ansible-playbook playbooks/confidential-containers.yml`.
5. **Verify** a pod runs inside a VM: the kernel it reports differs from
   the node's.

   ```yaml
   apiVersion: v1
   kind: Pod
   metadata: {name: tdx-test}
   spec:
     runtimeClassName: kata-qemu-tdx
     tolerations: [{key: confidential, operator: Equal, value: "true", effect: NoSchedule}]
     containers:
       - name: c
         image: docker.io/library/busybox
         command: [sh, -c, "uname -r; sleep 3600"]
   ```

   ```bash
   kubectl get pod tdx-test -o wide        # Running on tee01/tee02
   kubectl logs tdx-test                   # guest kernel
   ssh tee01 uname -r                      # host kernel: different
   ```

6. **Attestation.** Deploy Trustee (KBS) and point workloads at it before
   placing secrets in confidential pods.

## Configuration

### Variables

| Variable | Default | Description |
|---|---|---|
| `coco_chart` | `oci://ghcr.io/confidential-containers/charts/confidential-containers` | Chart (OCI) |
| `coco_chart_version` | `0.23.0` | Chart version (Kata Containers 4.2.0) |
| `coco_release` | `coco` | Release name |
| `coco_namespace` | `coco-system` | Namespace for the Kata installer |
| `coco_kubeconfig` | `/etc/rancher/rke2/rke2.yaml` | Kubeconfig on the servers |
| `coco_node_group` | `coco_nodes` | Inventory group of the nodes that run confidential pods |
| `coco_node_label` | `confidential-computing=enabled` | Label put on those nodes; the installer only runs where it's set |
| `coco_shims` | `qemu-tdx`, `qemu-snp`, `qemu-coco-dev`, `qemu-coco-dev-runtime-rs` | Runtimes to install; each becomes RuntimeClass `kata-<shim>` |
| `coco_selinux_permissive` | `false` | Allow the role to switch enforcing nodes to SELinux permissive |
| `coco_values_extra` | `{}` | Extra chart values, deep-merged over the generated ones |
| `coco_wait_timeout` | `900` | Seconds for the Helm install and the runtime class check |

### Runtimes

| RuntimeClass | Requires | Confidential |
|---|---|---|
| `kata-qemu-tdx` | Intel CPU with TDX, TDX-enabled host kernel and firmware | Yes |
| `kata-qemu-snp` | AMD EPYC with SEV-SNP, SNP-enabled host kernel and firmware | Yes |
| `kata-qemu-coco-dev` | KVM only | **No**: same workflow, no memory encryption |
| `kata-qemu-coco-dev-runtime-rs` | KVM only | **No**: as above, with the Rust shim |
| `kata-qemu-nvidia-gpu-tdx` / `-snp` | TEE plus a confidential-computing NVIDIA GPU | Yes (opt-in) |

The chart also enables the two GPU runtimes by default. This role lists
every one of them explicitly, so only those in `coco_shims` are installed.

### Behavior

`playbooks/confidential-containers.yml` runs two plays:

1. **Each host in `coco_nodes`** (`tasks/prerequisites.yml`):
   - Requires `/dev/kvm`: Kata runs each pod in a VM.
   - Checks SELinux. CoCo requires it not enforcing. On an enforcing node
     the play stops with an explanation, unless `coco_selinux_permissive`
     is `true`, in which case the node is switched to permissive.
   - Labels the Kubernetes node with `coco_node_label` (through the first
     server).
2. **First server** (`tasks/main.yml`):
   - Applies a `HelmChart` in `kube-system`. RKE2's helm-controller pulls
     the chart from the OCI registry. The values set
     `k8sDistribution: rke2`, so the installer writes RKE2's containerd
     configuration rather than the default path. The installer DaemonSet
     is restricted to the labelled nodes. `failurePolicy: abort` keeps a
     failed upgrade from triggering an uninstall, which would remove the
     runtimes from every node.
   - Waits for RuntimeClass `kata-<shim>` for each enabled shim. The
     installer creates them after it has set up the nodes.

### Examples

Development cluster without TEE hardware, RHEL nodes:

```yaml
coco_shims: [qemu-coco-dev]
coco_selinux_permissive: true
```

Make Kata's default `kata` RuntimeClass use TDX (chart values):

```yaml
coco_values_extra:
  kata-as-coco-runtime:
    defaultShim:
      amd64: qemu-tdx
```

### Operational Notes

- **Hardware**: the role installs the runtimes but not the host side of a
  TEE. TDX and SEV-SNP need a supported CPU, firmware settings, and a host
  kernel with TEE support (see the platform guides linked from the
  quick start). On nodes without it, only the `coco-dev` runtimes work.
- **SELinux**: running nodes permissive reduces host protection for every
  workload on them. Keep `coco_nodes` to dedicated nodes.
- **Kubewarden**: the installer runs privileged in `coco-system`. That
  namespace is in the Kubewarden role's default exemptions. Keep them in
  sync if you rename it.
- **Attestation**: confidentiality without attestation protects memory,
  but workloads can't prove where they run. Deploy Trustee (KBS) and
  configure the workloads to use it for encrypted images, signed images
  and sealed secrets.
- **Limitations**: per the release notes, a secure Kata agent policy may
  block commands such as `kubectl exec`. Containerd older than v2.3 may
  have problems with guest image pull; RKE2 1.36 ships containerd 2.3.
- **Version**: CoCo 0.24.0 has been announced, but its chart release (and
  git tag) wasn't published when this role was written. Move
  `coco_chart_version` to `0.24.0` once
  `helm show chart oci://ghcr.io/confidential-containers/charts/confidential-containers --version 0.24.0`
  works.
- **Uninstalling**: delete the HelmChart, which removes the runtimes and
  RuntimeClasses, before removing nodes from `coco_nodes`. Remove the node
  label by hand.
