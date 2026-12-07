# IndustriePulse Security Access Paths

## Purpose

This document defines the intended production authentication, authorization, and network access paths for IndustriePulse workloads.

The architecture uses Microsoft Entra ID, workload-specific permissions, and Azure Private Link to reduce reliance on shared credentials and public data-plane endpoints.

**Implementation boundary:** These paths describe a production-reference design. The complete private-network deployment has not been validated end to end.

## Workload Access Matrix

| Source                  | Destination                   | Authentication                      | Required authorization                         |
| ----------------------- | ----------------------------- | ----------------------------------- | ---------------------------------------------- |
| Telemetry producer      | Event Hubs telemetry          | Entra workload identity             | Azure Event Hubs Data Sender                   |
| Telemetry consumer      | Event Hubs telemetry          | Managed identity                    | Azure Event Hubs Data Receiver                 |
| Telemetry consumer      | Checkpoint Blob Storage       | Managed identity                    | Storage Blob Data Contributor                  |
| Telemetry consumer      | Cosmos DB machine state       | Managed identity                    | Cosmos DB Built-in Data Contributor            |
| Telemetry consumer      | Service Bus maintenance queue | Managed identity                    | Azure Service Bus Data Sender                  |
| API runtime             | Cosmos DB machine state       | Managed identity                    | Cosmos DB Built-in Data Reader                 |
| API runtime             | Azure Container Registry      | Managed identity                    | `AcrPull`                                      |
| Event Hubs Capture      | Capture Blob Storage          | Azure service integration           | Azure-managed capture authorization            |
| Replay worker           | Capture Blob Storage          | Entra or managed identity           | Scoped Blob data role                          |
| Replay worker           | Replay Event Hub              | Entra or managed identity           | Scoped Event Hubs sender role                  |
| DLQ operations tool     | Service Bus queue and DLQ     | Entra operator or workload identity | Required Service Bus sender and receiver roles |
| Terraform administrator | Azure Resource Manager        | Entra identity                      | Scoped control-plane RBAC                      |

The API and telemetry consumer use separate identities to prevent unnecessary privilege sharing.

## Network Access

The production-reference architecture routes supported Azure data-plane connections through private endpoints.

| Connection                                       | Intended network path                                                 |
| ------------------------------------------------ | --------------------------------------------------------------------- |
| Telemetry producer → Event Hubs                  | Approved factory or application network → Event Hubs private endpoint |
| Telemetry consumer → Event Hubs                  | Workload VNet → Event Hubs private endpoint                           |
| Telemetry consumer → Blob Storage                | Workload VNet → Blob private endpoint                                 |
| Telemetry consumer → Cosmos DB                   | Workload VNet → Cosmos DB private endpoint                            |
| Telemetry consumer → Service Bus                 | Workload VNet → Service Bus private endpoint                          |
| API → Cosmos DB                                  | Container Apps VNet → Cosmos DB private endpoint                      |
| Replay worker → Blob/Event Hubs                  | Approved network → corresponding private endpoints                    |
| DLQ operator → Service Bus                       | Approved administrative network → Service Bus private endpoint        |
| Terraform administrator → Azure Resource Manager | Azure management endpoint                                             |

Container registry access may remain public in the lower-cost configuration. Private ACR networking is a stricter production option.

The Event Hubs Capture service uses Azure-managed storage integration. Its service-side capture path must be validated separately from private endpoint access used by application workloads.

## Private DNS Configuration

The reference VNet uses the following Azure Private DNS zones:

| Service             | Private DNS zone                     |
| ------------------- | ------------------------------------ |
| Event Hubs          | `privatelink.servicebus.windows.net` |
| Service Bus         | `privatelink.servicebus.windows.net` |
| Blob Storage        | `privatelink.blob.core.windows.net`  |
| Cosmos DB for NoSQL | `privatelink.documents.azure.com`    |

Private DNS zone links allow connected workloads to resolve supported Azure service hostnames to private endpoint addresses.

A private endpoint alone does not prevent public access. Public network access must also be restricted after private connectivity has been verified.

## Identity Boundaries

### API

The API requires:

- `AcrPull` for the application image.
- Cosmos DB Built-in Data Reader for machine-state queries.

It does not require Event Hubs receiver permissions, Service Bus sender permissions, or checkpoint-storage write access.

### Telemetry Consumer

The consumer requires:

- Event Hubs Data Receiver for telemetry ingestion.
- Storage Blob Data Contributor for checkpoints.
- Cosmos DB Built-in Data Contributor for state updates.
- Service Bus Data Sender for maintenance commands.

It does not require registry administrator credentials or Service Bus management permissions.

### Operations

DLQ inspection and re-drive should use separate operator or automation identities.

Grant only the Service Bus send and receive permissions required by the recovery workflow.

Production operators should not reuse application identities.

## Development and Production Configuration

| Concern                | Development configuration | Production-reference target                                           |
| ---------------------- | ------------------------- | --------------------------------------------------------------------- |
| Event Hubs             | Scoped SAS rules          | Entra identity and Event Hubs RBAC                                    |
| Service Bus            | Scoped SAS rules          | Entra identity and Service Bus RBAC                                   |
| Cosmos DB              | Connection string         | Managed identity and Cosmos data-plane RBAC                           |
| Checkpoint storage     | Connection string         | Managed identity and Blob data RBAC                                   |
| ACR image pull         | Administrator credentials | Managed identity and `AcrPull`                                        |
| PaaS connectivity      | Public endpoints          | Private Link and private DNS                                          |
| Container Apps ingress | Public HTTPS              | Public or private ingress with appropriate application authentication |
| Local authentication   | Enabled where needed      | Disabled after migration where supported                              |

The development configuration remains optimized for temporary, low-cost Azure validation.

The production-reference model defines the intended security controls without claiming that every control has been deployed.

## Migration Sequence

1. Create separate workload identities.
2. Assign least-privilege RBAC permissions.
3. Configure applications to authenticate using Entra credentials.
4. Establish VNet connectivity, private endpoints, and private DNS.
5. Verify authentication, name resolution, and connectivity for each workload.
6. Disable public data-plane access where supported.
7. Disable local or key-based authentication where supported.
8. Remove obsolete connection strings, SAS policies, and registry administrator credentials.

This sequence reduces the risk of losing service access before replacement identity and network paths have been validated.

## Validation Requirements

Before production adoption, verify:

- Each workload can authenticate using its assigned identity.
- RBAC permissions allow required operations and reject unauthorized actions.
- Private DNS resolves service endpoints correctly.
- Workloads can access required services through private networking.
- Public access restrictions do not interrupt approved traffic.
- Event Hubs Capture remains functional with the selected storage-network configuration.
- Application access and operational actions are auditable.

Terraform configuration validation alone does not establish that these runtime requirements have been met.

## References

- [ADR-014: Identity and private connectivity](../adr/ADR-014-security-and-private-connectivity.md)
- [Threat model](threat-model.md)
- [Architecture overview](../architecture.md)
