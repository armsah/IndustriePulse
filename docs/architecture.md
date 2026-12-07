# IndustriePulse Architecture

IndustriePulse is an event-driven industrial telemetry platform built around Azure Event Hubs, .NET, Cosmos DB, Service Bus, and Blob Storage.

The system models five manufacturing sites with 5,000 machines generating approximately 1,000 telemetry events per second. This is a workload design target, not demonstrated Azure end-to-end throughput.

---

## 1. System Architecture

```mermaid
flowchart LR
    SIM["Python Simulator"]
    EH["Event Hubs<br/>8 partitions"]
    CON[".NET Telemetry Consumer"]
    CP["Blob Checkpoints"]
    DB["Cosmos DB<br/>Machine State"]
    SB["Service Bus<br/>Maintenance Commands"]
    DLQ["Dead-letter Queue"]
    CAP["Event Hubs Capture<br/>Blob Storage"]
    REPLAY["Python Replay"]
    REH["Isolated Replay Event Hub"]
    API["ASP.NET Core API/UI<br/>Container Apps"]
    ACR["Azure Container Registry"]
    OTEL["OpenTelemetry"]
    MON["Application Insights<br/>Azure Monitor"]

    SIM -->|machineId| EH
    EH --> CON
    EH --> CAP

    CON --> CP
    CON --> DB
    CON --> SB

    SB --> DLQ

    CAP --> REPLAY
    REPLAY --> REH

    DB --> API
    ACR --> API

    CON --> OTEL
    API --> OTEL
    OTEL --> MON
```

The Python simulator produces telemetry for CNC machines, compressors, and industrial robots.

Event Hubs partitions events by `machineId`. The .NET consumer processes telemetry, updates current machine state, evaluates maintenance rules, and publishes commands when required.

The API exposes current machine state through an ASP.NET Core service hosted on Azure Container Apps.

---

## 2. Stream Processing

The consumer uses Azure `EventProcessorClient` with Blob-backed partition ownership and checkpoints.

Processing follows these rules:

- Events from the same machine share an Event Hubs partition.
- Processing completes before the checkpoint advances.
- Machine state updates only when an incoming sequence number is newer than the stored sequence.
- Duplicate or stale telemetry cannot overwrite newer machine state.
- Maintenance rules execute only after successful state advancement.

The system uses at-least-once processing semantics. Duplicate delivery remains possible, so correctness depends on idempotent state updates and deterministic identifiers.

---

## 3. Maintenance and Failure Recovery

Maintenance rules detect overheating and excessive vibration.

Commands are published to Azure Service Bus using deterministic identifiers and duplicate detection.

Service Bus provides message settlement, retries, and dead-letter isolation. Operational tooling supports inspection and controlled re-drive of dead-lettered messages.

**Consistency limitation:** Cosmos DB state advancement and Service Bus command publication are not part of one atomic transaction. A transactional outbox is a future production-hardening option.

[Maintenance messaging decision](adr/ADR-001-messaging-roles.md) · [Idempotency decision](adr/ADR-007-maintenance-command-idempotency.md)

---

## 4. Historical Replay

Event Hubs Capture stores telemetry in Blob Storage.

The replay pipeline reads captured data and republishes events to an isolated replay Event Hub.

Replay isolation prevents historical processing from interfering with live consumer checkpoints and current-state processing.

[Replay architecture decision](adr/ADR-010-replay-isolation.md)

---

## 5. Scalability and Observability

The baseline workload uses:

| Parameter             |   Design value |
| --------------------- | -------------: |
| Manufacturing sites   |              5 |
| Simulated machines    |          5,000 |
| Telemetry interval    |      5 seconds |
| Nominal ingress       | 1,000 events/s |
| Short-duration peak   | 2,000 events/s |
| Event Hubs partitions |              8 |

Event Hubs partitions define the available partition-level processing parallelism.

OpenTelemetry captures processing outcomes, checkpoint activity, processing duration, event age, and consumer lag.

Azure Monitor and Application Insights provide operational visibility. Controlled slowdown experiments demonstrate backlog growth and subsequent recovery.

The current synchronous Python publisher limits achieved Azure throughput and should not be used to infer Event Hubs service capacity.

[Throughput and backpressure decision](adr/ADR-013-throughput-and-backpressure.md) · [Observability decision](adr/ADR-012-observability-and-processing-lag.md)

---

## 6. Deployment and Security

Terraform defines the Azure infrastructure, including messaging, storage, machine-state persistence, monitoring, and container hosting.

The development environment prioritizes short-lived, low-cost deployments. Resources are removed after validation.

The production-reference security design includes:

- Microsoft Entra workload identity.
- Separate managed identities for API and consumer workloads.
- Least-privilege Azure RBAC.
- VNet-integrated workloads.
- Private Link for Event Hubs, Service Bus, Cosmos DB, and Blob Storage.
- Private DNS and restricted public data-plane access.
- Removal of shared credentials after identity migration.

This security topology has been validated as a reference design, not deployed and tested as a complete private production environment.

[Security architecture decision](adr/ADR-014-security-and-private-connectivity.md) · [Threat model](security/threat-model.md) · [Access paths](security/access-paths.md)

---

## 7. Related Documentation

- [Non-functional requirements](nfr.md)
- [Architecture decision records](adr/README.md)
- [Demo walkthrough](demo/demo-script.md)
- [Validation evidence](demo/evidence-index.md)
