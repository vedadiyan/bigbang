# auxiliary/data-integration/debezium

Runs Debezium Server pipelines in Podman: change data capture from
databases into a message system.

## Overview

[Debezium](https://debezium.io) (Apache 2.0) reads a database's change log
(PostgreSQL logical replication, MySQL/Vitess binlog, MongoDB change
streams, …) and emits an event for every insert, update and delete.
**Debezium Server** runs a source connector without Kafka and sends the
events to a sink: NATS JetStream, Redis/Valkey streams, HTTP, Kafka, Pulsar
and others.

Each **pipeline** (one source, one sink) runs in its own container.
Debezium Server has no clustering of its own:

- **single:** every pipeline runs on the one host.
- **cluster:** pipelines are spread over the hosts. With offsets in a
  shared store (Redis/Valkey or JDBC), a pipeline can move to another host
  and continue where it stopped.

## Purpose

Stream changes from the off-cluster databases into
[NATS](../../../rke2/components/nats/README.md) (or another sink) for
services, caches, search indexes and [Feldera](../../../rke2/components/feldera/README.md).

## References

- Project: https://github.com/debezium/debezium-server
- Debezium Server documentation: https://debezium.io/documentation/reference/stable/operations/debezium-server.html
- Connectors: https://debezium.io/documentation/reference/stable/connectors/
- NATS JetStream sink: https://debezium.io/documentation/reference/stable/operations/debezium-server.html#_nats_jetstream
- Offset stores: https://debezium.io/documentation/reference/stable/operations/debezium-server.html#debezium-source-configuration-properties
- Image: https://quay.io/repository/debezium/server

## Quick Start

PostgreSQL changes into NATS JetStream. Prepare PostgreSQL for logical
decoding first: `postgres_settings: {wal_level: logical}` on the
[PostgreSQL role](../../databases/relational/postgres/README.md), and a
user with `REPLICATION`.

```yaml
# inventory/group_vars/debezium.yml (passwords from the vault file)
debezium_pipelines:
  - name: orders
    properties:
      debezium.source.connector.class: io.debezium.connector.postgresql.PostgresConnector
      debezium.source.plugin.name: pgoutput
      debezium.source.database.hostname: 10.10.0.51
      debezium.source.database.port: 5432
      debezium.source.database.user: debezium
      debezium.source.database.password: "{{ vault_debezium_pg_password }}"
      debezium.source.database.dbname: shop
      debezium.source.topic.prefix: shop
      debezium.source.table.include.list: public.orders
      debezium.sink.type: nats-jetstream
      debezium.sink.nats-jetstream.url: nats://10.0.0.205:4222
      debezium.sink.nats-jetstream.create-stream: true
      debezium.sink.nats-jetstream.subjects: "shop.>"
      debezium.sink.nats-jetstream.auth.user: nats
      debezium.sink.nats-jetstream.auth.password: "{{ vault_nats_password }}"
```

```bash
ansible-playbook playbooks/debezium.yml --ask-vault-pass
podman logs -f debezium-orders
```

## Advanced Setup

### Single-Node Deployment

1. **Inventory:** exactly one host in `[debezium]`.
2. **Pipelines** as in Quick Start; offsets go to a file in the pipeline's
   data directory by default.
3. **Deploy:** `ansible-playbook playbooks/debezium.yml --ask-vault-pass`
4. **Verify:**

   ```bash
   podman ps --filter label=bigbang.debezium.pipeline
   curl -s http://127.0.0.1:8080/q/health        # first pipeline on the host
   ```

### Cluster Deployment

1. **Inventory:** two or more hosts in `[debezium]`.
2. **Shared offsets**, so a pipeline can move between hosts. With
   [Valkey](../../databases/key-value/valkey/README.md):

   ```yaml
   debezium.source.offset.storage: io.debezium.storage.redis.offset.RedisOffsetBackingStore
   debezium.source.offset.storage.redis.address: 10.10.0.92:6379
   debezium.source.offset.storage.redis.password: "{{ vault_valkey_password }}"
   ```

   Connectors that keep a schema history (MySQL, Vitess) need the same for
   `debezium.source.schema.history.internal` (`RedisSchemaHistory`).
3. **Placement:** pipelines without a `host` go round-robin; pin one with
   `host: int-debezium2`.
4. **Deploy:** `ansible-playbook playbooks/debezium.yml --ask-vault-pass`
5. **Moving a pipeline** (host failure or maintenance): change its `host`
   and run the playbook; the container on the old host is removed (if
   reachable) and the pipeline resumes from the shared offsets on the new
   one. Never run the same pipeline on two hosts at once.

## Configuration

### Variables

| Variable | Default | Description |
|---|---|---|
| `debezium_mode` | `single` | `single` (exactly 1 host) or `cluster` (2+ hosts, pipelines spread) |
| `debezium_group` | `debezium` | Inventory group forming this deployment |
| `debezium_image` | `quay.io/debezium/server` | Image repository |
| `debezium_version` | `3.7.1.Final` | Image tag |
| `debezium_pipelines` | `[]` (required) | Pipelines: `name`, optional `host`, `properties` (full Debezium Server property names) |
| `debezium_http_port_base` | `8080` | A pipeline's HTTP (health) port is base + its position on the host |
| `debezium_java_opts` | `""` | JVM options for every pipeline, e.g. `-Xmx1g` |

### Behavior

- **Files.** Each pipeline gets `/opt/auxiliary/debezium/<name>/config/application.properties`
  (mode `0600`; it holds passwords) and a `data` directory; the container
  `debezium-<name>` mounts both. The role asks the image which user it runs
  as and owns the directories with it.
- **Defaults added** to every pipeline: `quarkus.http.port`, plain-text
  console logs, and a file offset store (`data/offsets.dat`) unless the
  pipeline sets `debezium.source.offset.storage`.
- **Changes** to a pipeline's properties restart its container.
- **Clean-up.** Containers labelled `bigbang.debezium.pipeline` that no
  longer belong on a host are removed.
- **Verification** waits for each pipeline's `/q/health/ready`.

## Operational Notes

- A PostgreSQL source creates a replication slot; a pipeline that is down
  for long keeps WAL on the primary (bounded by `max_slot_wal_keep_size` in
  the PostgreSQL role). Drop the slot when you remove a pipeline.
- Snapshots: on first start a connector snapshots the included tables
  (`snapshot.mode`), which can take long on big tables.
- Metrics: Quarkus exposes `/q/metrics` on each pipeline's port.
