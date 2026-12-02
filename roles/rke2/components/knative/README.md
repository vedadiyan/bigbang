# rke2/components/knative

Installs Knative Serving and routes it through RKE2's bundled Traefik.

## Overview

[Knative Serving](https://knative.dev/docs/serving/) runs stateless HTTP
workloads on Kubernetes with request-driven autoscaling, including scale to
zero, and revision-based traffic splitting.

## Purpose

It lets you deploy containers as serverless services (`kn service create`
or a `Service` manifest) on the RKE2 cluster, reachable at
`<service>.<namespace>.<knative_domain>`.

## References

- Project: https://github.com/knative/serving
- Documentation: https://knative.dev/docs/
- Installing Serving with YAML: https://knative.dev/docs/install/yaml-install/serving/install-serving-with-yaml/
- Traefik's Knative provider: https://doc.traefik.io/traefik/reference/install-configuration/providers/kubernetes/knative/
- Customising RKE2's bundled charts (HelmChartConfig): https://docs.rke2.io/add-ons/helm

## Quick Start

Requires Traefik as RKE2's ingress (the default from RKE2 v1.36; on older
versions set `rke2_ingress_controller: [traefik]`).

```yaml
knative_domain: apps.example.com
```

```bash
ansible-playbook playbooks/rke2.yml --ask-vault-pass
kubectl get pods -n knative-serving
```

Deploy a test service:

```bash
kubectl apply -f - <<'EOF'
apiVersion: serving.knative.dev/v1
kind: Service
metadata:
  name: hello
spec:
  template:
    spec:
      containers:
        - image: ghcr.io/knative/helloworld-go:latest
          env:
            - name: TARGET
              value: World
EOF
kubectl get ksvc hello     # URL: http://hello.default.apps.example.com
```

Point a wildcard DNS record (`*.apps.example.com`) at Traefik's address.

## Configuration

| Variable | Default | Description |
|---|---|---|
| `knative_version` | `knative-v1.24.1` | Knative Serving release tag |
| `knative_domain` | `knative.local` | Base domain for service URLs |
| `knative_kubeconfig` | `/etc/rancher/rke2/rke2.yaml` | Kubeconfig on the target |
| `knative_namespace` | `knative-serving` | Namespace from the upstream manifests |
| `knative_wait_timeout` | `600` | Seconds to wait for CRDs and deployments |

### Behavior

1. Checks that RKE2's Traefik chart is installed, and stops with a clear
   message if it isn't.
2. Creates a `HelmChartConfig` for `rke2-traefik` that turns on Traefik's
   Knative provider (`experimental.knative` and `providers.knative.enabled`).
   `HelmChartConfig` is RKE2's supported way to change a bundled chart:
   changes made directly to its `HelmChart` get overwritten. With the
   provider enabled, the Traefik chart also creates the RBAC it needs.
3. Applies `serving-crds.yaml` and waits until the CRDs are established,
   then applies `serving-core.yaml`.
4. Sets `ingress-class: traefik.ingress.networking.knative.dev` in
   `config-network` and your domain in `config-domain`.
5. Waits for `activator`, `autoscaler`, `controller` and `webhook`.

### Operational Notes

- Knative supports recent Kubernetes minors only. Check the release notes
  when you change `knative_version` or `rke2_version`.
- For HTTPS, see Knative's external-domain-TLS docs:
  https://knative.dev/docs/serving/encryption/external-domain-tls/
