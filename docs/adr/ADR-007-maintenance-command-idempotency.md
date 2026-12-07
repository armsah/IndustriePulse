# ADR-007: Maintenance-Command Idempotency

**Status:** Accepted  
**Date:** 2026-08-30

## Context

IndustriePulse processes Azure Event Hubs telemetry with at-least-once semantics.

Consumer restarts, checkpoint failures, and retries can cause the same telemetry event to be processed multiple times.

Maintenance rules must avoid generating duplicate commands when telemetry is replayed or redelivered.

## Decision

Evaluate maintenance rules only when the machine-state projection advances successfully.

The implemented rules are:

| Rule             | Condition              |
| ---------------- | ---------------------- |
| `OVERHEAT`       | `temperatureC >= 85.0` |
| `HIGH_VIBRATION` | `vibrationMmS >= 7.0`  |

Each maintenance command receives a deterministic identifier:

```text
commandId = SHA256(eventId + ":" + ruleId)
```

The Service Bus message `MessageId` uses the same identifier.

The queue enables duplicate detection with a ten-minute history window, providing additional protection against repeated sends.

Maintenance commands use the versioned `1.0` contract defined in [`contracts/maintenance-command.v1.json`](../../contracts/maintenance-command.v1.json).

The telemetry consumer uses send-only Service Bus permissions. Validation uses separate listen-only permissions.

## Processing Sequence

For an accepted telemetry event:

1. Validate the telemetry.
2. Advance the current machine-state projection.
3. Evaluate maintenance rules.
4. Publish matching maintenance commands.
5. Advance the Event Hubs checkpoint.

Duplicate or stale telemetry may be checkpointed but does not generate additional commands.

If command publication fails, the Event Hubs checkpoint is not advanced.

## Alternatives Considered

**Generate a new command ID for every processing attempt:** Rejected because retries could create duplicate logical commands.

**Rely exclusively on Service Bus duplicate detection:** Rejected because broker-side duplicate suppression is limited by its configured detection window.

**Use a transactional outbox:** Identified as a stronger consistency model but not implemented in the current architecture.

## Rationale

Sequence-aware state updates prevent duplicate telemetry from repeatedly advancing the machine projection.

Deterministic command identifiers preserve logical command identity across retries.

Service Bus duplicate detection adds broker-side protection against repeated publication within its configured window.

The design reduces duplicate commands but does not provide exactly-once processing.

## Consistency Limitation

**Cosmos DB state advancement and Service Bus command publication are not atomic.**

Machine state is persisted before command publication.

If the state update succeeds but Service Bus publication fails, the Event Hubs checkpoint remains unchanged. When the event is redelivered, the state repository may classify it as stale because its sequence was already stored.

Consequently, the maintenance command may never be regenerated.

This is a potential lost-command scenario despite the processing-before-checkpoint policy.

A transactional outbox or equivalent durable command-intent mechanism is required to close this consistency gap.

## Consequences

### Benefits

- Deterministic maintenance-command identities.
- Reduced duplicate command generation.
- Broker-side duplicate suppression.
- Clear separation between telemetry processing and command delivery.

### Trade-offs

- Exactly-once delivery is not guaranteed.
- Service Bus duplicate detection applies only within its configured history window.
- State persistence and command publication have a consistency gap.
- Stronger delivery guarantees require durable command-intent persistence.

## Validation

Tests should verify that:

- New telemetry can generate matching maintenance commands.
- Duplicate or stale telemetry does not generate additional commands.
- Repeated processing produces the same command identifier.
- Publication failures prevent checkpoint advancement.
- Broker duplicate detection suppresses repeated sends within its configured window.

Successful unit tests do not establish atomicity between Cosmos DB and Service Bus.

## References

- [ADR-005: Event Hubs checkpointing](ADR-005-event-hubs-checkpointing.md)
- [ADR-009: Maintenance-command retries and DLQ](ADR-009-maintenance-command-retry-dlq.md)
- [Maintenance-command contract](../../contracts/maintenance-command.v1.json)
- [Maintenance workflow evidence](../evidence/p5-rule-command-flow.md)
