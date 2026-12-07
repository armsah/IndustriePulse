# ADR-010: Historical Telemetry Replay Isolation

**Status:** Accepted  
**Date:** 2026-08-30

## Context

IndustriePulse requires durable telemetry history and a controlled mechanism for reprocessing previously ingested events.

Event Hubs retention is not intended to provide long-term archival storage.

Historical replay must also avoid unintended changes to live machine state or the generation of live maintenance commands.

## Decision

Use **Azure Event Hubs Capture** to archive telemetry from the live `telemetry` Event Hub into Azure Blob Storage.

Replay publishes historical events to a separate Event Hub named `telemetry-replay`, using the `replay-processor` consumer group.

### Capture configuration

| Setting          | Value                       |
| ---------------- | --------------------------- |
| Storage account  | Standard LRS StorageV2      |
| Access tier      | Cool                        |
| Container        | Private `telemetry-capture` |
| Capture format   | Avro                        |
| Capture interval | 60 seconds                  |
| Size threshold   | 10 MiB                      |
| Empty archives   | Disabled                    |

### Replay processing

The Python replay utility:

1. Enumerates captured Avro blobs.
2. Reads records using `fastavro`.
3. Extracts the original telemetry payload.
4. Validates the presence of `machineId`.
5. Republishes the payload using `machineId` as the partition key.
6. Adds replay metadata to the new broker event.

Replay credentials use separate send-only and listen-only permissions.

## Isolation and Ordering

Historical events are not republished into the live telemetry Event Hub.

This prevents replay from unintentionally advancing live machine-state projections or triggering maintenance workflows.

The original telemetry payload is preserved, including its application-level `eventId` and `machineId`.

Using the original machine identifier maintains machine-scoped partition affinity in the replay Event Hub.

Original broker metadata, including sequence number, offset, enqueue time, and partition identifier, is not preserved. The replay Event Hub assigns new broker metadata.

Replay processing remains **at-least-once**. Consumers must tolerate duplicate application events when replay jobs are repeated.

## Alternatives Considered

**Replay into the live Event Hub:** Rejected because historical processing could affect live state and maintenance workflows.

**Custom archival consumer:** Not selected because native Event Hubs Capture provides durable archival without an additional ingestion component.

**Azure Data Lake Storage Gen2:** Not required for the current replay workflow. Blob Storage provides sufficient functionality with lower configuration complexity.

ADLS Gen2 remains an option for future analytics requirements.

## Rationale

Separating live and replay Event Hubs provides an explicit operational boundary.

Event Hubs Capture preserves telemetry beyond stream retention, while the isolated replay pipeline allows historical processing without sharing live consumer checkpoints or side effects.

Preserving application identifiers supports deterministic processing and duplicate detection.

## Consequences

### Benefits

- Durable telemetry history independent of Event Hubs retention.
- Isolation between live and replay processing.
- Preservation of original application payloads.
- Machine-scoped partition affinity.
- No custom archival consumer required.

### Trade-offs

- Event Hubs Capture introduces additional cost.
- Captured data uses partitioned Avro files.
- Replay creates new broker metadata.
- Consumers must tolerate duplicate events.
- The current utility scans Blob prefixes or containers rather than maintaining a replay catalog.

## Validation

A controlled Azure validation used 12 telemetry events.

| Measurement                           | Result |
| ------------------------------------- | -----: |
| Captured Avro blobs                   |      8 |
| Captured records read                 |     12 |
| Historical records replayed           |     12 |
| Rejected records                      |      0 |
| Unique application event IDs verified |     12 |
| Verification result                   | Passed |

The temporary Azure infrastructure was destroyed after validation.

These results demonstrate the controlled replay workflow, not sustained replay throughput at production scale.

## References

- [Architecture overview](../architecture.md)
- [ADR-001: Messaging roles](ADR-001-messaging-roles.md)
- [ADR-002: Partition-key strategy](ADR-002-event-hubs-partition-key.md)
- [Replay validation evidence](../evidence/p7-capture-replay.md)
