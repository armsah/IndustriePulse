# IndustriePulse

**Industrial telemetry and maintenance-event platform built with Azure, .NET, Python, Terraform, and OpenTelemetry.**

IndustriePulse models a multi-site manufacturing estate containing CNC machines, compressors, and industrial robots. It demonstrates event-driven ingestion, partitioned stream processing, durable checkpoints, idempotent state projection, maintenance workflows, dead-letter recovery, historical replay, observability, backpressure, and production-reference security.

The baseline workload models **5 manufacturing sites and 5,000 machines**, each emitting telemetry every five seconds, for approximately **1,000 events/second nominal ingress**.

> This repository distinguishes executed evidence from sizing targets and reference architecture. The 1,000 events/second workload is a design target, not a claim of executed Azure end-to-end throughput.

## 1. Problem and Business Scenario

Industrial operators need to understand machine condition continuously while retaining enough history to investigate failures and trigger maintenance actions.

IndustriePulse models factories operating CNC machines, compressors, and industrial robots. Each machine emits telemetry including temperature, vibration, pressure, RPM, sequence number, firmware version, and event timestamp.

The platform must:

- ingest high-volume machine telemetry;
- preserve useful per-machine ordering;
- expose the latest known machine state;
- detect deterministic maintenance conditions;
- deliver maintenance commands reliably;
- tolerate duplicate, late, malformed, and poison messages;
- recover processing progress after consumer restarts;
- retain telemetry for historical replay;
- make processing lag and event age observable;
- demonstrate how the development architecture could evolve toward private, identity-based production access.

The workload model includes:

| Requirement | Baseline |
| --- | ---: |
| Manufacturing sites | 5 |
| Simulated machines | 5,000 |
| Telemetry interval | 5 seconds |
| Nominal ingress | ~1,000 events/s |
| Short-duration design peak | 2,000 events/s |
| Average payload | ~350 bytes |
| Late/out-of-order events | 2% |
| Duplicate events | 1% |
| Malformed events | 0.1% |
| Slowdown exercise | 3 minutes |
| Hot retention target | 7 days |
| Cold retention target | 30 days |

Full requirements: [`docs/nfr.md`](docs/nfr.md).

## 2. 30-Second Architecture Diagram

```mermaid
flowchart LR
    SIM["Python Simulator<br/>CNC / Compressor / Robot"]
    EH["Azure Event Hubs<br/>8 partitions"]
    CON[".NET Consumer<br/>EventProcessorClient"]
    CP["Blob Storage<br/>Checkpoints"]
    COSMOS["Cosmos DB<br/>Machine State"]
    SB["Service Bus<br/>Maintenance Commands"]
    DLQ["DLQ / Re-drive"]
    CAP["Event Hubs Capture<br/>Blob Storage"]
    REPLAY["Python Replay"]
    API["ASP.NET Core API/UI<br/>Container Apps"]
    MON["OpenTelemetry<br/>Application Insights<br/>Azure Monitor"]

    SIM -->|"machineId"| EH
    EH --> CON
    EH --> CAP
    CON --> CP
    CON --> COSMOS
    CON --> SB
    SB --> DLQ
    CAP --> REPLAY
    COSMOS --> API
    CON --> MON
    API --> MON
```

**Live path:** `Simulator -> Event Hubs -> Consumer -> Cosmos DB -> API`

**Maintenance path:** `Consumer -> Rule Engine -> Service Bus -> downstream maintenance processing`

**Replay path:** `Event Hubs Capture -> Blob -> replay pipeline -> isolated replay path`

**Observability path:** `Consumer/API -> OpenTelemetry -> Application Insights -> Azure Monitor`

See [`docs/architecture.md`](docs/architecture.md) for the expanded architecture.

## 3. Engineering Highlights

