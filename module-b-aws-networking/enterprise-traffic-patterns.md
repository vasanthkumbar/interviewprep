# Enterprise Traffic Flow Patterns - Production Security

---

## Pattern 1: Inbound from Internet (North-South In)

```
Customer → CloudFront (WAF + Shield + TLS at edge)
  → ALB (private, ingress VPC)
  → Network Firewall (inspection, optional for inbound)
  → TGW → App VPC (pod serves request)

Security: WAF blocks at edge, ALB never internet-facing directly, 
app VPC has no IGW, SG allows only from ALB.
```

## Pattern 2: Outbound to Internet (North-South Out)

```
Pod → TGW → Inspection VPC (Network Firewall: domain allow-list)
  → TGW → Egress VPC (NAT) → Internet

Security: only approved domains reachable, IPS checks for exfiltration,
centralized NAT for visibility, app VPC has no NAT/IGW.
```

## Pattern 3: East-West Between VPCs (Internal)

```
Pod-A → TGW (RT forces to inspection) → Network Firewall (5-tuple rules)
  → TGW (RT-Firewall routes to destination) → Pod-B

Security: deny-all default, explicit allow per service pair,
all east-west logged, SG on destination as defense-in-depth.
```

## Pattern 4: On-Prem to Cloud (Hybrid)

```
On-prem server → on-prem firewall → DX → DX Gateway → TGW
  → (optional: inspection VPC) → App VPC

Security: private path (DX, never internet), firewall both ends,
only BGP-advertised routes reachable, SG allows on-prem CIDRs only.
```

## Pattern 5: PCI Isolated Traffic (Compliance)

```
PCI Pod-A → TGW (RT-PCI: NO non-PCI routes) → Inspection VPC
  → TGW → PCI Pod-B

Security: 5 layers (account + TGW RT + firewall + SG + NACL),
no internet route, no cross-boundary routes, structurally impossible to breach.
```

## Pattern 6: Multi-Region Active-Active (Global)

```
User → Global Accelerator (anycast, < 30 sec failover)
  → nearest healthy region → ALB → pods → DynamoDB Global Table

Security: same WAF/SG/encryption both regions, instant failover,
data replicated < 1 sec between regions.
```

## Pattern 7: GWLB Third-Party Firewall Inspection

```
VPC-A → GWLB Endpoint → GENEVE tunnel → GWLB → Palo Alto VM fleet
  → inspect → return → GWLB Endpoint → VPC-B

Security: Palo Alto rules (reused from on-prem), auto-scaling fleet,
transparent (GENEVE preserves original packet), vendor-specific IPS/DPI.
Use when: must use third-party firewall (contract, existing rules, team expertise).
```

## Pattern 8: GWLB Centralized Ingress Inspection

```
Internet → ALB → GWLB Endpoint → GWLB → Palo Alto fleet (full IPS/IDS)
  → clean traffic → App VPC

Security: full deep packet inspection on inbound (beyond WAF rules),
IPS signatures, malware detection, behavioral analysis by Palo Alto.
```

## Pattern 9: GWLB + TGW Enterprise-Wide (All Traffic Through Palo Alto)

```
ALL directions (east-west, north-south, hybrid) route through:
Spoke → TGW → Security VPC (GWLB + Palo Alto fleet) → TGW → Destination

Same concept as Network Firewall pattern but with Palo Alto.
RT-Spoke: 0.0.0.0/0 → Security VPC. RT-Security: specific routes → destinations.
```

---

## GWLB vs Network Firewall

| Factor | AWS Network Firewall | GWLB + Palo Alto |
|--------|---------------------|-------------------|
| Managed by | AWS (no VMs) | You (EC2 fleet + licenses) |
| Rules | Suricata (open-source) | Vendor-specific (App-ID, User-ID) |
| Scaling | Automatic (AWS) | ASG (you manage) |
| Cost | ~$1,200/month (3 AZ + traffic) | ~$5,000+/month (EC2 + licenses) |
| Complexity | Low (one resource) | High (fleet, health checks, updates) |
| Use when | Greenfield, no existing rules | Must reuse on-prem Palo Alto rules |

---

## GWLB Key Concepts

