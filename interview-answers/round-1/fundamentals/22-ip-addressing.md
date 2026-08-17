# IP Addressing (Classes, Private, CIDR, Loopback, Special IPs)

## IP Address Basics

```
IP ADDRESS = unique identifier for a device on a network.
IPv4: 32 bits. 4 octets: 192.168.1.50 (each 0-255)
Total: ~4.3 billion (not enough → NAT + IPv6 exist)
```

## IP Classes (Legacy - Still Asked)

```
CLASS   RANGE                   DEFAULT MASK      USE
A       1.0.0.0 - 126.x.x.x   /8               Large orgs (few networks, many hosts)
B       128.0.0.0 - 191.x.x.x  /16              Mid-size orgs
C       192.0.0.0 - 223.x.x.x  /24              Small orgs (many networks, few hosts)
D       224.0.0.0 - 239.x.x.x  N/A              Multicast (group communication)
E       240.0.0.0 - 255.x.x.x  N/A              Reserved/experimental

Legacy: classes mostly irrelevant. CIDR (classless) replaced them. But know the ranges.
```

## Private IP Ranges (RFC 1918)

```
CLASS A:  10.0.0.0 - 10.255.255.255      (/8, 16.7M addresses)
CLASS B:  172.16.0.0 - 172.31.255.255     (/12, 1M addresses)
CLASS C:  192.168.0.0 - 192.168.255.255   (/16, 65K addresses)

├── Not routable on internet
├── Used INSIDE networks (VPC, home, office)
├── Reusable: every company uses 10.x.x.x (no conflict)
├── Need NAT to reach internet
└── AWS VPC: typically 10.0.0.0/16 or 172.16.0.0/16
```

## Special IP Addresses

```
127.0.0.1 (LOOPBACK / localhost):
├── Points to YOUR OWN machine. Never leaves computer.
├── App on 127.0.0.1:8080 = only accessible from same machine
├── Entire 127.0.0.0/8 range is loopback
└── Use: testing, local dev, inter-process on same host

0.0.0.0:
├── "All interfaces" (server listens on all IPs)
├── In route tables: 0.0.0.0/0 = default route (match everything)
└── 0.0.0.0:8080 = accept traffic on any IP. 127.0.0.1:8080 = local only.

255.255.255.255:
├── Broadcast (send to everyone on local network)
├── DHCP/ARP use this
└── Not used in AWS (VPC doesn't support broadcast)

169.254.x.x (Link-local / APIPA):
├── Auto-assigned when DHCP fails
├── Only local. Not routable.
├── If you see it: DHCP is broken.
├── EXCEPTION: 169.254.169.254 = AWS instance metadata (IMDS)
└── 169.254.170.2 = ECS task metadata
```

## CIDR (Classless Inter-Domain Routing)

```
FORMAT: IP/prefix (10.0.0.0/16)
/number = how many bits are NETWORK. Rest = HOSTS.

/8:   16,777,216 addresses (10.0.0.0/8 = entire 10.x.x.x)
/16:  65,536 addresses (10.0.0.0/16 = 10.0.x.x)
/20:  4,096 addresses
/24:  256 addresses (10.0.1.0/24 = 10.0.1.0 - 10.0.1.255)
/28:  16 addresses (smallest in AWS VPC)
/32:  1 address (single host)

COMMON AWS:
├── VPC: /16 (65,536)
├── Subnet: /24 (256) or /20 (4096)
├── SG rule: /32 (single IP)
├── 0.0.0.0/0 = ALL IPs
└── AWS reserves 5 per subnet (.0, .1, .2, .3, .255)

QUICK MATH: each +1 to prefix = halves addresses. Each -1 = doubles.
/24=256, /25=128, /26=64, /27=32, /28=16
```

## Subnet Mask

```
WHAT: defines which part is network vs host.

IP:       10.0.1.50
MASK:     255.255.255.0 (/24)
NETWORK:  10.0.1.0 (first 24 bits)
HOST:     .50 (last 8 bits)
RANGE:    10.0.1.0 - 10.0.1.255

HOW DEVICE DECIDES:
├── Destination 10.0.1.100 → same subnet → send directly (ARP for its MAC)
├── Destination 10.0.2.50 → different subnet → send to gateway
└── Mask tells: "is destination in MY network or outside?"
```

## IPv4 vs IPv6

```
IPv4: 32-bit. 4.3B addresses. Running out. NAT to share.
├── Format: 192.168.1.50
└── Still dominant internally.

IPv6: 128-bit. 340 undecillion. Never runs out. No NAT needed.
├── Format: 2001:0db8:85a3::8a2e:0370:7334
├── Every device gets globally unique IP
└── AWS supports dual-stack. Slowly adopting.

For interview: know both exist. Enterprise mostly IPv4 internally.
IPv6 for: IoT, mobile carriers, future.
```

## AWS Instance Metadata (169.254.169.254)

```
WHAT: special IP every EC2/pod calls to get info about itself.

RETURNS:
├── IAM role credentials (temporary)
├── Instance ID, type, region, AZ
├── Public/private IP, MAC
├── User data (startup script)
└── AWS SDK auto-fetches credentials from here.

SECURITY:
├── IMDSv1: simple GET (SSRF vulnerable)
├── IMDSv2: requires token (PUT first, then GET with token)
├── Enterprise: enforce IMDSv2 (HttpTokens=required)
└── Why: SSRF attack → steals IAM creds via metadata. IMDSv2 prevents this.
```

## Summary

```
CONCEPT              WHAT                                REMEMBER
Private IPs          10.x, 172.16-31.x, 192.168.x      Internal. Need NAT for internet.
Loopback             127.0.0.1                           Yourself. Never leaves machine.
0.0.0.0              All interfaces / default route      "Everything" or "listen all"
169.254.x.x          Link-local (DHCP failed)           AWS: metadata (169.254.169.254)
Broadcast            255.255.255.255                     Everyone on LAN.
CIDR                 /16=65K, /24=256, /32=1            Prefix = network size.
Subnet mask          Network vs host bits                Local vs remote decision.
IPv4                 32-bit, 4.3B, NAT                  Still dominant.
IPv6                 128-bit, unlimited, no NAT          Slowly adopting.
IMDS                 169.254.169.254                     Metadata. Enforce v2.
```
