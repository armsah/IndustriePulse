# Service Bus DLQ Inspection and Re-drive Runbook

## Purpose

This runbook describes how to inspect and recover maintenance commands from the Azure Service Bus dead-letter queue (DLQ).

Recovery is operator-controlled. Messages should be re-driven only after the underlying failure has been investigated.

## Queue Configuration

| Setting                    | Value                        |
| -------------------------- | ---------------------------- |
| Service Bus tier           | Standard                     |
| Queue                      | `maintenance-commands`       |
| Dead-letter queue          | Service Bus-managed subqueue |
| Maximum delivery count     | 10                           |
| Duplicate detection        | Enabled                      |
| Duplicate-detection window | 10 minutes                   |

## Access Requirements

The maintenance application uses separate authorization rules:

| Role                     | Send | Listen | Manage |
| ------------------------ | ---- | ------ | ------ |
| Producer                 | Yes  | No     | No     |
| Receiver                 | No   | Yes    | No     |
| `maintenance-operations` | Yes  | Yes    | No     |

The operations CLI requires:

```text
INDUSTRIEPULSE_SERVICEBUS_OPERATIONS_CONNECTION_STRING
INDUSTRIEPULSE_SERVICEBUS_QUEUE_NAME
```

**Do not print, log, or commit connection strings.**

## 1. Inspect Dead-Lettered Messages

Run the following command using `IndustriePulse.Maintenance.Cli`:

```powershell
dlq inspect --max 10
```

Inspection uses Service Bus peek operations and does not remove messages.

Review the following information before taking action:

- `MessageId` and `SequenceNumber`.
- `DeliveryCount`.
- `DeadLetterReason`.
- `DeadLetterErrorDescription`.
- Message body and maintenance-command schema.

Identify the processing failure and determine whether recovery is appropriate.

## 2. Run a Controlled Failure Test

For development validation, create a deliberately invalid maintenance command:

```powershell
dlq seed-poison --message-id p6-poison-001
```

The test message is explicitly dead-lettered with:

```text
DeadLetterReason: InvalidMaintenanceCommand
```

This command is a development test fixture, not a standard production operation.

## 3. Re-drive a Message

After investigating the failure, select the message by its original broker identifier:

```powershell
dlq redrive --message-id <id>
```

The CLI:

1. Receives the selected DLQ message using `PeekLock`.
2. Creates a replacement message containing the original body.
3. Assigns a deterministic replacement broker identifier.
4. Publishes the replacement to the main queue.
5. Completes the original DLQ message only after publication succeeds.

The replacement `MessageId` follows:

```text
<originalMessageId>:redrive:<deadLetterSequenceNumber>
```

Additional metadata includes:

- `redrive`
- `originalMessageId`
- `deadLetterSequenceNumber`
- Original dead-letter reason, when available.

Using a new broker identifier prevents the intentional re-drive from being immediately suppressed by duplicate detection associated with the original identifier.

## 4. Verify Recovery

After re-drive:

1. Confirm that the replacement message was published successfully.
2. Verify that the downstream receiver processed or completed it.
3. Inspect the DLQ again to confirm the original message is no longer present.
4. Check queue counts for any remaining active or dead-lettered messages.

The recorded Azure validation completed with:

| Queue state          | Final count |
| -------------------- | ----------: |
| Active messages      |           0 |
| Dead-letter messages |           0 |

These counts describe the historical validation run, not a guaranteed outcome for every recovery operation.

## Failure Handling

**Replacement publication fails:** The original DLQ message remains available for another recovery attempt.

**Execution stops after publication but before DLQ completion:** A subsequent attempt may publish the replacement again.

The deterministic replacement identifier allows Service Bus duplicate detection to suppress repeated sends within the configured ten-minute history window.

**Re-drive is not an atomic transaction and does not guarantee exactly-once delivery.**

The current CLI is intended for targeted recovery. It scans a limited number of DLQ messages and may abandon non-target messages during the search.

## Production Hardening

Production operations should include:

- Managed identity and least-privilege RBAC.
- Auditing of inspection and re-drive operations.
- Alerts for DLQ depth and message age.
- Schema validation before resubmission.
- Rate limits and controlled bulk recovery.

## References

- [ADR-009: Maintenance-command retry and DLQ recovery](../adr/ADR-009-maintenance-command-retry-dlq.md)
- [DLQ recovery evidence](../evidence/p6-dlq-redrive.md)
- [Maintenance-command idempotency](../adr/ADR-007-maintenance-command-idempotency.md)
