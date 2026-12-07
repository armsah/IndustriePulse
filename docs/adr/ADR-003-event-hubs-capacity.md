# ADR-003: Event Hubs Partition Count and Capacity

**Status:** Accepted  
**Date:** 2026-08-29

## Context

IndustriePulse uses Azure Event Hubs Standard for industrial telemetry ingestion.

The baseline workload models 5,000 machines generating approximately 1,000 events per second, with a planning payload of 350 bytes per event.

The architecture requires machine-level partition affinity, independent consumer groups, processing parallelism, and predictable infrastructure costs.

Event Hubs partition count and throughput-unit capacity address different constraints.

Partitions determine available stream-processing parallelism. Throughput units provide aggregate namespace ingress and egress capacity.

---

## Decision

The primary telemetry Event Hub uses:

| Configuration               | Selected value                        |
| --------------------------- | ------------------------------------- |
| Service tier                | Event Hubs Standard                   |
| Partitions                  | 8                                     |
| Retention                   | 1 day                                 |
| Normal development capacity | 1 throughput unit                     |
| Auto-inflate                | Disabled initially                    |
| Event Hubs Capture          | Enabled only when required for replay |

Throughput units may be increased temporarily for specific benchmarks.

Development capacity, executed benchmark capacity, and reference-production sizing must remain explicitly distinguished.

---

## Partition Count

Eight partitions provide a practical balance between consumer concurrency and operational complexity.

A deterministic local distribution analysis using 5,000 machine identifiers produced:

| Measurement                    | Result |
| ------------------------------ | -----: |
| Partitions used                | 8 of 8 |
| Minimum machines per partition |    581 |
| Maximum machines per partition |    654 |
| Maximum/mean ratio             |  1.046 |
| Coefficient of variation       |  0.035 |

The analysis demonstrates useful partition-key cardinality but does not reproduce Azure Event Hubs' internal partition-assignment algorithm.

Eight partitions allow up to eight active partition-owning consumers within one consumer group before additional instances become idle.

### Alternatives considered

| Partition count | Assessment                                                                       |
| --------------- | -------------------------------------------------------------------------------- |
| 1–2             | Insufficient consumer parallelism.                                               |
| 4               | Suitable for initial throughput but restricts future scale-out.                  |
| 8               | Selected balance of concurrency and complexity.                                  |
| 16–32           | Additional checkpoint and ownership overhead without a demonstrated requirement. |

For the selected Standard-tier configuration, increasing partition count later requires migration planning rather than assuming automatic expansion.

---

## Throughput-Unit Sizing

The capacity model uses the documented Standard-tier planning limits of approximately 1 MB/s or 1,000 ingress events/s per throughput unit, whichever constraint is reached first.

These limits must be checked against current Azure service documentation before production deployment.

| Scenario                    |           Events/s | Payload rate | Planned TUs |
| --------------------------- | -----------------: | -----------: | ----------: |
| Normal development          | Low-volume testing |     Variable |           1 |
| Baseline Azure validation   |              1,000 |    0.35 MB/s |           2 |
| Higher-load benchmark       |              2,000 |    0.70 MB/s |           3 |
| Reference production sizing |              4,000 |    1.40 MB/s |           5 |

At the assumed payload size, the ingress event-rate limit is more restrictive than the payload-bandwidth limit.

### Development

One throughput unit supports infrastructure validation, connectivity testing, checkpoint development, and low-volume integration tests.

It does not provide meaningful headroom for sustained operation at the 1,000-events/s design target.

### Baseline validation

Two throughput units provide capacity above the theoretical minimum for a 1,000-events/s workload.

This avoids running the benchmark directly against the nominal single-TU event-rate ceiling.

### Higher-load benchmark

Three throughput units are planned for 2,000 events/s, providing 50% event-rate headroom above the theoretical two-TU minimum.

### Production reference

The 4,000-events/s sizing scenario requires a theoretical minimum of four throughput units based on event rate.

Five throughput units provide approximately 25% additional event-rate capacity.

**These values are capacity calculations, not demonstrated Azure throughput.**

Production sizing requires actual message sizes, burst behavior, consumer topology, ingress and egress measurements, and sustained benchmark evidence.

---

## Retention and Capture

The primary telemetry Event Hub uses one-day retention.

At the modeled workload, this represents approximately 30.24 GB of uncompressed application payload per day.

Actual Event Hubs storage consumption may differ because of message encoding and service accounting.

Longer-term history belongs in the platform's telemetry storage and Capture pipeline.

Event Hubs Capture is enabled when historical replay requires it, rather than as an unnecessary dependency for basic ingestion and checkpoint validation.

---

## Egress and Consumer Scaling

Multiple consumer groups can independently read the same telemetry stream.

Aggregate egress therefore increases as additional consumers are introduced.

Capacity planning must account for both ingestion and consumption, including:

- Consumer-group count.
- Event size and ingestion bursts.
- Partition-processing concurrency.
- Checkpoint overhead.
- Downstream processing latency.
- Backlog recovery requirements.

Ingress capacity alone does not establish end-to-end processing capacity.

---

## Cost Constraints

Normal development should remain at one Standard throughput unit unless a specific experiment requires more capacity.

Auto-inflate remains disabled initially to keep costs predictable.

Higher throughput settings should be temporary, recorded alongside benchmark results, and reduced after validation.

Development resources should be destroyed when no longer required.

Local simulation and calculated production sizing must not be presented as executed Azure performance measurements.

---

## Consequences

### Benefits

- Eight partitions provide useful consumer scale-out capacity.
- The selected `machineId` key supports distribution across partitions.
- Development and benchmark workloads can use different throughput-unit settings.
- One-day retention limits unnecessary storage consumption.
- Explicit scaling keeps development costs predictable.

### Trade-offs

- More partitions increase checkpointing and ownership overhead.
- Partition-count changes require migration planning for the selected topology.
- One throughput unit is insufficient for sustained reference-load operation with comfortable headroom.
- Higher-capacity benchmarks introduce additional temporary cost.
- Production requirements may invalidate initial sizing assumptions.

---

## Validation

The decision requires:

- Eight Event Hubs partitions.
- Event Hubs Standard.
- One-day telemetry retention.
- One throughput unit for normal development.
- Explicit capacity changes for benchmark workloads.
- Recorded throughput-unit configurations in performance evidence.
- Clear separation between measured performance and calculated capacity.

Capacity assumptions should be revised when measured Azure throughput, processing lag, and recovery results justify changes.

---

## References

- [ADR-001: Messaging roles](ADR-001-messaging-roles.md)
- [ADR-002: Partition-key strategy](ADR-002-event-hubs-partition-key.md)
- [ADR-013: Throughput and backpressure](ADR-013-throughput-and-backpressure.md)
- [Non-functional requirements](../nfr.md)
- [Benchmark evidence](../evidence/p10-throughput-backpressure.md)
