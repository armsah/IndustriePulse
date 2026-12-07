# ADR-012: Observability and Processing Lag

**Status:** Accepted  
**Date:** 2026-08-30

## Context

IndustriePulse requires operational visibility into telemetry processing, failures, checkpoints, and consumer backlog.

Processing duration alone does not indicate whether a consumer is keeping pace with incoming Event Hubs telemetry.

The observability design must measure processing lag while controlling metric cardinality and monitoring costs.

## Decision

Use **OpenTelemetry, Azure Application Insights, Log Analytics, and Azure Monitor Workbooks** for consumer observability.

Terraform provisions:

- A Log Analytics workspace.
- A workspace-based Application Insights resource.
- An Azure Monitor Workbook named `IndustriePulse - Consumer Observability`.

The telemetry consumer exports:

| Metric                            | Purpose                                   |
| --------------------------------- | ----------------------------------------- |
| `consumer.events.processed`       | Successfully processed events             |
| `consumer.events.failed`          | Processing failures                       |
| `consumer.checkpoints`            | Checkpoint activity                       |
| `consumer.processing.duration.ms` | Processing duration                       |
| `consumer.processing.lag.events`  | Distance from the observed partition head |
| `consumer.event.age.ms`           | Event age at processing time              |

Metrics use the Event Hubs partition identifier as a dimension.

Machine IDs and event IDs are excluded to avoid high-cardinality metric series.

## Processing Lag

Processing lag is calculated for each processed event:

```text
processingLagEvents =
    max(0, lastEnqueuedSequenceNumber - currentEventSequenceNumber)
```

The last-enqueued sequence number comes from the Event Hubs partition's last-enqueued-event properties.

This measures the consumer's processing position relative to the observed partition head.

**Processing lag is not the same as durable checkpoint lag.** Checkpoint position may differ from processing position following failures, restarts, or ownership changes.

## Event Age

Event age is calculated using the broker enqueue timestamp:

```text
eventAgeMs =
    max(0, currentUtcTime - brokerEnqueuedTimeUtc)
```

Event age indicates how long telemetry has existed in Event Hubs before reaching application processing.

It complements processing lag and processing-duration measurements.

## Azure Monitor Aggregation

OpenTelemetry histogram measurements are exported as pre-aggregated Application Insights custom metrics.

Workbook queries use:

| Calculation              | Aggregation                       |
| ------------------------ | --------------------------------- |
| Maximum                  | `valueMax`                        |
| Minimum                  | `valueMin`                        |
| Weighted average         | `sum(valueSum) / sum(valueCount)` |
| Aggregated counter total | `sum(valueSum)`                   |

Applying `avg(value)` or `max(value)` directly to histogram metric rows would not correctly reproduce the underlying measurements.

## Dashboard

The Azure Monitor Workbook displays:

1. Processing lag.
2. Event age.
3. Processing outcomes.
4. Processing duration.

Together, these measurements support investigation of backlog accumulation, catch-up behavior, processing failures, and dependency slowdowns.

## Cost Constraints

The development monitoring configuration uses:

| Setting                    | Value                                |
| -------------------------- | ------------------------------------ |
| Log Analytics pricing tier | `PerGB2018`                          |
| Data retention             | 30 days                              |
| Daily ingestion quota      | 0.5 GB                               |
| Deployment model           | Temporary development infrastructure |

Low-cardinality metrics and controlled ingestion limits help keep observability costs predictable.

## Consequences

### Benefits

- Observable consumer backlog and recovery.
- Separation of event age from processing duration.
- Low-cardinality telemetry dimensions.
- Reproducible monitoring infrastructure.
- Consistent metrics across consumer processing operations.

### Trade-offs

- Processing lag does not represent durable checkpoint position.
- Exported histogram data is aggregated rather than individual measurements.
- Monitoring introduces ingestion and storage costs.
- Development-scale observability validation does not establish production throughput capacity.

## Validation

The observability implementation should demonstrate:

- Metric export to Application Insights.
- Correct lag and event-age calculations.
- Workbook queries using appropriate histogram aggregation.
- Visible lag growth during controlled slowdown.
- Reduced lag after normal processing capacity returns.

The monitoring configuration and controlled backpressure experiments provide supporting evidence but do not establish sustained production-scale performance.

## References

- [Architecture overview](../architecture.md)
- [ADR-005: Event Hubs checkpointing](ADR-005-event-hubs-checkpointing.md)
- [ADR-013: Throughput and backpressure](ADR-013-throughput-and-backpressure.md)
- [Observability evidence](../evidence/p9-observability-lag.md)
