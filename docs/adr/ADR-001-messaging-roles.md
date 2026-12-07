# ADR-001: Messaging Roles — Event Hubs, Service Bus, and Event Grid

**Status:** Accepted  
**Date:** 2026-08-29

## Context

IndustriePulse processes industrial telemetry from CNC machines, compressors, and robots across multiple manufacturing sites.

The baseline workload models 5,000 machines generating approximately 1,000 telemetry events per second, with a short-duration design peak of 2,000 events per second.

The platform requires partition-scoped ordering, independent telemetry consumers, historical replay, reliable maintenance commands, and bounded operational costs.

Telemetry streams and business commands have different delivery, retention, and recovery requirements. A single messaging service would not adequately represent both workloads.

---

## Decision

IndustriePulse assigns separate responsibilities to Azure Event Hubs, Azure Service Bus, and Azure Event Grid.

### Azure Event Hubs

Event Hubs is the primary transport for machine telemetry.

It provides partitioned ingestion, independent consumer groups, retention, and replay-oriented processing.

The development architecture uses Event Hubs Standard with eight partitions and an initial capacity of one throughput unit.

Higher-capacity configurations are reserved for targeted benchmarks and must not be confused with verified production throughput.

Partition-key selection and capacity planning are documented in ADR-002 and ADR-003.

### Azure Service Bus

Service Bus handles maintenance commands and workflow messages.

It provides queue-oriented delivery, retries, duplicate detection, dead-letter isolation, and controlled message re-drive.

Service Bus is not used for raw telemetry ingestion.

Application-level idempotency remains necessary because delivery and recovery operations may produce duplicate processing attempts.

### Azure Event Grid

Event Grid is optional and is not part of the core telemetry or maintenance-command pipeline.

It may support lightweight integration notifications when a concrete event-routing requirement emerges.

It is not a replacement for the durable telemetry stream or maintenance-command queue.

---

## Alternatives Considered

| Alternative                                   | Reason not selected                                                                           |
| --------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Service Bus for telemetry and commands        | Queue semantics do not match high-volume telemetry streaming and replay requirements.         |
| Event Hubs for telemetry and commands         | Maintenance workflows require explicit command settlement, retries, and dead-letter handling. |
| Event Grid for telemetry                      | Discrete event routing does not provide the required partitioned telemetry-stream model.      |
| Event Hubs Basic                              | Standard better supports independent consumers and Capture requirements.                      |
| Provision every messaging service immediately | Unnecessary infrastructure increases development cost and operational complexity.             |

---

## Rationale

Separating telemetry streams from maintenance commands allows each workload to use delivery semantics appropriate to its purpose.

Event Hubs supports high-throughput partitioned processing and independent consumers.

Service Bus provides reliable command handling and operational recovery.

Keeping Event Grid optional prevents unnecessary dependencies.

This architecture also supports incremental infrastructure provisioning and cost-controlled validation.

---

## Consequences

### Benefits

- Clear separation between streaming and workflow messaging.
- Independent telemetry consumers.
- Replay-capable telemetry architecture.
- Explicit maintenance-command retry and dead-letter handling.
- Lower development cost through selective provisioning.

### Trade-offs

- Multiple messaging services increase operational complexity.
- Engineers must account for different delivery and recovery semantics.
- Application-level idempotency remains necessary.
- Event Hubs throughput units incur charges while provisioned.
- Development-scale demonstrations do not establish production throughput.

---

## Cost Constraints

Development infrastructure should remain temporary and proportionate to the required validation.

Event Hubs begins with minimal practical Standard capacity. Higher throughput settings are used only for specific experiments.

Service Bus and other optional services should be provisioned only when their associated workflows require them.

Local simulation, calculated capacity estimates, and cloud benchmark results must remain clearly distinguishable.

Temporary Azure resources should be removed after validation.

---

## Validation

The decision is supported when:

- Raw telemetry flows through Event Hubs.
- Maintenance commands use Service Bus.
- Event Grid remains outside the core processing path.
- Event Hubs development capacity is explicitly controlled.
- Application processing accounts for duplicate delivery.
- Executed performance measurements are distinguished from design targets.

---

## References

- [Non-functional requirements](../nfr.md)
- [Architecture overview](../architecture.md)
- [ADR-002: Event Hubs partition key](ADR-002-event-hubs-partition-key.md)
- [ADR-003: Event Hubs capacity](ADR-003-event-hubs-capacity.md)
- [ADR-007: Maintenance-command idempotency](ADR-007-maintenance-command-idempotency.md)
