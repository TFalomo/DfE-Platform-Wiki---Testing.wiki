# Service Onboarding

## 1. Establish the service boundary

Record owner, criticality, data classification, support model, cost centre, RPO/RTO and expected regions.

## 2. Select the landing-zone pattern

Choose **isolated** unless a justified dependency requires corporate connectivity. For connected services, document the exact flows to corporate/on-premises systems.

## 3. Provision subscriptions

Normally use separate Dev, Test and Prod subscriptions in the approved ELZ management-group hierarchy.

## 4. Establish access

Create Reader/Contributor/owner groups, PIM eligibility and authorised production approvers. Avoid unmanaged standing privileged access.

## 5. Design networking

Define IP ranges, core/spoke VNets, vWAN attachment, inbound/outbound paths, required firewall flows, DNS, private endpoints, WAF and certificates.

## 6. Challenge corporate connectivity

Before connecting, answer:

- What on-premises or corporate service is required?
- Which source, destination, port and protocol are needed?
- Is there an approved existing rule/pattern?
- Could an Azure-native/private service remove the dependency?
- Will the service become dependent on manual firewall/DNS intervention?

## 7. Build through IaC

Use the approved GitHub/Azure DevOps delivery approach and Terraform/Bicep/other supported IaC standard. Include policy/security checks and network dependencies in pull-request review.

## 8. Prepare operations

Configure monitoring, diagnostics, cost controls, backup, restore testing, Defender decisions, incident routing and service runbooks.

## Production acceptance

Do not treat resource deployment as completion. Production acceptance requires proven identity, DNS, routing, firewall/WAF, observability, backup/restore and ownership.
