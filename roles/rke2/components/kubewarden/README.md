# rke2/components/kubewarden

Installs the Kubewarden admission controller, a policy engine that
validates and mutates Kubernetes requests with policies compiled to
WebAssembly.

## Overview

[Kubewarden](https://www.kubewarden.io) is a Kubernetes dynamic admission
controller (a CNCF sandbox project). Policies are WebAssembly modules,
written in Rust, Go, Rego, CEL or other languages, and distributed as OCI
artifacts from container registries. Components:

- **Controller**: reconciles policy resources and registers the admission
  webhooks.
- **Policy server**: runs the policies and answers admission requests.
- **Audit scanner**: re-checks resources that already exist against the
  policies, and writes the results as OpenReports (`reports.openreports.io`).

Policies are declared with `ClusterAdmissionPolicy`, `AdmissionPolicy`
and their `*Group` variants, and run in `monitor` (report only) or
`protect` (reject) mode.

## Purpose

Guardrails for the cluster: rejecting or flagging privileged pods, host
namespaces, privilege escalation and similar risky settings, and
enforcing your own rules (registries, labels, resource limits) when
objects are created. It complements Kubescape, which audits; Kubewarden
enforces at admission.

## References

- Project: https://github.com/kubewarden/adm-controller
- Documentation: https://docs.kubewarden.io
- Quick start: https://docs.kubewarden.io/admission-controller/latest/en/quick-start.html
- Helm charts: https://github.com/kubewarden/helm-charts
- Policy catalog: https://artifacthub.io/packages/search?kind=13
- Migrating from the three legacy charts: https://docs.kubewarden.io/admission-controller/latest/en/community-specific/howtos/migration/app136-to-app137-migration.html

## Quick Start

```bash
ansible-playbook playbooks/kubewarden.yml
kubectl -n kubewarden get pods
kubectl get clusteradmissionpolicies
```

The recommended policies start in `monitor` mode: nothing is blocked yet.
See what they report:

```bash
kubectl get reports.openreports.io -A
kubectl get clusterreports.openreports.io
```

Once the reports are clean (or the remaining findings are expected),
switch to enforcement:

```yaml
kubewarden_policy_mode: protect
```

## Advanced Setup

### Production Rollout

1. **Install in monitor mode** (the default) with a highly available
   policy server, in `inventory/group_vars/rke2_servers.yml`:

   ```yaml
   kubewarden_policy_mode: monitor
   kubewarden_policy_server_replicas: 2
   ```

   ```bash
   ansible-playbook playbooks/kubewarden.yml
   ```

2. **Let the audit scanner run** (it checks existing resources
   periodically), then list violations:

   ```bash
   kubectl get clusterreports.openreports.io
   kubectl get reports.openreports.io -A
   ```

3. **Fix or exempt.** Fix workloads that can comply. Exempt namespaces
   whose system components legitimately need privileges, keeping the
   defaults in the list:

   ```yaml
   kubewarden_skip_namespaces:
     - metallb-system
     - monitoring
     - seaweedfs
     - coco-system
     - logging
     - longhorn-system           # example: add your own
   ```

4. **Enforce:**

   ```yaml
   kubewarden_policy_mode: protect
   ```

   Run the playbook again, then confirm that a non-compliant pod is
   rejected:

   ```bash
   kubectl run priv-test --image=nginx --privileged --dry-run=server
   # Error from server: admission webhook ... denied the request
   ```

### Air-Gapped Policies

Mirror the policy images from `ghcr.io/kubewarden/policies/*` into an
internal registry (e.g. Quay), then:

```yaml
kubewarden_values_extra:
  recommendedPolicies:
    defaultPoliciesRegistry: quay.example.com:8080
```

### Additional Policies

Browse policies at https://artifacthub.io/packages/search?kind=13 and
apply them as `ClusterAdmissionPolicy` or `AdmissionPolicy` objects. Start
each in `mode: monitor`, as above.

## Configuration

### Variables

| Variable | Default | Description |
|---|---|---|
| `kubewarden_chart_version` | `6.2.0` | `admission-controller` chart version (Kubewarden v1.39) |
| `kubewarden_chart_repo` | `https://charts.kubewarden.io` | Helm repository |
| `kubewarden_release` | `kubewarden-controller` | Release name |
| `kubewarden_namespace` | `kubewarden` | Target namespace |
| `kubewarden_kubeconfig` | `/etc/rancher/rke2/rke2.yaml` | Kubeconfig on the target |
| `kubewarden_policy_server_enabled` | `true` | Deploy the default PolicyServer |
| `kubewarden_policy_server_replicas` | `1` | Policy server replicas |
| `kubewarden_audit_scanner_enabled` | `true` | Periodically audit existing resources |
| `kubewarden_recommended_policies_enabled` | `true` | Install Kubewarden's recommended baseline policies |
| `kubewarden_policy_mode` | `monitor` | `monitor` reports violations; `protect` rejects them |
| `kubewarden_skip_namespaces` | see below | Extra namespaces exempt from the recommended policies |
| `kubewarden_values_extra` | `{}` | Extra chart values, deep-merged over the generated ones |
| `kubewarden_wait_timeout` | `600` | Seconds for the Helm install and each readiness check |

### Behavior

1. Applies a `HelmChart` in `kube-system` for RKE2's helm-controller. It
   uses the unified `admission-controller` chart, which replaces the
   deprecated `kubewarden-crds`, `kubewarden-controller` and
   `kubewarden-defaults` charts and installs CRDs, controller, policy server
   and policies in one release. `failurePolicy: abort` leaves a failed
   upgrade for inspection instead of uninstalling the webhooks and CRDs.
2. Waits for the controller Deployment, then for `policy-server-default`,
   which the controller creates.

### Platform Namespaces

The chart exempts a built-in list of system namespaces from the
recommended policies (`kube-system`, `longhorn-system`, `cert-manager`, …).
Several components of this platform legitimately run privileged pods in
namespaces that list doesn't cover. The role adds them through
`kubewarden_skip_namespaces`:

| Namespace | Component | Why it needs an exemption |
|---|---|---|
| `metallb-system` | MetalLB speaker | Host network, raw sockets for ARP/BGP |
| `monitoring` | Prometheus node-exporter | Host network and PID namespace, host paths |
| `seaweedfs` | SeaweedFS FUSE mount | Privileged, bidirectional mount propagation |
| `coco-system` | Confidential Containers (Kata installer) | Privileged; installs runtimes on the host |
| `logging` | Fluent Bit | Host paths (`/var/log`) to read container and journal logs |

If you changed any of those namespaces in the other roles, change this
list to match. Otherwise `protect` mode will block them.

### Examples

Enforce, with two policy server replicas:

```yaml
kubewarden_policy_mode: protect
kubewarden_policy_server_replicas: 2
```

Add a policy of your own (only images from your Quay registry):

```yaml
apiVersion: policies.kubewarden.io/v1
kind: ClusterAdmissionPolicy
metadata:
  name: trusted-registries
spec:
  module: ghcr.io/kubewarden/policies/trusted-repos:latest
  mode: protect
  rules:
    - apiGroups: [""]
      apiVersions: ["v1"]
      resources: ["pods"]
      operations: ["CREATE", "UPDATE"]
  settings:
    registries:
      allow: ["quay.example.com:8080"]
```

### Operational Notes

- **Start in monitor mode**: switching straight to `protect` on a running
  cluster can block existing controllers when they recreate pods. Review
  the reports (`reports.openreports.io`) first.
- **Policy server availability**: admission requests for the matched
  resources go through the policy server. Run 2+ replicas for production
  so one failing pod doesn't stall deployments.
- **Policy downloads**: policies are pulled from OCI registries
  (`ghcr.io` by default). Air-gapped clusters need them mirrored, for
  example into Quay. See `recommendedPolicies.defaultPoliciesRegistry`.
- **Uninstalling**: CRDs are kept on uninstall
  (`helm.sh/resource-policy: keep`) so policies aren't cascade-deleted.
  Delete the `*.policies.kubewarden.io` CRDs by hand to remove everything.
