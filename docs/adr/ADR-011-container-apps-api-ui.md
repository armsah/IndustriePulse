# ADR-011: Azure Container Apps Deployment

**Status:** Accepted  
**Date:** 2026-08-30

## Context

IndustriePulse requires an HTTP API for querying current machine state and a lightweight dashboard for displaying operational information.

The development workload is intermittent, making continuously running application replicas unnecessarily expensive.

The deployment must support containerization, HTTPS access, health checks, and reproducible infrastructure configuration.

## Decision

Deploy the **ASP.NET Core API and static dashboard as one containerized application on Azure Container Apps**.

The deployment uses:

| Setting            | Configuration                       |
| ------------------ | ----------------------------------- |
| Runtime            | ASP.NET Core / .NET 10              |
| Dashboard          | Static assets served from `wwwroot` |
| Container registry | Azure Container Registry Basic      |
| Ingress            | External HTTPS                      |
| Target port        | `8080`                              |
| Revision mode      | Single                              |
| CPU                | 0.25 vCPU per replica               |
| Memory             | 0.5 GiB per replica                 |
| Minimum replicas   | 0                                   |
| Maximum replicas   | 3                                   |
| Health endpoint    | `/health`                           |
| State storage      | Azure Cosmos DB                     |

Cosmos DB configuration is supplied through environment settings and Container Apps secrets.

The minimum replica count permits scale-to-zero behavior when the application is idle.

## Alternatives Considered

### Separate API and dashboard deployments

Not selected because the dashboard is small and communicates directly with the existing API.

A shared container reduces deployment and networking complexity without changing the API boundary.

### Azure Kubernetes Service

Not selected for the development environment because managing a Kubernetes cluster would introduce unnecessary operational complexity and cost.

Container Apps provides managed ingress, revisions, health probes, and scaling without requiring direct cluster administration.

### Continuously running application replicas

Not selected because the demonstration workload is intermittent.

Scale-to-zero is more appropriate for short-lived validation environments, accepting possible cold-start latency.

## Rationale

Azure Container Apps provides a managed deployment platform suited to the project's operational requirements and development budget.

Serving the dashboard from ASP.NET Core creates one deployable artifact.

The configured replica limits allow horizontal scaling while restricting unnecessary resource consumption.

Terraform defines the runtime configuration and supports reproducible deployment.

## Security Considerations

The development deployment uses Azure Container Registry administrator credentials stored as a Container Apps secret.

This is a development simplification rather than the intended production authentication model.

Production hardening should replace administrator credentials with managed identity and the `AcrPull` role.

Terraform state may contain sensitive infrastructure values and must remain protected.

The broader security architecture is documented in ADR-014.

## Consequences

### Benefits

- One deployable API and dashboard artifact.
- Managed HTTPS ingress and health probes.
- Scale-to-zero capability.
- Configurable horizontal scaling.
- Reproducible Terraform deployment.
- No direct Kubernetes cluster management.

### Trade-offs

- Cold starts may increase latency after idle periods.
- API and dashboard scale together.
- Development registry authentication uses administrator credentials.
- Cosmos DB and other Azure dependencies can incur costs even when the application has no running replicas.
- Terraform state requires secure handling.

Scale-to-zero reduces application compute consumption but does not make the entire Azure environment free.

## Validation

The deployment was validated using temporary Azure infrastructure.

| Validation                  | Result     |
| --------------------------- | ---------- |
| Terraform tests             | 5 passed   |
| .NET tests                  | 26 passed  |
| Production Docker build     | Successful |
| Image build and ACR push    | Successful |
| Container Apps provisioning | Successful |
| `/health` endpoint          | Healthy    |
| Dashboard HTTP response     | 200        |
| Minimum replicas            | 0          |
| Maximum replicas            | 3          |

| Cosmos DB
