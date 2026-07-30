# How DR Region Gets the Same Network

## Short Answer

It doesn't happen automatically. You **pre-build** the network before disaster strikes. Different CIDRs, same structure.

## Why Different CIDRs

Can't use same CIDR in both regions (would conflict when connected via TGW peering).

```
IPAM allocates:
├── us-east-1 pool: 10.1.0.0/16
└── us-west-2 pool: 10.2.0.0/16

Same structure, different ranges:
├── Payments east: 10.1.0.0/20
├── Payments west: 10.2.0.0/20
```

## What's Pre-Built vs What Launches on Failover

```
PRE-BUILT (always exists, ~$226/month):
├── VPCs, subnets, route tables (~free)
├── TGW attachment ($0.05/hr per attachment)
├── VPC endpoints ($0.01/hr each)
├── Security groups (free)
└── DNS records (negligible)

ALWAYS RUNNING (data layer):
├── RDS read replica (replication)
├── DynamoDB Global Table replica
└── S3 (CRR keeps data replicated)

LAUNCHES ON FAILOVER:
├── EC2/ECS tasks (scale from 0)
├── NAT Gateways
└── Caches (cold start)
```

## Terraform: Same Module, Two Regions

```hcl
# environments/us-east-1/main.tf
module "network" {
  source      = "../../modules/network"
  region      = "us-east-1"
  cidr_block  = "10.1.0.0/20"
  environment = "primary"
}

# environments/us-west-2/main.tf
module "network" {
  source      = "../../modules/network"
  region      = "us-west-2"
  cidr_block  = "10.2.0.0/20"
  environment = "dr"
}
```

## Mental Model

```
Primary office: building, rooms, hallways, people working, filing cabinets
DR office:      building, rooms, hallways (pre-built), desks EMPTY, copy of filing cabinets

Failover = "send people to the other building" (it was already there)
```
