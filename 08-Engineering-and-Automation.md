# Engineering and Automation

## Current reality

The estate contains a mixture of Terraform, Bicep, ARM templates, Azure DevOps, GitHub and portal-created resources. Older environments contain more manually created infrastructure.

## Strategic direction

GitHub Enterprise is increasingly important for repositories and centrally purchased security capabilities such as secret scanning. Azure DevOps remains in use during transition, so the wiki should not describe it as retired.

## The automation boundary

Deploying a VNet with Terraform does not make delivery automated if the deployment then waits for a person to create a firewall rule or DNS record.

```mermaid
flowchart LR
 C[Code change] --> PR[Pull request]
 PR --> V[Policy/security validation]
 V --> I[IaC deployment]
 I --> N[Network intent]
 N --> D[DNS/private endpoint automation]
 D --> T[Connectivity tests]
 T --> R[Release]
```

### Platform goal

Routine, pre-approved connectivity should become machine-readable and auditable wherever feasible. Exceptional or high-risk flows can retain manual approval.

## Minimum deployment standard

- infrastructure defined in source control
- pull-request review
- Dev/Test/Prod separation
- no long-lived deployment secrets where workload identity/federation is available
- security and policy validation before deployment
- deployment evidence retained
- no undocumented portal changes
- DNS, routing and firewall dependencies defined before production release
- rollback or roll-forward procedure.
