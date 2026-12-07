# ADR-014: Identity and Private Connectivity

**Status:** Accepted  
**Date:** 2026-08-31

## Context

IndustriePulse uses cost-efficient Azure configurations for development and temporary validation.

These configurations include scoped connection strings, SAS authorization rules, Azure Container Registry administrator credentials, and public Azure service endpoints.

While suitable for controlled development, these mechanisms are not the intended production security model.

A production-oriented architecture requires workload-specific identities, least-privilege permissions, and private access to Azure data services.

## Decision

Maintain two distinct security profiles: a development configuration and an optional production-reference architecture.

### Development Configuration

The existing low-cost deployment remains the default.

Terraform sets `security_reference_enabled = false`, avoiding additional private networking resources and preserving the demonstrated development workflows.

### Production-Reference Architecture

When explicitly enabled, Terraform defines:

- A dedicated virtual network.
- A subnet for private endpoints.
- A delegated Azure Container Apps subnet.
- Private DNS zones for Event Hubs, Service Bus, Blob Storage, and Cosmos DB.
- Private endpoints for Event Hubs, Service Bus, Cosmos DB, checkpoint storage, and telemetry-capture storage.
- Separate managed identities for the API and telemetry consumer.

The reference architecture assigns permissions according to workload responsibilities:

| Workload           | Required access                                                                                         |
| ------------------ | ------------------------------------------------------------------------------------------------------- |
| API                | ACR `AcrPull` and Cosmos DB data-plane Reader                                                           |
| Telemetry consumer | Event Hubs receiver, Service Bus sender, Blob Storage contributor, and Cosmos DB data-plane Contributor |

Following successful migration to Microsoft Entra ID authentication and verified private connectivity, production environments should disable local authentication and public data-plane access where supported.

## Identity and Network Boundaries

### Separate Workload Identities

The API requires image-pull permissions and read access to machine state.

The telemetry consumer requires permissions to receive telemetry, maintain checkpoints, update machine state, and publish maintenance commands.

Separate identities prevent unrelated application components from sharing an unnecessarily broad permission set.

### Private Connectivity

Azure Private Link provides private IP-based connectivity to supported Azure services.

Private endpoints must be combined with correct DNS resolution and appropriate network restrictions.

**A private endpoint alone does not guarantee isolation.** Public network access must also be disabled after application connectivity has been verified.

### Container Registry

The development environment retains the lower-cost registry configuration.

The production-reference design uses managed identity with `AcrPull` instead of registry administrator credentials.

Private registry networking remains a separate production hardening option because it may require a higher registry tier and additional networking resources.

## Alternatives Considered

**Replace development authentication immediately:** Rejected because it would increase complexity and disrupt existing low-cost validation workflows.

**Use connection strings with private networking only:** Rejected because shared credentials remain a security risk and do not provide workload-specific least privilege.

**Use managed identities with public service endpoints:** Improves authentication but does not fully address public network exposure.

**Enable private networking in every development deployment:** Rejected because the additional resources and costs are unnecessary for routine local testing.

## Consequences

### Benefits

- Workload-specific permissions and improved auditability.
- Reduced dependence on application secrets.
- Defined private connectivity paths for core Azure services.
- Separate development and production security requirements.
- Terraform-based validation without mandatory Azure provisioning.

### Trade-offs

- Additional DNS, routing, and networking complexity.
- Application configuration changes for managed identity authentication.
- Careful migration sequencing before disabling public or local access.
- Additional costs for private endpoints and supporting resources.
- Potentially higher registry costs for private ACR connectivity.

## Validation and Implementation Boundary

The production-reference architecture is represented in Terraform and supporting security documentation.

Terraform validation can assess configuration structure and resource relationships without provisioning the complete environment.

The reference design does **not** establish that the full private connectivity path, managed identity authentication, and public-access restrictions have been deployed and verified together.

Production adoption requires integration testing of authentication, DNS resolution, private endpoints, workload connectivity, and access restrictions.

## References

- [Threat model](../security/threat-model.md)
- [Security access paths](../security/access-paths.md)
- [Architecture overview](../architecture.md)
- [ADR-011: Azure Container Apps deployment](ADR-011-container-apps-api-ui.md)
