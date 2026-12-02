# auxiliary/databases/relational/vitess

Runs Vitess in Podman: a MySQL-compatible database that shards and replicates
MySQL, as a single node or as a replicated cluster.

## Overview

[Vitess](https://vitess.io) (a CNCF graduated project) runs many MySQL
servers behind one MySQL endpoint. Data is organised in **keyspaces**
(logical databases), each split into **shards**. The pieces:

| Component | Runs on | Does |
|---|---|---|
| **Topology (etcd)** | the `[etcd]` hosts | Stores keyspaces, shards and tablets ([etcd role](../../key-value/etcd/README.md)) |
| **Tablet** = MySQL + `mysqlctld` + `vttablet` | every host, one per shard | Holds one shard's data; one tablet per shard is the primary, the rest replicas |
| **VTOrc** | first 1–3 hosts | Elects primaries for new shards and repairs replication after failures |
| **vtctld** | first host | Administration API (`vtctldclient`) and web UI |
| **VTGate** | every host | MySQL protocol endpoint; routes queries to the right shards |

## Purpose

A horizontally scalable MySQL for applications in the cluster, kept on
dedicated hosts.

## References

- Project: https://github.com/vitessio/vitess
- Documentation: https://vitess.io/docs/24.0/
- Concepts (keyspace, shard, tablet): https://vitess.io/docs/24.0/concepts/
- Local example this role follows: https://vitess.io/docs/24.0/get-started/local/
- VTOrc: https://vitess.io/docs/24.0/user-guides/configuration-basic/vtorc/
- Durability policies: https://vitess.io/docs/24.0/user-guides/configuration-basic/durability_policy/
- Image: https://hub.docker.com/r/vitess/lite (includes MySQL 8.4)

## Quick Start

Vitess needs etcd; deploy [etcd](../../key-value/etcd/README.md) first
(`[etcd]` group). In an ansible-vault file:

```yaml
vitess_repl_password: "<openssl rand -hex 24>"
vitess_mysql_users:
  - {user: app, password: "<openssl rand -hex 24>"}
```

```bash
ansible-playbook playbooks/etcd.yml
ansible-playbook playbooks/vitess.yml --ask-vault-pass
mysql -h <host> -P 15306 -u app -p main
```

The default keyspace is `main` with one unsharded shard.

## Advanced Setup

Settings go in `inventory/group_vars/vitess.yml`; passwords in the vault
file.

### Single-Node Deployment

One host runs vtctld, VTOrc, VTGate and one tablet per shard (a primary, no
replicas).

1. **Inventory:** one host in `[vitess]`, and etcd (one or three hosts).

   ```ini
   [etcd]
   db-etcd1 ansible_host=192.168.169.101

   [vitess]
   db-vitess1 ansible_host=192.168.169.111
   ```

2. **Settings:**

   ```yaml
   vitess_mode: single                 # durability policy "none"
   vitess_keyspaces:
     - name: main
       shards: ["0"]
   ```

3. **Deploy:**

   ```bash
   ansible-playbook playbooks/etcd.yml
   ansible-playbook playbooks/vitess.yml --ask-vault-pass
   ```

4. **Verify:**

   ```bash
   podman exec vitess-vtctld vtctldclient --server localhost:15999 GetTablets
   mysql -h 192.168.169.111 -P 15306 -u app -p -e 'SHOW VITESS_TABLETS'
   ```

   Expect one `PRIMARY` tablet per shard. The vtctld web UI is at
   `http://192.168.169.111:15000`.

### Cluster Deployment

**Plan.**
- Every host runs one tablet per shard, so each shard has one primary and
  `hosts - 1` replicas. 3 hosts give a primary and two replicas.
- Durability `semi_sync` (default in cluster mode): a commit waits until one
  replica has it, so a primary failure loses no acknowledged write. With
  only 2 hosts, writes stop while the single replica is down.
- etcd should itself be a 3-member cluster.
- Use S3 backups so a replacement or new replica starts from a backup
  instead of an empty database.

1. **Inventory:**

   ```ini
   [etcd]
   db-etcd1 ansible_host=192.168.169.101
   db-etcd2 ansible_host=192.168.169.102
   db-etcd3 ansible_host=192.168.169.103

   [vitess]
   db-vitess1 ansible_host=192.168.169.111
   db-vitess2 ansible_host=192.168.169.112
   db-vitess3 ansible_host=192.168.169.113
   ```

2. **Settings:**

   ```yaml
   # inventory/group_vars/etcd.yml
   etcd_mode: cluster

   # inventory/group_vars/vitess.yml
   vitess_mode: cluster
   vitess_keyspaces:
     - name: main
       shards: ["0"]
     - name: orders               # sharded in two
       shards: ["-80", "80-"]
   vitess_backup_storage: s3
   vitess_backup_s3_bucket: vitess-backups
   vitess_backup_s3_endpoint: http://10.0.0.210:8333
   # vault: vitess_backup_s3_access_key / vitess_backup_s3_secret_key
   ```

3. **Deploy:**

   ```bash
   ansible-playbook playbooks/etcd.yml
   ansible-playbook playbooks/vitess.yml --ask-vault-pass
   ```

   The run registers the cell, creates the keyspaces, starts every tablet,
   lets VTOrc elect a primary per shard, waits until each shard has one,
   then starts VTGate on every host.

4. **Verify:**

   ```bash
   podman exec vitess-vtctld vtctldclient --server localhost:15999 GetTablets
   podman exec vitess-vtctld vtctldclient --server localhost:15999 GetShard orders/-80
   ```

5. **Sharded keyspaces need a VSchema** that says how rows map to shards:

   ```bash
   podman exec -i vitess-vtctld vtctldclient --server localhost:15999 \
     ApplyVSchema --vschema "$(cat vschema_orders.json)" orders
   ```

6. **Connect applications** to VTGate on any host (port 15306); put a TCP
   load balancer in front of all of them.

### Planned Failover

Move a shard's primary to another tablet (for maintenance):

```bash
podman exec vitess-vtctld vtctldclient --server localhost:15999 \
  PlannedReparentShard main/0 --new-primary zone1-0000000200
```

Unplanned failures are handled by VTOrc.

## Configuration

### Variables

| Variable | Default | Description |
|---|---|---|
| `vitess_mode` | `single` | `single` (exactly 1 host) or `cluster` (2 or more hosts) |
| `vitess_group` | `vitess` | Inventory group forming this deployment |
| `vitess_image` | `docker.io/vitess/lite` | Image (Vitess binaries and MySQL 8.4) |
| `vitess_version` | `v24.0.5` | Image tag |
| `vitess_cell` | `zone1` | Cell name (a failure domain in Vitess terms) |
| `vitess_topo_group` | `etcd` | Inventory group whose etcd members hold the topology |
| `vitess_topo_servers` | `[]` | Explicit etcd endpoints (`host:port`); overrides `vitess_topo_group` |
| `vitess_topo_global_root` | `/vitess/global` | etcd key prefix for the global topology |
| `vitess_keyspaces` | `[{name: main, shards: ["0"]}]` | Keyspaces and their shards (key ranges) |
| `vitess_durability_policy` | `""` | Empty: `none` in single mode, `semi_sync` in cluster mode |
| `vitess_mysql_users` | `[]` (required) | Application users for VTGate: `[{user, password}]` |
| `vitess_repl_password` | `""` (required) | Password of the MySQL replication user `vt_repl` |
| `vitess_vtgate_mysql_port` | `15306` | VTGate MySQL port |
| `vitess_vtgate_port` | `15001` | VTGate HTTP port |
| `vitess_vtgate_grpc_port` | `15991` | VTGate gRPC port |
| `vitess_vtctld_port` | `15000` | vtctld HTTP port (web UI) |
| `vitess_vtctld_grpc_port` | `15999` | vtctld gRPC port (`vtctldclient`) |
| `vitess_vtorc_port` | `16000` | VTOrc HTTP port |
| `vitess_tablet_port_base` | `15100` | Tablet *n*'s HTTP port is base + *n* |
| `vitess_tablet_grpc_port_base` | `16100` | Tablet *n*'s gRPC port is base + *n* |
| `vitess_tablet_mysql_port_base` | `17100` | Tablet *n*'s MySQL port is base + *n* |
| `vitess_backup_storage` | `file` | `file` (each host's disk) or `s3` (shared) |
| `vitess_backup_s3_bucket` | `""` | S3 bucket |
| `vitess_backup_s3_endpoint` | `""` | S3-compatible endpoint; empty for AWS |
| `vitess_backup_s3_region` | `us-east-1` | Region |
| `vitess_backup_s3_access_key` | `""` | S3 access key |
| `vitess_backup_s3_secret_key` | `""` | S3 secret key |
| `vitess_vttablet_extra_args` | `[]` | Extra `vttablet` arguments |
| `vitess_vtgate_extra_args` | `[]` | Extra `vtgate` arguments |

### Behavior

- **Tablets.** Tablet *n* on a host is the *n*-th keyspace/shard pair (in
  `vitess_keyspaces` order). Its UID is `(host position + 1) × 100 + n`,
  so UIDs are unique across hosts (alias `zone1-0000000101`, …). Each
  tablet runs two containers sharing `/opt/databases/vitess/vtdataroot`:
  `vitess-mysql-<uid>` (`mysqlctld`, which initialises and runs MySQL) and
  `vitess-vttablet-<uid>`.
- **MySQL users.** Vitess's stock `init_db.sql` creates the replication
  user `vt_repl@'%'` without a password; the role's copy sets
  `vitess_repl_password`, and vttablet reads it from a credentials file.
  The other built-in users connect over the Unix socket only.
- **VTGate users** come from a static auth file
  (`--mysql-auth-server-impl=static`).
- **Image user.** The image creates its `vitess` user as a system account,
  so the role asks the image for its UID and owns the directories with it.
- **Idempotent setup.** The cell and keyspaces are created only if missing;
  the durability policy is re-applied each run.

## Operational Notes

- **Unencrypted internal traffic.** gRPC between components and MySQL
  replication are not encrypted, and gRPC has no authentication. Restrict
  the ports with `databases_firewall_sources` to the database network and
  the clients.
- **Adding a host** adds a replica to every shard. With `file` backups the
  new replica starts empty and replicates from the binlog only if the
  primary still has it from the beginning; use S3 backups for real data.
- **Resharding** and moving tables use VReplication workflows
  (`vtctldclient Reshard` / `MoveTables`); see the Vitess user guides.
- Removing a keyspace from `vitess_keyspaces` does not delete it; its
  tablets' containers stay until removed by hand.
