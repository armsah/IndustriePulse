# IndustriePulse Evidence Index

This index links IndustriePulse's engineering decisions to supporting implementation and validation evidence.

**Measured results, workload targets, and production-reference designs are distinct.** Local benchmarks and short-lived Azure experiments should not be interpreted as production-scale capacity certification.

## Engineering Evidence

| Capability              | Evidence                                                                                    | What it demonstrates                                                                  |
| ----------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Workload definition     | [Non-functional requirements](../nfr.md)                                                    | Five sites, 5,000 machines, telemetry rates, fault injection, and performance targets |
| Telemetry simulation    | [Simulator benchmark](../p1-simulator-benchmark.md)                                         | Deterministic generation and local throughput measurements                            |
| Event Hubs architecture | [Messaging and capacity decisions](../adr/README.md)                                        | Service selection, partition-key strategy, and throughput-unit planning               |
| Consumer processing     | [Checkpointing evidence](../evidence/p3-consumer-checkpointing.md)                          | Partition ownership, durable checkpoints, and restart recovery                        |
| Machine state           | [State and API evidence](../evidence/p4-machine-state-api.md)                               | Sequence-aware current-state projection and machine queries                           |
| Maintenance commands    | [Rule and command evidence](../evidence/p5-rule-command-flow.md)                            | Threshold evaluation and Service Bus command publication                              |
| Failure recovery        | [DLQ and re-drive evidence](../evidence/p6-dlq-redrive.md)                                  | Dead-letter inspection and controlled command recovery                                |
| Historical telemetry    | [Capture and replay evidence](../evidence/p7-capture-replay.md)                             | Blob-based archival and isolated historical replay                                    |
| API and dashboard       | [Container Apps evidence](../evidence/p8-container-apps-deployment.md)                      | Container deployment, HTTPS access, health checks, and Cosmos DB integration          |
| Observability           | [Processing-lag evidence](../evidence/p9-observability-lag.md)                              | Azure Monitor metrics, processing lag, and event age                                  |
| Backpressure            | [Throughput benchmark](../evidence/p10-throughput-backpressure.md)                          | Controlled slowdown, backlog accumulation, and recovery                               |
| Security architecture   | [Threat model](../security/threat-model.md) and [access paths](../security/access-paths.md) | Production-reference identity, RBAC, and private connectivity                         |
| Technical walkthrough   | [Demo script](demo-script.md)                                                               | A structured 10–15-minute project demonstration                                       |

## Measured Results

The following measurements come from documented local tests and controlled Azure experiments.

| Measurement                       |              Result | Interpretation                                          |
| --------------------------------- | ------------------: | ------------------------------------------------------- |
| Local simulator throughput        |    ~10,977 events/s | Generation and serialization, excluding Azure transport |
| Local paced producer              |      99.81 events/s | Producer pacing validation                              |
| Synchronous Azure publisher probe |      14.98 events/s | Application-side publishing bottleneck                  |
| Controlled slowdown arrival rate  |      16.99 events/s | Measured incoming telemetry rate                        |
| Slowed consumer throughput        |    6.1–6.9 events/s | Deliberately reduced processing capacity                |
| Maximum processing lag            | 99 events/partition | Backlog accumulation during slowdown                    |
| Maximum event age                 |        ~218 seconds | Processing delay caused by backlog                      |
| Recovery marker lag               |          0–4 events | Low-lag processing resumed                              |
| Recovery marker maximum age       |       ~1.71 seconds | Fresh events returned to low processing age             |

The controlled slowdown demonstrates measurable backpressure. It does not establish the maximum throughput of Event Hubs.

## Workload Targets

The modeled workload consists of:

- Five German manufacturing sites.
- 5,000 machines.
- One telemetry event per machine every five seconds.
- Approximately **1,000 events/s** nominal throughput.
- A **2,000 events/s** peak design target.

These figures are workload requirements, not achieved Azure benchmark results.

See the [non-functional requirements](../nfr.md) for additional sizing assumptions and performance objectives.

## Implementation Boundaries

The available evidence does **not** establish:

- End-to-end Azure ingestion at 1,000 events/s.
- The maximum throughput capacity of Azure Event Hubs.
- Exactly-once telemetry processing or maintenance-command delivery.
- Atomic consistency between Cosmos DB state updates and Service Bus publication.
- A verified recovery duration for the interrupted backpressure measurement.
- End-to-end deployment of the production-reference Private Link architecture.
- Production availability or capacity certification.

These limitations are documented to distinguish demonstrated functionality from future hardening requirements.

## Architecture and Operations

The [ADR index](../adr/README.md) explains the major design decisions and alternatives.

Operational documentation includes the [Service Bus DLQ recovery runbook](../runbooks/service-bus-dlq-redrive.md).

Live Azure validation generally used temporary infrastructure that was destroyed after evidence collection. The repository can therefore be reviewed and tested without permanently provisioned cloud resources.
