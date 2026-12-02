# rke2/registries

Configures the container registries every RKE2 node pulls from: private
registries such as the project's Quay, registry mirrors, credentials and
TLS settings.

## Overview

RKE2's containerd reads its registry settings from
`/etc/rancher/rke2/registries.yaml` when RKE2 starts. The file has two
sections:

- **`mirrors`**: for each registry name used in image references, the
  endpoints to pull from, tried in order. Optional rewrite rules change the
  image path for those endpoints.
- **`configs`**: per endpoint host, the credentials (`username`/`password`)
  and TLS settings (CA, client certificate, skip verification).

This role generates that file from one list, `rke2_registries`. It
installs any CA certificates you give inline, optionally adds `/etc/hosts`
entries, and restarts RKE2 on nodes where the file changed.

## Purpose

- Pull workload images from the private Quay registry
  ([`auxiliary/registry/quay`](../../auxiliary/registry/quay/README.md)) on every node,
  without `imagePullSecrets` in each namespace.
- Route public images (Docker Hub, ghcr.io, …) through a local mirror or
  Quay proxy cache, avoiding rate limits and keeping working when the
  internet doesn't.
- Trust registries signed by an internal CA.

## References

- RKE2 private registry configuration: https://docs.rke2.io/install/private_registry
- registries.yaml types (wharfie): https://github.com/rancher/wharfie/blob/main/pkg/registries/types.go
- Using Quay (robot accounts, proxy cache organisations): https://docs.projectquay.io/use_quay.html

## Quick Start

In `inventory/group_vars/rke2.yml` (servers and workers; password in
ansible-vault):

```yaml
rke2_registries:
  - name: quay.example.com:8080
    endpoint: http://quay.example.com:8080     # Quay from auxiliary/registry/quay serves plain HTTP
    username: "myorg+k8s"                       # Quay robot account
    password: "<robot token>"

rke2_registries_hosts_entries:                   # only if the name has no DNS record
  - ip: 192.168.169.25
    names: [quay.example.com]
```

New clusters pick it up from `playbooks/rke2.yml`, which runs this role
before RKE2 starts. On an existing cluster:

```bash
ansible-playbook playbooks/registries.yml --ask-vault-pass
```

Then use the images directly:

```yaml
containers:
  - name: app
    image: quay.example.com:8080/myorg/app:1.0
```

## Advanced Setup

### End to End: Pulling from the Project's Quay

1. Deploy Quay ([`auxiliary/registry/quay`](../../auxiliary/registry/quay/README.md)) and
   create an organisation, e.g. `myorg`.
2. In Quay, create a robot account (*myorg → Robot Accounts*, e.g.
   `myorg+k8s`), give it **Read** on the repositories, and copy its token.
3. Put the entry in `inventory/group_vars/rke2.yml`, with the token in the
   vault file:

   ```yaml
   rke2_registries:
     - name: quay.example.com:8080
       endpoint: http://quay.example.com:8080
       username: "myorg+k8s"
       password: "{{ vault_quay_robot_token }}"
   rke2_registries_hosts_entries:              # skip if DNS resolves the name
     - ip: 192.168.169.25
       names: [quay.example.com]
   ```

4. Apply it:
   - **New cluster:** `ansible-playbook playbooks/rke2.yml --ask-vault-pass`
     (registries are written before RKE2 first starts).
   - **Running cluster:**
     `ansible-playbook playbooks/registries.yml --ask-vault-pass`
     (one node at a time).
5. **Verify** on any node by pulling directly through containerd:

   ```bash
   /var/lib/rancher/rke2/bin/crictl \
     --runtime-endpoint unix:///run/k3s/containerd/containerd.sock \
     pull quay.example.com:8080/myorg/app:1.0
   cat /etc/rancher/rke2/registries.yaml      # the generated file
   ```

### Rotating Registry Credentials

1. Create a new robot token in Quay (keep the old one valid).
2. Update the password in the vault file.
3. Run `ansible-playbook playbooks/registries.yml --ask-vault-pass`.
4. When every node has been updated, revoke the old token.

### Air-Gapped Clusters

Mirror every image the cluster needs into the internal registry, then stop
nodes falling back to the internet:

```yaml
# inventory/group_vars/rke2.yml
rke2_registries:
  - name: registry.internal:5000
    ca_cert: "{{ lookup('file', 'files/internal-ca.pem') }}"
    mirror_for:
      - registry: docker.io
      - registry: quay.io
      - registry: ghcr.io
      - registry: registry.k8s.io
```

