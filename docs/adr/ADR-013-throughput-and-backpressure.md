# ADR-013: Throughput and Backpressure

**Status:** Accepted

## Context

IndustriePulse requires measurable evidence of telemetry throughput, downstream slowdown, backlog accumulation, and recovery.

The Python Azure publisher sends events synchronously, making it suitable for functional testing but unsuitable for establishing the maximum throughput of Azure Event Hubs.

Benchmark results must distinguish achieved performance from requested rates and calculated production capacity.

## Decision

Use configuration-controlled benchmarks to measure throughput and backpressure without changing normal processing semantics.

The implementation provides:

- Configurable producer pacing through a target events-per-second setting.
- Measurement of achieved rather than requested throughput.
- An optional consumer delay configured through `Benchmark:ProcessingDelayMs`.
- A default processing delay of zero.
- Delay injection before durable event processing.
- Azure Monitor processing lag and event age as primary backpressure indicators.

The controlled benchmark uses Event Hubs Standard with one throughput unit, eight partitions, and auto-inflate disabled.

## Alternatives Considered

### Increase Event Hubs throughput units

Not selected because the synchronous producer was already the limiting component. Additional throughput units would increase cost without resolving the observed publisher bottleneck.

### Enable auto-inflate

Not selected because automatic capacity changes would reduce benchmark reproducibility and introduce additional cost.

### Report requested throughput as achieved throughput

Rejected. The benchmark reports measured event rates and clearly distinguishes execution results from capacity targets.

## Rationale

Controlled consumer delays make it possible to reduce processing capacity without changing the application's normal behavior.

When the arrival rate exceeds consumer throughput, processing lag and event age increase.

Restoring normal processing capacity allows the consumer to reduce its backlog.

This demonstrates backpressure and recovery behavior without requiring production-scale ingestion.

## Results

The synchronous Python publisher achieved approximately **15–17 events/s** in the Azure environment.

The controlled experiment demonstrated:

- Incoming telemetry exceeding deliberately reduced consumer capacity.
- Increasing Event Hubs processing lag.
- Increasing event age during the slowdown.
- Reduced backlog after normal processing resumed.

The benchmark does not establish the Event Hubs service throughput ceiling.

A process-launch quoting error interrupted the initial recovery-time measurement. The available evidence supports eventual recovery, not a verified end-to-end recovery duration for that interrupted run.

## Consequences

### Benefits

- Reproducible producer pacing and consumer slowdown.
- Observable backlog growth and recovery.
- No artificial processing delay during normal operation.
- Clear separation between measured performance and design targets.
- Cost-controlled benchmark infrastructure.

### Trade-offs

- Synchronous publishing limits achieved Azure throughput.
- The benchmark does not validate production-scale ingestion.
- Consumer delay simulates reduced capacity rather than reproducing every real dependency failure.
- Uninterrupted benchmark execution is required for reliable recovery-time measurements.

Future capacity testing should use batched publishing, asynchronous sends, or multiple concurrent producers.

## Validation

Benchmark evidence should include achieved producer throughput, consumer processing rate, processing lag, event age, and recovery observations.

Results must identify configuration settings and distinguish measured outcomes from theoretical capacity.

## References

- [ADR-003: Event Hubs capacity](ADR-003-event-hubs-capacity.md)
- [ADR-012: Observability and processing lag](ADR-012-observability-and-processing-lag.md)
- [Throughput and backpressure evidence](../evidence/p10-throughput-backpressure.md)
- [Non-functional requirements](../nfr.md)
