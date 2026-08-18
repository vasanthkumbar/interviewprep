# Question: "Tell me about architecture you designed end-to-end"

**Also answers:**
- "Complex project you led"
- "Cloud migration experience"
- "Greenfield AWS build"
- "What are you most proud of?"
( 1 - This AWS build , 2 - Identified and eliminated so many single point of failures as in GG hub and Secondary Region.) 
---

## QUICK RECAP
```
├── Greenfield AWS + first critical app migration (12-month deadline)
├── 4 workstreams: infra, networking, DB, DevOps. You led all 4.
├── many challenges: PCI fight, RDS→EC2 pivot, cutover abort 2AM
├── Result: on time, PCI passed, 99.99% uptime, enterprise standard
└── Key: TAD, Control Tower, TGW, PCI separation, pragmatism, repeatable
```

✅ Landing Zone (Control Tower, OUs, SCPs, account vending/AFT, Terraform)

✅ Networking (TGW, route table segmentation, IPAM, shared VPCs via RAM,
              north-south inspection, east-west inspection, centralised egress,
              DX dual connections, DX Gateway, BGP, hybrid DNS, VPC endpoints)
              
✅ Compute (EKS: cluster, node groups, IRSA, service accounts, namespaces, add-ons
           EC2: launch templates, ASG
           ECS Fargate: task def, task roles, execution roles)
           
✅ DevOps (Jenkins on EKS, shared library, Groovy, pipeline stages,
          Bitbucket/GitHub, ECR, security scanning, deployment patterns)
          
✅ Database (Oracle on EC2, DataGuard standby, GoldenGate replication,
           DMS, RDS testing/failure, BYOL, KMS encryption, validation criteria)


---

## 10 CHALLENGES
```
1. PCI segregation fight → pushed back with data, won, audit passed
2. RDS failure → pragmatic pivot to EC2, Phase 2 documented
3. Cutover abort 2AM → DX bandwidth, batch backlog, added capacity
4. Account vending breaking others → IPAM, RAM org-wide, intake form
5. Asymmetric routing → appliance mode + route table fix
6. OOMKilled pods → Java heap/off-heap, MaxRAMPercentage=75
7. ImagePullBackOff → missing S3 endpoint, added to baseline
8. Shared library broke 40 pipelines → version tags (dev→canary→stable)
9. DX failover didn't work → BGP timer + BFD + TCP keepalive
10. Secret in build log → scrubbing + banned env dump + credential binding
```

---

## 5-MIN ANSWER (detailed answer)

