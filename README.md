# IndustriePulse

IndustriePulse is an industrial telemetry and maintenance-event platform built with Azure, .NET 10, Python, Terraform and OpenTelemetry.

The platform models a distributed manufacturing environment and demonstrates event-driven processing, durable checkpointing, machine-state projection, maintenance automation, historical replay and operational observability.

## 1. What problem is solved?

Industrial operators need continuous visibility into machine conditions, reliable maintenance workflows and historical telemetry for failure analysis.

IndustriePulse simulates CNC machines, compressors and industrial robots across five manufacturing sites. Each machine produces telemetry containing temperature, vibration, pressure, RPM, sequence number and event timestamp.

The modeled workload consists of 5,000 machines emitting telemetry every five seconds, representing a nominal ingress target of 1,000 events/s.

The platform handles duplicate, delayed, malformed and out-of-order events while maintaining current machine state and detecting maintenance conditions.

[Non-functional requirements](docs/nfr.md)

---

## 2. What is the architecture?

```mermaid
flowchart LR
    SIM[Python Simulator]
    EH[Azure Event Hubs]
    CON[.NET Consumer]
    CP[Blob Checkpoints]
    DB[Cosmos DB]
    SB[Service Bus]
    DLQ[Dead-letter Queue]
    CAP[Event Hubs Capture]
    REP[Replay Pipeline]
    API[ASP.NET Core API/UI]
    MON[Azure Monitor]

    SIM -->|machineId| EH
    EH --> CON
    EH --> CAP
    CON --> CP
    CON --> DB
    CON --> SB
    SB --> DLQ
    CAP --> REP
    DB --> API
    CON --> MON
    API --> MON
```

| Component                       | Responsibility                             |
| ------------------------------- | ------------------------------------------ |
| Python                          | Telemetry simulation and historical replay |
| Azure Event Hubs                | Partitioned telemetry ingestion            |
| .NET EventProcessorClient       | Event processing and checkpoint management |
| Cosmos DB                       | Current machine-state projection           |
| Azure Service Bus               | Maintenance-command delivery               |
| Blob Storage                    | Checkpoints and captured telemetry         |
| Azure Container Apps            | API and dashboard hosting                  |
| OpenTelemetry and Azure Monitor | Operational observability                  |
| Terraform                       | Infrastructure provisioning and validation |

Event Hubs uses eight partitions with `machineId` as the partition key. Service Bus handles maintenance commands separately from the telemetry stream.

[Architecture overview](docs/architecture.md) · [Architecture decisions](docs/adr/README.md)

---

## 3. What senior engineering problems are solved?

### Stream processing and reliability

The consumer uses Blob-backed partition ownership and durable checkpoints. Processing occurs before checkpoint advancement, with checkpoint blocking following partition processing failures.

Sequence-aware Cosmos DB updates prevent duplicate or stale telemetry from overwriting newer machine state.

The platform follows at-least-once processing semantics.

### Maintenance workflows

Deterministic rules detect overheating and excessive vibration. Maintenance commands use versioned contracts, deterministic identifiers and Service Bus duplicate detection.

Dead-letter inspection and redrive tooling support controlled message recovery.

[DLQ recovery runbook](docs/runbooks/service-bus-dlq-redrive.md)

### Historical replay

Event Hubs Capture retains telemetry in Blob Storage. Historical events are replayed through an isolated pipeline without sharing live consumer checkpoints.

### Observability and backpressure

OpenTelemetry exposes processing outcomes, checkpoint activity, processing duration, event age and consumer lag.

Controlled slowdown experiments demonstrate backlog accumulation and subsequent recovery.

### Infrastructure and security

Terraform defines the Azure infrastructure and supports automated infrastructure validation.

The development environment prioritizes low cost. A separate production-reference design defines managed identities, least-privilege RBAC, private endpoints, private DNS and restricted public access.

The complete private production topology has not been deployed end-to-end.

[Threat model](docs/security/threat-model.md) · [Security access paths](docs/security/access-paths.md)

---

## 4. How can I run or inspect the demo?

### Prerequisites

- .NET 10 SDK
- Python 3.14-compatible environment
- Terraform 1.15+
- Azure CLI for cloud demonstrations

### .NET build and tests

```powershell
dotnet build IndustriePulse.slnx
dotnet test IndustriePulse.slnx --no-build
```

### Python simulator tests

From an existing configured Python virtual environment:

```powershell
Push-Location simulator/python
python -m pytest
Pop-Location
```

### Terraform validation

```powershell
Push-Location infra/terraform
terraform init
terraform fmt -check -recursive
terraform validate
terraform test
Pop-Location
```

### Recorded validation results

| Validation                        | Result              |
| --------------------------------- | ------------------- |
| Python simulator tests            | 55 passed           |
| .NET tests                        | 34 passed           |
| Terraform tests                   | 8 passed            |
| Local simulator throughput        | 10,977 events/s     |
| Producer pacing validation        | 99.81 events/s      |
| Azure synchronous publisher       | 14.98 events/s      |
| Maximum processing lag            | 99 events/partition |
| Maximum event age during slowdown | 218 seconds         |
| Recovery marker lag               | 0-4 events          |
| Recovery marker maximum age       | 1.71 seconds        |

The local simulator benchmark measures generation and serialization throughput. The modeled 1,000 events/s workload is a capacity target, not demonstrated Azure end-to-end throughput.

Azure demonstrations should use temporary infrastructure. Review the Terraform plan before provisioning and remove demonstration resources after validation.

[Demo walkthrough](docs/demo/demo-script.md) · [Validation evidence](docs/demo/evidence-index.md)

---

## 5. Current limitations and next milestones

The synchronous Python publisher limits measured Azure throughput. Batching, asynchronous publishing and concurrent producers are required for representative capacity testing.

Per-event checkpointing simplifies recovery semantics but increases storage operations.

Cosmos DB state updates and Service Bus command publication are not atomic. A transactional outbox or equivalent mechanism would improve consistency.

Further development includes:

- Production-scale throughput and partition testing.
- Checkpoint batching and recovery optimization.
- Transactional maintenance-command publication.
- Historical analytics.
- End-to-end managed identity and private connectivity validation.
- Automated CI/CD and environment promotion.

The project demonstrates industrial event-driven architecture and operational engineering patterns rather than a production-certified manufacturing platform.

## License

See [LICENSE](LICENSE).
