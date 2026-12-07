# Historical Telemetry Capture and Replay Evidence

## Objective

Validate the archival and isolated replay of historical telemetry using Azure Event Hubs Capture, Blob Storage, and a Python replay utility.

**Result:** A controlled batch of 12 historical events was successfully captured, replayed, and independently verified.

## Architecture

The validated workflow was:

```text
Live Event Hub (telemetry)
    ↓
Event Hubs Capture
    ↓
Azure Blob Storage (Avro)
    ↓
Python replay utility
    ↓
Replay Event Hub (telemetry-replay)
    ↓
Replay consumer group (replay-processor)
```

Event Hubs Capture stores telemetry in a private Blob container.

The replay utility reads the captured Avro records and publishes the original application payloads to a separate Event Hub.

## Automated Validation

The recorded test results were:

| Validation                 | Result             |
| -------------------------- | ------------------ |
| Replay tests               | 6 passed           |
| Simulator regression tests | 52 passed          |
| Terraform validation       | Successful         |
| Terraform tests            | 4 passed, 0 failed |

These results represent the historical validation run, not newly executed tests.

## Azure Integration Validation

A controlled batch of **12 telemetry events** was published to the live `telemetry` Event Hub.

### Capture and Replay Results

| Measurement          | Result |
| -------------------- | -----: |
| Avro blobs generated |      8 |
| Blobs scanned        |      8 |
| Records read         |     12 |
| Records replayed     |     12 |
| Records rejected     |      0 |

### Independent Verification

The dedicated replay verifier reported:

| Measurement                  | Result                                    |
| ---------------------------- | ----------------------------------------- |
| Expected events              | 12                                        |
| Unique application event IDs | 12                                        |
| Verification                 | `true`                                    |
| Event ID range               | `p7-history-001` through `p7-history-012` |

The results confirm that the historical batch was ingested, archived, read from Avro, republished, and consumed through the isolated replay pipeline.

## Replay Isolation and Semantics

Historical events are published to `telemetry-replay`, not the live `telemetry` Event Hub.

This prevents replay from unintentionally advancing live machine-state projections or triggering live maintenance commands.

The replay utility preserves:

- Original telemetry JSON payload.
- Application-level `eventId`.
- `machineId` as the partition key.

Original Event Hubs broker metadata is not preserved, including sequence numbers, offsets, enqueue timestamps, and partition identifiers.

Replay follows **at-least-once delivery semantics**. Repeated replay operations may produce duplicate application events, so downstream consumers must implement appropriate idempotency controls.

## Resource Cleanup

The Azure environment was temporary and was destroyed after validation.

Post-destroy checks confirmed:

- Terraform state contained no resources.
- The development resource group no longer existed.
- Runtime connection strings were cleared from the PowerShell session.

## Limitations

This experiment demonstrates functional historical capture and replay.

It does not establish sustained replay throughput, production-scale archival performance, or exactly-once processing.

## References

- [ADR-010: Historical telemetry replay isolation](../adr/ADR-010-replay-isolation.md)
- [Architecture overview](../architecture.md)
- [Evidence index](../demo/evidence-index.md)
