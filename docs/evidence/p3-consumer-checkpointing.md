# Event Hubs Consumer and Checkpointing Evidence

## Objective

Validate the .NET telemetry consumer, durable Azure Event Hubs checkpoints, restart recovery, and failure handling.

## Implementation

The consumer uses a **.NET 10 Worker Service** with Azure Event Hubs `EventProcessorClient`.

Implemented features include:

- Dedicated `telemetry-processor` consumer group.
- Listen-only Event Hubs authorization.
- Blob-backed partition ownership and checkpoints.
- Validation and processing before checkpoint advancement.
- Partition-specific checkpoint barriers after processing failures.
- Graceful worker startup and shutdown.
- Application-level metrics using `System.Diagnostics.Metrics`.

Consumer metrics include processed events, failed events, checkpoints, and processing duration.

OpenTelemetry and Azure Monitor provide the broader observability integration documented separately.

## Automated Validation

The .NET 10 solution built successfully.

The checkpointing test suite produced:

| Measurement    | Result |
| -------------- | -----: |
| Tests executed |      7 |
| Passed         |      7 |
| Failed         |      0 |
| Skipped        |      0 |

Tests covered:

- Successful processing and checkpoint advancement.
- Malformed telemetry and missing required fields.
- Checkpoint failure propagation.
- Partition-specific failure barriers.

These results represent the recorded test execution, not a new test run.

## Azure Integration Validation

A temporary Azure environment used:

| Component              | Configuration                |
| ---------------------- | ---------------------------- |
| Event Hubs             | Standard                     |
| Telemetry partitions   | 8                            |
| Consumer group         | `telemetry-processor`        |
| Producer authorization | Send-only                    |
| Consumer authorization | Listen-only                  |
| Checkpoint storage     | Standard LRS Storage Account |
| Blob container         | Private checkpoint container |

### Initial Processing

The Python simulator published **20 clean telemetry events** without injected faults.

Blob inspection confirmed the creation of partition ownership and durable checkpoint records.

### Restart Recovery

The consumer was stopped and restarted.

After restart:

- Partition ownership was reacquired.
- A second batch of **10 clean telemetry events** was published.
- Durable checkpoint timestamps advanced.

This demonstrated checkpoint persistence and continued processing progress after worker restart.

## Processing Guarantees and Limitations

The consumer follows **at-least-once processing semantics**.

Events are checkpointed only after successful validation and processing.

If an event fails, a partition-specific barrier prevents later successful events from advancing the checkpoint beyond that failure during the same worker process.

After restart, the durable checkpoint remains at its last successful position, allowing uncheckpointed work to be replayed.

This approach has important limitations:

- Replayed events may be processed more than once.
- A persistent poison telemetry event can block safe checkpoint progress for its partition.
- Service Bus dead-letter handling for maintenance commands does not automatically resolve poison telemetry events in Event Hubs.
- Per-event checkpointing prioritizes correctness and introduces additional storage operations.
- Production throughput may require checkpoint batching or cadence adjustments.

The validation does not establish exactly-once processing or sustained production-scale throughput.

## Resource Cleanup

The Azure environment was deployed only for integration validation.

After testing:

- Terraform destroyed all **8 managed resources**.
- Terraform state was empty.
- The development resource group no longer existed.
- Local environment variables containing Event Hubs and Storage credentials were removed.

## References

- [ADR-004: Telemetry consumer hosting](../adr/ADR-004-telemetry-consumer-hosting.md)
- [ADR-005: Event Hubs checkpointing](../adr/ADR-005-event-hubs-checkpointing.md)
- [Throughput and backpressure evidence](p10-throughput-backpressure.md)
- [Evidence index](../demo/evidence-index.md)
