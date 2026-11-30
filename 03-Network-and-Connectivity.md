# Network and Connectivity

## End-to-end model

```mermaid
flowchart LR
 O[DfE offices] --> PR[Prisma Access]
 R[Remote users] -->|GlobalProtect| PR
 G[Gov Wi-Fi] -->|managed device / GlobalProtect| PR
 PR -->|service connections| U[UK South vWAN secure hub]
 PR -->|service connections| W[West Europe vWAN]
 U --> FW[Cloud NGFW]
 FW --> CS[Connected application spokes]
 W --> WL[West Europe connectivity architecture]
 P[Public users] --> WAF[Barracuda WAF]
 WAF --> APP[Published applications]
```

## Prisma Access

Palo Alto Prisma Access provides a common connectivity/security path for corporate office and remote users. GlobalProtect provides remote-device connectivity. Prisma connects into Azure vWAN through resilient service connections.

## Why corporate connectivity matters

Corporate connectivity is a design choice with operational consequences. Connected services gain access to required corporate resources, but can also inherit centrally managed firewall, DNS and routing dependencies.

### When a firewall-rule request may be required

Treat a rule request as likely when a new flow crosses a controlled security boundary and is not already covered by an approved rule or standard pattern, for example:

- a new application-to-on-premises flow
- a new port/protocol between security zones
- a new source or destination range
- a new inbound or outbound path that changes existing policy
- an exception to standard segmentation.

Do **not** assume a new rule is required simply because a resource has been deployed. Existing approved flows, isolated services and platform-standard paths may not need a new bespoke rule. The current rule catalogue and Network Operations process remain authoritative.

## Design principle: minimise manual dependencies

Manual firewall intervention can slow services that use IaC and CI/CD. Before requesting corporate connectivity ask:

1. What exact dependency requires the corporate network?
2. Can the dependency be reached using an Azure-native or private service pattern?
3. Can the workload remain isolated?
4. Is an existing approved connectivity pattern sufficient?
5. Can the required network intent be represented and validated as code?

The target should be **service autonomy inside centrally governed security controls**, not the removal of security controls.

## Public application access

Public web access and general network security are different functions. Barracuda WAF is shown for protected inbound web access, while Palo Alto firewalls/Cloud NGFW enforce network segmentation and controlled internet/corporate traffic.
