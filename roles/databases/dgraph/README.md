# databases/dgraph

Runs Dgraph in Podman: one Zero and one Alpha in single mode, or a
replicated multi-group cluster.

## Overview

[Dgraph](https://dgraph.io) is a distributed graph database with GraphQL
and DQL query languages. A deployment has two kinds of process:

- **Zero** keeps cluster membership, assigns data to groups and hands out
  IDs and timestamps.
- **Alpha** stores data and serves queries. Alphas form groups of
  `dgraph_replicas` members; each group holds a share of the data,
  replicated with Raft.

ACL (users, groups, permissions) is enabled with a shared HMAC secret.

## Purpose

A graph database for applications in the cluster, on dedicated hosts.

## References

- Project: https://github.com/hypermodeinc/dgraph
- Documentation: https://docs.hypermode.com/dgraph/overview
- Deployment (Zero and Alpha): https://docs.hypermode.com/dgraph/self-managed/overview
- Access control (ACL): https://docs.hypermode.com/dgraph/admin/enterprise-features/access-control-lists
- Image: https://hub.docker.com/r/dgraph/dgraph

## Quick Start

In an ansible-vault file:

```yaml
dgraph_acl_secret: "<openssl rand -hex 32>"     # at least 32 characters
dgraph_admin_password: "<openssl rand -hex 16>"  # password for user groot
```

```bash
ansible-playbook playbooks/dgraph.yml --ask-vault-pass
curl -s http://<host>:8080/health
```

Log in through `/admin` as `groot` with `dgraph_admin_password`.

For a cluster, put 3 (or 6, 9, …) hosts in `[dgraph]` and set
`dgraph_mode: cluster` in `inventory/group_vars/dgraph.yml`.

## Configuration

### Variables

| Variable | Default | Description |
|---|---|---|
| `dgraph_mode` | `single` | `single` (exactly 1 host) or `cluster` (3 or more hosts) |
| `dgraph_group` | `dgraph` | Inventory group forming this deployment |
| `dgraph_image` | `docker.io/dgraph/dgraph` | Image repository |
| `dgraph_version` | `v25.5.1` | Image tag |
| `dgraph_replicas` | `3` | Cluster mode: Alphas per group. Odd; the host count must be a multiple of it |
| `dgraph_zero_count` | `3` | Cluster mode: number of Zeros, run on the first hosts. Odd, at most the host count |
| `dgraph_port_offset` | `0` | Added to every port (Zero 5080/6080, Alpha 7080/8080/9080) |
| `dgraph_acl_secret` | `""` (required) | ACL HMAC secret, at least 32 characters, same on every Alpha |
| `dgraph_admin_password` | `""` (required) | Password set for the `groot` user (at least 6 characters) |
| `dgraph_admin_whitelist` | `""` | Addresses allowed to call admin endpoints, e.g. `10.0.0.0/8,127.0.0.1`. Empty allows localhost only |
| `dgraph_zero_extra_args` | `[]` | Extra `dgraph zero` arguments |
| `dgraph_alpha_extra_args` | `[]` | Extra `dgraph alpha` arguments, e.g. `['--cache', 'size-mb=4096']` |

### Ports

| Port | Process | Use |
|---|---|---|
| 5080 | Zero | gRPC: Alphas and other Zeros |
| 6080 | Zero | HTTP: health and administration (not opened in the firewall) |
| 7080 | Alpha | Internal gRPC between Alphas |
| 8080 | Alpha | HTTP: GraphQL, DQL, `/admin`, `/health` |
| 9080 | Alpha | gRPC: client libraries |

### Behavior

- **Zeros** (`dgraph-zero` container) run on the first `dgraph_zero_count`
  hosts. Each gets `--raft idx=<position in group>`; all but the first
  join with `--peer <first Zero>`.
- **Alphas** (`dgraph-alpha` container) run on every host and connect to
  the full list of Zeros. Zero places them into groups of
  `dgraph_replicas` in the order they join.
- **ACL.** The secret is written to `/opt/databases/dgraph/acl/hmac_secret`
  (mode `0400`) and passed with `DGRAPH_ALPHA_ACL=secret-file=...`.
- **groot password.** The role logs in to `/admin` with
  `dgraph_admin_password`; if that fails, it logs in with Dgraph's default
  (`password`) and changes it. It runs on the first host only.
- Telemetry and Sentry reporting are turned off.

### Examples

Six hosts as two groups of three replicas, with three Zeros:

```yaml
dgraph_mode: cluster
dgraph_replicas: 3
dgraph_zero_count: 3
dgraph_admin_whitelist: "10.42.0.0/16,192.168.169.0/24"
```

## Operational Notes

- **Raft indices are positions in the group.** Only append hosts; reordering
  or removing hosts from the middle changes Zero indices and breaks the
  Zero cluster.
- **Grow in whole groups.** Add `dgraph_replicas` hosts at a time.
- **Removing an Alpha** needs `/removeNode` on a Zero before the host is
  taken away; see the Dgraph documentation.
- Back up with the `export` admin mutation or binary backups.
