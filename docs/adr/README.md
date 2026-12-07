# Architecture Decision Records

This directory contains the Architecture Decision Records (ADRs) for IndustriePulse.

ADRs document significant architectural choices, their rationale, alternatives, and consequences. They provide a record of how the platform's reliability, scalability, security, and operational requirements influenced its design.

## 1. Decision Index

| ADR                                                     | Decision                                                 |
| ------------------------------------------------------- | -------------------------------------------------------- |
| [ADR-001](ADR-001-messaging-roles.md)                   | Messaging roles: Event Hubs, Service Bus, and Event Grid |
| [ADR-002](ADR-002-event-hubs-partition-key.md)          | Event Hubs partition-key strategy                        |
| [ADR-003](ADR-003-event-hubs-capacity.md)               | Event Hubs capacity and partition count                  |
| [ADR-004](ADR-004-telemetry-consumer-hosting.md)        | Telemetry consumer hosting                               |
| [ADR-005](ADR-005-event-hubs-checkpointing.md)          | Event Hubs checkpointing                                 |
| [ADR-006](ADR-006-machine-state-store.md)               | Machine current-state storage                            |
| [ADR-007](ADR-007-maintenance-command-idempotency.md)   | Maintenance-command idempotency                          |
| [ADR-009](ADR-009-maintenance-command-retry-dlq.md)     | Maintenance-command retries and dead-letter recovery     |
| [ADR-010](ADR-010-replay-isolation.md)                  | Historical replay isolation                              |
| [ADR-011](ADR-011-container-apps-api-ui.md)             | Container Apps API/UI deployment                         |
| [ADR-012](ADR-012-observability-and-processing-lag.md)  | Observability and processing lag                         |
| [ADR-013](ADR-013-throughput-and-backpressure.md)       | Throughput and backpressure                              |
| [ADR-014](ADR-014-security-and-private-connectivity.md) | Security and private connectivity                        |

ADR-008 has not been created. Existing ADR numbers are retained to preserve historical references.

---

## 2. Key Architecture Decisions

### Messaging

Azure Event Hubs handles high-volume machine telemetry, while Azure Service Bus handles maintenance commands requiring queue semantics, retries, duplicate detection, and dead-letter recovery.

Event Grid is not part of the core processing path.

### Partitioning and capacity

Telemetry uses `machineId` as its Event Hubs partition key to preserve machine-scoped partition affinity.

The baseline topology uses eight partitions, one-day retention, and development capacity sized separately from production targets.

### Stream processing

A .NET Worker Service uses `EventProcessorClient` with Blob-backed partition ownership and checkpoints.

Processing precedes checkpoint advancement, and partition failures prevent subsequent checkpoint progress from passing failed work during the process lifetime.

### Machine state

Azure Cosmos DB stores the latest accepted state for each machine.

Documents use `machineId` as their identity and partition key. Sequence-aware updates prevent stale telemetry from replacing newer state.

### Maintenance reliability

Deterministic command identifiers and Service Bus duplicate detection reduce duplicate maintenance work.

Dead-letter inspection and controlled re-drive support operational recovery.

Cosmos DB state updates and Service Bus publication remain non-atomic. A transactional outbox is a future improvement.

### Replay and observability

Historical telemetry is replayed through an isolated pipeline.

OpenTelemetry and Azure Monitor expose processing outcomes, event age, checkpoint activity, consumer lag, and backpressure behavior.

### Deployment and security

Azure Container Apps hosts the API/UI, with infrastructure defined in Terraform.

The development environment prioritizes temporary, low-cost deployments. The production-reference architecture defines managed identities, least-privilege RBAC, private endpoints, and private DNS.

The complete private production topology has not been validated end-to-end.

---

## 3. ADR Format

ADRs should use the following structure:

```markdown
# ADR-NNN: Decision Title

## Status

Accepted

## Context

The architectural problem and relevant constraints.

## Decision

The selected approach.

## Alternatives Considered

Other viable approaches and their trade-offs.

## Rationale

Why the decision fits the requirements.

## Consequences

Benefits, limitations, and operational implications.

## Validation

Implementation, test, benchmark, or infrastructure evidence.

## References

Related ADRs and technical documentation.
```

An ADR may use a shorter format when additional sections would not improve clarity.

---

## 4. Decision Management

ADR statuses are:

- **Proposed:** Under evaluation.
- **Accepted:** Current architectural decision.
- **Superseded:** Replaced by a newer decision.
- **Deprecated:** Retained for historical context but no longer recommended.

Decisions should reflect explicit requirements, measured evidence where available, and documented trade-offs.

Development cost is a significant constraint. Calculated production capacity must remain distinguishable from measured demonstration results.

Accepted decisions may be superseded when implementation experience or benchmark evidence justifies a change.

---

## 5. Related Documentation

- [Architecture overview](../architecture.md)
- [Non-functional requirements](../nfr.md)
- [Demo walkthrough](../demo/demo-script.md)
- [Validation evidence](../demo/evidence-index.md)
- [Threat model](../security/threat-model.md)
