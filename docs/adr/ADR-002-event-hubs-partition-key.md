# ADR-002: Event Hubs Partition-Key Strategy

**Status:** Accepted  
**Date:** 2026-08-29

## Context

IndustriePulse models 5,000 machines across five manufacturing sites, generating approximately 1,000 telemetry events per second.

Telemetry processing requires machine-scoped ordering, sequence validation, duplicate detection, and parallel processing across Event Hubs partitions.

Azure Event Hubs preserves ordering within individual partitions, not across the entire event hub.

A suitable partition key must maintain machine-level event affinity while distributing telemetry across available partitions.

---

## Decision

**Use `machineId` as the Azure Event Hubs partition key.**

Producers supply the machine identifier as the logical partition key rather than selecting physical partition IDs.

This ensures events published with the same machine identifier are assigned to the same partition.

Machine-scoped partition affinity supports sequence validation, duplicate detection, and current-state processing without requiring global or site-wide ordering.

---

## Alternatives Considered

| Strategy            | Assessment                                                                                |
| ------------------- | ----------------------------------------------------------------------------------------- |
| `machineId`         | Selected. High cardinality, machine-level affinity, and balanced distribution.            |
| `siteId`            | Rejected. Only five keys, creating uneven distribution and potentially unused partitions. |
| No partition key    | Rejected. Does not preserve stable machine-level partition affinity.                      |
| Direct partition ID | Rejected. Couples producers to the physical Event Hubs partition topology.                |

A disproportionately active machine may still create a hot partition. The modeled workload assumes approximately equal reporting frequency across machines.

---

## Rationale

The machine is the application's consistency boundary.

Using `machineId` aligns Event Hubs partition affinity with the machine-local `sequence` field.

This allows independent machines to be processed concurrently while keeping events from each machine within one partition.

Sequence validation remains necessary because partition ordering does not eliminate duplicates, late events, or retries under at-least-once processing.

---

## Local Distribution Analysis

A deterministic Python analysis compared `machineId` and `siteId` using the 5,000-machine inventory and modeled partition counts of 4, 8, and 16.

The analysis used SHA-256 with modulo partition count. **This does not reproduce Azure Event Hubs' internal partition assignment algorithm.** It evaluates the distribution characteristics of the candidate keys.

| Partition key | Partitions | Used | Minimum machines | Maximum machines | Max/mean |  CV |
| ------------- | ---------: | ---: | ---------------: | ---------------: | -------: | --: |
| `machineId`   |          4 |    4 |            1,219 |            1,296 |
