# Identity, Access and Governance

## Identity foundation

```mermaid
flowchart LR
 AD[AD.HQ.DEPT] --> EC[Microsoft Entra Connect]
 EC --> E[education.gov.uk Entra ID]
 E --> G[Security groups]
 E --> P[PIM]
 E --> SP[Service principals / workload identities]
 G --> A[Azure RBAC]
 P --> A
```

Corporate standard identities are created in AD and synchronised to the corporate Entra ID tenant. Other Azure tenants historically use B2B guest identities. Cloud-native administrative accounts are also used for privileged administration.

## Privileged access

The newer landing-zone model assigns permissions at subscription scope through Entra groups. Development Contributor may be standing where approved; Test and Production use PIM wrappers, with stronger production approval expected.

## Management groups

The architecture material shows the tenant root flowing into structured DfE and ELZ management groups, including **ELZ-Platform-Services**, **ELZ-Applications**, standard governance, environment groupings, sandbox/pre-onboarding and deprecated/decommissioned areas.

## Azure Policy

Policy provides inherited governance. Controls can deny, audit, append or deploy settings. Typical controls include:

- allowed regions
- permitted VM SKUs
- mandatory tags
- encryption
- private networking/private endpoints
- regulatory and security configuration.

The intent is for delivery teams to move quickly **inside** these guardrails rather than relying on central teams to build every resource.
