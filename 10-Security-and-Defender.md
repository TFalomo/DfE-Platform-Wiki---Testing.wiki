# Security and Defender

## Security layers

- Entra ID, MFA, Conditional Access and PIM
- RBAC through security groups
- Azure Policy
- Prisma Access
- Palo Alto Cloud NGFW and legacy Palo Alto firewalls
- WAF for published web applications
- NSGs/private endpoints
- Microsoft Defender for Cloud capabilities
- repository and secret scanning
- central logging and incident response.

## Defender model

Baseline/free capabilities can be centrally enabled. Paid plans such as Defender for Containers or AKS require an explicit scope and funding decision unless a later central mandate supersedes that model.

Each service should record:

- relevant Defender plans
- enablement status
- funding owner
- exception/risk decision where disabled
- alert destination
- incident owner
- review date.

## Security versus delivery speed

Security guardrails should be reusable and policy-driven. Repeated manual rule creation for standard patterns is a platform engineering problem, but bypassing required controls is not the solution. The desired state is tested, auditable, pre-approved patterns with human approval reserved for exceptions.