- Deterministic Python telemetry simulation for CNC machines, compressors, and robots.
- Reproducible late, duplicate, malformed, missing, overheating, and vibration-drift scenarios.
- `machineId` Event Hubs partition key for per-machine stream affinity.
- Eight Event Hubs partitions and dedicated consumer groups.
- .NET `EventProcessorClient` with Blob-backed partition ownership and checkpoints.
- Processing-before-checkpoint semantics.
- Sequence-aware Cosmos DB projection preventing stale telemetry from regressing machine state.
- ASP.NET Core current-state API and simple dashboard.
- Deterministic `OVERHEAT` and `HIGH_VIBRATION` maintenance rules.
- Versioned maintenance-command contract and deterministic command IDs.
- Azure Service Bus duplicate detection, DLQ handling, and explicit re-drive tooling.
- Event Hubs Capture plus isolated historical replay.
- Containerized API/UI deployed to Azure Container Apps.
- OpenTelemetry metrics for lag, event age, outcomes, checkpoints, and processing duration.
- Controlled backpressure experiment demonstrating backlog growth and recovery.
- Terraform-managed Azure infrastructure and automated Terraform tests.
- Production-reference Entra ID, managed identity, RBAC, Private Link, and private DNS design.

## 4. Architecture and Service-Selection Decisions

### Event Hubs for telemetry

Telemetry is a high-volume ordered event stream rather than a work queue. Azure Event Hubs provides partitioned ingestion, independent consumer groups, retention, and Capture integration.

`machineId` is used as the partition key so events for one machine retain partition affinity. Eight partitions provide parallelism while keeping the low-cost demonstration topology manageable.

### Service Bus for maintenance commands

Maintenance commands require queue semantics rather than telemetry-log semantics. Service Bus provides retries, duplicate detection, dead-lettering, and explicit message settlement.

### Cosmos DB for current state

The API primarily needs the latest state for a machine rather than relational joins. Cosmos DB provides a natural document model using `machineId` as both document identity and partition key.

Sequence-aware writes ensure duplicate or out-of-order telemetry cannot overwrite newer state.

### Blob Storage for checkpoints and replay

Blob Storage provides durable `EventProcessorClient` ownership/checkpoint state and inexpensive cold storage for captured telemetry.

### Container Apps for the API/UI

Azure Container Apps provides a container-based deployment model with Consumption economics appropriate for a short-lived portfolio environment.

### Terraform for infrastructure

Azure infrastructure is represented as code and validated with Terraform tests. The production-reference security topology is disabled by default so normal development validation remains inexpensive.

Architecture Decision Records: [`docs/adr`](docs/adr/README.md).

## 5. Security Model

The project separates the inexpensive development topology from a stronger production-reference security model.

### Development model

Short-lived demonstrations may use scoped connection strings/SAS credentials and public Azure endpoints. Resources are destroyed after evidence collection.

### Production-reference model

The production design moves toward:

- Microsoft Entra workload identity;
- separate managed identities for the API and telemetry consumer;
- least-privilege Azure RBAC;
- Cosmos DB data-plane RBAC;
- VNet-integrated workloads;
- Event Hubs Private Link;
- Service Bus Private Link;
- Cosmos DB Private Link;
- Blob Storage Private Link;
- private DNS;
- removal of shared registry credentials through managed identity and `AcrPull`;
- disabling local authentication and public data-plane access after identity migration and private-path validation.

The API and consumer use separate identities so compromise of one workload does not automatically grant the permissions of the other.

The P11 private topology is a **validated production-reference design**, not a claim that the entire private production path was deployed end-to-end.

Security documentation:

- [`docs/security/threat-model.md`](docs/security/threat-model.md)
- [`docs/security/access-paths.md`](docs/security/access-paths.md)
- [`docs/adr/ADR-014-security-and-private-connectivity.md`](docs/adr/ADR-014-security-and-private-connectivity.md)

## 6. Reliability / Failure Model

IndustriePulse deliberately uses **at-least-once processing** rather than claiming exactly-once delivery.

Reliability depends on several complementary mechanisms:

- deterministic event identifiers;
- deterministic maintenance-command identifiers;
- sequence-aware machine-state updates;
- processing before checkpoint advancement;
- checkpoint blocking after partition processing failure;
- Service Bus duplicate detection;
- explicit DLQ isolation and re-drive;
- isolated historical replay.

### Consumer restart

Event Hubs partition ownership and checkpoints are stored in Blob Storage. A restarted consumer can reacquire partitions and resume from durable progress.

### Duplicate or stale telemetry

Machine state advances only when an incoming sequence number is newer than the stored sequence. Duplicate and stale events therefore cannot regress the current-state projection.

### Poison maintenance message

