# Landing Zones and Subscriptions

## Enterprise Landing Zone

ELZ is hosted in the `education.gov.uk` tenant and is the strategic location for new DfE Azure services. A business service is normally allocated separate **Development, Test and Production** subscriptions.

## Platform subscriptions

The platform design separates shared services into three subscription types for each environment:

- **Connectivity**: vWAN, secure hubs, connectivity and network-security integration.
- **Identity**: AD DS, certificate services, DNS and related identity dependencies.
- **Management**: shared management services, Key Vault, Recovery Services Vaults, storage, operational tooling and related platform capabilities.

Production platform capability is represented in UK South and West Europe. Development and Test placement must be checked against the live implementation before making region-specific assumptions.

## Connected versus isolated landing zones

### Corporate-connected
Use where a workload genuinely requires corporate resources, on-premises dependencies or other approved private connectivity. A centrally governed core/spoke network path connects the service to the platform.

### Isolated
Use where the service can operate without corporate connectivity. This reduces dependency on central routing/firewall operations and can better support autonomous CI/CD delivery.

## Subscription structure

```text
Tenant
└── Management Groups
    ├── ELZ Platform Services
    │   ├── Identity
    │   ├── Management
    │   └── Connectivity
    └── ELZ Applications
        └── Governed application landing zones
            ├── Service A - Dev
            ├── Service A - Test
            └── Service A - Prod
```

## Service-team model

Business-service teams own workload resources, architecture and delivery within platform guardrails. Central operations retain platform responsibilities and may continue to support migrated Tier 1 services during transition.
