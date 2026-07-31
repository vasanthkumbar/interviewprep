# Centralized Network Inspection - Scenario-Based Questions

---

## Scenario 1: Design Inspection for 50-Account Org

### Question

> "You have 50 application VPCs connected via TGW. Security team mandates all east-west traffic must be inspected. PCI VPCs need stricter rules than non-PCI. Design the inspection architecture."

### Answer

```
Architecture:
├── 2 Inspection VPCs:
│   ├── inspection-prod (inspects prod + PCI east-west)
│   └── inspection-nonprod (inspects dev/staging)
│
├── TGW Route Tables:
│   ├── RT-Prod: 0.0.0.0/0 → inspection-prod VPC
│   ├── RT-PCI: 0.0.0.0/0 → inspection-prod VPC (same firewall, different rules)
│   ├── RT-NonProd: 0.0.0.0/0 → inspection-nonprod VPC
│   └── RT-Firewall-Prod: specific routes to each spoke (no loop)
│
├── Firewall Policies:
│   ├── Policy-Prod: domain allow-list + IPS + 5-tuple east-west rules
│   ├── Policy-PCI: deny-all default + explicit allow only PCI↔PCI flows
│   └── Policy-NonProd: alert-only (log but don't block in dev)
│
└── Key decision: same firewall VPC handles both prod and PCI
    (different rule groups applied based on source CIDR)
    OR: separate firewall VPC per compliance zone (more isolation, more cost)
```

**Recommendation:** Same inspection VPC with different rule groups. The firewall can match on source CIDR and apply PCI rules to PCI traffic, prod rules to prod traffic.

| Evaluates | Demonstrates |
|-----------|-------------|
| Segmentation design | Different policies per environment |
| Cost awareness | Shared firewall VPC (not one per spoke) |
| PCI knowledge | Deny-all default for regulated traffic |

---

## Scenario 2: Outbound Domain Filtering

### Question

> "Developers keep deploying apps that call random APIs on the internet. Last month one app was sending data to a suspicious endpoint in Eastern Europe. Implement egress control."

### Answer

```
Solution: Domain allow-list on Network Firewall (stateful rule group)

Step 1: Deploy (or reuse) inspection VPC in egress path
        All internet-bound traffic: Spoke → TGW → Firewall → NAT → Internet

Step 2: Create domain allow-list rule group:
        Allowed domains:
        ├── .amazonaws.com
        ├── .stripe.com
        ├── .github.com
        ├── .datadog.com
        ├── .npmjs.org
        └── (team-specific additions via Terraform variable)
        
        Default: DENY all other domains

Step 3: Exception process:
        ├── Team needs new domain → PR to Terraform repo
        ├── Security reviews → approves/denies
        ├── Merged → pipeline deploys updated rule group
        └── Takes effect in minutes (no firewall restart)

Step 4: Logging:
        ├── All DENY actions logged to S3 + CloudWatch
        ├── Alert on: high volume of denies from single VPC (indicates misconfigured app)
        └── Weekly report to security: "top blocked domains"
```

**The suspicious endpoint scenario:**
```
App calls suspicious-site.ru:
├── Traffic hits firewall
├── Domain not in allow-list
├── Firewall: DROP + ALERT
├── Alert fires to security team
├── App can't exfiltrate data
└── Prevented automatically (no human needed to notice)
```

| Evaluates | Demonstrates |
|-----------|-------------|
| Practical prevention | Domain allow-list, not just monitoring |
| Process design | Exception workflow via PR/review |
| Detection + response | Logging + alerting for denied traffic |

---

## Scenario 3: Firewall Causing Latency Issues

### Question

> "After deploying centralized inspection, a real-time trading application reports 3ms added latency on every API call between VPCs. Trading team says this is unacceptable. How do you solve it without removing inspection?"

### Answer

```
Options (from least to most effort):

Option 1: Bypass inspection for specific flows
├── Create static route in TGW: Trading-A CIDR → Trading-B attachment directly
├── This bypasses the firewall for ONLY this specific pair
├── All other traffic still inspected
├── Trade-off: these two VPCs unmonitored between each other
└── Mitigate: VPC security groups + Flow Logs for this pair

Option 2: VPC Sharing (eliminate TGW hop entirely)
├── Put Trading-A and Trading-B in shared VPC
├── Same VPC = local routing, no TGW, no firewall hop
├── Latency: ~0ms added
├── Trade-off: shared network space (less isolation)
└── Acceptable if same team, same trust boundary

Option 3: Stateless-only rules for this traffic
├── Stateless is faster than stateful (no connection tracking)
├── Create stateless PASS rule: Trading-A ↔ Trading-B on specific ports
├── Traffic passes without stateful inspection (~0.5ms vs ~3ms)
└── Less deep inspection but much faster

Recommendation: Option 1 or 3 depending on compliance requirements.
If trading is PCI-scoped: can't bypass (use Option 3 stateless-only).
If not regulated: Option 1 is simplest.
```

