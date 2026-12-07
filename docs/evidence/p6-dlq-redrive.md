# Service Bus DLQ and Re-drive Evidence

## Objective

Validate the inspection and controlled recovery of dead-lettered Azure Service Bus maintenance commands.

**Result:** A deliberately dead-lettered message was recovered, processed, and removed from the queue.

## Implementation

The `IndustriePulse.Maintenance.Cli` provides operational commands for inspecting dead-lettered messages, injecting controlled test failures, and re-driving selected messages.

Supported commands:

```text
dlq inspect [--max 10]
dlq seed-poison [--message-id <id>]
dlq redrive --message-id <id>
```

Re-drive preserves the original message body and business identity while assigning a deterministic replacement broker identifier.

The implementation also includes a re-drive factory test and an [operational runbook](../runbooks/service-bus-dlq-redrive.md).

## Authorization

A dedicated Service Bus authorization rule provides the operations CLI with:

| Permission | Enabled |
| --- | --- |
| Send | Yes |
| Listen | Yes |
| Manage | No |

Existing producer and receiver permissions remain unchanged.

## Automated Validation

The recorded validation results were:

| Validation | Passed | Failed | Skipped |
| --- | ---: | ---: | ---: |
| .NET tests | 25 | 0 | 0 |
| Terraform tests | 3 | 0 | — |

Terraform formatting and configuration validation also passed.

These results represent the documented test execution, not a new test run.

## Azure Integration Validation

A temporary Azure environment was used to demonstrate the complete recovery workflow.

### Initial Queue State

| Metric | Count |
| --- | ---: |
| Active messages | 0 |
| Dead-letter messages | 0 |

### Poison-Message Injection

A controlled poison message was injected and explicitly dead-lettered.

DLQ inspection returned:

| Field | Verified value |
| --- | --- |
| `MessageId` | `p6-poison-001` |
| `SequenceNumber` | `1` |
| `DeadLetterReason` | `InvalidMaintenanceCommand` |
| `DeadLetterErrorDescription` | `P6 controlled poison message failed maintenance-command validation.` |

The diagnostic description is preserved exactly as recorded during the historical test.

### Re-drive

The CLI republished the message using the deterministic broker identifier:

```text
p6-poison-001:redrive:1
```

A receiver verified:

| Field | Verified value |
| --- | --- |
| Original message ID | `p6-poison-001` |
| Re-drive message ID | `p6-poison-001:redrive:1` |
| Re-drive flag | `True` |

The recovered message was completed successfully.

### Final Queue State

| Metric | Count |
| --- | ---: |
| Active messages | 0 |
| Dead-letter messages | 0 |

A subsequent re-drive attempt correctly reported that the original message was no longer present in the DLQ.

## Recovery Guarantees and Limitations

The re-drive operation publishes the replacement message **before** completing the original DLQ message.

This ordering provides the following behavior:

- If replacement publication fails, the original message remains available for recovery.
- If execution stops after publication but before DLQ completion, another re-drive attempt may occur.
- Deterministic replacement identifiers allow Service Bus duplicate detection to suppress repeated sends within its configured detection window.

**Re-drive is not an atomic distributed transaction and does not provide exactly-once delivery.**

The CLI supports targeted operator recovery rather than large-scale automated reprocessing.

## Resource Cleanup

The temporary Azure environment was destroyed after validation.

Runtime Service Bus credentials were also cleared from the local environment.

## References

- [ADR-009: Maintenance-command retry and DLQ recovery](../adr/ADR-009-maintenance-command-retry-dlq.md)
- [DLQ recovery runbook](../runbooks/service-bus-dlq-redrive.md)
- [Maintenance-command evidence](p5-rule-command-flow.md)
- [Evidence index](../demo/evidence-index.md)