# ADR-009: Maintenance Command Retry and DLQ Recovery

**Status:** Accepted

## Context

IndustriePulse uses Azure Service Bus for maintenance commands that require reliable delivery, retries, duplicate detection, and dead-letter handling.

Messages that repeatedly fail processing must remain available for diagnosis and controlled recovery.

## Decision

Use the native Service Bus dead-letter subqueue for failed maintenance commands.

The queue uses a maximum delivery count of **10**. Controlled validation failures may be explicitly dead-lettered with a diagnostic reason and description.

Operators must inspect failed messages before initiating recovery.

Re-drive preserves the original message body and business identity but assigns a deterministic replacement broker identifier:

```text
<originalMessageId>:redrive:<deadLetterSequenceNumber>
```

This prevents intentional recovery from being immediately suppressed by duplicate detection associated with the original `MessageId`.

Re-driven messages include the following metadata:

- `redrive`
- `originalMessageId`
- `deadLetterSequenceNumber`
- Original dead-letter reason, when available.

The recovery operation sends the replacement message before completing the original dead-lettered message.

Operational tooling uses dedicated Service Bus permissions with **Send** and **Listen** access, without **Manage** permissions.

## Alternatives Considered

**Reuse the original broker MessageId:** Rejected because Service Bus duplicate detection could suppress the replacement message.

**Complete the dead-lettered message before sending:** Rejected because a failed replacement send could permanently lose the recovery opportunity.

**Automatically re-drive every dead-lettered message:** Rejected because unresolved processing failures could produce repeated failures or duplicate business actions.

## Rationale

Non-destructive inspection allows operators to identify the failure before recovery.

A deterministic replacement identifier supports repeated recovery attempts while retaining the original business identity.

Sending before completing the dead-lettered message ensures the original remains available if publication fails.

## Consequences

### Benefits

- Failed commands remain available for investigation.
- Operators control recovery decisions.
- Original business identity is preserved.
- Failed replacement sends leave the original message recoverable.
- Duplicate detection provides limited protection against repeated re-drive attempts.

### Trade-offs

- A failure after replacement publication but before DLQ completion can cause another re-drive attempt.
- Duplicate detection applies only within the configured history window.
- Re-drive is not an atomic transaction and does not guarantee exactly-once delivery.
- The current CLI supports targeted recovery rather than high-volume bulk processing.
- Non-target messages may be abandoned while the CLI searches the DLQ.

Production hardening should include managed identity, RBAC, operational auditing, DLQ monitoring, and controlled bulk recovery.

## Validation

Recovery validation should demonstrate:

- Failed command delivery and dead-letter isolation.
- Non-destructive inspection of the failure reason.
- Replacement publication with deterministic identification.
- Preservation of the original business identity.
- Completion of the original DLQ message after successful publication.
- Recovery behavior when replacement publication fails.

## References

- [ADR-001: Messaging roles](ADR-001-messaging-roles.md)
- [ADR-007: Maintenance-command idempotency](ADR-007-maintenance-command-idempotency.md)
- [DLQ recovery runbook](../runbooks/service-bus-dlq-redrive.md)
- [DLQ and re-drive evidence](../evidence/p6-dlq-redrive.md)