> "Yeah, so the piece I'm most proud of - I led the full build of our organisation's AWS platform from scratch and migrated our core revenue application onto it. Greenfield to production.
>
> The context: we had a leadership change. New leadership reviewed what was coming up for renewal - multi-million in hardware, VMware licensing, Oracle licensing, data centre contracts. All due within 12 months. They made the call: we're not renewing, move to cloud. So overnight this became a time-bound, high-pressure programme. If we don't deliver, the business literally has no platform to run on.
>
> The migration was divided into multiple workstreams. I was leading four: infrastructure, networking, database, and DevOps. I was the single point of contact for all architectural decisions across these streams, and working closely with the application, security, and testing teams to keep everything aligned.
>
> Let me walk you through how I approached the architecture and build.
>
> **Starting point:** we had nothing on AWS. No accounts, no networking, no connectivity. Greenfield. My first deliverable was the TAD - the Technical Architecture Document - covering the end-to-end target state. I spent the first 2 weeks in discovery: mapping application dependencies, understanding data flows, documenting what was on-prem - servers, databases, middleware, network paths, firewall rules, DNS entries. You can't design a target state without understanding the source state properly. I used a combination of interviews with the app team, network diagrams from the infrastructure team, and actual traffic analysis to build the dependency map.
>
> **Landing zone.** Once I understood what we were migrating, I designed the AWS foundation. Organizations with Control Tower, implemented in Terraform. The OU structure was driven by two things: compliance requirements and operational isolation. We're PCI in-scope, so I needed hard boundaries between PCI and non-PCI workloads. I set up: Security OU with log archive and security tooling accounts, Infrastructure OU with the network hub and shared services, then PCI OU, Workloads-Prod, Workloads-Non-Prod, and Sandbox. Each OU has specific SCPs - deny actions outside eu-west-1, deny public S3 bucket creation, enforce encryption on EBS and RDS at creation time, protect CloudTrail and Config from being disabled or deleted.
>
> For account provisioning, I built a Terraform-based account vending machine using 4 AWS repos. A team submits a request - account name, OU, purpose - and the automation provisions the account with full baseline: VPC created, TGW attachment configured, IAM roles deployed, Config rules enabled, CloudTrail flowing to central log archive. Ready to use in 30 minutes. This was critical because we had multiple programme teams queueing behind us for cloud access. I couldn't be the bottleneck for every new account.
>
> **Networking.** This was the most architecturally complex piece. I designed a hub-and-spoke model from a central network account. Transit Gateway as the hub, shared to all accounts via RAM. The VPCs themselves were also created in the central network account and shared to workload accounts using RAM - so teams get subnets to deploy into, but they don't own or manage the VPC. This gives me central control over routing, IP allocation, and security group boundaries. I used IPAM for address management - no conflicts, no manual tracking.
>
> The TGW route table design was the critical piece: four route tables - PCI, Non-PCI, Shared Services, and Egress. PCI route table only has routes to shared services and the egress VPC. It cannot route to non-PCI workloads. That's enforcement at the network layer - not a policy someone can ignore, it's physically unroutable.
>
> For traffic inspection, I designed two patterns. North-south: all traffic entering or leaving the environment goes through a centralised inspection VPC. Ingress traffic from the internet hits a public ALB in the inspection VPC, gets inspected by Network Firewall, then routes to the workload via TGW. Egress traffic from workloads routes through TGW to the same inspection VPC - Network Firewall does domain-based filtering against an allowlist, only approved domains pass through, then out via NAT gateways. No workload has a direct internet path.
>
> East-west: traffic between VPCs also routes through TGW. For PCI workloads, I configured inspection on east-west traffic too - any traffic leaving a PCI VPC passes through Network Firewall before reaching shared services. Non-PCI to non-PCI goes through TGW without inspection - the risk doesn't justify the latency and cost for internal non-sensitive traffic. That's a deliberate trade-off: inspect what matters, don't over-engineer what doesn't.
>
> Direct Connect for hybrid connectivity - two connections at separate locations for redundancy, DX Gateway attached to TGW, BGP for route advertisement. On-prem reaches AWS over DX, AWS reaches on-prem. I designed the AWS side, the network team handled physical cross-connects and on-prem router config. Hybrid DNS via Route53 Resolver: on-prem resolves AWS names, AWS resolves on-prem names. Without this working, nothing migrates.
>
> Hybrid DNS was the piece that tied it together. Route53 private hosted zones for AWS resources. Route53 Resolver with inbound endpoints - so on-prem DNS servers could forward queries for AWS domains and resolve them. Outbound endpoints - so workloads on AWS could resolve on-prem hostnames. I configured conditional forwarding rules: anything ending in .onprem.company.com forwards to the on-prem DNS servers via DX. Anything ending in .aws.company.com resolves in Route53. Without this, applications on either side can't find each other by name. This seems small but it's a blocker if missed.
>
> **Compute and container platform.** The app team decided to refactor into microservices rather than lift-and-shift. My job was building the platform they'd land on. I designed an EKS cluster in the workload account: managed node groups spread across 3 AZs for high availability, VPC CNI for pod networking so each pod gets a real VPC IP, IRSA so pods assume specific IAM roles rather than using the node's role. I defined the namespace strategy - one per service, with resource quotas so one team can't consume the entire cluster. I set up the AWS Load Balancer Controller for automatic ALB provisioning from Kubernetes ingress resources. External Secrets Operator to pull secrets from Secrets Manager into pods without baking them into images or configs.
>
> **CI/CD.** Jenkins running on EKS in the shared services account. I designed the pipeline architecture: source from Bitbucket, build and unit test, container image build, push to ECR, security scan with Trivy, deploy to dev, integration test, deploy to staging, performance test gate, manual approval, deploy to production. I defined the shared library - standardised Groovy functions that all teams call. This means every team's pipeline follows the same stages, same security gates, same deployment patterns. If I need to add a new security check, I add it to the shared library once and every pipeline inherits it.
>
> **Database.** I provisioned the target: Oracle on EC2 with EBS storage. Multi-AZ using DataGuard for standby. Encrypted with a customer-managed KMS key. Automated backups via snapshots. Security group locked to only allow connections from the application subnet on port 1521. I set up the GoldenGate replication from on-prem to AWS - initial load to get the bulk data across, then continuous change data capture to keep them in sync. The DBA handled the GoldenGate configuration, I designed the approach, specified the network path over DX, and defined the validation criteria: row counts per table hourly, checksum comparison daily, replication lag monitored in CloudWatch with alerting if it exceeds 30 seconds.
>
> **Observability.** I set this up BEFORE the application migrated - not after. CloudWatch for infrastructure metrics: CPU, memory, disk, network across all instances and pods. Dynatrace agents deployed on EKS for application performance monitoring - traces, service maps, error tracking. CloudWatch Logs centralised to the log archive account with 90-day retention. PagerDuty integrated: P1 alerts for error rate above 1% or latency above 500ms. Runbooks linked to every alert - when it fires, the on-call engineer has a documented procedure. I baselined the on-prem metrics before migration so we could compare: is AWS performing the same or better than what we left?
>
> At this point - around month 6 - we had: a governed landing zone, networking working end-to-end including DX and hybrid DNS, EKS platform ready, CI/CD pipelines running, database replicating, and monitoring in place. The foundation was complete. We started deploying application services and running tests."


