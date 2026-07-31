# VPC Architecture - Scenarios

## Scenario 1: Design VPC for a New Microservice

> "New team needs a VPC for their microservice. It needs: private app tier, database tier, connectivity to shared services, and internet outbound for calling third-party APIs. Design it."

**Answer:**
```
VPC: 10.1.64.0/20 (from IPAM, non-overlapping)
├── Private subnets (app): 10.1.64.0/22 (AZ-a), 10.1.68.0/22 (AZ-b), 10.1.72.0/22 (AZ-c)
├── Data subnets (DB): 10.1.76.0/26 (AZ-a), 10.1.76.64/26 (AZ-b), 10.1.76.128/26 (AZ-c)
├── TGW subnets: 10.1.79.0/28, 10.1.79.16/28, 10.1.79.32/28
├── NO public subnets (centralized egress via TGW)
├── Route table (private): 0.0.0.0/0 → TGW, 10.0.0.0/8 → TGW
├── Route table (data): 10.0.0.0/8 → TGW only (no internet route)
├── TGW attachment → associated to RT-Prod
└── VPC endpoints: S3 (gateway, free), ECR, Logs, STS (interface)
```

## Scenario 2: VPC Running Out of IPs

> "Application team reports they can't launch new ECS tasks - 'no available IPs in subnet'. The VPC was created with /24 subnets. What do you do?"

**Answer:**
```
Immediate: check which IPs are consumed (ENIs from ECS tasks, Lambda, endpoints)
Short-term: add secondary CIDR to VPC (non-disruptive, adds IP space)
Long-term: re-create VPC with larger subnets from IPAM (/20 not /24)

Prevention: always size subnets for 3-5x current need.
ECS gotcha: each task uses 1 ENI = 1 IP. 100 tasks = 100 IPs.
VPC endpoints: each uses 1 IP per AZ.
/24 = 251 usable. Sounds like a lot. Runs out fast with ECS.
```

## Scenario 3: Two VPCs Need to Communicate But Have Overlapping CIDRs

> "Team A's VPC is 10.0.0.0/16. Team B's VPC is also 10.0.0.0/16. They need to communicate. What are the options?"

**Answer:**
```
TGW/Peering: IMPOSSIBLE (can't route overlapping CIDRs)

Options:
1. PrivateLink: expose specific service via NLB + endpoint (CIDRs irrelevant)
2. Re-IP one VPC: painful but correct long-term (deploy new VPC, migrate)
3. NAT between them: ALB/NLB in a third VPC translates (complex, fragile)

Recommendation: PrivateLink for immediate need + plan re-IP for long-term.
This is why IPAM matters from day 1 (prevents overlaps).
```

## Scenario 4: Private Subnet Instances Can't Reach AWS Services

> "EC2 instances in private subnets can't pull images from ECR or write to CloudWatch Logs. Internet works fine via NAT. What's wrong?"

**Answer:**
```
Issue: AWS service traffic going through NAT (works but expensive at $0.045/GB)
OR: NAT is overwhelmed/failing and AWS traffic also breaks.

Better architecture:
├── Add VPC endpoints for ECR (interface), Logs (interface), S3 (gateway)
├── Traffic goes directly to service (no NAT needed)
├── Faster, free (gateway) or cheap ($0.01/hr interface)
└── Also works if NAT fails (endpoints are independent path)

If already have endpoints but still failing:
├── Check: private DNS enabled on endpoint? (resolves service URL to private IP)
├── Check: security group on endpoint allows inbound from instance subnet
├── Check: route table has route for S3 prefix list (gateway endpoint)
```

## Scenario 5: Architect a VPC for PCI-Compliant Application

> "New payment processing app must be PCI-DSS compliant. Design the VPC with all required security controls."

**Answer:**
```
VPC: 10.100.0.0/20 (from PCI IPAM pool, separate from non-PCI)
├── Private subnets only (NO public subnets, NO IGW)
├── Data subnets: extra NACLs (deny all except specific app subnet CIDRs)
├── TGW: associated to RT-PCI (isolated, no non-PCI routes)
├── No internet: PrivateLink for AWS services (no NAT)
├── VPC Flow Logs: ALL traffic (not just rejected), sent to Log Archive S3
├── Security Groups: explicit allow only PCI CIDRs, deny all else
├── Encryption: all EBS encrypted (SCP enforced), all traffic TLS
├── Network Firewall: all traffic inspected (east-west and any outbound)
└── No direct on-prem: only via PCI-specific DX path through inspection

Additional:
├── Dedicated TGW route table (no routes to non-PCI VPCs)
├── Separate account (account boundary = audit scope boundary)
├── Config rules: encrypted-volumes, flow-logs-enabled, restricted-ports
└── Evidence: route table exports + flow logs + firewall deny logs for QSA
```