Messages that cannot be processed successfully can reach the Service Bus DLQ. The repository includes inspection and re-drive tooling plus an operational runbook.

### Historical replay

Captured telemetry is replayed through an isolated replay Event Hub/consumer path rather than silently sharing live processing progress.

### Known consistency boundary

Cosmos DB state advancement and Service Bus maintenance-command publication are not atomic. A transactional outbox is a production-hardening option documented in ADR-007.

## 7. Observability and SLOs

The consumer emits OpenTelemetry metrics to Application Insights and Azure Monitor.

Observed signals include:

- processed events;
- failed events;
- checkpoints;
- processing duration;
- processing lag;
- event age.

The Azure Monitor workbook visualizes processing lag, event age, processing outcomes, and processing duration.

The NFR model targets low normal processing latency and requires backlog to be measurable during downstream slowdown. The controlled benchmark demonstrated both lag growth and return to low-lag operation.

Executed observability evidence: [`docs/evidence/p9-observability-lag.md`](docs/evidence/p9-observability-lag.md).

## 8. Deployment and CI/CD

Infrastructure is defined under `infra/terraform`.

Terraform manages the development architecture including:

- Event Hubs;
- Service Bus;
- Blob Storage;
- Cosmos DB;
- Azure Container Registry;
- Azure Container Apps;
- Application Insights;
- Log Analytics;
- Azure Monitor workbook.

Terraform tests validate the infrastructure contracts without requiring every test to create live Azure resources.

The repository currently demonstrates reproducible infrastructure, builds, tests, containerization, and deployment commands. A full GitHub Actions promotion pipeline is a logical production improvement rather than something this repository claims to have implemented.

## 9. How to Run Locally

### Prerequisites

- Python 3.14-compatible environment;
- .NET 10 SDK;
- Terraform 1.15+ for infrastructure validation;
- Azure CLI when running Azure demonstrations.

### Python simulator tests

```powershell
Push-Location simulator\python
& .\.venv\Scripts\python.exe -m pytest
Pop-Location
```

### Build the .NET solution

```powershell
dotnet build .\IndustriePulse.slnx
```

### Run .NET tests

```powershell
dotnet test .\IndustriePulse.slnx --no-build
```

### Validate Terraform

```powershell
Push-Location infra\terraform
terraform fmt -check -recursive
terraform validate
terraform test
Pop-Location
```

The complete local validation path does not require provisioning Azure resources.

## 10. How to Deploy a Low-Cost Azure Demo

The Azure demo is intentionally designed to be temporary.

### 1. Authenticate

```powershell
az login
az account show
```

Confirm that the intended Azure subscription is selected before provisioning resources.

### 2. Initialize Terraform

```powershell
Push-Location infra\terraform
terraform init
terraform validate
terraform test
```

### 3. Review the deployment plan

```powershell
terraform plan -out="demo.tfplan"
```

Review the plan before applying it.

### 4. Provision the development environment

```powershell
terraform apply "demo.tfplan"
```

### 5. Run the selected demonstration

Use [`docs/demo/demo-script.md`](docs/demo/demo-script.md) as the walkthrough and the phase evidence documents for scenarios that do not need to be re-created during every review.

The production-reference security topology remains disabled by default to avoid turning a portfolio demonstration into a higher-cost private-network deployment.

## 11. Test and Benchmark Results

### Automated regression

The final repository regression completed successfully:

| Suite | Result |
| --- | ---: |
| Python simulator | **55 passed** |
| .NET tests | **34 passed, 0 failed** |
| Terraform tests | **8 passed, 0 failed** |
| Terraform validation | **Valid** |
| .NET solution build | **Succeeded** |

### Performance and backpressure

| Measurement | Result | Interpretation |
| --- | ---: | --- |
| Local simulator benchmark | **~10,977 events/s** | Generation/serialization benchmark, not Azure throughput |
| Modeled nominal workload | **~1,000 events/s** | Capacity target, not executed Azure throughput |
| Local pacing validation | **99.81 events/s** | Producer pacing behaved as configured |
| Azure synchronous publisher probe | **14.98 events/s** | Current publisher became the bottleneck before Event Hubs |
| Controlled slowdown arrival rate | **16.99 events/s** | Arrival rate exceeded consumer service rate |
| Deliberately slowed consumer | **~6.1-6.9 events/s** | Artificial one-second processing delay |
| Maximum processing lag | **99 events/partition** | Backpressure became measurable |
| Maximum event age | **~218 seconds** | Backlog increased processing age |
| Recovery marker lag | **0-4 events** | Low-lag operation resumed |
| Recovery marker max age | **~1.71 seconds** | Fresh-event processing returned to low age |

