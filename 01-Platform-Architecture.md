# Platform Architecture

## Architectural view

DfE has a hybrid Azure estate connected to corporate offices and remote users, with Azure resources distributed across four resource-hosting Entra ID tenants. The strategic model is the Enterprise Landing Zone in the corporate tenant.

```mermaid
flowchart TB
 U[Offices / remote users] --> PR[Prisma Access]
 PR --> VW[Azure Virtual WAN]
 VW --> PS[Platform landing zones]
 PS --> CC[Connectivity]
 PS --> ID[Identity]
 PS --> MG[Management]
 CC --> ALZ[Application landing zones]
 ID --> ALZ
 MG --> ALZ
 ALZ --> C[Corporate-connected workloads]
 ALZ --> I[Isolated workloads]
```

## Core architecture principles

1. **Central guardrails, decentralised workload ownership.** Platform teams operate shared controls; service teams own application landing zones.
2. **UK South is the preferred pattern for new services.** The secure vWAN hub integrates Palo Alto Cloud NGFW.
3. **Corporate connectivity is optional, not the default.** A workload should connect only when a genuine dependency requires it.
4. **Platform automation must extend beyond resource deployment.** Firewall, DNS and routing dependencies can otherwise undermine CI/CD.
5. **Legacy patterns are explicitly labelled.** West Europe and Tier 1 explain the estate but should not silently become templates for new services.
6. **Identity, DNS and network control planes are recovery dependencies.** Availability alone does not prove recoverability.

## Platform landing zone

The platform layer groups shared services under **Connectivity, Identity and Management** concerns. It provides vWAN/hub connectivity, AD/DNS/certificate dependencies, management services and policy controls to application landing zones.

## Application landing zone

Each business service receives application subscriptions and can operate **corporate-connected** or **isolated** VNets. The diagrams explicitly represent Dev, Test and Production application landing zones in both connected and isolated patterns.
