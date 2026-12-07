# IndustriePulse Technical Demo Script

**Duration:** 10–15 minutes  
**Purpose:** Demonstrate the architecture, implementation, engineering trade-offs, and captured validation evidence.

The walkthrough uses local tests and historical Azure evidence. It does not require continuously running cloud infrastructure.

## 1. Architecture and Workload

Open [architecture.md](../architecture.md) and [nfr.md](../nfr.md).

Explain the primary processing path:

```text
Python simulator → Event Hubs → .NET consumer → Cosmos DB → ASP.NET Core API
```

Supporting workflows:

- **Maintenance:** Rules generate Azure Service Bus commands.
- **Historical replay:** Event Hubs Capture archives telemetry to Blob Storage for isolated replay.
- **Observability:** OpenTelemetry exports consumer metrics to Azure Monitor.

The workload models five German manufacturing sites and 5,000 machines, each producing one event every five seconds.

This corresponds to approximately **1,000 events/s** as a design target, not a measured Azure ingestion rate.

The simulator also models late events (2%), duplicates (1%), and malformed events (0.1%).

## 2. Simulator and Local Validation

From the repository root, run:

```powershell
Push-Location simulator\python
& .\.venv\Scripts\python.exe -m pytest
Pop-Location

dotnet build .\IndustriePulse.slnx
dotnet test .\IndustriePulse.slnx --no-build

Push-Location infra\terraform
terraform fmt -check -recursive
terraform validate
terraform test
Pop-Location
```

These commands check the simulator, .NET implementation, and Terraform configuration without provisioning Azure resources.

The captured local simulator benchmark reached approximately **10,977 events/s** while modeling 10,000 virtual machines.

This measures generation and serialization performance, not Event Hubs transport throughput.

Evidence: [Simulator benchmark](../p1-simulator-benchmark.md).

## 3. Stream Processing and Machine State

Explain the consumer implementation:

- `EventProcessorClient` coordinates partition ownership.
- Blob Storage maintains durable checkpoints.
- Events are processed before checkpoints advance.
- A partition-specific failure barrier prevents checkpointing beyond failed processing.
- Cosmos DB maintains one current-state document per machine.
- Sequence-aware updates reject stale and duplicate telemetry.

Highlight that Event Hubs processing is **at-least-once**, not exactly-once.

Evidence: [Consumer checkpointing](../evidence/p3-consumer-checkpointing.md) and [Machine-state API](../evidence/p4-machine-state-api.md).

## 4. Maintenance Commands and Failure Recovery

Explain the command-processing sequence:

```text
Telemetry → State update → Maintenance rule → Service Bus command
```

Two deterministic rules are implemented:

| Rule             | Threshold          |
| ---------------- | ------------------ |
| `OVERHEAT`       | Temperature ≥ 85°C |
| `HIGH_VIBRATION` | Vibration ≥ 7 mm/s |

Maintenance commands use deterministic identifiers to reduce duplicate publication.

Service Bus provides retry handling, duplicate detection, and a dead-letter queue. The operations CLI supports targeted DLQ inspection and controlled re-drive.

**Important limitation:** Cosmos DB state updates and Service Bus publication are not atomic. A successful state update followed by a failed command send can result in a missing command. A transactional outbox would address this gap.

Evidence: [Maintenance commands](../evidence/p5-rule-command-flow.md), [DLQ recovery](../evidence/p6-dlq-redrive.md), and [Recovery runbook](../runbooks/service-bus-dlq-redrive.md).

## 5. Historical Capture and Replay

Explain how Event Hubs Capture archives telemetry as Avro files in Blob Storage.

The Python replay utility reads captured records and republishes them to a dedicated `telemetry-replay` Event Hub.

This separates historical reprocessing from live machine-state updates, maintenance commands, and consumer checkpoints.

A controlled Azure validation successfully replayed **12 historical records**, with **12 unique application event IDs** verified.

Evidence: [Capture and replay](../evidence/p7-capture-replay.md).

## 6. API, Dashboard, and Azure Hosting

Open the [Container Apps deployment evidence](../evidence/p8-container-apps-deployment.md).

The ASP.NET Core API and static dashboard share one Docker image.

The Azure deployment uses:

- Azure Container Registry for image storage.
- Azure Container Apps with external HTTPS ingress.
- A `/health` endpoint.
- Scale-to-zero configuration with 0–3 replicas.
- Cosmos DB for machine-state queries.

Validation confirmed successful container deployment, dashboard HTTP 200 responses, a healthy endpoint, and a Cosmos-backed machine lookup.

The temporary Azure environment was removed after testing.

## 7. Observability and Backpressure

Open the [observability evidence](../evidence/p9-observability-lag.md) and [throughput benchmark](../evidence/p10-throughput-backpressure.md).

OpenTelemetry captures processing outcomes, processing duration, event age, checkpoint activity, and partition-level processing lag.

A controlled slowdown produced:

| Measurement                |         Observed result |
| -------------------------- | ----------------------: |
| Producer throughput        |          16.99 events/s |
| Slowed consumer throughput |        6.1–6.9 events/s |
| Maximum lag                | 99 events per partition |
| Maximum event age          |     Approximately 218 s |

After normal processing resumed, fresh recovery markers showed:

- **Processing lag:** 0–4 events.
- **Maximum event age:** Approximately 1.71 seconds.

The synchronous Python Azure publisher reached only **14.98 events/s** during a separate throughput probe.

This identifies an application-side publisher bottleneck. It does **not** establish the Event Hubs service capacity limit.

An interrupted recovery measurement also means the project does not claim a verified end-to-end recovery duration for that run.

## 8. Production Security Reference

Open the [threat model](../security/threat-model.md) and [security access paths](../security/access-paths.md).

Explain the intended security improvements:

- Replace connection strings and SAS credentials with Microsoft Entra workload identities.
- Assign least-privilege RBAC permissions separately to the API and consumer.
- Use Private Link, private DNS, and appropriate network restrictions for Azure data services.
- Replace registry administrator credentials with managed identity and `AcrPull`.

**Implementation boundary:** The private-connectivity architecture is represented in Terraform and supporting documentation. The full production-private deployment has not been validated end to end.

## 9. Engineering Trade-offs

Close with the decisions that matter most:

- Machine-based partitioning preserves per-machine event affinity.
- Durable checkpoints support recovery but do not guarantee exactly-once processing.
- Per-event checkpointing prioritizes correctness over throughput.
- Cosmos DB and Service Bus require a stronger consistency pattern for guaranteed command publication.
- Historical replay is isolated from live processing.
- Production-scale throughput testing requires a batched or concurrent Azure publisher.
- Managed identities and private connectivity are production hardening requirements.

For supporting artifacts and historical validation results, see the [evidence index](evidence-index.md).
