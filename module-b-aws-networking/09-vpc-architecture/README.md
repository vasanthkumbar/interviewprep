# Topic 9: VPC Architecture

## Core Concepts

```
VPC = your isolated private network in AWS (virtual data center)
├── CIDR block: IP range (e.g., 10.1.0.0/20 = 4,096 IPs)
├── Spans all AZs in a region
├── Subnets: segments within the VPC (one AZ each)
├── Route tables: where traffic goes
├── Internet Gateway (IGW): connects VPC to internet
└── NAT Gateway: lets private subnets reach internet (outbound only)
```

## Subnet Types

```
Public subnet:
├── Route table: 0.0.0.0/0 → IGW
├── Resources get public IPs
└── Use for: ALBs, NAT Gateways, bastion hosts (legacy)

Private subnet:
├── Route table: 0.0.0.0/0 → NAT Gateway (or TGW for centralized egress)
├── No direct internet access inbound
└── Use for: application servers, containers, Lambda (VPC)

Data subnet (isolated):
├── Route table: NO default route (or only internal CIDRs)
├── Cannot reach internet at all
└── Use for: RDS, ElastiCache, sensitive databases
```

## Enterprise VPC Template

```
VPC: 10.1.0.0/20 (4,096 IPs)
├── Public:  10.1.0.0/24, 10.1.1.0/24, 10.1.2.0/24   (3 AZs, 768 IPs)
├── Private: 10.1.4.0/22, 10.1.8.0/22                  (2 blocks, 2,048 IPs)
├── Data:    10.1.12.0/24, 10.1.13.0/24, 10.1.14.0/24  (3 AZs, 768 IPs)
└── TGW:     10.1.15.0/28, 10.1.15.16/28, 10.1.15.32/28 (3 AZs, /28 each)
```

## CIDR Planning

```
Rules:
├── /16 is max VPC size (65,536 IPs)
├── /28 is min subnet size (16 IPs, 11 usable - AWS reserves 5)
├── Plan for growth (don't start with /24 if you'll need /20)
├── Non-overlapping across all VPCs (if using TGW/peering)
├── Reserve ranges for on-prem (don't overlap with corporate)
└── Use IPAM for automated allocation at scale
```

## Key Points for Interview

1. "Every enterprise VPC: private subnets only. No public subnets except for ALBs/NAT (or none if using centralized egress)."
2. "CIDR planning with IPAM prevents overlaps. Different ranges per region."
3. "TGW subnets: dedicated /28 per AZ. Never mix with workload subnets."
4. "Data subnets: no default route. Databases can't reach internet even if SG allows."
