# Throughput and Backpressure Benchmark

**Date:** 2026-08-31

## Objective

Measure Azure Event Hubs ingestion, consumer backpressure, and recovery under controlled conditions.

The benchmark evaluates actual throughput and processing behavior. It does not attempt to establish the maximum capacity of Azure Event Hubs.

## Test Configuration

| Component              | Configuration                                      |
| ---------------------- | -------------------------------------------------- |
| Event Hubs             | Standard                                           |
| Throughput units       | 1                                                  |
| Telemetry partitions   | 8                                                  |
| Auto-inflate           | Disabled                                           |
| Consumer group         | `telemetry-processor`                              |
| Consumer               | .NET `EventProcessorClient`                        |
| Checkpoint storage     | Azure Blob Storage                                 |
| State projection       | Azure Cosmos DB                                    |
| Maintenance processing | Rule evaluation in the consumer                    |
| Observability          | OpenTelemetry, Application Insights, Azure Monitor |

The simulator supports configurable producer pacing and reports achieved throughput.

The consumer supports `Benchmark:ProcessingDelayMs`, which introduces a cancellable delay before normal event processing. The default value is `0`.

## Local Producer Pacing

A local test verified rate control without Azure transport overhead.

| Measurement         |             Result |
| ------------------- | -----------------: |
| Target rate         |       100 events/s |
| Logical events      |                200 |
| Emitted records     |                200 |
| Elapsed time        |            2.004 s |
| Achieved throughput | **99.81 events/s** |

The result validates local pacing accuracy, not Azure ingestion capacity.

## Azure Publisher Throughput

A separate test requested 1,000 events/s using the existing Python Azure publisher.

| Measurement         |             Result |
| ------------------- | -----------------: |
| Requested rate      |     1,000 events/s |
| Logical events      |                500 |
| Emitted records     |                500 |
| Elapsed time        |           33.379 s |
| Achieved throughput | **14.98 events/s** |

The current `AzureEventHubSink` sends events synchronously, one event per send operation.

This implementation became the bottleneck before the Event Hubs service limit was reached.

**The result must not be interpreted as an Event Hubs throughput ceiling.**

## Controlled Backpressure

The consumer was configured with:

```text
Benchmark:ProcessingDelayMs=1000
```

The injected one-second delay reduced downstream processing capacity.

### Producer Measurements

| Measurement         |             Result |
| ------------------- | -----------------: |
| Logical events      |              3,000 |
| Emitted records     |              3,000 |
| Elapsed time        |          176.611 s |
| Achieved throughput | **16.99 events/s** |

### Consumer Measurements

Azure Monitor reported approximately **366–416 processed events/minute**, equivalent to **6.1–6.9 events/s**.

Because the producer's arrival rate exceeded consumer processing capacity, an Event Hubs backlog accumulated.

### Processing Lag and Event Age

| Measurement                  |            Observed result |
| ---------------------------- | -------------------------: |
| Partitions reporting lag     |                          8 |
| Maximum lag                  |    99 events per partition |
| Average lag by partition     | Approximately 39–49 events |
| Maximum event age            |                 218,023 ms |
| Maximum event age in seconds |        Approximately 218 s |

The results demonstrate increasing processing lag and event age under constrained consumer capacity.

## Recovery

The artificial delay was removed:

```text
Benchmark:ProcessingDelayMs=0
```

The initial background recovery command failed because a DLL path containing spaces was not quoted correctly.

A foreground launch confirmed that the consumer could start successfully. The background command was then corrected.

After the zero-delay consumer resumed, an 80-event marker batch was published.

### Recovery Measurements

| Measurement              |                   Result |
| ------------------------ | -----------------------: |
| Marker events            |                       80 |
| Partitions observed      |                        8 |
| Maximum marker lag       | 0–4 events per partition |
| Minimum lag              |     0 on every partition |
| Maximum marker event age |   Approximately 1,712 ms |
| Minimum marker event age |   Approximately 75–94 ms |

The fresh marker measurements support the conclusion that the accumulated backlog had drained and low-lag processing had resumed.

**An exact recovery duration is not reported.** The initial process-launch error interrupted the measurement, preventing a reliable uninterrupted recovery-time calculation.

## Interpretation and Limitations

The experiment demonstrates three behaviors:

1. Backlog accumulates when telemetry arrival exceeds consumer processing capacity.
2. Event Hubs retains telemetry while consumers fall behind.
3. Processing lag and event age return to low values after sufficient consumer capacity is restored.

The results have important limits:

- The synchronous Python publisher achieved only approximately 15–17 events/s in Azure.
- The benchmark did not saturate Event Hubs.
- Eight partitions limit useful partition-level consumer parallelism.
- Artificial processing delay does not reproduce every real-world dependency bottleneck.
- Cosmos DB writes, maintenance rules, checkpointing, and downstream services contribute to actual processing time.
- Auto-inflate was disabled to preserve test determinism and control costs.
- The modeled **1,000 events/s** nominal workload remains a sizing target, not an executed Azure result.
- The interrupted recovery run does not support a precise recovery-time claim.

A service-capacity benchmark would require batched, asynchronous, or concurrent event publishing.

## Conclusion

The controlled Azure experiment demonstrated measurable backpressure, backlog accumulation, and subsequent recovery.

It provides evidence of stream-processing behavior under constrained consumer capacity, **not production-scale throughput certification**.

## References

- [ADR-003: Event Hubs capacity](../adr/ADR-003-event-hubs-capacity.md)
- [ADR-012: Observability and processing lag](../adr/ADR-012-observability-and-processing-lag.md)
- [ADR-013: Throughput and backpressure](../adr/ADR-013-throughput-and-backpressure.md)
- [Evidence index](../demo/evidence-index.md)
