# Operations, Resilience and Recovery

## Ownership model

Central platform teams are responsible for shared controls such as vWAN, secure hubs, Prisma integration, Cloud NGFW platform, policy and shared identity/DNS capabilities. Business-service teams own workload architecture, IaC, deployments, service monitoring, application support and workload recovery. Transitional Tier 1 arrangements may vary.

## Separate three resilience questions

### Availability
Can the service tolerate normal component, zone, firewall or circuit failure?

### Disaster recovery
Can the service be restored after loss, deletion or regional/service failure?

### Cyber recovery
Can a trustworthy service be reconstructed after identity, privileged-access, PKI, configuration or security-control compromise?

Replication is not a substitute for backup and does not by itself provide cyber recovery.

## Recovery record

Every critical service should record:

- owner and criticality
- regions and failure domains
- service dependencies
- backup mechanism, retention and immutability
- RPO and RTO
- last restore/failover test and evidence
- identity, DNS, PKI, Key Vault and network dependencies needed during recovery
- incident and recovery runbooks.

## Operational monitoring

Monitor the service and the dependencies required to reach it: DNS, vWAN/route state, firewall health, certificates, identity, endpoint health, backup jobs and security alerts.
