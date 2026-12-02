# auxiliary/security

Security services outside the RKE2 cluster, in Podman.

## Overview

| Role | Service | Playbook |
|---|---|---|
| [`vault`](vault/README.md) | HashiCorp Vault: secrets management (Raft storage) | `playbooks/vault.yml` |

Every role supports single-node and cluster mode; see its **Advanced Setup**.
