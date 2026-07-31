# Hybrid & Multi-Cloud - Scenarios

## Scenario 1: Workload Placement Decision
> "New application: customer-facing API, needs elastic scaling, processes EU personal data, team is cloud-native. Where does it run?"

**Answer:** AWS (eu-west-1). Meets all criteria: elastic (auto-scaling), data residency (EU region), team capability (cloud-native). On-prem only if: regulatory mandate (rare for cloud-native), ultra-low latency to physical devices, or legacy dependency that can't be accessed remotely. Default: cloud unless forced otherwise.

## Scenario 2: Migration Wave Planning for 200 Applications
> "200 apps on-prem. Plan migration waves. Some have dependencies on each other."

**Answer:** (1) Discovery: map all 200 apps + dependencies (AWS Migration Hub + Application Discovery Service). (2) Group by dependency cluster (apps that depend on each other migrate together). (3) Wave 1 (week 1-4): standalone apps, no dependencies, simple (rehost). ~50 apps. (4) Wave 2 (month 2-3): dependency clusters, databases (replatform to RDS). ~100 apps. (5) Wave 3 (month 4-6): complex/legacy (refactor or retain). ~50 apps. (6) Retained: ~20 apps stay on-prem (mainframes, specialized hardware). Connect via DX.

## Scenario 3: Hybrid Application Spanning Cloud and On-Prem
> "Frontend on AWS, backend database still on-prem (can't migrate for 12 months). Design connectivity."

**Answer:** Direct Connect (Transit VIF → TGW) for private, consistent connectivity. Application in AWS private VPC → route to on-prem via TGW → DX. Latency: ~5-10ms (acceptable for most apps). VPN as backup (auto-failover via BGP). DNS: Route53 Resolver outbound rule forwards db.internal → on-prem DNS. Security: encrypt in transit (application-level TLS to database). Plan: migrate DB to Aurora in 12 months (AWS DMS for replication).

## Scenario 4: Consistent Terraform Across AWS + Azure
> "Organization uses both clouds. One team manages infra. How to keep IaC consistent?"

**Answer:** (1) Terraform for both (single language, different providers). (2) Shared modules: abstract common patterns (networking, compute, storage) with cloud-specific implementations. (3) OPA policies: validate plans against company standards (encryption, tagging, sizing) regardless of cloud. (4) One repo, two provider directories. (5) CI/CD: same pipeline structure for both (plan → review → apply). (6) State: separate backends per cloud (S3 for AWS, Azure Storage for Azure).

## Scenario 5: Decision - Keep On-Prem or Migrate to Cloud
> "Finance team runs SAP on-prem. $2M/year infrastructure cost. Should it move to cloud?"

**Answer:** Evaluate: (1) Can it run on cloud? (SAP on AWS is supported, certified). (2) Cost: on-prem $2M vs cloud estimate. Run AWS Pricing Calculator + factor in: no hardware refresh, no DC costs, elastic sizing. (3) Risk: SAP migration is complex (6-12 months, specialist needed). (4) Business case: if hardware refresh due in 18 months ($3M CapEx), migrating avoids that spend. (5) Recommendation: migrate if hardware refresh approaching OR if team needs cloud capabilities (scaling, DR). Retain if: working fine, no hardware refresh soon, team has no cloud skills. Typical: replatform SAP to AWS (EC2 or AWS-specific SAP services). Not rehost (same VMs) or refactor (too risky for SAP).
