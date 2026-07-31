# Topic 15: Centralized Network Inspection - AWS Network Firewall

## Table of Contents
- [What It Is](#what-it-is)
- [Components](#components)
- [Stateless vs Stateful Rules](#stateless-vs-stateful-rules)
- [Rule Group Types](#rule-group-types)
- [Deployment Architecture](#deployment-architecture-with-tgw)
- [The Two Route Tables](#the-two-route-tables-why-no-loop)
- [Inspection Models](#inspection-models)
- [Firewall Policy Structure](#firewall-policy-structure)
- [Logging](#logging)
- [Cost](#cost)
- [Architecture Decisions](#architecture-decisions)
- [Interview Talking Points](#interview-ready-talking-points)
- [References](#references)

---

## What It Is

AWS Network Firewall is a managed stateful/stateless firewall. You deploy it in a dedicated VPC and use TGW route tables to force all traffic through it before reaching any destination.

```
Without: VPC-A hacked → hacker moves to VPC-B → VPC-C → database (nobody saw it)
With:    VPC-A hacked → traffic must pass firewall → "suspicious pattern" → BLOCKED
```

---

## Components

```
1. FIREWALL (the resource)
   └── Deployed in inspection VPC, ENIs in firewall subnets

2. FIREWALL POLICY (what to do)
   ├── Stateless rules (fast, per-packet)
   ├── Stateful rules (connection-aware, deep inspection)
   └── Order: stateless first → pass to stateful

3. RULE GROUPS (actual rules)
   ├── Stateless (IP/port match, fast pass/drop)
   └── Stateful (Suricata-compatible, domain filtering, IPS)
```

---

## Stateless vs Stateful Rules

```
STATELESS (per-packet, no memory):
├── Every packet evaluated independently
├── Actions: pass, drop, forward-to-stateful
├── Use: quick allow/deny by IP and port
└── Example: "Drop all from 192.168.1.0/24"

STATEFUL (connection-aware, deep):
├── Tracks connection state (request + response linked)
├── Inspects application layer
├── Actions: pass, drop, alert
├── Use: domain filtering, IPS, protocol validation
└── Example: "Allow HTTPS only to *.stripe.com"
```

**Flow:**
```
Packet → Stateless (fast filter) → FORWARD → Stateful (deep inspect) → PASS/DROP
```

---

## Rule Group Types

### Domain List (Egress Control)
```
Allow only:
├── .amazonaws.com (AWS services)
├── .stripe.com (payments)
├── .datadog.com (monitoring)
└── Everything else: BLOCKED

Prevents: data exfiltration, malware C2 callbacks, unapproved APIs
```

### Suricata IPS Rules
```
alert http any any -> any any (msg:"SQL Injection"; content:"UNION SELECT"; sid:1000001;)
drop tcp any any -> any 4444 (msg:"Known C2 port"; sid:1000002;)
```

### 5-Tuple Rules (IP/Port/Protocol)
```
pass tcp 10.1.0.0/20 any -> 10.1.48.0/20 443   (Payments → Shared on 443)
drop tcp 10.1.0.0/20 any -> 10.2.0.0/20 any    (Payments → Dev blocked)
```

---

## Deployment Architecture (With TGW)

### Inspection VPC Layout
```
Inspection VPC:
├── Firewall subnets (3 AZs): /28 each ← Network Firewall ENIs
├── TGW subnets (3 AZs): /28 each ← TGW attachment ENIs
└── Route tables:
    ├── TGW subnet RT: 0.0.0.0/0 → Firewall endpoint
    └── Firewall subnet RT: 0.0.0.0/0 → TGW
```

### Traffic Flow (Step by Step)
```
Payments (10.1.0.0/20) → Analytics (10.1.32.0/20):

1. Payments VPC RT: 10.0.0.0/8 → TGW          (enters TGW)
2. TGW RT-Prod: 0.0.0.0/0 → Inspection VPC    (sent to firewall)
3. TGW subnet RT: 0.0.0.0/0 → Firewall ENI    (hits firewall)
4. Firewall inspects → ALLOW                    (rule passes it)
5. Firewall subnet RT: 10.1.32.0/20 → TGW     (back to TGW)
6. TGW RT-Firewall: 10.1.32.0/20 → Analytics  (delivered)

Path: Spoke → TGW → Inspection VPC → Firewall → TGW → Destination
```

---

## The Two Route Tables (Why No Loop)

```
RT-Prod (spokes use):
└── 0.0.0.0/0 → Inspection VPC     "send ALL to firewall"

RT-Firewall (inspection VPC uses):
├── 10.1.0.0/20 → Payments
├── 10.1.16.0/20 → Fraud
├── 10.1.32.0/20 → Analytics
└── 0.0.0.0/0 → NAT/Egress         "after inspecting, send DIRECTLY"

No loop because:
├── Spokes → firewall (via RT-Prod)
├── Firewall → destination directly (via RT-Firewall)
└── Different RTs = different routing = no loop
```

---

## Inspection Models

| Model | What's Inspected | When |
|-------|-----------------|------|
| East-West only | VPC ↔ VPC traffic | Prevent lateral movement |
| North-South only | Internet traffic | Control outbound (domain filtering) |
| All traffic | Both | Regulated environments (PCI, financial) |

---

## Firewall Policy Structure

```
Policy:
├── Stateless default: forward_to_sfe (everything to stateful)
├── Stateless RGs: drop known-bad IPs, pass established connections
├── Stateful RGs:
│   ├── Domain allow-list (egress)
│   ├── IPS signatures (malware)
│   ├── 5-tuple east-west rules
│   └── Geo-blocking (sanctioned countries)
└── Stateful default: drop_all (deny unless allowed)
```

---

## Logging

```
Destinations: CloudWatch (real-time), S3 (compliance), Kinesis (SIEM)

Log types:
├── ALERT: rule triggered (traffic may pass but logged)
├── FLOW: connection metadata (src, dst, port, bytes, action)
└── TLS: handshake details (SNI, certificates)
```

---

## Cost

```
├── Firewall endpoint: $0.395/hr per AZ (~$288/month/AZ)
├── Traffic processed: $0.065/GB
├── 3 AZs + 5TB/month = ~$1,189/month
└── Cheaper than Palo Alto on EC2 + license ($3K-5K/month)
```

---

## Architecture Decisions

| Decision | Guidance |
|----------|----------|
| What to inspect | Start cross-boundary. All traffic = expensive. |
| AWS NF vs 3rd party | AWS NF for most. 3rd party if existing rule library. |
| Deployment | Per-environment (prod + nonprod separate) |
| Default action | Deny-all for PCI/regulated. Allow-all + deny for general. |
| Logging | S3 (compliance) + CloudWatch (alerts) + SIEM (correlation) |

---

## Interview-Ready Talking Points

1. "Dedicated inspection VPC with Network Firewall. TGW route tables force all spoke traffic through it. Separate RTs prevent loops."

2. "Stateless for quick IP/port filtering. Stateful for deep inspection: domain lists, IPS signatures, protocol validation."

3. "Domain allow-listing prevents data exfiltration and C2 communication. Only approved external endpoints reachable."

4. "Per-environment inspection VPCs so dev rule changes can't break production."

5. "The two-RT pattern: spokes send everything to firewall, firewall sends directly to destinations."

6. "For financial services: deny-all default on stateful. Everything blocked unless explicitly allowed."

7. "Three logging destinations: S3 for 7-year compliance, CloudWatch for real-time alerts, forward to SIEM for event correlation."

---

## References

- [AWS Network Firewall Docs](https://docs.aws.amazon.com/network-firewall/latest/developerguide/what-is-aws-network-firewall.html)
- [Deployment Models (AWS Blog)](https://aws.amazon.com/blogs/networking-and-content-delivery/deployment-models-for-aws-network-firewall/)
- [Network Firewall + TGW](https://docs.aws.amazon.com/prescriptive-guidance/latest/inline-traffic-inspection-third-party-appliances/transit-gateway-architecture.html)
- [Suricata Rule Format](https://suricata.readthedocs.io/en/latest/rules/intro.html)
- [Pricing](https://aws.amazon.com/network-firewall/pricing/)