```yaml
# inventory/group_vars/rke2_servers.yml
rke2_config_extra:
  system-default-registry: registry.internal:5000
  disable-default-registry-endpoint: true
# inventory/group_vars/rke2_workers.yml
rke2_worker_config_extra:
  disable-default-registry-endpoint: true
```

RKE2's own images must also be in the registry; RKE2 publishes their list
with each release (`rke2-images-all.linux-amd64.txt`).

## Configuration

### Variables

| Variable | Default | Description |
|---|---|---|
| `rke2_registries` | `[]` | Registries; fields below |
| `rke2_registries_hosts_entries` | `[]` | `/etc/hosts` lines: `ip` and `names` (list). Empty removes the managed block |

### Registry Fields

| Field | Required | Description |
|---|---|---|
| `name` | yes | Registry as written in image references, `host[:port]` (e.g. `quay.example.com:8080`) |
| `endpoint` | no | URL to pull from. Default `https://<name>`. Use `http://` for registries without TLS, such as Quay from `auxiliary/registry/quay` |
| `username`, `password` | no | Basic-auth credentials (Quay robot account, registry user) |
| `ca_cert` | no | PEM content of the CA that signed the registry certificate; installed under `/etc/rancher/rke2/registries.d/` |
| `ca_file` | no | Path of a CA file already on the nodes (instead of `ca_cert`) |
| `cert_file`, `key_file` | no | Client certificate and key paths on the nodes, for mutual TLS |
| `insecure_skip_verify` | no | Skip TLS verification. Avoid outside of tests |
| `mirror_for` | no | Other registries this endpoint also serves, each with `registry` and optional `rewrite` (regex → replacement) |

### Behavior

1. Validates every entry: a `name`, an `http://` or `https://` endpoint,
   credential and certificate pairs, `mirror_for` entries with a `registry`.
2. Manages a marked block of `/etc/hosts` lines.
3. Writes inline CA certificates, then `/etc/rancher/rke2/registries.yaml`
   (mode `0600`, because it holds credentials):
   - `mirrors.<name>` points at the registry's endpoint.
   - For every `mirror_for` entry, the endpoint is **appended** to that
     registry's endpoint list, so several mirrors are tried in the order
     listed, and RKE2 still falls back to the upstream registry last.
     Rewrites are merged per registry.
   - `configs` are keyed by the host and port of the endpoint: the address
     containerd actually connects to.
4. If anything changed and RKE2 is running on the node, restarts
   `rke2-server` or `rke2-agent` right away. Nodes where RKE2 isn't running
   yet are skipped; they read the file on first start.

`playbooks/registries.yml` applies changes one node at a time, servers
first, so etcd keeps its majority and workloads move gradually.

### Examples

Docker Hub through a Quay proxy-cache organisation. Enable
`quay_feature_proxy_cache` in `auxiliary/registry/quay` and create an organisation,
e.g. `dockerhub`, with Docker Hub as its upstream:

```yaml
rke2_registries:
  - name: quay.example.com:8080
    endpoint: http://quay.example.com:8080
    username: "dockerhub+k8s"
    password: "<robot token>"
    mirror_for:
      - registry: docker.io
        rewrite:
          "^(.*)$": "dockerhub/$1"     # docker.io/library/nginx -> quay.example.com:8080/dockerhub/library/nginx
```

Internal registry with its own CA, mirroring ghcr.io:

```yaml
rke2_registries:
  - name: registry.internal:5000
    ca_cert: "{{ lookup('file', 'files/internal-ca.pem') }}"
    mirror_for:
      - registry: ghcr.io
```

### Operational Notes

- **Restarts**: RKE2 has to restart to apply registry changes. Running pods
  keep running, but the node's kubelet and container runtime restart. On
  servers this includes the control plane, which is why the standalone
  playbook goes one node at a time.
- **Plain HTTP**: Quay from `auxiliary/registry/quay` has no TLS, so credentials
  cross the network unencrypted. Put TLS in front of Quay for production
  and switch `endpoint` to `https://`.
- **Fallback**: RKE2 always tries the upstream registry last. To forbid
  that (air-gapped clusters), set `disable-default-registry-endpoint: true`
  through `rke2_config_extra` / `rke2_worker_config_extra`.
- **RKE2's own images**: this role covers workload images. To pull RKE2's
  system images from a private registry, set `system-default-registry` in
  the RKE2 config (`rke2_config_extra`) and mirror those images there.
- **Removing a registry**: delete it from `rke2_registries` and run the
  playbook. The file is regenerated in full, and stale CA files are
  harmless.
