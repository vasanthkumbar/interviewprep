# IP Addressing & CIDR

## CIDR Notation

```
10.0.0.0/16 means:
├── First 16 bits are the NETWORK (fixed)
├── Remaining 16 bits are HOSTS (variable)
├── = 65,536 IP addresses (2^16)
└── Range: 10.0.0.0 – 10.0.255.255

Quick reference:
├── /8  = 16,777,216 IPs (10.0.0.0/8 = entire 10.x.x.x range)
├── /16 = 65,536 IPs (one VPC max on AWS)
├── /20 = 4,096 IPs (good VPC size for most apps)
├── /24 = 256 IPs (typical subnet)
├── /28 = 16 IPs (smallest AWS subnet, 11 usable)
└── /32 = 1 IP (single host route)
```

## Private IP Ranges (RFC 1918)

```
10.0.0.0/8       (10.0.0.0 – 10.255.255.255)    = 16M addresses
172.16.0.0/12    (172.16.0.0 – 172.31.255.255)   = 1M addresses
192.168.0.0/16   (192.168.0.0 – 192.168.255.255) = 65K addresses

Enterprise typically uses 10.0.0.0/8 (largest range, most flexibility)
```

## Subnetting (Dividing a Network)

```
VPC: 10.1.0.0/20 (4,096 IPs)
Split into subnets:

10.1.0.0/24   (256 IPs) ← subnet 1
10.1.1.0/24   (256 IPs) ← subnet 2
10.1.2.0/24   (256 IPs) ← subnet 3
10.1.3.0/24   (256 IPs) ← subnet 4
... up to 10.1.15.0/24 (16 possible /24 subnets in a /20)
```

## AWS-Specific

```
AWS reserves 5 IPs per subnet:
├── .0 = network address
├── .1 = VPC router
├── .2 = DNS
├── .3 = reserved for future
└── .255 = broadcast (not used but reserved)

So a /24 (256 IPs) = 251 usable
And a /28 (16 IPs) = 11 usable
```

## Key Interview Points

1. "/20 per VPC is a good balance (4,096 IPs). /16 if large. /24 is too small for most VPCs."
2. "Never overlap CIDRs between VPCs if using TGW/peering (can't route overlapping)."
3. "IPAM automates allocation: teams request from pool, get guaranteed non-overlapping range."
4. "Reserve ranges for on-prem (exclude from IPAM) to prevent cloud/on-prem overlap."
