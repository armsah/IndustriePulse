# IndustriePulse Simulator Benchmark

## Objective

Validate that the Python simulator can model 10,000 industrial machines and generate deterministic telemetry locally.

The benchmark measures event generation and JSON serialization. It excludes Azure services, network transport, and filesystem write performance.

## Test Environment

| Setting                | Value                           |
| ---------------------- | ------------------------------- |
| Platform               | Windows                         |
| Python                 | 3.14.2                          |
| Simulator              | IndustriePulse Python simulator |
| Execution              | Local                           |
| Random seed            | 42                              |
| Virtual machines       | 10,000                          |
| Telemetry cycles       | 100                             |
| Total events           | 1,000,000                       |
| Logical event interval | 5 seconds                       |
| Machine types          | CNC, compressor, robot          |

## Benchmark Command

```powershell
python benchmark.py --machines 10000 --cycles 100 --seed 42 --result benchmark-result-1m.json
```

## Results

| Measurement                          |                 Result |
| ------------------------------------ | ---------------------: |
| Virtual machines                     |                 10,000 |
| Telemetry cycles                     |                    100 |
| Events generated                     |              1,000,000 |
| Inventory creation time              |               0.0671 s |
| Generation and serialization time    |              91.1021 s |
| Total benchmark time                 |              91.1692 s |
| Generation throughput                | **10,976.69 events/s** |
| Average serialized payload           |           270.62 bytes |
| Serialized payload throughput        |             2.971 MB/s |
| Peak Python-tracked allocated memory |                1.13 MB |

**Result: Passed.** The simulator successfully represented 10,000 virtual machines and generated one million events.

## Interpretation

The measured generation throughput was approximately **10,977 events/s**, roughly 11 times the modeled nominal workload of 1,000 events/s.

This comparison demonstrates local event-generation headroom only. It does not establish equivalent Azure ingestion, consumer processing, or end-to-end system throughput.

The measured average event size was **270.62 bytes**. The architecture separately uses **350 bytes per event** as a conservative capacity-planning assumption.

Memory was measured using Python's `tracemalloc`. The recorded **1.13 MB** represents peak Python-tracked allocations, not total operating-system process memory.

## Reproducibility

Telemetry generation uses deterministic machine inventories and SHA-256-derived pseudo-random seeds based on:

- The configured seed.
- Machine identity.
- Telemetry sequence number.
- Random-decision type.

Given identical configuration, machine inventory, sequence numbers, and logical timestamps, the simulator produces reproducible telemetry.

CLI-level reproducibility was also verified by generating equivalent datasets and comparing their SHA-256 file hashes.

## Scope and Limitations

The benchmark measures local simulation and serialization performance.

It does not measure:

- Azure Event Hubs ingestion capacity.
- Network throughput or latency.
- Consumer processing and checkpoint persistence.
- Cosmos DB state updates.
- Service Bus maintenance workflows.
- Filesystem write throughput.
- End-to-end processing latency.

These components require separate integration and performance measurements.

## Conclusion

The simulator successfully generated **1,000,000 telemetry events across 10,000 virtual machines**, achieving **10,976.69 events/s** locally.

The result validates simulator capacity and deterministic workload generation, not production-scale distributed-system performance.

## References

- [Non-functional requirements](nfr.md)
- [Architecture overview](architecture.md)
- [Throughput and backpressure evidence](evidence/p10-throughput-backpressure.md)
- [Evidence index](demo/evidence-index.md)
