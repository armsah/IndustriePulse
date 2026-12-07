# IndustriePulse Threat Model

## Scope

This threat model covers IndustriePulse telemetry ingestion, stream processing, machine-state storage, maintenance messaging, historical replay, API hosting, container image delivery, and operational access.

It distinguishes the implemented development configuration from the intended production security architecture.

**Implementation boundary:** The production-reference controls are documented and represented in Terraform but have not been validated as a complete private deployment.

## Security Objectives

The architecture aims to:

- Prevent unauthorized telemetry publication and consumption.
- Protect machine-state and maintenance-command integrity.
- Restrict access to historical telemetry and dead-lettered messages.
- Minimize exposure of credentials, connection strings, keys, and tokens.
- Apply workload-specific identities and least-privilege authorization.
- Restrict production data-plane traffic to approved network paths.
- Preserve service availability and recovery capabilities.
- Support auditing of security-sensitive operations.

## Protected Assets

| Asset                             | Primary security concern                    |
| --------------------------------- | ------------------------------------------- |
| Live telemetry                    | Integrity, confidentiality, availability    |
| Event Hubs checkpoints            | Integrity and recovery                      |
| Machine current state             | Integrity and confidentiality               |
| Maintenance commands              | Authorization and integrity                 |
| Dead-lettered messages            | Confidentiality and controlled recovery     |
| Captured telemetry                | Confidentiality, integrity, retention       |
| Container images                  | Software supply-chain integrity             |
| Azure identities and RBAC         | Privilege control                           |
| Monitoring data                   | Operational confidentiality and integrity   |
| Terraform state and configuration | Sensitive information and access boundaries |

## Trust Boundaries

The main boundaries are:

1. Factory or simulator producer → Azure Event Hubs.
2. Event Hubs → telemetry consumer.
3. Consumer → Blob checkpoint storage.
4. Consumer → Cosmos DB.
5. Consumer → Service Bus.
6. API → Cosmos DB.
7. Container Apps → Azure Container Registry.
8. Application workloads → private endpoints and private DNS.
9. Operators and deployment identities → Azure management plane.

Each boundary requires appropriate authentication, authorization, and network controls.

## STRIDE Threat Analysis

| Category               | Threat                                        | Planned or implemented mitigation                                        | Residual risk                                                 |
| ---------------------- | --------------------------------------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------- |
| Spoofing               | Unauthorized telemetry producer               | Entra workload identity, scoped Event Hubs Data Sender role, TLS         | Compromised producer identity may send events until revoked   |
| Spoofing               | API or consumer impersonation                 | Separate managed identities                                              | Workload identity compromise remains possible                 |
| Tampering              | Unauthorized machine-state updates            | Cosmos DB data-plane RBAC; consumer write access, API read access        | Authorized application defects can corrupt state              |
| Tampering              | Maintenance-command injection                 | Scoped Service Bus sender permissions and deterministic command identity | Compromised authorized senders can still publish commands     |
| Tampering              | Checkpoint manipulation                       | Blob Storage data-plane RBAC                                             | A compromised consumer may alter its checkpoints              |
| Repudiation            | Operator denies administrative action         | Entra authentication, Azure Activity Log, Azure Monitor                  | Retention and log review require operational processes        |
| Information disclosure | Connection-string or SAS-key leakage          | Managed identity in the production-reference design                      | Development configuration still uses shared credentials       |
| Information disclosure | Public Azure service exposure                 | Private Link, private DNS, public-access restrictions                    | Misconfiguration can weaken isolation or disrupt connectivity |
| Information disclosure | Unauthorized access to captured telemetry     | Private Blob container, scoped RBAC, Private Link                        | Storage administrators retain elevated access                 |
| Denial of service      | Excessive Event Hubs ingestion                | Authorization, quotas, monitoring, capacity planning                     | Authorized producers can still overload the pipeline          |
| Denial of service      | Private DNS or endpoint outage                | Defined DNS topology, monitoring, Terraform recovery                     | Private networking introduces additional dependencies         |
| Elevation of privilege | Shared credentials grant excessive access     | Resource-scoped RBAC and separate identities                             | Privileged administrators retain broad control-plane access   |
| Elevation of privilege | ACR administrator credentials are compromised | Managed identity with `AcrPull` in the production-reference design       | Development registry retains administrator credentials        |

These mitigations reduce risk but do not eliminate compromise, misconfiguration, or application-level failures.

## Development Security Profile

The development environment prioritizes temporary deployments and low operating cost.

Its accepted security limitations include:

- Event Hubs and Service Bus use local authentication and public endpoints.
- Checkpoint and capture storage permit public network access.
- Cosmos DB permits public access, with connection-string authentication used by the API.
- Azure Container Registry Basic has administrator credentials enabled.
- Azure Container Apps exposes public HTTPS ingress.

These settings are development conveniences, not recommended production defaults.

Development credentials should remain scoped, protected, and excluded from source control.

## Production-Reference Controls

The production-reference architecture defines:

### Identity and Authorization

- Separate managed identities for the API and telemetry consumer.
- Event Hubs Data Receiver permissions for the consumer.
- Service Bus Data Sender permissions for maintenance-command publication.
- Blob Storage contributor permissions for checkpoint persistence.
- Cosmos DB data-plane Reader access for the API.
- Cosmos DB data-plane Contributor access for the consumer.
- Managed identity and `AcrPull` for application image retrieval.

### Network Isolation

- A dedicated virtual network.
- Separate Container Apps and private-endpoint subnets.
- Private endpoints for Event Hubs, Service Bus, Cosmos DB, checkpoint storage, and capture storage.
- Private DNS zones and VNet links for Azure service resolution.

After application authentication and private connectivity are verified, production environments should disable local authentication and public data-plane access where supported.

**Private endpoints alone are insufficient.** Network restrictions, DNS configuration, and identity controls must work together.

## Container Registry Trade-off

Azure Container Registry Basic is used to minimize development costs.

The production-reference design replaces administrator credentials with managed identity and `AcrPull`.

Full registry network isolation through Private Link requires a higher registry tier and additional infrastructure.

Private registry connectivity is therefore a separate production hardening option, not part of the default development deployment.

## Residual Risks and Validation Requirements

Before production adoption, the architecture requires validation of:

- Managed identity authentication and RBAC enforcement.
- Private endpoint connectivity and DNS resolution.
- Public network access restrictions.
- Credential removal and secret-handling procedures.
- Audit-log coverage and retention.
- Recovery behavior following identity or network failures.
- Azure service integrations, including Event Hubs Capture, under the selected network restrictions.

Terraform configuration tests verify infrastructure definitions but cannot establish that all runtime security controls operate correctly together.

## Out of Scope

This model does not cover:

- Corporate Entra Conditional Access policies.
- End-user authorization and tenant federation.
- Enterprise firewall or SIEM operations.
- Physical factory-device certificate lifecycle.
- Complete CI/CD signing and software provenance.
- Production incident-response staffing and procedures.

## Conclusion

IndustriePulse separates low-cost development settings from its production security objectives.

The production-reference architecture defines workload-specific identities, least-privilege access, and private Azure data-plane connectivity.

These controls provide a deployment blueprint. End-to-end security validation remains necessary before production use.

## References

- [Security access paths](access-paths.md)
- [ADR-014: Identity and private connectivity](../adr/ADR-014-security-and-private-connectivity.md)
- [Architecture overview](../architecture.md)