---

## 3-MIN ANSWER

> "Architecture I'm most proud of - I led the full build of our AWS platform from scratch and migrated our core revenue application onto it. Greenfield to production.

> Context: leadership change, licence renewals due in 12 months - multi-million. New leadership said get to cloud. Time-bound, fail and business has no platform.

> Migration divided into multiple workstreams. I was leading four: infrastructure, networking, database, and DevOps. Single point of contact for all architectural decisions. Team of 3 engineers and a DBA. App team had their own lead - I provided platform, not code decisions. TAD was my primary deliverable.

> Three things made this complex.

> First - PCI. App team wanted co-mingled. I pushed back - audit scope expands tenfold. Took numbers to compliance architect. Kept separate. Passed PCI audit first time.

> Second - database. RDS plan failed testing (3 weeks). Pragmatic pivot: Oracle on EC2 BYOL. Same engine, zero app changes, exits data centre. Phase 2 Aurora documented.

> Third - cutover night 2AM. GoldenGate lag spiked (month-end batch backlog + DX bandwidth). Made the call: abort. Added dedicated DX. Second attempt: clean, zero data loss.

> Result: 12 months delivered. Licence avoided. Platform became enterprise standard. 99.99% uptime. Repeatable."

---

## FOLLOW-UP Q&A
```
"What would you do differently?" → Test with production-volume data including batch peaks
"Timeline risk?" → Weekly RAG to Director, escalated same day when cutover failed
"Why not delay?" → Licence deadline fixed, can't extend
"PCI push-back?" → Brought data (cost comparison), not just technical opinion
"Team structure?" → 3 engineers + DBA. I designed, they implemented. Critical PRs: I reviewed.
```

# Part 2: Challenges, Problems, Decisions, Outcome

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


## Landing Zone Challenges

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


### Challenge 1: PCI Segregation Fight

> "The app team wanted PCI and non-PCI workloads in the same VPC. Their argument was valid from their perspective - simpler networking, fewer hops between services, faster to 
build. Three of their microservices needed to communicate: one handled card data (PCI), two didn't. Putting them together was the path of least resistance.

> I pushed back. I said: if we co-mingle, every resource in that boundary becomes PCI in-scope. Not just the one service handling card data - all three. The nodes they run on, 
the developers who access them, the CI/CD pipeline that deploys them, the logs they generate. Audit scope expands tenfold. Annual compliance cost roughly doubles because every 
component needs PCI controls, evidence collection, quarterly scans.

> I didn't just override them. I put together a one-page comparison: cost of separate VPCs and TGW routing between them versus cost of expanded PCI audit scope over 3 years. 
Brought it to the compliance architect. The numbers were clear - separation was cheaper long-term. App team accepted once they saw it wasn't a technical preference, it was a 
business decision.

> Result: passed PCI-DSS audit first time. Auditor specifically noted clean segmentation. App team added one small latency hop via TGW between their services - sub-millisecond, 
no performance impact."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


### Challenge 2: Account Vending Machine Breaking Other Teams

