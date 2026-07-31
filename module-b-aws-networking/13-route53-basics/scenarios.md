# Route53 - Scenarios

## Scenario 1: DNS Failover Not Working - Users Still Hit Dead Region

> "Route53 failover configured. Primary health check shows unhealthy. But some users still reach the dead primary. Why?"

**Answer:** DNS TTL. Even after Route53 switches the answer, clients cache the old IP for the duration of TTL. If TTL=300 (5 min): users stuck for up to 5 minutes. Fix: lower TTL to 60 seconds on failover records. Also: some corporate resolvers ignore TTL (cache longer). For instant failover: use Global Accelerator (anycast IPs, no DNS caching issue) instead of Route53 failover.

## Scenario 2: Weighted Routing for Canary Deployment

> "Deploy new version to 5% of users via DNS before full rollout. Design this."

**Answer:** Route53 weighted routing: create 2 records for api.company.com. Record 1: weight=95 → production ALB. Record 2: weight=5 → canary ALB (new version). Monitor: error rate on canary. If good: increase weight gradually (5→25→50→100). If bad: set canary weight to 0 (instant rollback). Key: TTL=60 so weight changes take effect within 1 minute. Not precise (DNS doesn't guarantee exact 5%) but good enough for canary.

## Scenario 3: Multi-Region Active-Active with Latency Routing

> "App in 3 regions (us-east-1, eu-west-1, ap-southeast-1). Users should hit nearest region. Design DNS."

**Answer:** Route53 latency-based routing. Three records for api.company.com, each with region set. Route53 measures latency from user's resolver to each region. Returns IP of lowest-latency region. User in London → eu-west-1 (~10ms). User in Sydney → ap-southeast-1 (~20ms). Add health check on each: if region fails, Route53 removes it from answers automatically. Combine with Global Accelerator for even faster failover (no DNS TTL issue).

## Scenario 4: Private Hosted Zone Not Resolving in New VPC

> "Created private hosted zone internal.company.com. Works in VPC-A but not VPC-B. Both in same account."

**Answer:** Private hosted zone must be ASSOCIATED with each VPC that needs to resolve it. Creating the zone only auto-associates with the VPC you specify during creation. Fix: associate VPC-B with the zone (Route53 → hosted zone → associate VPC). For cross-account: share zone via RAM, then associate consumer VPCs. Common miss in multi-VPC architectures.

## Scenario 5: Geolocation Routing for GDPR Compliance

> "EU users must ALWAYS hit eu-west-1 (GDPR). US users hit us-east-1. A user in EU using US VPN should still go to EU. How?"

**Answer:** Route53 geolocation uses the resolver's location (not user's actual IP from VPN). If EU user uses US VPN → their DNS resolver is in US → Route53 may route to us-east-1. DNS-level geolocation is NOT sufficient for strict GDPR. Additional controls needed: (1) Application-level geo-check (IP geolocation on the request itself, redirect if wrong). (2) CloudFront geo-restriction. (3) SCP on EU account blocking non-EU regions (structural). DNS geolocation is a first layer, not the enforcement layer. Real enforcement = SCPs + application checks.
