# IndustriePulse — Non-Functional Requirements

**Status:** Accepted baseline

## 1. Overview

This document defines the workload, reliability, performance, security, and operational requirements for IndustriePulse.

The platform distinguishes between measured demonstration results and calculated production-sizing targets. Design targets must not be presented as achieved throughput.

---

## 2. Manufacturing and Telemetry Workload

The baseline models five manufacturing sites with 1,000 machines per site. Supported machine types include CNC machines, compressors, and industrial robots.

Each machine emits one telemetry event every five seconds.

| Parameter                    |       Baseline |
| ---------------------------- | -------------: |
| Manufacturing sites          |              5 |
| Total machines               |          5,000 |
| Reporting interval           |      5 seconds |
| Nominal ingress              | 1,000 events/s |
| Short-duration peak          | 2,000 events/s |
| Planning event size          |      350 bytes |
| Nominal payload rate         |       350 KB/s |
| Events per day               |   86.4 million |
| Uncompressed payload per day |       30.24 GB |

Event volumes and payload sizes are planning estimates, excluding transport and storage overhead.

The larger production-reference scenario models 20 sites, 20,000 machines, 4,000 events/s, and approximately 121 GB of uncompressed payload per day. These figures are sizing assumptions, not measured capacity.

---

## 3. Simulator and Fault Injection

The Python simulator must support at least 10,000 virtual devices locally.

Configuration must include machine count, site count, reporting rate, duration, deterministic seed, and fault-injection parameters.

| Fault condition             | Target |
| --------------------------- | -----: |
| Late or out-of-order events |     2% |
| Duplicate events            |     1% |
| Malformed events            |   0.1% |

Fault generation must be reproducible with the same configuration and seed.

These rates are test inputs, not estimates of actual industrial equipment failure rates.

---

## 4. Ordering and Processing Reliability

Telemetry processing assumes **at-least-once delivery**.

The platform does not require global ordering. Events use `machineId` for partition affinity, and ordering is only guaranteed within an Event Hubs partition.

Each event contains an event identifier, timestamp, and machine-local sequence number.

Consumers must detect duplicates, sequence gaps, and out-of-order events. Older telemetry must not overwrite newer current machine state.

Processing should complete before checkpoint advancement. Restart and retry behavior must preserve recoverability without assuming exactly-once execution.

Duplicate processing must not create duplicate logical maintenance commands or incidents.

The initial late-event tolerance for rolling telemetry evaluation is five minutes. Late events remain available for historical analysis even when they cannot update current state.

---

## 5. Performance Targets

Under normal workload and healthy dependencies:

| Operation                                      | p95 target |
| ---------------------------------------------- | ---------: |
| Ingestion to consumer processing               |      ≤ 5 s |
| Ingestion to current-state visibility          |     ≤ 10 s |
| Rule violation to maintenance command creation |     ≤ 10 s |
| Current-state API request                      |   ≤ 500 ms |

These are engineering objectives, not verified production service-level agreements.

The current-state model must support 5,000 machines initially and accommodate 100,000 machine identities without a fundamental data-model redesign.

---

## 6. State, Queries, and Retention

### Current machine state

Each machine record should include its identity, site, type, latest accepted sequence, event and receipt timestamps, telemetry values, firmware version, operational status, and active alert state.

Current state is derived information and should be reconstructable from sufficiently retained source telemetry.

### Query requirements

The operations interface should support:

- Current machine state by `machineId`.
- Site-level machine lists filtered by type, status, and alert state.
- Active alerts filtered by site, machine, severity, and rule.
- Recent machine telemetry over bounded time ranges.
- Maintenance incidents filtered by machine, site, status, and date.

Interactive telemetry views should support windows of up to 24 hours, with typical views covering 15 minutes to six hours.

These are product requirements; not every query capability is implemented in the current demonstration.

### Retention targets

| Data                           | Target retention |
| ------------------------------ | ---------------- |
| Event Hubs stream              | 1 day            |
| Hot, query-optimized telemetry | 7 days           |
| Cold telemetry                 | 30 days          |

