# seaweedfs/mq-agent

SeaweedMQ agent: a single, simple gRPC endpoint for MQ clients.

## Overview

`weed mq.agent` sits between clients and the [brokers](../mq-broker/README.md).
It gives clients a simplified gRPC publish/subscribe API and forwards to
the brokers, so applications connect to one address instead of handling
brokers themselves. It can run server-side (as here) or as a sidecar.

## Purpose

Easier client code, and one stable Service address (`seaweed-fs-mq-agent-service:16777`)
for applications in the cluster.

## References

- Project: https://github.com/seaweedfs/seaweedfs
- SeaweedMQ: https://github.com/seaweedfs/seaweedfs/wiki/Seaweed-Message-Queue

## Quick Start

Deploy after `mq-broker`:

```bash
kubectl -n seaweedfs get svc seaweed-fs-mq-agent-service
```

Point MQ clients at `seaweed-fs-mq-agent-service.seaweedfs:16777`.

## Advanced Setup

### Clients Outside the Cluster

```yaml
seaweed_fs_mq_agent_replicas: 2
seaweed_fs_mq_agent_service_type: LoadBalancer
seaweed_fs_mq_agent_service_annotations:
  metallb.io/loadBalancerIPs: 192.168.169.213
```

Clients connect to `192.168.169.213:16777` with gRPC. The agent has no
authentication; expose it only on a trusted network.

Agents are stateless, so `seaweed_fs_mq_agent_replicas` can be raised at
any time; they find the brokers through the master.

## Configuration

| Variable | Default | Description |
|---|---|---|
| `seaweed_fs_mq_agent_name` | `seaweed-fs-mq-agent` | Deployment name |
| `seaweed_fs_mq_agent_service_name` | `seaweed-fs-mq-agent-service` | Service name |
| `seaweed_fs_mq_agent_replicas` | `1` | Agent pods |
| `seaweed_fs_mq_agent_port` | `16777` | gRPC port |
| `seaweed_fs_mq_agent_service_type` | `ClusterIP` | Service type |
| `seaweed_fs_mq_agent_service_annotations` | `{}` | Service annotations |
| `seaweed_fs_mq_agent_extra_args` | `[]` | Extra `weed mq.agent` flags |
| `seaweed_fs_mq_agent_resources` | `{}` | Container resources |

### Behavior

- `-broker` lists every broker pod by its stable DNS name, generated from
  the broker replica count in [`common`](../common/README.md).
- `-ip.bind=0.0.0.0` so the agent listens on the pod network.
- gRPC only: readiness and liveness are TCP checks.
