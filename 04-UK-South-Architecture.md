# UK South Architecture

**Status: Strategic target pattern for newer services.**

## Secure hub

UK South uses an Azure vWAN hub with Palo Alto Cloud NGFW integrated into the hub, creating the secure-hub model. Application core/spoke VNets requiring connectivity attach to that architecture.

```mermaid
flowchart LR
 S[Application spoke/core VNet] --> H[UK South Secure vWAN Hub]
 H --> F[Palo Alto Cloud NGFW]
 F --> C[Corporate services]
 F --> E[Internet]
 F --> O[Authorised spokes]
```

Cloud NGFW is delivered as a managed cloud-native firewall capability, scales with demand and provides consistent controls for internet and east-west traffic.

## Routing

Routing intent allows the secure hub to advertise routes to attached networks, reducing per-spoke UDRs. Exceptions must be documented where an application component such as a WAF or Application Gateway needs a specific symmetric return path.

## DNS

Connected service networks should use the approved environment-specific corporate DNS pattern. Private endpoints introduce private DNS requirements and must be included in service design, not treated as a post-deployment detail.

## WAF

The architecture material shows dedicated UK South WAF VNets for production services requiring Barracuda-protected inbound access. WAF migration must therefore be planned alongside workload, DNS and certificate migration.