```
GWLB Endpoint: in YOUR VPC (route table points to it, sends traffic to GWLB)
GWLB: in Security VPC (distributes across firewall VMs)
GENEVE: encapsulation preserving original packet (firewall sees real source/dest)
Flow stickiness: request + response go to SAME firewall VM
Auto-scale: ASG adds/removes Palo Alto VMs based on throughput
Health check: GWLB checks VMs alive, removes unhealthy
```

---

## Interview Lines (5 Per Pattern Area)

### Inbound/Outbound (North-South)

1. "CloudFront + WAF at edge absorbs attacks before reaching my VPC. ALB stays private. App never internet-facing directly."
2. "All outbound through centralized inspection with domain allow-listing. Can't call unapproved domains. If compromised, attacker can't phone home."
3. "Centralized egress VPC with NAT for all accounts. One exit point = full visibility + cost control. App VPCs have no IGW or NAT."
4. "Inbound: attack traffic never reaches my VPC (blocked at edge). Outbound: data can't leave to unapproved destinations (blocked at firewall)."
5. "Defense in depth for north-south: Shield (L3/4) → WAF (L7) → Network Firewall (IPS) → SG (L4) → pod. Four layers before traffic touches application."

### East-West (Internal)

1. "ALL east-west through Network Firewall. Deny-all default. Explicit allow per service-pair. Zero Trust internally."
2. "TGW route table forces all cross-VPC traffic through inspection. No bypass possible - route is the enforcement."
3. "Even internal traffic is untrusted. If VPC-A is compromised, firewall prevents lateral movement to VPC-B."
4. "East-west rules are 5-tuple: source VPC CIDR + dest VPC CIDR + port. Only the specific service pair on specific port is allowed."
5. "Every internal flow logged. Auditors get: firewall logs showing what was allowed/denied between every VPC pair."

### Hybrid (On-Prem ↔ Cloud)

1. "Direct Connect: private fiber, never internet. Regulatory compliance satisfied. VPN as always-on backup with BGP failover."
2. "On-prem traffic inspected at BOTH ends: on-prem firewall inspects exiting traffic, AWS Network Firewall inspects arriving traffic."
3. "Only BGP-advertised routes are reachable. Can't reach what isn't announced. Network team controls what's advertised."
4. "Hybrid DNS via Route53 Resolver: on-prem resolves AWS names (inbound endpoint), AWS resolves on-prem names (outbound + rules via RAM)."
5. "DX fails → BFD detects sub-second → BGP withdraws → VPN takes over automatically. No human intervention. Tested quarterly."

### PCI/Compliance Isolation

1. "PCI segmentation via TGW route tables: non-PCI routes DON'T EXIST in RT-PCI. Structurally unreachable, not just denied."
2. "Five layers: account boundary + TGW RT + Network Firewall + SG + NACL. All five must fail for breach."
3. "PCI VPCs have no internet route. PrivateLink for AWS services. No NAT. No IGW. Can't reach outside."
4. "Audit evidence: route table exports showing no cross-routes + firewall deny logs + flow logs + pen test results."
5. "PCI segmentation reduces audit scope: 500 servers → 20 in CDE scope. Saves months of audit effort."

### GWLB (Third-Party Firewalls)

1. "GWLB scales Palo Alto horizontally. GENEVE preserves original packet. Transparent insertion - firewall doesn't need to be inline natively."
2. "Use GWLB when: must reuse existing Palo Alto rules from on-prem. Vendor contract. Team only knows Palo Alto."
3. "Use Network Firewall when: greenfield, no existing rules to migrate, want AWS-managed simplicity."
4. "GWLB + ASG: 3 Palo Alto VMs at normal traffic. Scales to 10 during peak. Scales back down. Pay only for what you use."
5. "Flow stickiness ensures request and response hit same firewall VM. Stateful inspection works correctly across the session."

### Multi-Region

1. "Global Accelerator for sub-30-second failover. No DNS TTL delay. Same static IPs forever."
2. "Same security posture both regions: identical WAF rules, SGs, encryption, firewall policies. Not 'one is more secure than the other.'"
3. "DynamoDB Global Table for active-active writes. < 1 sec replication. Both regions serve traffic simultaneously."
4. "If one region dies: GA health check detects → traffic shifts → users barely notice. No human intervention."
5. "Data residency: geolocation routing ensures EU traffic → EU region. SCPs lock EU account to EU regions only. Structural enforcement."
