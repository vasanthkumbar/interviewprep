# Firewalls

## Stateful vs Stateless

```
STATEFUL (remembers connections):
├── Tracks: "this outbound request → expect a response inbound"
├── Response automatically allowed (no separate rule needed)
├── AWS: Security Groups
└── Example: allow outbound HTTPS → response inbound auto-allowed

STATELESS (no memory):
├── Every packet evaluated independently
├── Must explicitly allow BOTH outbound AND inbound (including responses)
├── AWS: NACLs
└── Example: allow inbound HTTPS + must also allow outbound ephemeral ports
```

## Firewall Types

```
Packet filter: IP/port rules (L3/L4) - fast, basic
├── AWS: Security Groups, NACLs

Stateful inspection: connection tracking + rules (L3/L4) - more context
├── AWS: Security Groups

Next-generation (NGFW): deep packet inspection (L7) - slowest, most powerful
├── Domain filtering, IPS/IDS, application awareness
├── AWS: Network Firewall, or 3rd party (Palo Alto, Fortinet)
```

## Key Interview Points

1. "Security Groups = stateful (response auto-allowed). NACLs = stateless (must allow both directions)."
2. "Network Firewall = NGFW on AWS: domain filtering, IPS signatures, deep inspection."
3. "Defense in depth: SG (instance) + NACL (subnet) + Network Firewall (VPC) = three independent layers."
