# Question: "How do you design for disaster recovery?"

**Also answers:**
- "Tell me about multi-region architecture"
- "How do you ensure business continuity?"
- "How do you test DR?"
- "What's your RPO/RTO and how do you achieve it?"

---

## QUICK RECAP

```
├── Inherited: single region, no DR, revenue-critical PCI system
├── Designed: warm standby eu-west-2 (20% of primary cost)
├── Aurora Global (sub-second), EKS standby, EC2 AMIs replicated, MQ mirrored, GG via Commvault
├── Terraform: same code, different tfvars (no drift between regions)
├── Route53 failover: automatic detection, 60s TTL
├── Tested quarterly: actual failover, measured, documented
├── Result: RPO<5min, RTO<15min, 20% cost, leadership confident
└── Principle: "untested DR is just a document. I test it quarterly with numbers."
```

---

## 5-MINUTE ANSWER

> "When I joined, we had one region. Everything in eu-west-1. No DR. Revenue-critical PCI system - single region with no recovery. I raised this to the Director: unacceptable risk. Got approval to design DR.
>
> **Decision: warm standby, not active-active.** Active-active doubles cost and introduces data consistency complexity. Our targets: RPO under 5 minutes, RTO under 15 minutes. Warm standby achieves this at 20% of primary cost. Business accepted.
>
> **Each layer:**
>
> **Database: Aurora Global.** Primary in eu-west-1, secondary in eu-west-2. Storage-level replication, lag under 1 second. Failover: promote secondary in under a minute. App connection via Route53 CNAME - apps don't know which region is primary.
>
> **GoldenGate (Oracle on EC2):** FSX backed up daily via Commvault to eu-west-2. Trail files, configs, checkpoints replicated. DR: restore FSX, Terraform provisions hubs, GoldenGate resumes from checkpoint. RTO for replication layer: under 2 hours. Tested.
>
> **EKS:** DR cluster running minimum - 2 nodes, core pods, health checks passing. Not serving traffic. On failover: HPA scales to production capacity, Karpenter provisions nodes. 3-5 minutes to full capacity. Service UP immediately, full performance within minutes.
>
> **EC2:** AMIs replicated cross-region automatically. Launch templates in DR reference replicated AMIs. ASG desired count: 0 in normal state (no cost). Failover: set desired to production level. Instances launch from pre-baked AMIs in 3-4 minutes.
>
> **MQ:** Standby broker with mirrored configuration - queue definitions, channels, auth records synced. Accept up to 5 minutes message loss for async workloads. Critical transactions go through Aurora (sub-second RPO). Different RPO per component based on business impact.
>
> **Networking:** TGW mirrored in eu-west-2, same route table structure. DX Gateway attached to both regional TGWs. Route53 private hosted zones associated with DR VPCs. On-prem reaches DR over same DX connections (different BGP advertisements activated).
>
> **Route53 failover:** Health check on primary ALB every 30 seconds. 3 failures = unhealthy. Failover record returns DR ALB IP. TTL 60 seconds. Users routed to DR within 2-3 minutes of detection.
>
> **Terraform: same code, both regions.** Same modules, different tfvars. `terraform apply -var-file=eu-west-2.tfvars`. Any change to primary applies to DR. They never drift - same code.
>
> **Failover runbook:** Route53 detects failure → alert fires → human validates (not false positive?) → promote Aurora (1 min) → scale EKS + EC2 (3-5 min) → activate MQ standby (2 min) → validate end-to-end → confirm. Total: under 15 minutes.
>
> **Quarterly testing.** Every quarter: actual failover. Promote DB. Scale compute. Route traffic to DR. Measure RTO with stopwatch. Validate data integrity. Failback. Document. Fix anything slow. Present to Director.
>
> **Result.** From: zero DR. To: warm standby, RPO under 5 min, RTO under 15 min. Tested quarterly - not theoretical. Cost: 20% of primary. Leadership confident: if eu-west-1 goes down, business continues. The principle: untested DR is just a document. I test it and prove it works - quarterly, with numbers."

---

## STRUCTURE TO REMEMBER

```
1. PROBLEM: single region, no DR, PCI critical
2. DECISION: warm standby (not active-active). 20% cost. RPO<5, RTO<15.
3. AURORA: Global DB, sub-second replication, promote in 1 min
4. GOLDENGATE: Commvault to DR, restore FSX, resume checkpoint
5. EKS: minimal in DR, scales on failover (3-5 min)
6. EC2: AMIs replicated, ASG desired=0, scale up (3-4 min)
7. MQ: config mirrored, standby broker, 5-min message loss acceptable
8. NETWORKING: TGW mirrored, DX Gateway both regions, Route53 failover
9. TERRAFORM: same code, different tfvars, no drift
10. TESTING: quarterly actual failover, measured, documented
11. RESULT: RPO<5, RTO<15, tested, 20% cost, confident
```

---

## FOLLOW-UP Q&A

```
"Why warm standby not active-active?"
→ "Doubles cost, data consistency complexity. RPO/RTO targets met with warm 
   standby at 20% cost. Business decision: extra cost not justified."

"What about MQ message loss?"
→ "Async work only (notifications, reports) - retryable. Transactional data 
   goes through Aurora (sub-second RPO). Different RPO per component based 
   on business impact. Business agreed."

"How does failback work?"
→ "Reverse replication DR→primary to catch up. Validate primary. Switch back 
   during maintenance window. Not rushed - DR serving fine. Take days if needed."

"Quarterly test - what does it look like?"
→ "Sunday 2AM. Simulate failure. Execute runbook. Measure RTO. Validate data. 
   Failback. Document. Action items if exceeded target. Present to Director."

"Same Terraform code for both regions?"
→ "Same modules, different tfvars (region, AZs, CIDR). One change applies to 
   both. Drift impossible because it's the same codebase. DR stays current."
```