The synchronous Python Event Hubs publisher is therefore **not** suitable for measuring the Event Hubs service throughput ceiling. A future capacity benchmark should use batching, asynchronous sends, or concurrent producers.

Consolidated evidence: [`docs/demo/evidence-index.md`](docs/demo/evidence-index.md).

## 12. Known Trade-offs / Production Improvements

The project intentionally exposes its engineering boundaries rather than presenting the demonstration as a production-certified platform.

### Publisher throughput

The current Python Azure sink sends synchronously and becomes the bottleneck well below the modeled workload. Production benchmarking should use batching, async publishing, or multiple producers.

### Checkpoint frequency

Per-event checkpointing favors simple correctness semantics but increases storage operations. Production tuning should evaluate checkpoint batching against acceptable replay distance.

### State + command atomicity

Cosmos state advancement and Service Bus publication are not transactional together. A transactional outbox or equivalent pattern would close this consistency gap.

### Partition scaling

Eight Event Hubs partitions bound useful partition-level consumer parallelism. Production partition count should be selected from measured throughput, consumer concurrency, and future growth requirements.

### Hot analytics

The portfolio focuses on current-state queries, replay, and operational telemetry. A production implementation with substantial historical analytics requirements could add Azure Data Explorer or another dedicated analytical store.

### Security migration

Development credentials and public endpoints should be replaced by managed/workload identity, private data paths, and disabled local authentication after migration validation.

### Container registry networking

The development registry prioritizes low cost. A stricter production environment can evaluate Premium ACR with Private Link where private registry networking justifies the additional cost.

### CI/CD

A production repository should add automated GitHub Actions workflows for build, test, Terraform validation/plan, container publishing, environment promotion, and protected deployment approvals.

## 13. Demo Walkthrough

The portfolio demo is designed to be reviewed in approximately **10-15 minutes**.

Recommended sequence:

1. Explain the workload and architecture.
2. Show deterministic Python telemetry generation.
3. Explain Event Hubs partitioning and the checkpointed .NET consumer.
4. Show sequence-aware Cosmos DB current state.
5. Show telemetry rule -> Service Bus maintenance command.
6. Show poison-message DLQ recovery.
7. Show Event Hubs Capture and historical replay.
8. Show the Container Apps API/UI evidence.
9. Show Azure Monitor processing lag.
10. Show the controlled backpressure and recovery results.
11. Close with the Entra ID / Private Link production-reference security model.

Full walkthrough: [`docs/demo/demo-script.md`](docs/demo/demo-script.md).

Evidence index: [`docs/demo/evidence-index.md`](docs/demo/evidence-index.md).

## 14. Resource Cleanup

Azure resources used for portfolio validation should not remain provisioned unnecessarily.

From `infra/terraform`, review the state before destruction:

```powershell
Push-Location infra\terraform
terraform state list
```

Destroy the Terraform-managed development environment:

```powershell
terraform destroy
```

After destruction, verify that Terraform no longer tracks resources:

```powershell
terraform state list
Pop-Location
```

For short-lived demonstrations, also verify the Azure resource group in the Azure portal or Azure CLI so manually created or Azure-generated dependent resources are not unintentionally left running.

Local Terraform state, plans, benchmark logs, Python environments, build outputs, and simulator outputs are excluded from Git through `.gitignore`.

---

## Documentation

- [Architecture overview](docs/architecture.md)
- [Portfolio demo script](docs/demo/demo-script.md)
- [Evidence index](docs/demo/evidence-index.md)
- [Non-functional requirements](docs/nfr.md)
- [Architecture Decision Records](docs/adr/README.md)
- [Threat model](docs/security/threat-model.md)
- [Security access paths](docs/security/access-paths.md)
- [Service Bus DLQ/re-drive runbook](docs/runbooks/service-bus-dlq-redrive.md)

## License

See [`LICENSE`](LICENSE).
