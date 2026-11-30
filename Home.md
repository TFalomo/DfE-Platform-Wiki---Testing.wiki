# DfE Azure Platform Wiki

This wiki is the technical entry point for the DfE Azure estate. It describes the **current platform**, the **strategic Enterprise Landing Zone (ELZ)**, the networking and identity foundations, the major legacy estates, and the transition path toward a more standard, service-owned and automated platform.

## How to use this wiki

- Start with [Platform Architecture](01-Platform-Architecture) for the big picture.
- Use [Landing Zones and Subscriptions](02-Landing-Zones-and-Subscriptions) when onboarding or designing a service.
- Use [Network and Connectivity](03-Network-and-Connectivity) to understand Prisma Access, vWAN, Cloud NGFW, WAFs and corporate connectivity.
- Use [Identity, Access and Governance](06-Identity-Access-and-Governance) for Entra ID, RBAC, PIM, management groups and Azure Policy.
- Use [Engineering and Automation](08-Engineering-and-Automation) for IaC, CI/CD and the manual-dependency problem.
- Use [Operations and Recovery](09-Operations-Resilience-and-Recovery) for ownership, monitoring, backup, DR and cyber recovery.

## Architecture status language

- **Strategic target**: preferred design for new services.
- **Current**: known operating model.
- **Transition**: being migrated or standardised.
- **Legacy**: retained for existing workloads, not the default for new design.
- **Validate**: time-sensitive or owner-controlled information that must be checked before being treated as authoritative.

> **Handling note:** source network diagrams are marked OFFICIAL SENSITIVE. Do not copy them to a public repository. Use only an appropriately controlled DfE GitHub location and preserve the required information classification.
