# Azure Container Apps Deployment Evidence

## Objective

Validate the deployment of the IndustriePulse API and dashboard to Azure Container Apps.

The experiment covers container builds, infrastructure provisioning, public HTTPS access, Cosmos DB integration, scaling configuration, and resource cleanup.

**Result:** The application was deployed and verified successfully using temporary Azure infrastructure.

## Deployment Configuration

| Component          | Configuration                   |
| ------------------ | ------------------------------- |
| Application        | ASP.NET Core / .NET 10          |
| Dashboard          | Static assets served by the API |
| Container registry | Azure Container Registry Basic  |
| Hosting            | Azure Container Apps            |
| Revision mode      | Single                          |
| Ingress            | External HTTPS                  |
| Target port        | `8080`                          |
| CPU                | 0.25 vCPU per replica           |
| Memory             | 0.5 GiB per replica             |
| Minimum replicas   | 0                               |
| Maximum replicas   | 3                               |
| Health endpoint    | `/health`                       |
| State storage      | Azure Cosmos DB                 |

Terraform defines the Azure infrastructure and runtime settings.

## Automated Validation

### Terraform

The recorded Terraform test result was:

```text
Success! 5 passed, 0 failed.
```

Tests verified the container registry tier, revision mode, ingress, target port, replica limits, CPU, and memory configuration.

### .NET

The recorded .NET test result was:

```text
Test summary: total: 26, failed: 0, succeeded: 26, skipped: 0
```

The API tests included `/health` endpoint verification.

### Container Build

The production Dockerfile built successfully using Docker Desktop.

The image used the historical validation tag:

```text
industriepulse-api:p8
```

The final image used the .NET 10 ASP.NET runtime and exposed port `8080`.

These are results from the documented validation run, not newly executed tests.

## Azure Deployment

Azure Container Registry was provisioned first because the Container App required an available application image.

The deployment sequence was:

1. Bootstrap the resource group and Basic container registry using targeted Terraform provisioning.
2. Build and push the application image to ACR.
3. Run a normal Terraform apply to reconcile the complete infrastructure.
4. Verify Container Apps provisioning and application endpoints.

The complete Terraform apply reported:

```text
Apply complete! Resources: 23 added, 0 changed, 0 destroyed.
```

The Container App provisioning state was `Succeeded`.

The deployed image matched the expected validation tag.

## Live Application Verification

### Health Endpoint

The public HTTPS health endpoint returned:

```json
{
  "status": "healthy"
}
```

This confirmed that the application was running and reachable through Container Apps ingress.

### Dashboard

The dashboard returned:

```text
UI_STATUS=200
UI_HAS_TITLE=True
UI_HAS_MACHINE_STATE=True
```

The response verified that the deployed container served the IndustriePulse dashboard and Machine State interface.

### Cosmos DB Integration

A deterministic machine-state document was inserted directly into Cosmos DB for deployment verification.

The test machine was `P8-DEMO-CNC-0001`.

A request through the deployed API returned:

```text
machineId    : P8-DEMO-CNC-0001
siteId       : SITE-P8
machineType  : CNC
temperatureC : 61.5
vibrationMmS : 2.3
sequence     : 1
```

The verified request path was:

```text
HTTPS client
    ↓
Azure Container Apps ingress
    ↓
IndustriePulse.Api
    ↓
Azure Cosmos DB
```

This demonstrated that the hosted API could retrieve current machine state from Cosmos DB.

The document was inserted specifically for deployment testing; this experiment did not independently validate the complete telemetry-ingestion pipeline.

## Scaling and Development Costs

Terraform state confirmed:

```text
min_replicas = 0
max_replicas = 3
```

The Azure CLI returned:

```json
{
  "cooldownPeriod": 300,
  "maxReplicas": 3,
  "minReplicas": null,
  "pollingInterval": 30,
  "rules": null
}
```

The CLI omitted the zero-valued minimum, while Terraform state retained the explicit configuration. Azure Container Apps uses zero as the default minimum for HTTP scaling.

The configuration therefore permits scale-to-zero and limits application scaling to three replicas.

**This validates the configuration, not an observed scale-to-zero transition.**

Scale-to-zero can reduce application compute costs during idle periods, but the wider Azure environment may continue incurring charges for ACR, Event Hubs, Service Bus, Cosmos DB, Storage, monitoring, and networking.

Cold-start latency is an accepted trade-off for this development workload.

## Security Considerations

The development deployment used:

- ACR administrator credentials stored as a Container Apps secret.
- A Cosmos DB connection string supplied through secret configuration.
- Public HTTPS ingress for demonstration access.

These are development-specific choices, not the intended production authentication architecture.

The production-reference design uses managed identities, least-privilege RBAC, and private connectivity where appropriate.

Terraform state can contain sensitive values and must remain protected and uncommitted.

See [ADR-014](../adr/ADR-014-security-and-private-connectivity.md).

## Infrastructure Teardown and Dependency Fix

The initial Terraform destroy encountered an Event Hubs Capture dependency issue.

The Capture storage destination was removed before Terraform deleted an Event Hub authorization rule.

Azure rejected the authorization-rule deletion because it continued validating the now-invalid Capture destination.

The deployed Event Hub was confirmed to have Capture disabled:

```text
captureEnabled : false
status         : Active
```

The affected Event Hub was removed through Azure CLI.

Terraform then refreshed the out-of-band deletion and successfully destroyed the remaining infrastructure.

Final verification reported:

```text
TERRAFORM_STATE_EMPTY=True
RESOURCE_GROUP_EXISTS=false
```

### Terraform Hardening

The infrastructure dependency graph was subsequently updated so the Event Hubs module explicitly depends on the Capture storage container.

This establishes the intended lifecycle ordering:

- **Creation:** Provision the Capture destination before dependent Event Hubs resources.
- **Destruction:** Remove dependent Event Hubs resources before deleting the Capture destination.

The change addresses the dependency ordering that caused the observed teardown failure. A separate clean lifecycle run would be required to confirm the fix end to end.

## Conclusion

The Azure validation demonstrated:

- Successful container build and registry publication.
- Terraform-based Container Apps provisioning.
- A healthy API endpoint over HTTPS.
- Successful dashboard delivery.
- Cosmos-backed machine-state retrieval.
- Configured scale-to-zero eligibility.
- Complete cleanup of temporary infrastructure.

The experiment demonstrates deployment functionality, not production availability, sustained scaling performance, or fully hardened private connectivity.

## References

- [ADR-011: Azure Container Apps deployment](../adr/ADR-011-container-apps-api-ui.md)
- [ADR-014: Identity and private connectivity](../adr/ADR-014-security-and-private-connectivity.md)
- [Machine-state API evidence](p4-machine-state-api.md)
- [Evidence index](../demo/evidence-index.md)