| Evaluates | Demonstrates |
|-----------|-------------|
| Not dogmatic | Inspection isn't all-or-nothing |
| Practical trade-offs | Speed vs security, knows when to compromise |
| Technical depth | Knows stateless is faster than stateful |

---

## Scenario 4: Network Firewall Rule Causing Production Outage

### Question

> "A new firewall rule was deployed to block cryptocurrency mining traffic. Within minutes, the payments app stops working. Investigation shows the new Suricata rule is matching legitimate payment traffic as 'crypto mining.' How do you handle immediate fix and prevention?"

### Answer

**Immediate (5 minutes):**
```
Option A: Remove the rule
├── aws network-firewall update-rule-group → remove the offending rule
├── Takes effect in seconds (no restart)
└── Payments resumes immediately

Option B: Change rule from DROP to ALERT
├── Traffic passes but logs continue
├── Gives time to fix the rule without impact
└── Use this if you can't identify which rule quickly

Choose B if unsure which rule. Choose A if you know exactly which one.
```

**Root cause:**
```
The Suricata rule was too broad:
  drop tcp any any -> any any (content:"coin"; sid:9999;)

This matched "coinbase" in payment metadata (legitimate payment processor).
Should have been:
  drop tcp any any -> any any (content:"stratum+tcp"; sid:9999;)
  (specific mining pool protocol, won't match payment traffic)
```

**Prevention:**
```
1. Test rules in ALERT mode first (never deploy DROP directly)
   ├── Deploy as ALERT for 7 days
   ├── Analyze: what's matching?
   ├── If false positives: refine rule
   └── Only then switch to DROP

2. Staged rollout
   ├── Deploy to nonprod firewall first
   ├── Wait 24 hours
   ├── Deploy to prod firewall
   └── Monitor for 1 hour before moving on

3. Canary VPC
   ├── Route one non-critical VPC through new rules first
   ├── If breaks: only one VPC affected
   └── After 24h stable: apply to all

4. Automated rollback
   ├── CloudWatch alarm: traffic drop > 50% through firewall
   ├── Auto-triggers: revert to previous rule group version
   └── Notify security team
```

| Evaluates | Demonstrates |
|-----------|-------------|
| Incident response speed | Immediate fix in 5 min |
| Root cause depth | Overly broad regex matching |
| Prevention mindset | Alert-first, staged rollout, canary pattern |

---

## Scenario 5: Choosing Between AWS Network Firewall and Third-Party

### Question

> "Your security team currently uses Palo Alto firewalls on-premises. They want the same in AWS. Your team prefers AWS-native. Make the recommendation."

### Answer

```
Comparison:

| Factor | AWS Network Firewall | Palo Alto on EC2 |
|--------|---------------------|------------------|
| Cost | ~$1,200/month (3AZ + 5TB) | ~$4,000/month (EC2 + license) |
| Management | Fully managed (no patching) | You manage EC2, OS, patches |
| HA | Built-in multi-AZ | You build HA (2 instances + failover) |
| Scaling | Auto-scales with traffic | You scale manually (upgrade instance) |
| Rules | Suricata-compatible | Palo Alto proprietary format |
| Existing rules | Must convert/rewrite | Can reuse on-prem rule sets |
| Features | Domain filtering, IPS, 5-tuple | More features (app-ID, user-ID, threat intel) |
| Integration | Native CloudWatch, S3 | Panorama (separate management) |
| Expertise needed | AWS networking | Palo Alto + AWS networking |
```

**My recommendation:**
```
Use AWS Network Firewall UNLESS:
├── You have 500+ existing Palo Alto rules that can't be rewritten (migration cost too high)
├── You need Palo Alto-specific features (App-ID, User-ID, advanced threat intel)
├── Security team refuses to learn new tooling (organizational constraint)
└── Vendor contract requires Palo Alto (commercial obligation)

For most greenfield deployments:
├── AWS NF is cheaper, simpler, managed
├── Suricata rules are open-source (large community, free rule sets)
├── No licensing headaches
└── Native AWS integration (CloudWatch, S3, TGW routing)

Hybrid approach (if team insists):
├── AWS NF for basic east-west inspection (5-tuple, domain filtering)
├── Palo Alto as GWLB appliance for advanced north-south (internet egress)
└── Each does what it's best at
```

| Evaluates | Demonstrates |
|-----------|-------------|
| Vendor-neutral thinking | Not dogmatic about AWS-native |
| Cost analysis | Quantified difference |
| Practical compromise | Hybrid approach if team won't budge |
| Decision framework | Clear criteria for when each is appropriate |
