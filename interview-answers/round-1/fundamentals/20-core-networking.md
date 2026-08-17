# Core Networking (DNS, DHCP, LDAP, ARP, NAT, VLAN, Subnet, Gateway)

## DNS (Domain Name System)

```
WHAT: translates domain names to IP addresses. Phone book of internet.
HOW: you type google.com → DNS resolves → 142.250.80.46

RESOLUTION FLOW:
Browser cache → OS cache → resolver (ISP/corporate) → root → .com → google.com authoritative → answer

RECORD TYPES:
├── A: domain → IPv4 (google.com → 142.250.80.46)
├── AAAA: domain → IPv6
├── CNAME: domain → another domain (alias: www → company.com)
├── MX: mail server
├── TXT: text (SPF, DKIM, ACM validation)
├── NS: nameserver (who's authoritative)
└── PTR: reverse (IP → domain)

AWS:
├── Route53: authoritative DNS + resolver
├── VPC DNS: AmazonProvidedDNS (CIDR+2)
├── Private Hosted Zone: internal (service.internal → 10.0.1.50)
├── Public Hosted Zone: internet-facing (company.com → ALB)
└── Route53 Resolver: hybrid DNS (VPC ↔ on-prem)
```

## DHCP (Dynamic Host Configuration Protocol)

```
WHAT: automatically assigns IP address + network config when device joins network.
WITHOUT: manually configure IP on every device.

FLOW:
├── Device joins → broadcasts DHCPDISCOVER
├── DHCP server → DHCPOFFER (here's an IP)
├── Device → DHCPREQUEST (I'll take it)
├── Server → DHCPACK (confirmed, lease for 24hrs)

PROVIDES: IP address, subnet mask, default gateway, DNS servers, lease time.

AWS:
├── VPC has DHCP options set (auto-configured)
├── EC2/pods get IP from subnet CIDR automatically
├── You don't run DHCP server. AWS handles it.
├── Custom: change DHCP options for custom DNS servers
└── Pods in EKS: VPC CNI assigns from subnet CIDR

ON-PREM:
├── DHCP server on router or AD domain controller
├── IP pool: range (10.0.1.100 - 10.0.1.200)
├── Servers: static IP. Workstations: dynamic.
└── Reservation: specific MAC always gets same IP.
```

## LDAP (Lightweight Directory Access Protocol)

```
WHAT: protocol to query user directory (database of users, groups, computers).
DIRECTORY: hierarchical, optimized for reads. Active Directory IS an LDAP directory.

HOW:
├── App connects to LDAP server (port 389, LDAPS 636)
├── Queries: "find user where sAMAccountName=vasanth"
├── Returns: name, email, groups, department
└── LDAP = protocol. Active Directory = implementation.

STRUCTURE (DN = Distinguished Name):
DC=company,DC=com → OU=Engineering → CN=Vasanth Kumar
DN: CN=Vasanth Kumar,OU=Engineering,DC=company,DC=com

LEGACY vs MODERN:
├── LEGACY: app → LDAP query to AD → verify password (app implements LDAP)
├── MODERN: app → redirect to IdP (Okta/Entra) → IdP talks to AD → OIDC/SAML token
└── Apps shouldn't call LDAP directly anymore. IdP abstracts it.
```

## ARP (Address Resolution Protocol)

```
WHAT: finds MAC address for a known IP (Layer 3 → Layer 2 mapping).
WHY: switch delivers frames by MAC. You know IP. Need MAC to send frame.

HOW:
├── Broadcast: "who has 10.0.1.1? Tell me your MAC!"
├── Gateway responds: "I'm 10.0.1.1, MAC is aa:bb:cc:dd:ee:ff"
├── Cached in ARP table (avoid re-asking)
└── LOCAL only. Doesn't cross routers.

WITHOUT ARP: can't build Layer 2 frame → packet never leaves machine.

HOP-BY-HOP:
├── IP stays SAME end-to-end (global address)
├── MAC changes EVERY hop (local delivery to next device)
├── Each router: strips old MAC, ARPs for next hop MAC, builds new frame
├── Your machine: only ARPs for gateway. Done.
├── Each router along path: ARPs for ITS next hop independently.
└── 100 hops = 100 independent ARP lookups (each router handles its own)

AWS: handled transparently. You never deal with ARP in VPC.
ON-PREM: real, visible. Can cause issues (ARP storms, spoofing, stale cache).
```

