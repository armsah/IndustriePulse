# Maintenance Rule and Command Flow Evidence

## Objective

Validate the end-to-end generation of Azure Service Bus maintenance commands from Event Hubs telemetry.

**Result:** Successfully demonstrated using live Azure services.

The validated processing path was:

```text
Event Hubs → .NET consumer → Cosmos DB → Rule engine → Service Bus
```

## Rule Engine

The implementation uses deterministic threshold rules:

| Rule | Condition | Severity | Action |
| --- | --- | --- | --- |
| `OVERHEAT` | `temperatureC >= 85.0` | `Critical` | `InspectCoolingSystem` |
| `HIGH_VIBRATION` | `vibrationMmS >= 7.0` | `Warning` | `InspectMachine` |

Maintenance commands use schema version `1.0`, defined in [maintenance-command.v1.json](../../contracts/maintenance-command.v1.json).

Command identity is deterministic:

```text
commandId = SHA256(eventId + ":" + ruleId)
```

The resulting identifier is also used as the Service Bus `MessageId`.

## Processing Behavior

The telemetry consumer:

1. Validates the incoming telemetry.
2. Attempts to advance the machine-state projection.
3. Evaluates rules only when machine state advances.
4. Publishes matching maintenance commands.
5. Advances the Event Hubs checkpoint after successful processing.

Stale and duplicate telemetry does not generate additional commands.

If Service Bus publication fails, the Event Hubs checkpoint does not advance.

## Automated Validation

### .NET Tests

| Measurement | Result |
| --- | ---: |
| Executed | 24 |
| Passed | 24 |
| Failed | 0 |
| Skipped | 0 |

Tests covered normal telemetry, both threshold rules, simultaneous matches, deterministic command identifiers, JSON serialization, publication behavior, checkpoint handling, and stale-event suppression.

### Terraform Validation

| Check | Result |
| --- | --- |
| `terraform fmt -check -recursive` | Passed |
| `terraform validate` | Passed |
| `terraform test` | **3 passed, 0 failed** |

Terraform tests verified the Service Bus queue configuration and scoped authorization rules.

These are results from the recorded validation runs, not newly executed tests.

## Azure Integration Validation

A temporary Azure deployment used the following Service Bus configuration:

| Setting | Value |
| --- | --- |
| Namespace tier | Standard |
| Queue | `maintenance-commands` |
| Duplicate detection | Enabled |
| Duplicate-detection window | 10 minutes |
| Maximum delivery count | 10 |
| Dead-letter on expiration | Enabled |
| Consumer authorization | Send-only |
| Validation receiver authorization | Listen-only |

### Test Event

The following deterministic telemetry event was published to Azure Event Hubs:

| Field | Value |
| --- | --- |
| `eventId` | `p5-live-overheat-001` |
| `machineId` | `P5-LIVE-CNC-0001` |
| `sequence` | `1` |
| `temperatureC` | `96.0` |

The running .NET consumer processed the event, advanced machine state, matched the `OVERHEAT` rule, and published a maintenance command.

### Verified Maintenance Command

The command was retrieved from Service Bus using a separate listen-only credential.

| Field | Verified value |
| --- | --- |
| `schemaVersion` | `1.0` |
| `ruleId` | `OVERHEAT` |
| `eventId` | `p5-live-overheat-001` |
| `machineId` | `P5-LIVE-CNC-0001` |
| `sequence` | `1` |
| `severity` | `Critical` |
| `action` | `InspectCoolingSystem` |

This demonstrates actual Event Hubs-to-Service Bus command publication rather than a mocked messaging workflow.

## Security and Cleanup

The telemetry consumer used a Service Bus authorization rule with **Send** permissions only.

The validation receiver used a separate **Listen** authorization rule.

After validation:

- The telemetry consumer was stopped.
- Runtime credentials were cleared from the shell.
- Terraform destroyed the temporary resources.
- `terraform state list` returned no resources.
- Azure confirmed the resource group no longer existed.

No credentials or connection strings were committed to the repository.

## Consistency Limitation

**Cosmos DB state advancement and Service Bus publication are not atomic.**

Machine state is persisted before maintenance-command publication.

If the state update succeeds but Service Bus publication fails, Event Hubs does not checkpoint the event.

However, after redelivery, the persisted sequence may cause the event to be classified as stale, preventing regeneration of the maintenance command.

This creates a potential lost-command scenario.

The implementation therefore does not guarantee exactly-once processing or atomic state-and-command persistence.

A transactional outbox or equivalent durable command-intent mechanism would address this consistency gap.

## Scope of Validation

This experiment establishes successful rule-driven command publication and verifies configured retry and dead-letter settings.

It does not independently demonstrate the complete dead-letter inspection and re-drive workflow. That workflow is documented in the separate [DLQ recovery evidence](p6-dlq-redrive.md).

## References

- [ADR-007: Maintenance-command idempotency](../adr/ADR-007-maintenance-command-idempotency.md)
- [ADR-009: Maintenance-command retry and DLQ recovery](../adr/ADR-009-maintenance-command-retry-dlq.md)
- [DLQ recovery evidence](p6-dlq-redrive.md)
- [Evidence index](../demo/evidence-index.md)