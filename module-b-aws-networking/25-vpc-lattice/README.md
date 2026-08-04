# VPC Lattice - Detailed

## Problem: service-to-service across VPCs

TGW: full connectivity, over-permissive, network-auth only
PrivateLink: precise but complex (NLB + endpoint per consumer per service)
Lattice: per-service, IAM auth, no plumbing. Define service → associate VPCs → call by DNS.

## How It Works

1. Define Service-B as Lattice service (target group + listener + auth policy)
2. Create service network
3. Associate VPCs with network
4. Service-A calls: http://service-b.network.lattice.amazonaws.com
5. Lattice: checks IAM → routes → done

## Auth: identity-based (not network-based)

TGW: "allow CIDR 10.1.0.0/20" (any pod in that range can call)
Lattice: "allow role ServiceA-TaskRole" (only that service, Zero Trust)

## When to use

Lattice: HTTP/gRPC cross-VPC, IAM auth, greenfield
TGW: on-prem, non-HTTP, inspection, VPN
Both: TGW for infra, Lattice for service-to-service