## NAT (Network Address Translation)

```
WHAT: translates private IP to public IP (and back).
WHY: pods have private IPs. Internet doesn't route private. NAT bridges this.

FLOW:
├── Pod sends: src 10.0.1.50 → dst 52.32.178.45
├── NAT replaces: src → 54.200.100.5 (public Elastic IP)
├── Response comes to 54.200.100.5 → NAT translates back to 10.0.1.50
└── Pod receives response. Transparent.

AWS:
├── NAT Gateway: managed, multi-AZ, $0.045/GB + $0.045/hr
├── One per AZ (HA)
├── Outbound only (private → internet). Not inbound.
├── VPC endpoints bypass NAT for AWS services (save cost)

TYPES:
├── SNAT (Source NAT): change source IP (outbound). NAT GW does this.
├── DNAT (Destination NAT): change dest IP (inbound). ALB/NLB does this.
└── PAT (Port Address Translation): many private IPs share ONE public IP. NAT GW does this.
```

## VLAN (Virtual LAN)

```
WHAT: logically divide ONE physical network into multiple isolated networks.
WHY: isolation without separate hardware. Engineering can't see Finance traffic.

HOW:
├── Switch ports assigned to VLANs (VLAN 10 = engineering, VLAN 20 = finance)
├── Traffic in VLAN 10 CANNOT reach VLAN 20 (Layer 2 isolation)
├── Cross-VLAN: must go through router (Layer 3)
├── VLAN tag (802.1Q): header identifying which VLAN
└── Trunk port: carries multiple VLANs between switches

AWS:
├── VPCs = cloud equivalent of VLANs
├── You don't configure VLANs in AWS (VPC handles isolation)
├── WHERE you see VLANs: Direct Connect VIFs
│   ├── Private VIF: VLAN 100
│   ├── Public VIF: VLAN 200
│   └── Transit VIF: VLAN 300
└── Each VIF = separate VLAN on shared DX fibre
```

## Subnet

```
WHAT: range of IP addresses within VPC. Divides network into segments.
WHY: organize, control routing, apply different rules per segment.

AWS:
├── VPC CIDR: 10.0.0.0/16 (65,536 IPs)
├── Subnets: 10.0.1.0/24 (256 IPs each)
├── Each subnet: one AZ, one route table, one NACL
├── Public: route to IGW (internet-reachable)
├── Private: route to NAT or no internet (not directly reachable)
└── Enterprise: workloads ALWAYS private. Only LBs in public (or not even that).
```

## Default Gateway

```
WHAT: IP where device sends traffic when destination is NOT on local subnet.
HOW: "52.32.178.45 not in my 10.0.1.0/24 → send to gateway 10.0.1.1 (router)"

AWS:
├── Every subnet: implicit VPC router (first IP +1: 10.0.1.1)
├── Pod/EC2 default gateway = this IP
├── VPC router checks route table → forwards
└── You manage ROUTE TABLE. AWS manages the router.
```

## Summary Table

```
TERM     WHAT                              LAYER    AWS EQUIVALENT
DNS      Name → IP                         7        Route53
DHCP     Auto-assign IP                    2/3      VPC auto-assigns
LDAP     Query user directory              7        AD / Entra ID
ARP      IP → MAC resolution              2        AWS handles transparently
NAT      Private → Public IP               3        NAT Gateway
VLAN     Logical network isolation          2        VPC / DX VIFs
Subnet   IP range segment                  3        VPC subnets
Gateway  Exit from local subnet            3        VPC router (implicit)
```
