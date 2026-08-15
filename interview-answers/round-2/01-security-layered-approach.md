# How Do You Secure a Cloud Platform? (Layered Approach)

## 5-Minute Ready Answer

**Opening:**

> "I design security in layers - each layer assumes the one above it has failed. Let me walk through how I secure an enterprise platform, outside-in."

---

### Layer 1: Organization Boundary

> "SCPs enforce what's structurally impossible. Can't create resources in unapproved regions. Can't disable CloudTrail or GuardDuty. Can't make S3 buckets public. Can't launch unencrypted volumes. These aren't guidelines - they're hard enforcement. Even an account administrator can't override them. The management account is locked down: billing only, MFA on root, no workloads."

---

### Layer 2: Network

> "Every workload VPC is fully private - no internet gateway, no public subnets. If you need internet, you go through our centralized egress with Network Firewall doing domain allow-listing. Cross-VPC traffic goes through TGW with route table segmentation - PCI VPCs have no route to non-PCI. If the route doesn't exist, you can't reach it regardless of what your security group says. All traffic logged via VPC Flow Logs. VPC endpoints for AWS services so nothing goes through NAT unnecessarily."

---

### Layer 3: Network Controls (SGs + NACLs)

> "Security groups are the primary control at instance level - stateful, reference-based. App-SG allows only from ALB-SG, DB-SG allows only from App-SG. Each tier only reaches the next. NACLs as additional layer on PCI subnets - stateless explicit deny for non-PCI CIDRs. Defense in depth: even if firewall rule is wrong, SG blocks. Even if SG is wrong, NACL blocks. Three independent controls must ALL fail for unauthorized traffic to flow."

---

### Layer 4: Identity

> "Zero long-lived credentials anywhere. Humans use SSO with MFA. Services use IAM roles with temporary credentials. Pods get individual roles via IRSA - not the node role. Permission boundaries ensure teams can't exceed the ceiling we've set. If I grep our entire codebase for AWS keys, I find zero. Secrets live in Secrets Manager with auto-rotation every 30 days."

---

### Layer 5: Data

> "Everything encrypted. At rest: SCP enforces - can't create unencrypted EBS, RDS, or S3. In transit: TLS everywhere, mTLS between services via Istio. Customer-managed KMS keys for anything that crosses accounts. Data classified by sensitivity - PCI data gets isolated accounts, separate TGW route tables, and audit logging on every access."

---

### Layer 6: Application

> "WAF on CloudFront catches attacks at the edge before they reach our VPC. Rate limiting, bot detection, SQLi/XSS rules. The ALB is private - not internet-facing. Only CloudFront can reach it. Auth is token-based, short-lived, validated every request."

---

### Layer 7: Centralized Ingress

> "All inbound traffic enters through a centralized ingress point. CloudFront at the edge absorbs DDoS and runs WAF rules - attacks never reach our VPC. Behind it, a private ALB in an ingress VPC routes to backend services via TGW. No workload VPC is directly internet-facing. One entry point means: one WAF rule set, one Shield subscription, one place to audit all inbound. If it didn't come through our front door, it doesn't get in."

---

### Layer 8: Detection & Response

> "GuardDuty for threat detection. Config for continuous compliance. Access Analyzer for unintended external access. All feeding into Security Hub. Critical finding: auto-pages on-call. Non-compliant resource: auto-remediated by Lambda. We don't wait for quarterly audits - we detect within minutes, respond within minutes."

---

### Layer 9: Zero Trust (Underlying Principle)

> "Underlying all of this: Zero Trust. Never trust anything by default - not even internal traffic. Every request must be authenticated and authorized regardless of where it comes from.
>
> In practice: network doesn't grant trust (being inside the VPC doesn't mean you're allowed). Identity must be proven on every call (short-lived tokens, validated per request). Services authenticate to each other (mTLS - every pod proves its identity). Even if an attacker gets inside one VPC: they can't move laterally (firewall blocks), can't assume roles (no credentials on disk), can't reach other services (mTLS rejects unknown identity), can't exfiltrate data (endpoint policy blocks non-company buckets, egress firewall blocks unapproved domains). Every layer assumes breach. Every layer verifies independently."

---

### Closing Line

> "The principle across all layers: **prevent structurally where possible, detect continuously where prevention isn't absolute, respond automatically where we can.** Each layer assumes the one above has failed - that's defense in depth."

---

### Optional Addition (For PPA - AI Context)

> "Same principles applied to our AI platform: IAM for model access, guardrails for content filtering, budgets for cost control, audit logging for compliance. Security doesn't change because the workload is AI - the patterns are the same."

---

## Memory Aid

```
"ON-ID-AD" = Org, Network, Identity, Data, App, Detect

Full order:
Org → Network → Network Controls → Identity → Data → App → Ingress → Detect → Zero Trust
```

---

## Follow-Up: "Isn't Centralized a Single Point of Failure?"

> "Centralized doesn't mean single-point-of-failure. CloudFront is 400 edge locations - it IS distributed. NAT is multi-AZ and AWS-managed. Firewall is multi-AZ and auto-scales. For extreme HA: dual egress VPCs with auto-failover."

---

## Follow-Up: "What About Latency?"

> "Adds 2-3ms per centralized hop. For external API calls (50-200ms anyway): invisible. For east-west inspection: 2ms. 99% of services don't notice. The 1% that are latency-critical: I bypass inspection for that specific pair (documented exception, compensating controls like SGs and flow logs). The trade-off: 2ms latency buys me full visibility, domain filtering, IPS, and one place to audit all traffic. For enterprise: worth it every time."

---

## Follow-Up: "In Real World, Does ALL Traffic Go Through One Pipe?"

> "No. Centralize at TRUST BOUNDARIES only:
>
> - Outbound to internet: centralized (one exit, inspected, domain filtered)
> - S3/AWS services: via VPC endpoint directly (not through NAT - independent path)
> - On-prem: via DX directly (not through egress VPC)
> - Internal users from VPN: direct to app (no CloudFront)
> - East-west same domain: direct via TGW (no inspection - same trust boundary)
> - East-west CROSS boundary (PCI to non-PCI): through firewall
>
> Only traffic that crosses a trust boundary goes through centralized inspection. Traffic within same trust boundary: direct, fast, cheap."

---

## Follow-Up: "Explain Zero Trust Simply"

> "The old model was castle-and-moat: once you're inside the walls, you're trusted. Zero Trust says: there are no walls. Every room has its own lock. Every person proves who they are at every door.
>
> I implement it at every layer: network (inspect even internal traffic), identity (every call carries a verified token), service-to-service (mTLS - pods prove identity to each other), data (encrypt + log every access), and egress (even outbound is filtered - you can't call a domain that's not approved)."

---

## Framework Summary

```
PREVENT → DETECT → RESPOND at each layer:

Layer           Prevent              Detect                Respond
────            ───────              ──────                ───────
Org             SCPs                 Config rules          Auto-remediate
Network         No route exists      Flow Logs             Firewall block
Identity        Least privilege      Access Analyzer       Revoke
Data            Encryption (SCP)     Macie                 Alert
App             WAF                  GuardDuty             Shield
Pipeline        Scan (SAST/DAST)     Quality gate          Block deploy
AI              Guardrails           Token monitoring      Throttle
```
