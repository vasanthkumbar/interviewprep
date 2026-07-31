# IPv6 & Dual-Stack - Scenarios

## Scenario 1: Reducing Public IPv4 Costs

> "AWS now charges $0.005/hr per public IPv4. You have 500 Elastic IPs. That's $1,825/month. How to reduce?"

**Answer:** Audit: how many EIPs are actually needed? (1) Release unused EIPs (attached to nothing). (2) Services behind ALB: remove instance EIPs (ALB is the public endpoint). (3) For internet-facing: add IPv6, serve dual-stack, some clients use IPv6 (no IPv4 needed). (4) Internal services: no EIP needed at all (private only). Target: reduce from 500 to ~50 EIPs. Savings: ~$1,600/month.

## Scenario 2: Enable IPv6 on Existing Production VPC

> "Enable IPv6 on production VPC without disruption."

**Answer:** Non-disruptive steps: (1) Add IPv6 CIDR to VPC (aws ec2 associate-vpc-cidr-block). (2) Add IPv6 CIDR to each subnet. (3) Update route tables: add ::/0 → IGW (or egress-only IGW for private). (4) Update security groups: add IPv6 rules (existing IPv4 rules unchanged). (5) Instances get IPv6 automatically if subnet has it. (6) Test: existing IPv4 traffic unaffected. IPv6 now also works. All additive - nothing removed or changed for existing IPv4.

## Scenario 3: Private Subnet Needs IPv6 Outbound (Not Inbound)

> "Lambda in private subnet needs to call IPv6-only external API but shouldn't be reachable from internet."

**Answer:** Egress-only Internet Gateway. Like NAT but for IPv6. Allows outbound IPv6, blocks inbound IPv6. Free (no hourly charge like NAT). Route: ::/0 → eigw-xxx in private subnet route table. Lambda can reach IPv6 internet, but nothing on internet can reach Lambda.

## Scenario 4: Application Breaks After Enabling IPv6

> "After enabling IPv6 dual-stack on ALB, some internal services can't reach it. They resolve the AAAA record but can't connect."

**Answer:** Internal services' security groups probably don't have IPv6 rules. When ALB gets AAAA record, internal clients may prefer IPv6. But their SG only allows the IPv4 CIDR. Fix: add IPv6 CIDR (::/0 or specific IPv6 range) to SGs. Or: if internal only, don't enable IPv6 on internal ALBs (only external-facing ones benefit).

## Scenario 5: Dual-Stack TGW Routing

> "TGW connects 50 VPCs. Now need to support IPv6 between them. What changes?"

**Answer:** TGW supports dual-stack natively. Steps: (1) VPCs already have IPv6 CIDRs (from earlier enablement). (2) TGW route tables: add IPv6 routes (propagation handles this automatically if enabled). (3) VPC route tables: add ::/0 or IPv6 CIDRs → TGW. (4) Security groups: add IPv6 rules for cross-VPC traffic. No TGW replacement or new TGW needed. Just additional routes + SG rules.