> "We built the account vending automation and it worked perfectly for our team. Then three other programme teams started using it. Within a week, things broke. One team 
requested an account with a VPC CIDR that overlapped with an existing account - IPAM wasn't integrated yet, we were using a manual CIDR spreadsheet. Another team got an account 
but their TGW attachment failed silently because the RAM share hadn't propagated to their OU yet. Third team got an account but their developers couldn't log in because the SSO 
permission set wasn't mapped to their AD group.

> The problem wasn't the automation - it was that I'd built it for MY use case and assumed other teams would follow the same process. They didn't. They had different AD groups, 
different VPC size needs, different OU placements.

> I redesigned: integrated IPAM to replace the manual spreadsheet (no more CIDR conflicts), added a validation step that checks RAM share status before attempting TGW attachment 
(waits and retries), and added a prerequisite check for SSO group mapping before provisioning starts. Also added a simple intake form so teams fill in their requirements upfront 
rather than requesting blind.

> Result: zero failed provisions after the fix. 15 accounts provisioned by other teams in the following quarter without needing my involvement. The platform scaled without me 
being the bottleneck."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


## Networking Challenges

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


### Challenge 3: Asymmetric Routing After Adding Inspection VPC

> "Deployed the centralised inspection VPC with Network Firewall. All looked good in dev. Moved to production - certain traffic flows started dropping silently. No errors, just 
timeouts. Took us a day to figure out.

> The problem: asymmetric routing. Traffic from workload VPC went to the internet via inspection VPC (correct path: workload → TGW → inspection → firewall → NAT → internet). But 
return traffic was coming back to the NAT gateway and going directly to the workload VPC via TGW, bypassing the firewall on the way back. The firewall is stateful - it saw the 
outbound packet but never saw the return, so it dropped it as an untracked connection.

> Root cause: the TGW route table for the inspection VPC had a propagated route for the workload CIDR pointing back via TGW. Return traffic was taking this route instead of going
back through the firewall. I needed the appliance mode on the TGW attachment and I needed to ensure return traffic passes through the firewall by adjusting the route tables in 
the inspection VPC itself - the subnet with the firewall endpoint had a route to the workload CIDRs via TGW, but the NAT subnet needed to route BACK through the firewall, not 
directly to TGW.

> Fix: enabled appliance mode on the inspection VPC's TGW attachment (ensures traffic symmetry for stateful appliances) and corrected the route tables inside the inspection VPC 
so return traffic from NAT goes to firewall endpoint first, then firewall sends it to TGW. Tested with packet captures to confirm symmetric flow.

> Result: all traffic now flows symmetrically through the firewall. Stateful inspection works correctly. This is a known gotcha with centralised inspection - AWS documentation 
mentions appliance mode but it's easy to miss."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


### Challenge 4: Direct Connect Failover Didn't Actually Fail Over

> "We had dual DX connections at two locations for redundancy. Tested failover by asking the network team to shut down the primary. Expected: traffic shifts to secondary within 
BGP convergence time (60-90 seconds). Actual: partial traffic shifted, some flows broke entirely.

> Investigation revealed two problems. First: BGP timers on the on-prem router were set to default hold time of 180 seconds. So it took 3 minutes before the router even detected 
the primary was down and withdrew the route. Second: some application connections were long-lived TCP sessions. Even after BGP converged, those sessions were pinned to the dead 
path. They didn't reconnect until they timed out (TCP keepalive: 30 minutes by default).

> Fix: worked with the network team to reduce BGP hold timer from 180 to 30 seconds and enabled BFD (Bidirectional Forwarding Detection) for sub-second failure detection. For the
application layer: configured connection pools to validate connections before use and set TCP keepalive to 60 seconds on the application servers so stale connections are 
detected and recycled faster.

> Result: retested failover. BGP converged in under 10 seconds with BFD. Application connections recycled within 60 seconds. Total failover: under 90 seconds end-to-end. Met our 
RTO requirement."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


## Compute / EKS Challenges

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


### Challenge 5: Pod Crashing on Deploy - OOMKilled

> "First real deployment to EKS. Application worked perfectly in dev. Deployed to staging with production-like traffic. Pods kept getting OOMKilled after 10-15 minutes. 
Restarting continuously.

> The app team had set memory requests at 512Mi and limits at 512Mi (same value). In dev with 10 users, fine. Under load, the Java application's heap grew beyond 512Mi. 
Kubernetes killed it immediately because limit = hard cap.