At the modeled workload, 30 days represents approximately 907 GB of uncompressed payload.

Development environments may use shorter retention and smaller datasets to control cost.

---

## 7. Alerts and Maintenance Commands

The rule model includes temperature, vibration, pressure, RPM, missing telemetry, and sequence-gap conditions.

Supported severity levels are `Info`, `Warning`, and `Critical`.

An alert should identify the machine, site, rule, severity, triggering event, detection time, measured values, thresholds, and current status.

One continuous fault condition should produce one logical active incident unless a rule explicitly specifies otherwise.

A machine becomes a missing-telemetry candidate after 30 seconds without an event. This threshold must be configurable.

Maintenance-command processing requires:

- Idempotent handling.
- Bounded retries.
- Dead-letter isolation after terminal failure.
- Operator-visible failure information.
- Controlled manual re-drive.
- Protection against repeating already completed work.

Cosmos DB state updates and Service Bus command publication are not atomic in the current design. A transactional outbox remains a production-hardening option.

---

## 8. Replay and Failure Recovery

Historical telemetry must be replayable without modifying live state by default.

Replay should use an isolated processing path, preserve relevant rule-version information, expose progress and failures, and produce deterministic logical results when the same inputs and rules are used.

The initial local replay-throughput objective is at least 5,000 events/s. Cloud results must be measured independently.

### Backpressure validation

A controlled three-minute downstream slowdown must demonstrate:

- Reduced processing throughput.
- Increasing backlog and consumer lag.
- No silent loss of accepted telemetry.
- Recovery after normal processing capacity returns.
- Backlog reduction toward normal levels.

The recovery objective is to drain the generated backlog within ten minutes under the tested configuration.

### Dependency outages

A three-minute controlled dependency outage should establish retry limits, checkpoint behavior, duplicate-processing implications, recovery behavior, and terminal failure handling.

### Dead-letter recovery

A poison-message exercise must demonstrate failure, retry exhaustion, dead-letter inspection, correction or amendment, re-drive, and completion without duplicated work.

---

## 9. Observability and Benchmarking

OpenTelemetry is the preferred instrumentation standard.

The platform should expose:

- Producer and consumer throughput.
- Processing success and failure counts.
- Malformed, duplicate, and late-event counts.
- Processing duration and event age.
- Consumer lag and checkpoint progress.
- Maintenance-command generation.
- Service Bus active and dead-letter counts.
- API latency and dependency failures.

Benchmark reports should record achieved throughput, payload rate, resource consumption, throttling, processing latency, backlog, recovery time, and fault-handling outcomes.

Results must clearly distinguish executed measurements from modeled capacity.

[Validation evidence](demo/evidence-index.md)

---

## 10. Security and Cost Constraints

Development infrastructure should remain inexpensive and temporary.

Requirements include:

- No committed credentials or connection strings.
- Environment variables or developer-secret mechanisms for local secrets.
- Protected secret storage for automated deployments.
- Sensitive handling of Terraform state.
- Restricted access to administrative interfaces.
- Short-lived development resources and controlled retention.
- Explicit infrastructure cleanup after validation.

The production-reference architecture adds Microsoft Entra identity, workload-specific managed identities, least-privilege RBAC, network isolation, Private Link, and private DNS.

The complete private production environment has not been validated end-to-end.

[Threat model](security/threat-model.md) · [Access paths](security/access-paths.md)

---

## 11. Architecture and Implementation Boundaries

The selected technology stack includes Python, .NET, Azure Event Hubs, Service Bus, Cosmos DB, Blob Storage, Container Apps, Terraform, and Azure Monitor.

The current demonstration focuses on telemetry generation, stream consumption, current-state projection, deterministic maintenance rules, command delivery, dead-letter recovery, replay, and operational observability.

Broader site queries, historical analytics, production-scale throughput, and complete private-network deployment remain further development objectives.

Architecture trade-offs are documented in the [Architecture Decision Records](adr/README.md).
