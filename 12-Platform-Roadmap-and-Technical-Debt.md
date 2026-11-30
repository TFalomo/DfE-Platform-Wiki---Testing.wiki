# Platform Roadmap and Technical Debt

## West Europe convergence

Move legacy West Europe networking toward the secure vWAN/Cloud NGFW model used in UK South, validate application/WAF/DNS dependencies, and retire obsolete firewalls/connectivity VNets only after successful cutover.

## Tier 1 reduction

Shared Tier 1 subscriptions are expected to reduce as services move to service-specific ELZ subscriptions. Migration should be lifecycle-led and supported by dependency discovery.

## Network-rule automation

**Problem:** routine corporate connectivity can require manually implemented firewall changes.

**Desired outcome:** approved network intent represented as code or structured requests, with automated policy validation and implementation where permitted.

## Private DNS automation

**Problem:** manual private-endpoint record creation creates a central-team dependency.

**Desired outcome:** centrally governed private DNS zones/resolution with endpoint lifecycle automation.

## Engineering standardisation

Clarify the required scope of GitHub Enterprise and the continuing role of Azure DevOps, standardise approved IaC workflows, and reduce undocumented portal deployment.

## Security consistency

Define where paid Defender plans are mandatory, optional or risk-assessed, and make service-level coverage visible.

## Architecture drift

The source diagrams evolve as the platform changes. Every architecture page should therefore carry a review date and owner, and diagrams should be checked against live configuration before being used for implementation decisions.