> But the deeper problem: the app team used -Xmx512m in their JVM flags. The JVM thinks it has 512MB for heap, but the JVM also uses off-heap memory: thread stacks, metaspace, 
NIO buffers, GC overhead. Total JVM footprint was actually 650-700MB. The container limit was 512MB. Guaranteed OOMKill under load.

> Fix: changed JVM flags to -XX:MaxRAMPercentage=75 instead of fixed -Xmx. This tells the JVM: use 75% of container's available memory for heap, leaving 25% for off-heap. Set 
container memory limit to 1024Mi (based on profiling actual usage under load). Request set to 768Mi (what it typically uses), limit at 1024Mi (burst headroom).

> Result: zero OOMKills since. Runs stable under 3x peak traffic. The lesson I shared with all teams: never use fixed -Xmx in containers. Use -XX:MaxRAMPercentage=75 so JVM 
adapts to whatever memory the container is given."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


### Challenge 6: Pod Can't Pull Images - Timeout on ECR

> "New workload account provisioned. EKS cluster deployed. First pod deployment: stuck in ImagePullBackOff. Image exists in ECR in the shared services account. Cross-account pull
policy was set. But pods couldn't reach ECR.

> Investigated: the workload VPC was in private subnets with no NAT gateway (by design - we use VPC endpoints). But we'd missed one endpoint. We had ecr.api and ecr.dkr interface
endpoints (for the ECR API), but ECR actually stores image layers in S3 under the hood. Without the S3 gateway endpoint, the pull of image layers was trying to reach S3 over the
internet - which didn't exist because there was no NAT and no internet route.

> Fix: added S3 gateway endpoint (free) to the workload VPC. Also added this to the account baseline Terraform so every new VPC gets it automatically. While at it, I audited: 
what other VPC endpoints do we need? Added logs (for CloudWatch), sts (for IRSA token exchange), ssm and ssmmessages (for ECS Exec and Session Manager).

> Result: image pulls work. Response time actually improved because traffic to ECR/S3 now goes via AWS backbone (VPC endpoint) instead of NAT → internet → AWS. I updated the 
standard VPC baseline: every VPC now gets S3 gateway + ECR + Logs + STS endpoints by default. No team will hit this again."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


## DevOps / CI-CD Challenges

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


### Challenge 7: Jenkins Shared Library Broke All Pipelines Simultaneously

> "I updated the Jenkins shared library - added a new security scanning stage (Trivy for container vulnerabilities). Tested with one pipeline, worked fine. Merged to main. Within
30 minutes: every team's pipeline failed. 40 pipelines broken at once.

> The problem: the shared library is referenced from main branch by all pipelines. When I merged, every pipeline pulled the new version immediately. The new Trivy stage required 
a Docker socket to scan images - but our Jenkins agents ran as non-root containers without Docker socket mounted. My test worked because I tested on a specific agent that had 
Docker. The default agents didn't.

> Two mistakes: one, no staged rollout for shared library changes. Two, untested assumption about the agent environment.

> Fix: immediate rollback of the shared library (reverted commit, pipelines recovered within 5 minutes). Then I implemented: version tagging on the shared library. Pipelines now 
reference a specific version (@library('shared-lib@v2.3')) not main. New versions go through: dev tag first (my pipelines test it), then canary tag (3 volunteer teams), then 
stable tag (everyone inherits). Also switched Trivy to run without Docker socket using --input flag on saved tar images.

> Result: never broke all pipelines simultaneously again. Shared library has proper release process now. Teams upgrade on their own cadence. Critical change like a new security 
gate: I communicate first, canary for a week, then promote to stable."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


### Challenge 8: Secret Leaked in Jenkins Build Log

> "Developer configured a pipeline step that printed environment variables for debugging: env | sort. This dumped everything including DB_PASSWORD which was injected from Secrets
Manager as an environment variable. The build log - visible to the whole team - now had the production database password in plain text.

> The password was masked in Jenkins credential store, but the masking only works when Jenkins recognises the variable name. The developer used a custom step that bypassed 
Jenkins' built-in masking by dumping raw env vars directly.

> Immediate response: rotated the password within 30 minutes. Cleared build logs. Investigated: no evidence of misuse (CloudTrail showed no unusual DB access).

