# Azure Monitor Observability and Processing Lag Evidence

**Date:** 2026-08-30

## Objective

Validate the export and visualization of telemetry-consumer metrics in Azure Monitor.

**Result:** Processing lag and event age were measured during a controlled backlog experiment, with subsequent metrics showing consumer catch-up.

## Observability Configuration

Terraform provisioned:

- A Log Analytics workspace.
- Workspace-based Azure Application Insights.
- An Azure Monitor Workbook named `IndustriePulse - Consumer Observability`.

The workbook provides four views:

1. Processing lag.
2. Event age.
3. Processing outcomes.
4. Processing duration.

The consumer exports metrics through OpenTelemetry, using the Event Hubs partition identifier as the metric dimension.

Machine IDs and event IDs are excluded to avoid high-cardinality metric series.

## Controlled Backlog Experiment

A deterministic telemetry batch was published before the consumer started.

| Setting            | Value         |
| ------------------ | ------------- |
| Simulated machines | 2,000         |
| Telemetry cycles   | 1             |
| Random seed        | Deterministic |
| Late events        | 0%            |
| Duplicate events   | 0%            |
| Malformed events   | 0%            |
| Missing events     | 0%            |

Starting the consumer after publication created an initial backlog that could be observed through Azure Monitor.

This experiment tested observability functionality rather than maximum ingestion or processing throughput.

## Exported Metrics

Application Insights received the following consumer metrics:

| Metric                            | Purpose                                   |
| --------------------------------- | ----------------------------------------- |
| `consumer.events.processed`       | Successfully processed events             |
| `consumer.checkpoints`            | Checkpoint activity                       |
| `consumer.processing.duration.ms` | Processing duration                       |
| `consumer.processing.lag.events`  | Distance from the observed partition head |
| `consumer.event.age.ms`           | Event age at processing time              |

The measurements confirmed that consumer activity and backlog indicators were available for workbook queries.

## Processing Lag Results

Azure Monitor recorded substantial lag while the consumer processed the initial backlog.

### Backlog Observations

| Partition aggregate | Samples | Maximum lag |
| ------------------- | ------: | ----------: |
| Observation 1       |     252 |  253 events |
| Observation 2       |     237 |  236 events |

Later metric windows reported smaller lag values:

| Observation    | Maximum lag | Minimum lag |
| -------------- | ----------: | ----------: |
| Later window 1 |   10 events |           0 |
| Later window 2 |    8 events |           0 |
| Later window 3 |     1 event |           0 |

These measurements demonstrate observable backlog and subsequent reduction in processing lag.

Processing lag measures distance from the observed Event Hubs partition head. It is not equivalent to durable checkpoint lag.

## Event Age and Processing Activity

Azure Monitor also received `consumer.event.age.ms`.

During the backlog experiment, observed event-age aggregates were approximately **90–160 seconds**.

This confirmed that broker enqueue timestamps could be used to measure telemetry staleness during processing.

Processed-event counters, checkpoint counters, and processing-duration histograms were also available, allowing processing activity to be examined alongside backlog measurements.

## Workbook Query Correction

The initial workbook queries incorrectly treated pre-aggregated OpenTelemetry histogram rows as individual scalar measurements.

The workbook was corrected to use Application Insights aggregation fields:

| Calculation      | KQL aggregation                   |
| ---------------- | --------------------------------- |
| Maximum          | `max(valueMax)`                   |
| Minimum          | `min(valueMin)`                   |
| Weighted average | `sum(valueSum) / sum(valueCount)` |
| Counter total    | `sum(valueSum)`                   |

Terraform reported the workbook update as:

```text
0 to add, 1 to change, 0 to destroy
```

The live Terraform state was subsequently checked and confirmed to contain the corrected queries.

This correction is significant because incorrect histogram aggregation can produce misleading monitoring results.

## Deployment Observations

The wider temporary Azure environment encountered two setup issues:

- The previously built Container Apps image was unavailable after recreating Azure Container Registry.
- Event Hubs Capture experienced a transient storage-destination or authentication-propagation issue.

The Azure Monitor resources were provisioned successfully.

A targeted Terraform apply restored the required Event Hubs consumer authorization rule.

These were deployment recovery actions, not the intended standard provisioning sequence.

## Interpretation and Limitations

The experiment demonstrated:

- Successful consumer metric export to Application Insights.
- Measurable processing lag during an initial backlog.
- Lower lag values as processing caught up.
- Event-age measurements based on broker enqueue timestamps.
- Corrected workbook aggregation for histogram metrics.

The test does not establish sustained production-scale throughput, a maximum Event Hubs service capacity, or durable checkpoint-lag measurements.

## References

- [ADR-012: Observability and processing lag](../adr/ADR-012-observability-and-processing-lag.md)
- [ADR-013: Throughput and backpressure](../adr/ADR-013-throughput-and-backpressure.md)
- [Throughput and backpressure evidence](p10-throughput-backpressure.md)
- [Evidence index](../demo/evidence-index.md)
