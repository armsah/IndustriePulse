# ADR-005: Event Hubs Checkpointing and Failure Recovery

**Status:** Accepted

## Context

Azure Event Hubs preserves event ordering within partitions but does not guarantee exactly-once application processing.

IndustriePulse requires durable processing progress without allowing failed events to be skipped after a consumer restart.

Checkpointing before successful processing, or advancing past a failed event, could result in lost application work.

## Decision

Use Azure Blob Storage for `EventProcessorClient` partition ownership and checkpoints.

The processing sequence is:

1. Receive an Event Hubs event.
2. Validate and process the event.
3. Advance the checkpoint only after successful processing.

When processing fails, a partition-specific failure barrier prevents further checkpoint advancement for that partition during the worker's lifetime.

Other partitions can continue processing and checkpointing independently.

After restart, the in-memory barrier is cleared. The durable checkpoint remains at its last successful position, allowing uncheckpointed events to be replayed.

Blob checkpoints track stream-processing progress, not machine or maintenance business state.

## Alternatives Considered

**Checkpoint before processing:** Rejected because failures could cause unprocessed events to be skipped.

**Continue checkpointing after a failure:** Rejected because a later successful event could advance the durable checkpoint beyond failed work.

**Stop all partitions after one failure:** Rejected because unrelated partitions should continue operating independently.

## Rationale

The failure barrier preserves the intended at-least-once processing semantics.

If event N fails, checkpointing event N+1 could cause recovery to resume beyond the failed event.

Preventing further checkpoint advancement on the affected partition avoids this failure mode while preserving progress elsewhere.

## Consequences

### Benefits

- Durable recovery after consumer restarts.
- Protection against checkpointing beyond failed events.
- Independent processing progress across partitions.
- Explicit and testable recovery behavior.

### Trade-offs

- Permanently unprocessable events can prevent checkpoint progress.
- Replayed events may be processed more than once.
- Per-event checkpointing increases storage operations.
- Production throughput may require checkpoint batching and additional failure-recovery controls.

Service Bus dead-letter handling applies to maintenance commands and does not, by itself, resolve poison telemetry events in Event Hubs.

## Validation

Unit tests verify successful checkpointing, rejection of checkpoints after processing failures, checkpoint-error propagation, and partition-level failure isolation.

Azure integration validation demonstrated partition ownership acquisition, Blob checkpoint creation, clean shutdown, restart, ownership reacquisition, and continued checkpoint advancement.

## References

- [ADR-004: Telemetry consumer hosting](ADR-004-telemetry-consumer-hosting.md)
- [ADR-013: Throughput and backpressure](ADR-013-throughput-and-backpressure.md)
- [Consumer checkpointing evidence](../evidence/p3-consumer-checkpointing.md)
- [Architecture overview](../architecture.md)
