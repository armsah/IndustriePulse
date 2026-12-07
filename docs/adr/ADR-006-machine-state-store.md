# ADR-006: Machine Current-State Store

**Status:** Accepted

## Context

IndustriePulse requires durable storage for the latest accepted state of each machine.

The telemetry stream contains duplicate, late, and out-of-order events. The current-state store must support low-latency machine lookups without allowing older telemetry to overwrite newer measurements.

The baseline workload contains 5,000 machines. The storage design must also support future growth while remaining economical for temporary development environments.

## Decision

Use **Azure Cosmos DB for NoSQL** for machine current-state storage.

Each machine is represented by one document with:

- `id`: Machine identifier.
- Partition key: `/machineId`.
- Latest accepted telemetry sequence.
- Event and receipt timestamps.
- Current measurements and operational state.

The API uses point reads when retrieving a machine by ID.

State advances only when an incoming telemetry sequence is newer than the stored sequence. Duplicate or stale events cannot regress current state.

Storage access is encapsulated behind a repository abstraction so application logic remains independent of the Cosmos DB SDK.

## Alternatives Considered

### PostgreSQL

PostgreSQL offers relational modeling, SQL queries, transactions, and mature operational tooling.

It was not selected because the primary workload requires document-style machine lookups rather than relational joins.

An Azure-hosted PostgreSQL deployment would also require provisioned database resources during development.

### Azure Cosmos DB for NoSQL

Cosmos DB provides a document model, efficient point reads, managed partitioning, and serverless capacity suitable for low-volume demonstrations.

Its limitations include request-unit costs, potentially expensive cross-partition queries, and the need for application-level concurrency controls.

## Rationale

The primary access pattern is retrieving the latest state of an individual machine.

Using `machineId` as both document identity and partition key aligns the storage model with this access pattern.

Sequence-aware writes provide protection against duplicate and out-of-order telemetry.

The repository abstraction supports local testing without requiring a live Azure database.

## Consequences

### Benefits

- Efficient machine-level point reads.
- Natural document representation.
- Managed horizontal partitioning.
- Serverless development capacity.
- Independent application and persistence layers.
- Local testing through repository abstractions.

### Trade-offs

- Request-unit consumption requires monitoring.
- Cross-partition queries may be expensive.
- Relational queries and constraints are not primary capabilities.
- Concurrency and event ordering must be handled explicitly.
- Current-state storage does not replace historical telemetry storage.

## Validation

The implementation should verify that:

- Current state can be retrieved by machine ID.
- Newer telemetry advances the stored projection.
- Duplicate and stale events cannot overwrite newer state.
- Concurrent updates preserve sequence ordering.
- API and repository tests can run without Azure dependencies.

Live integration validation and throughput measurements should be used to assess request-unit consumption and future scaling requirements.

## References

- [Architecture overview](../architecture.md)
- [Non-functional requirements](../nfr.md)
- [Machine-state and API evidence](../evidence/p4-machine-state-api.md)
- [ADR-002: Event Hubs partition-key strategy](ADR-002-event-hubs-partition-key.md)
