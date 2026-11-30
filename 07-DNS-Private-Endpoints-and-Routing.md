# DNS, Private Endpoints and Routing

## DNS is a platform dependency

Corporate connected VNets use environment-specific custom DNS services hosted from the identity/platform layer and integrated with Active Directory.

## Private endpoints

A private endpoint is not complete until its name resolves to the correct private address from every required client network.

### Current operational concern

Private endpoint DNS can require a manual central-team request. Like manually implemented firewall rules, this creates a delivery dependency outside an otherwise automated pipeline.

### Target direction

```mermaid
flowchart LR
 P[Private endpoint deployment] --> Z[Central Private DNS zone]
 Z --> R[Private DNS resolver / approved resolution path]
 R --> C[Corporate conditional forwarding]
 R --> S[Application spokes]
```

Target characteristics:

- centrally owned private DNS zones
- clear zone-link/resolver ownership
- conditional forwarding between corporate and Azure DNS
- automated registration/removal tied to endpoint lifecycle
- environment separation where required
- monitoring for resolution and forwarding failures.

## Routing

UK South should normally use vWAN routing intent rather than bespoke UDRs. West Europe retains more legacy route tables during transition. Any exception must document symmetry, next hop, ownership and failure behaviour.
