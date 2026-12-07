# ADR-004: Telemetry Consumer Hosting

**Status:** Accepted

## Context

IndustriePulse requires a long-running consumer that processes partitioned Azure Event Hubs telemetry, maintains durable checkpoints, and exposes operational metrics.

The application needs explicit control over partition ownership, event processing, checkpoint advancement, shutdown, and failure recovery.

Azure Functions provides an Event Hubs trigger, but the project requires direct visibility into distributed stream-processing behavior.

## Decision

Use a **.NET Worker Service** with Azure Event Hubs `EventProcessorClient`.

The worker:

- Uses the `telemetry-processor` consumer group.
- Stores partition ownership and checkpoints in Azure Blob Storage.
- Controls processing and checkpoint advancement explicitly.
- Records consumer metrics through `System.Diagnostics.Metrics`.
- Supports local execution and containerized deployment.

## Alternatives Considered

**Azure Functions with an Event Hubs trigger** was considered but not selected.

Functions simplifies hosting and scaling, while the Worker Service provides greater control over processing lifecycle, checkpoint boundaries, and failure handling.

## Rationale

`EventProcessorClient` provides partition load balancing, ownership coordination, and checkpoint management.

A Worker Service keeps the processing lifecycle explicit and testable while allowing the application to determine when an event has been processed successfully.

The same hosting model can be used locally or deployed as a container without changing the core processing approach.

## Consequences

### Benefits

- Explicit partition ownership and checkpoint management.
- Testable processing and recovery behavior.
- Independent consumer instrumentation.
- Compatibility with containerized hosting.

### Trade-offs

- More application-managed lifecycle and error-handling logic.
- Explicit scaling and deployment configuration.
- Greater operational responsibility than a managed trigger-based model.

## Validation

The worker was validated against a temporary Azure Event Hubs deployment.

The validation demonstrated partition acquisition, simulator-event processing, Blob-backed checkpoint persistence, clean shutdown, restart, partition reacquisition, and continued checkpoint advancement.

## References

- [ADR-001: Messaging roles](ADR-001-messaging-roles.md)
- [ADR-005: Event Hubs checkpointing](ADR-005-event-hubs-checkpointing.md)
- [Consumer checkpointing evidence](../evidence/p3-consumer-checkpointing.md)
