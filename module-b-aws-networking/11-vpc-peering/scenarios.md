# VPC Peering - Scenarios

## Scenario 1: When to Keep Peering Alongside TGW

> "You have TGW for 50 accounts. Two VPCs transfer 5TB/month between them. TGW costs $100/month just for that traffic ($0.02/GB). Should you add peering?"

**Answer:** Yes. VPC peering has zero data processing fee. For high-bandwidth pairs, add peering alongside TGW. TGW for general connectivity, peering for specific high-traffic pairs. Saves $100/month for this pair alone. If 5 such pairs: $500/month savings.

## Scenario 2: Peering Breaks After Adding Secondary CIDR

> "VPC-A added secondary CIDR 10.2.0.0/16. VPC-B is peered with VPC-A. Traffic to the new CIDR doesn't work."

**Answer:** Peering doesn't auto-update routes for new CIDRs. You must: (1) update VPC-B's route table to add 10.2.0.0/16 → pcx-xxx, (2) update VPC-A's route table if bidirectional. Peering connection itself supports it, but route tables need manual update.

## Scenario 3: Cross-Region Peering Latency

> "Peering between us-east-1 and eu-west-1. Developer expects same-region latency. Getting 80ms."

**Answer:** 80ms is correct for transatlantic. Peering doesn't reduce latency - it's still limited by physics (speed of light). Peering just provides private path (AWS backbone, not internet). For lower latency: deploy service in the same region as the caller. Peering is for privacy, not speed.

## Scenario 4: Third-Party SaaS Wants to Peer with Your VPC

> "Vendor says 'peer your VPC with ours for private connectivity.' Security team is concerned."

**Answer:** Don't peer with vendors. Peering gives full network access (they can reach anything in your VPC). Instead: PrivateLink. Vendor exposes their service via endpoint service. You create interface endpoint. They can only provide their service - can't scan or access your VPC. PrivateLink = surgical. Peering = wide open.

## Scenario 5: Can't Create Peering - CIDRs Overlap

> "Need connectivity between two VPCs. Both are 10.0.0.0/16. Can't peer. Can't use TGW. Options?"

**Answer:** (1) PrivateLink for specific services (ignores CIDRs). (2) Re-IP one VPC (painful but correct long-term). (3) ALB/NLB as proxy in a third VPC with non-overlapping CIDR (complex). Best: PrivateLink for immediate need + plan to re-IP for future. Prevention: IPAM from day 1.
