# Machine-State Store and API Evidence

## Objective

Validate durable machine-state projection in Azure Cosmos DB and retrieval through the ASP.NET Core API.

## Storage Configuration

Azure Cosmos DB for NoSQL was selected for the current-state projection.

| Setting               | Configuration    |
| --------------------- | ---------------- |
| Database              | `industriepulse` |
| Container             | `machine-state`  |
| Document ID           | Machine ID       |
| Partition key         | `/machineId`     |
| Consistency           | Session          |
| Development capacity  | Serverless       |
| Partition-key version | 2                |

Each machine has one current-state document.

A telemetry event advances the stored projection only when its `sequence` is greater than the previously accepted sequence.

This prevents duplicate, late, or out-of-order events from overwriting newer machine state.

The primary access pattern is a Cosmos DB point read using machine identity.

## Consumer Integration

The Event Hubs consumer accesses the state store through `IMachineStateRepository`.

Processing follows this sequence:

1. Parse and validate telemetry.
2. Attempt to advance the machine-state projection.
3. Checkpoint the Event Hubs event only after successful state processing.

Stale or duplicate events may be checkpointed without modifying current state.

Malformed telemetry and state-store failures prevent checkpoint advancement. The partition-specific failure barrier also prevents later events from moving the checkpoint beyond failed processing during the same worker process.

## API Contract

The ASP.NET Core API exposes:

```http
GET /api/machines/{machineId}
```

| Response        | Meaning                        |
| --------------- | ------------------------------ |
| `200 OK`        | Current machine state returned |
| `404 Not Found` | Machine does not exist         |

## Automated Validation

### .NET Tests

The recorded .NET test execution completed successfully:

| Measurement | Result |
| ----------- | -----: |
| Total tests |     15 |
| Passed      |     15 |
| Failed      |      0 |
| Skipped     |      0 |

Tests covered repository updates, stale and duplicate handling, API responses, consumer persistence, validation failures, checkpoint failures, and partition checkpoint barriers.

### Terraform Tests

Terraform validation completed successfully.

**Result: 2 passed, 0 failed.**

Tests covered the Event Hubs module and Cosmos DB configuration, including serverless capacity, Session consistency, database and container names, partitioning, and partition-key version.

## Azure Integration Validation

Terraform provisioned a temporary environment.

```text
Apply complete! Resources: 11 added, 0 changed, 0 destroyed.
```

The validated processing path was:

```text
Python simulator
    ↓
Azure Event Hubs
    ↓
.NET telemetry consumer
    ↓
Azure Cosmos DB
    ↓
ASP.NET Core API
```

A live API request was executed:

```http
GET /api/machines/CNC-00001
```

The response returned current machine state with:

```json
{
  "sequence": 2,
  "timestamp": "2026-01-01T00:00:05+00:00"
}
```

These are the relevant values from the recorded response, not a complete response payload.

The returned sequence confirms that the later event from the two-cycle telemetry run became the current projected state.

## Resource Cleanup

The Azure environment was destroyed after validation.

Post-destroy checks confirmed:

- Terraform state contained no resources.
- The development resource group no longer existed.
- Event Hubs, checkpoint-storage, Cosmos DB, and producer credentials were removed from the PowerShell environment.

The recorded validation concluded with no remaining deployed infrastructure from that test.

## Limitations

This experiment demonstrates current-state projection, API retrieval, and integration functionality.

It does not establish production-scale Cosmos DB throughput, request-unit consumption, or API latency under sustained load.

## References

- [ADR-006: Machine current-state store](../adr/ADR-006-machine-state-store.md)
- [Consumer checkpointing evidence](p3-consumer-checkpointing.md)
- [Architecture overview](../architecture.md)
- [Evidence index](../demo/evidence-index.md)
