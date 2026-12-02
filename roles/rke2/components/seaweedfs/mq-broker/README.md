# seaweedfs/mq-broker

SeaweedMQ message brokers.

## Overview

`weed mq.broker` is SeaweedFS's message queue broker: partitioned topics,
publish/subscribe over gRPC, and consumer groups. Brokers are stateless;
messages are persisted through the filer, so they inherit SeaweedFS's
replication.

## Purpose

A lightweight message queue on the same storage, for event streams, logs
and pipelines. Messages can later be queried with SQL.

## References

- Project: https://github.com/seaweedfs/seaweedfs
- SeaweedMQ: https://github.com/seaweedfs/seaweedfs/wiki/Seaweed-Message-Queue
- Pub/Sub to SQL: https://github.com/seaweedfs/seaweedfs/wiki/Pub-Sub-to-SMQ-to-SQL
- SQL on MQ: https://github.com/seaweedfs/seaweedfs/wiki/SQL-Queries-on-Message-Queue

## Quick Start

Deploy after `filer`:

```bash
kubectl -n seaweedfs get pods -l app=seaweed-fs-mq-broker
```

Clients connect to a broker over gRPC on port 17777, or more simply
through the [MQ agent](../mq-agent/README.md).

## Advanced Setup

### Single Broker

```yaml
seaweed_fs_mq_broker_replicas: 1
```

Topics stay available while the pod restarts only if clients retry.

### Several Brokers

```yaml
seaweed_fs_mq_broker_replicas: 3
seaweed_fs_mq_broker_log_flush_interval: 2    # seconds; lower = less unflushed data
seaweed_fs_mq_broker_resources:
  requests: {cpu: 500m, memory: 512Mi}
```

Brokers split topic partitions between them and register with the master.
Messages are persisted through the filer, so a shared filer store (see
[filer](../filer/README.md#several-filers-shared-store)) is recommended
with several filers.

Verify:

```bash
kubectl -n seaweedfs get pods -l app=seaweed-fs-mq-broker
kubectl -n seaweedfs exec seaweed-fs-master-0 -- \
  sh -c 'echo "cluster.ps" | weed shell -master=localhost:9333'
```

## Configuration

Name, service, port and replica count are in [`common`](../common/README.md)
(the agent needs them too).

| Variable | Default | Description |
|---|---|---|
| `seaweed_fs_mq_broker_data_center` | `""` | Prefer volumes in this data center |
| `seaweed_fs_mq_broker_rack` | `""` | Prefer volumes in this rack |
| `seaweed_fs_mq_broker_log_flush_interval` | `5` | Seconds between flushes of buffered messages to the filer |
| `seaweed_fs_mq_broker_extra_args` | `[]` | Extra `weed mq.broker` flags |
| `seaweed_fs_mq_broker_resources` | `{}` | Container resources |

### Behavior

- StatefulSet **without** volumes: the brokers hold no data, but each one
  registers its `-ip` with the master and needs a stable, resolvable name
  (`<pod>.seaweed-fs-mq-broker-headless.<namespace>`).
- Brokers find the masters through the generated `-master` list, and the
  filer through the masters.
- gRPC only: readiness and liveness are TCP checks on port 17777.
- PodDisruptionBudget `maxUnavailable: 1`. Scale with
  `seaweed_fs_mq_broker_replicas` (the agent's broker list follows).

### Operational Notes

- Data written in the last `log_flush_interval` seconds is in broker
  memory and is lost if a broker crashes.
- The Kafka-protocol gateway (`weed mq.kafka.gateway`) isn't deployed: it
  requires a Schema Registry URL to start.
