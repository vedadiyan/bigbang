# auxiliary/quay

Runs a standalone Quay container registry on a single host with Podman,
backed by PostgreSQL and Redis containers.

## Overview

[Quay](https://www.projectquay.io) (Project Quay, upstream of Red Hat Quay)
is a container image registry with a web UI, organizations and teams,
robot accounts, repository mirroring and fine-grained permissions.

## Purpose

A private registry for images built for, or mirrored into, the RKE2
cluster.

## References

- Project: https://github.com/quay/quay
- Documentation: https://docs.projectquay.io
- Deploying Project Quay (proof of concept): https://docs.projectquay.io/deploy_quay.html
- Red Hat Quay docs: https://docs.redhat.com/en/documentation/red_hat_quay/3
- `containers.podman` collection: https://docs.ansible.com/ansible/latest/collections/containers/podman/

## Quick Start

In an ansible-vault file:

```yaml
quay_db_password: "<openssl rand -hex 24>"
quay_redis_password: "<openssl rand -hex 24>"
quay_database_secret_key: "<openssl rand -hex 32>"   # never change after first run
quay_secret_key: "<openssl rand -hex 32>"
```

In `inventory/group_vars/web.yml`:

```yaml
quay_server_hostname: registry.example.com:8080
quay_image: quay.io/projectquay/quay:3.17.6-arm64     # tag for your CPU architecture
```

```bash
ansible-playbook playbooks/quay.yml --ask-vault-pass
```

Open `http://<host>:8080`, create a user called `admin` (it becomes a super
user), then:

```bash
podman login --tls-verify=false registry.example.com:8080
```

## Configuration

### Variables

| Variable | Default | Description |
|---|---|---|
| `quay_dir` | `/opt/quay` | Host directory for config, database and image storage |
| `quay_port` | `8080` | Host port; Quay listens on 8080 inside the container |
| `quay_server_hostname` | `quay:8080` | Hostname (and port) clients use |
| `quay_image` | `quay.io/projectquay/quay:3.17.6-arm64` | Quay image. Use the tag for your CPU architecture |
| `quay_postgres_image` | `docker.io/library/postgres:15` | Database image |
| `quay_redis_image` | `docker.io/library/redis:6.2` | Redis image |
| `quay_network` | `quay` | Private Podman network for the three containers |
| `quay_super_users` | `[admin]` | Usernames given super user rights |
| `quay_feature_proxy_cache` | `false` | Let organisations act as pull-through caches for upstream registries |
| `quay_db_user` | `quay` | Database user |
| `quay_db_password` | `""` (required) | Database password |
| `quay_redis_password` | `""` (required) | Redis password |
| `quay_database_secret_key` | `""` (required) | Encrypts database fields. Changing it makes existing data unreadable |
| `quay_secret_key` | `""` (required) | Signs sessions and tokens |
| `quay_wait_timeout` | `300` | Seconds to wait for PostgreSQL and Quay |

### Architecture

```
clients ──► host:quay_port ──► quay (:8080)
                                 │   podman network "quay"
                                 ├──► postgresql (:5432)   data: <quay_dir>/postgres
                                 └──► redis      (:6379)
quay mounts: <quay_dir>/config -> /conf/stack, <quay_dir>/storage -> /datastorage
```

- Containers find each other by name on a private Podman network. The
  config doesn't depend on container IPs, which change on restart.
- Only Quay is published on the host. PostgreSQL and Redis aren't reachable
  from outside.
- All three containers use `restart_policy: always`, so they come back
  after a reboot.
- `config.yaml` holds passwords and is readable only by Quay's user
  (uid 1001). A config change restarts Quay.
- The role waits for PostgreSQL to accept connections before enabling
  `pg_trgm`, and for Quay's `/health/instance` before it finishes.

### Migration from PostgreSQL 10

The earlier version used PostgreSQL 10. A data directory created by
PostgreSQL 10 won't start under PostgreSQL 15. Dump it first:

```bash
podman exec postgresql pg_dumpall -U <user> > quay.sql
podman rm -f postgresql && mv /opt/quay/postgres /opt/quay/postgres.pg10
# run the playbook, then:
podman exec -i postgresql psql -U <user> -d postgres < quay.sql
```

### Using Quay from the RKE2 Cluster

Point the cluster's nodes at this registry with
[`rke2/registries`](../../rke2/registries/README.md). Create a robot
account in Quay (*Organization → Robot Accounts*), give it read access to
the repositories, then in `inventory/group_vars/rke2.yml`:

```yaml
rke2_registries:
  - name: quay.example.com:8080              # matches quay_server_hostname
    endpoint: http://quay.example.com:8080   # this role serves plain HTTP
    username: "myorg+k8s"
    password: "<robot token>"                # ansible-vault
```

Images such as `quay.example.com:8080/myorg/app:1.0` can then be used in
pod specs without `imagePullSecrets`. With `quay_feature_proxy_cache: true`
and a proxy-cache organisation for Docker Hub, the same entry can also
mirror `docker.io` (see the `mirror_for` example in `rke2/registries`).

### Operational Notes

- Local storage suits a single host. For production, Quay recommends
  object storage (S3, Ceph RGW); the SeaweedFS S3 gateway in this project
  is one option.
- For TLS, put a reverse proxy in front, or see Quay's SSL guide.
