# auxiliary/security/vault

Runs HashiCorp Vault in Podman with integrated (Raft) storage, as a single
server or as a highly available cluster, and initialises and unseals it.

## Overview

[Vault](https://www.vaultproject.io) stores and controls access to secrets:
static secrets, dynamic database credentials, PKI certificates, encryption
as a service. With integrated storage each server keeps a Raft copy of the
data; one server is **active**, the others are **standbys** that take over
if it fails.

**Licence.** Vault Community Edition is distributed under the Business
Source License 1.1 (since 2023): free to use, including in production,
except to offer a competing hosted service. OpenBao is the open-source fork
if you need an OSI licence.

## Purpose

Central secrets management for the platform and its applications, outside
the cluster it serves.

## References

- Project: https://github.com/hashicorp/vault
- Documentation: https://developer.hashicorp.com/vault/docs
- Integrated storage (Raft): https://developer.hashicorp.com/vault/docs/configuration/storage/raft
- Raft reference architecture: https://developer.hashicorp.com/vault/tutorials/raft/raft-reference-architecture
- Seal/unseal: https://developer.hashicorp.com/vault/docs/concepts/seal
- 2.x release notes: https://developer.hashicorp.com/vault/docs/updates/release-notes
- Image: https://hub.docker.com/r/hashicorp/vault

## Quick Start

```ini
[vault]
sec-vault1 ansible_host=192.168.169.151 ansible_user=root
```

```bash
ansible-playbook playbooks/vault.yml
```

The first run initialises Vault and writes the unseal keys and root token to
`~/.bigbang/vault-init-vault.json` on the machine running Ansible (mode
`0600`). Then:

```bash
export VAULT_ADDR=http://192.168.169.151:8200
vault login        # root token from the file
vault status
```

Move the keys somewhere safe and delete the file (see Advanced Setup).

## Advanced Setup

Settings go in `inventory/group_vars/vault.yml`; certificates and keys in
the vault file.

### Single-Node Deployment

1. **Inventory:** exactly one host in `[vault]`.
2. **TLS** (strongly recommended): a certificate for the host's name.

   ```yaml
   vault_tls_cert: "{{ lookup('file', 'files/vault.crt') }}"
   vault_tls_key: "{{ lookup('file', 'files/vault.key') }}"
   ```

3. **Settings:**

   ```yaml
   vault_mode: single
   vault_key_shares: 5
   vault_key_threshold: 3
   auxiliary_firewall_sources: [192.168.169.0/24, 10.42.0.0/16]
   ```

4. **Deploy:** `ansible-playbook playbooks/vault.yml`
5. **Secure the keys.** Give each unseal key to a different person, or put
   them in ansible-vault as `vault_unseal_keys` so later runs can unseal
   after restarts. Revoke the root token once you have other admin access
   (`vault token revoke <token>`). Delete the init file.
6. **Verify:** `vault status` shows `Sealed false`, `HA Enabled true`.

### Cluster Deployment

**Plan.** An odd number of servers, at least 3 (5 survives two failures).
Each must reach the others on 8200 (API) and 8201 (cluster). Clients use a
load balancer or DNS name in front of all servers; standbys forward
requests to the active server.

1. **Inventory:**

   ```ini
   [vault]
   sec-vault1 ansible_host=192.168.169.151 auxiliary_address=10.20.0.151
   sec-vault2 ansible_host=192.168.169.152 auxiliary_address=10.20.0.152
   sec-vault3 ansible_host=192.168.169.153 auxiliary_address=10.20.0.153
   ```

2. **TLS:** one certificate valid for every server's address (and the load
   balancer name), plus its CA so joining servers trust the leader:

   ```yaml
   vault_tls_cert: "{{ lookup('file', 'files/vault.crt') }}"
   vault_tls_key: "{{ lookup('file', 'files/vault.key') }}"
   vault_tls_ca: "{{ lookup('file', 'files/ca.crt') }}"
   ```

3. **Settings:**

   ```yaml
   vault_mode: cluster
   ```

4. **Deploy:** `ansible-playbook playbooks/vault.yml`. The first server is
   initialised and unsealed and becomes the Raft leader; the others join it
   through `retry_join` and are unsealed in turn.
5. **Verify:**

   ```bash
   vault operator raft list-peers      # three voters, one leader
   vault status                        # on each server: Sealed false
   ```

### Unsealing After Restarts

Every restarted server starts **sealed**. Run the playbook again (with
`vault_unseal_keys` set, or the init file present), or unseal by hand on
each server: `vault operator unseal` three times with different keys. For
automatic unsealing, configure an auto-unseal `seal` stanza (cloud KMS,
Transit, HSM) through Vault's docs; the role does not manage it.

### Moving from Single Node to Cluster

Append two hosts, set `vault_mode: cluster` and run the playbook. The
existing server's `vault.hcl` gains `retry_join` entries (it restarts and
is unsealed again); the new servers join it and are unsealed.

## Configuration

### Variables

| Variable | Default | Description |
|---|---|---|
| `vault_mode` | `single` | `single` (exactly 1 host) or `cluster` (odd number, at least 3) |
| `vault_group` | `vault` | Inventory group forming this deployment |
| `vault_image` | `docker.io/hashicorp/vault` | Image repository |
| `vault_version` | `"2.2.2"` | Image tag |
| `vault_container_name` | `vault` | Container name |
| `vault_api_port` | `8200` | API and UI port |
| `vault_cluster_port` | `8201` | Server-to-server port |
| `vault_tls_cert` | `""` | Server certificate (PEM); empty serves plain HTTP |
| `vault_tls_key` | `""` | Its private key (PEM) |
| `vault_tls_ca` | `""` | CA certificate joining servers use to trust the leader |
| `vault_ui` | `true` | Serve the web UI |
| `vault_log_level` | `info` | Log level |
| `vault_init` | `true` | Initialise Vault on the first run |
| `vault_key_shares` | `5` | Unseal keys generated |
| `vault_key_threshold` | `3` | Keys needed to unseal |
| `vault_init_output_file` | `""` | Where the init output goes on the controller; empty is `~/.bigbang/vault-init-<group>.json` |
| `vault_unseal_keys` | `[]` | Unseal keys to use; empty reads the init file |

### Behavior

- **Configuration.** `/opt/auxiliary/vault/config/vault.hcl`: Raft storage
  (`node_id` = inventory name, a `retry_join` block for every other server),
  a TCP listener with TLS or `tls_disable`, `disable_mlock = true` (required
  with integrated storage). A changed file restarts servers one at a time.
- **Image user.** Since 2.0.2 the image runs as the `vault` user and needs
  no `IPC_LOCK`; the role asks the image for that user's UID and owns the
  directories with it.
- **Initialisation and unsealing** use the HTTP API (`/v1/sys/init`,
  `/v1/sys/unseal`) on each server's loopback address, so keys never appear
  in command lines; those tasks run with `no_log`. The first server is
  unsealed first, then the rest.
- **Verification.** Every server must report active (200) or standby (429).

## Operational Notes

- **Without TLS**, tokens and secrets cross the network in clear text. Use
  plain HTTP only in labs.
- **Keep the unseal keys and root token off the controller**; the init file
  is a convenience for the first run.
- **Backups:** `vault operator raft snapshot save backup.snap` on any server.
- **Removing a server:** `vault operator raft remove-peer <node_id>`, then
  remove the host. Keep the count odd.
- **Upgrades:** change `vault_version`; restarted servers come back sealed,
  so have the keys ready. Read the 2.x important-changes page first.
