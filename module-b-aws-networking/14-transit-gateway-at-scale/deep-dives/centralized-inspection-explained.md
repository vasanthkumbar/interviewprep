# Centralized Inspection - Simple Explanation

## The Concept

All traffic between VPCs or to internet passes through ONE firewall before reaching its destination.

## Traffic Types

```
North-South: entering/leaving your network (internet, external)
East-West:   moving between VPCs (internal, lateral)
```

## Without Inspection

```
VPC-A → TGW → VPC-B (direct, nobody looked at the traffic)
If A is hacked: malware spreads to B freely.
```

## With Inspection

```
VPC-A → TGW → Firewall VPC (checks traffic) → TGW → VPC-B
Firewall: "Is this malware? Bad IP? Unauthorized port? Data exfiltration?"
├── Normal? ALLOW through.
└── Suspicious? DROP + alert.
```

## How Route Tables Make It Work

```
Spoke RT (used by app VPCs):
└── 0.0.0.0/0 → Firewall VPC   ← everything goes to firewall first

Firewall RT (used by firewall VPC):
├── 10.1.0.0/20 → VPC-A        ← firewall knows how to forward to each VPC
├── 10.1.16.0/20 → VPC-B
└── 0.0.0.0/0 → NAT/Internet

SEPARATE RTs prevent loops:
├── If firewall used spoke RT: it would send traffic back to itself (loop!)
└── Firewall needs its own RT with direct routes to destinations
```

## What the Firewall Checks

```
├── Known-bad IPs and domains
├── Unauthorized ports/protocols (port 4444 = suspicious)
├── Malware signatures in packets
├── Data exfiltration patterns (large upload to unknown destination)
└── Policy violations (vendor accessing wrong system)
```

## Why Centralized (One Firewall, Not 50)

```
50 separate firewalls: 50 rule sets to manage, expensive, inconsistent
1 centralized firewall: one rule set, one audit point, consistent policy
```

## The Building Security Guard Analogy

```
Building = your network
Hallways = TGW
Security checkpoint = Firewall VPC
Guard = AWS Network Firewall

Everyone walking between rooms passes the guard.
Guard checks badge, destination, what they're carrying.
"OK go" (ALLOW) or "No entry" (DROP)
```
