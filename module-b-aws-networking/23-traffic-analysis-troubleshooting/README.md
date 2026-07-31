# Topic 23: Traffic Analysis & Troubleshooting

## Table of Contents
- [VPC Flow Logs](#vpc-flow-logs)
- [Traffic Mirroring](#traffic-mirroring)
- [Reachability Analyzer](#reachability-analyzer)
- [Network Access Analyzer](#network-access-analyzer)
- [Troubleshooting Methodology](#troubleshooting-methodology)
- [Interview Talking Points](#interview-ready-talking-points)

---

## VPC Flow Logs

Captures metadata about IP traffic going to/from network interfaces.

```
What it captures (per flow):
├── Source IP, Destination IP
├── Source Port, Destination Port
├── Protocol (TCP/UDP/ICMP)
├── Packets count, Bytes count
├── Start time, End time
├── Action: ACCEPT or REJECT
└── (v5+): VPC ID, subnet ID, instance ID, TCP flags, traffic path

What it does NOT capture:
├── Packet content/payload (use Traffic Mirroring for that)
├── DNS queries to AmazonProvidedDNS
├── DHCP traffic
├── Metadata to 169.254.169.254
└── Traffic to/from .2 DNS address
```

### Flow Log Levels

```
VPC level:      captures ALL traffic in the VPC
Subnet level:   captures traffic for that subnet
ENI level:      captures traffic for specific interface

For troubleshooting: start at VPC level, narrow to subnet/ENI
For compliance:      VPC level always (capture everything)
For cost optimization: subnet or ENI level (less data = cheaper)
```

### Destinations

```
├── CloudWatch Logs: real-time queries, Insights, but expensive at scale
├── S3: cheap long-term storage, query with Athena
└── Kinesis Data Firehose: stream to third-party (Splunk, Datadog)

Enterprise pattern:
├── All VPCs → S3 (compliance, cheap, Athena queryable)
├── Security-critical → also CloudWatch (real-time alerting)
└── Retention: S3 Glacier after 90 days, delete after 7 years (PCI)
```

### Common Troubleshooting with Flow Logs

```
"Why is traffic being dropped?"
Query: filter action = REJECT, group by source IP, dest port
→ Tells you: which IP is being blocked and on which port
→ Then check: Security Group or NACL causing the reject

"Is VPC-A traffic reaching VPC-B?"
Query: filter source = VPC-A CIDR, dest = VPC-B CIDR
→ If no records: traffic never leaving VPC-A (route table issue)
→ If REJECT: reaching VPC-B but SG/NACL blocking

"Data exfiltration detection?"
Query: filter dest NOT in internal CIDRs, sort by bytes DESC
→ Shows: which internal IPs sending most data externally
→ Alert: if > threshold to unknown IPs
```

---

## Traffic Mirroring

Copies actual packets (not just metadata) to an inspection tool.

```
Flow Logs: "10.1.0.5 talked to 10.2.0.10 on port 443, 5000 bytes"
Traffic Mirroring: <actual packet content including payload>

Use cases:
├── Deep packet inspection (IDS/IPS appliance)
├── Forensic analysis (capture traffic during incident)
├── Compliance (record all traffic content)
└── Threat detection (analyze payloads for malware)

How it works:
├── Mirror source: ENI of the instance you want to monitor
├── Mirror target: NLB or ENI of your inspection tool (Suricata, Zeek)
├── Mirror filter: what traffic to capture (can filter by port, protocol)
└── Captured traffic → sent to your tool for analysis
```

---

## Reachability Analyzer

"Can A reach B?" - answers WITHOUT sending actual traffic.

```
What it does:
├── Analyzes route tables, security groups, NACLs, VPC peering, TGW
├── Tells you: "YES path exists" or "NO, blocked at step X"
├── Shows the full path: source → route table → TGW → route table → SG → dest
└── Identifies the EXACT component blocking (which SG rule, which NACL, which missing route)

Use cases:
├── "Lambda can't reach RDS" → run analyzer → "blocked by SG rule 4"
├── Validating TGW routes without sending test traffic
├── Pre-deployment verification: "will this new VPC be reachable?"
└── Troubleshooting cross-account connectivity

Limitations:
├── Doesn't check application-level issues (DNS, TLS, app bugs)
├── Doesn't work across TGW peering (cross-region)
└── Analysis takes 1-3 minutes per path
```

---

## Network Access Analyzer

"What CAN be reached?" - finds unintended access paths.

```
What it does:
├── Scans your VPC configuration
├── Finds: "these resources are reachable from the internet"
├── Finds: "these resources can reach external IPs"
├── Generates findings: unintended access paths
└── Like IAM Access Analyzer but for NETWORK paths

Use cases:
├── "Do any instances have internet access they shouldn't?"
├── "Which security groups allow 0.0.0.0/0?"
├── Pre-audit scan: find all internet-facing resources
└── Compliance: verify no unintended external connectivity
```

---

## Troubleshooting Methodology

```
"App in VPC-A can't reach database in VPC-B via TGW"

Step 1: Reachability Analyzer
  → Run: source ENI (app) → destination ENI (DB)
  → If "not reachable": shows exactly where blocked
  → Jump to that component

Step 2: If Analyzer says "reachable" but still failing:
  → It's not a network path issue. Check:
  ├── DNS resolution (is hostname resolving correctly?)
  ├── Application port (is DB listening on expected port?)
  ├── TLS/authentication (cert issues?)
  └── Application-level timeout

Step 3: Flow Logs (confirm traffic is flowing)
  → Check source VPC: is traffic leaving? (action=ACCEPT outbound)
  → Check dest VPC: is traffic arriving? (any records at all?)
  → If not arriving: routing issue (TGW RT, VPC RT)
  → If REJECT at dest: SG or NACL

Step 4: If cross-account/TGW:
  ├── Check TGW association: is source VPC in correct RT?
  ├── Check TGW propagation: is dest CIDR in source's RT?
  ├── Check return path: is source CIDR in dest's RT?
  └── Check VPC route tables: both sides have TGW route?

Order: Reachability Analyzer → Flow Logs → TGW RTs → VPC RTs → SGs → NACLs → DNS → App
```

---

## Architecture Decisions

| Decision | Guidance |
|----------|----------|
| Flow Logs destination | S3 for compliance (cheap), CloudWatch for real-time alerts |
| Flow Logs level | VPC level for compliance. ENI for targeted troubleshooting. |
| Traffic Mirroring | Only for forensics/IDS. Not always-on (expensive bandwidth). |
| Reachability Analyzer | First tool for connectivity issues. Fast, no traffic needed. |
| Network Access Analyzer | Run monthly as audit (find unintended paths). |

---

## Interview-Ready Talking Points

1. "Flow Logs for metadata (who talked to whom). Traffic Mirroring for content (what was said). Different use cases."

2. "Reachability Analyzer first for connectivity issues - tells you exactly which component is blocking without sending traffic."

3. "Flow Logs to S3 + Athena for compliance queries. VPC-level capture, Glacier after 90 days, 7 years for PCI."

4. "Troubleshooting order: Reachability Analyzer → Flow Logs → TGW route tables → VPC route tables → Security Groups → NACLs → DNS."

5. "Network Access Analyzer monthly as an audit: finds unintended internet exposure before an attacker does."

---

## References

- [VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html)
- [Traffic Mirroring](https://docs.aws.amazon.com/vpc/latest/mirroring/what-is-traffic-mirroring.html)
- [Reachability Analyzer](https://docs.aws.amazon.com/vpc/latest/reachability/what-is-reachability-analyzer.html)
- [Network Access Analyzer](https://docs.aws.amazon.com/vpc/latest/network-access-analyzer/what-is-network-access-analyzer.html)
