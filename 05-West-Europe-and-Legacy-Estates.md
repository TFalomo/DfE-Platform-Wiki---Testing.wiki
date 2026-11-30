# West Europe and Legacy Estates

## West Europe

West Europe is historically dominant because DfE adopted Azure before UK regions were available. The original design predates Cloud NGFW integration in the vWAN hub.

### Legacy network design

- Dev/Test/Prod corporate-connectivity VNets
- Palo Alto firewall appliances for corporate segmentation
- separate internet-connectivity VNets
- Palo Alto firewall appliances for secure internet access
- extensive VNet peering and UDRs
- custom DNS from identity hubs
- Barracuda WAF for inbound web applications.

### Transition

West Europe is being aligned with the UK South secure vWAN/Cloud NGFW pattern. Treat specific completion dates as **Validate** until confirmed in the current platform roadmap.

## Tier 1

Tier 1 is the original central environment in the corporate tenant. It contains shared Prod, Pre-Prod, Test and Dev subscriptions, historically with red/untrusted and green/trusted network zones. Central Infrastructure Operations supports much of this estate, and permanent elevated access has existed historically.

## CIP

CIP, in `platform.education.gov.uk`, introduced separate business-service subscriptions, centrally managed connected networks, isolated VNets and PIM in Test/Prod. Cross-tenant B2B guest identity is a notable operational complexity.

## FCS and CDS

FCS mainly hosts production/pre-production workload subscriptions; CDS mainly hosts development/test. The architecture diagrams show FCS connected and isolated patterns and CDS as isolated from corporate resources.

## Migration principle

Do not migrate a workload merely to change tenant. Prefer migration when the workload is being re-architected or when consolidation provides a measurable identity, security, operational, supportability or cost benefit.