> Permanent fix: three things. First, added a post-build step in the shared library that scrubs build logs for patterns matching secrets (regex for known formats: connection 
strings, AWS keys, passwords). Second, prohibited env and printenv commands in pipelines via Jenkins script security sandbox. Third, moved all secret injection to use credential 
binding with the credentials() step which Jenkins masks automatically - banned raw environment variable injection for secrets.

> Result: no secret leakage since. The scrubbing step has caught 4 near-misses in the following months where developers accidentally echoed variables. Defence in depth: mask + 
scrub + prevent."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


## Database Challenges

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


### Challenge 9: RDS Testing Failure (The Pivot to Oracle on EC2)

> "Original plan: Oracle on-prem to Amazon RDS for Oracle. Managed service, less operational burden, Auto backups, Multi-AZ. Ran testing for 3 weeks.

> Three issues killed it. First: PL/SQL stored procedures with CONNECT BY hierarchical queries behaved differently. On-prem Oracle had specific optimizer behaviour that RDS didn'
t replicate exactly - execution plans differed, some queries went from 2 seconds to 45 seconds. Second: the application used Oracle Advanced Queuing (AQ) for internal messaging 
between modules. AQ on RDS had limitations around propagation that didn't exist on-prem. Third: application had hard-coded TNS_ADMIN paths and Oracle-specific JDBC thin driver 
configurations that assumed file system access to tnsnames.ora and wallet files in specific locations - RDS doesn't give you file system access.

> Any one of these we could have worked around. All three together with a 12-month deadline and an app team already stretched on microservices refactoring? Too risky. If we push 
through and it fails in production, we lose revenue AND miss the deadline.

> I presented three options to the Director: push through with RDS (high risk), delay migration by 6 months to refactor Oracle dependencies (leadership rejected - licence 
deadline fixed), or pivot to Oracle on EC2 with BYOL (safe, zero app changes, still exits data centre).

> Decision: Oracle on EC2. Same engine, same compatibility, zero application code changes. Not the ideal long-term state. Documented Phase 2 roadmap: once the app team removes 
Oracle-specific dependencies (AQ replaced with SQS, stored procedures rewritten as application logic, TNS references replaced), we move to Aurora PostgreSQL. Estimated 60% cost 
reduction at that point.

> Result: migration proceeded on time. Zero database compatibility issues. Pragmatism over perfection."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


### Challenge 10: Cutover Night - Abort at 2AM

> "GoldenGate replication running for 2 weeks. Validation passing: row counts matching, checksums clean, lag under 5 seconds during normal hours. Confidence was high. Cutover 
scheduled Saturday 2AM.

> Cutover runbook: stop writes on-prem, wait for GoldenGate to drain remaining changes (lag → 0), validate final consistency, switch application config to AWS database, start 
application, validate, open to users.

> 2AM: stop writes. GoldenGate starts draining. Expected: lag to reach zero within 5-10 minutes (based on 2 weeks of observation). Actual: lag started climbing. 5 minutes in: lag
at 10 minutes. 10 minutes in: lag at 20 minutes. Going up, not down.

> Root cause (figured out in the moment): Friday evening had been month-end batch processing. Massive volume of transactions written between 6PM-midnight. GoldenGate was 
replicating continuously but at normal speed. When we stopped writes and expected it to drain, it was still catching up on 6 hours of batch data. The DX link was saturated - 
1Gbps connection, GoldenGate trying to push bulk changes faster than the link could handle.

> 15 people on the bridge. Pressure to wait it out ('it'll catch up eventually'). I looked at the math: lag increasing at the rate of 2 minutes per minute. It would take over an 
hour to drain. Our rollback window was 4 hours. If I wait and it still fails, I lose the ability to rollback cleanly.

> My call: abort. Rollback. Revert application to on-prem. Not popular at 2:30AM with everyone exhausted.

> Fix for next attempt: requested additional 1Gbps DX connection dedicated to migration traffic (provisioned in 2 weeks since we already had the cross-connect, just added a VIF).
Rescheduled cutover for Sunday 3AM - after validating no batch processing was running. Also coordinated with the batch team: no batch jobs Friday/Saturday before cutover. Clear 
the runway.

> Second attempt: DX at 2Gbps total. No batch backlog. GoldenGate drained in 4 minutes. Cutover completed by 3:30AM. Zero data loss. Application live on AWS.

> Lesson: test your cutover under realistic data volumes. We tested with synthetic data that didn't represent month-end batch. And always have enough bandwidth headroom for the 
bulk catch-up phase."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


