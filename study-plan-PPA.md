# 🎯 Study Plan: Principal Platform Architect (PPA)

## Based on: JD + Hiring Manager Intel + Recruiter Discussion

---

## Your Positioning (Memorize This)

> "I'm an infrastructure architect who works across cloud and on-premises environments. I take requirements from programme teams, design hybrid solutions that meet security and compliance standards, and deliver through automated pipelines. I've done cloud transformation work - migrating workloads, building landing zones, establishing governance. More recently, I've been focused on enabling AI initiatives - understanding what platforms like Copilot need from an infrastructure standpoint: identity, data governance, networking, and security."

---

## 🔴 TIER 1: MUST KNOW COLD

### 1. Infrastructure Design & Requirements Gathering
**Why:** "Help define infrastructure requirements" - their PRIMARY ask.

📖 [Read: Requirements Gathering Process & Template](module-l-hybrid-infrastructure-PPA/03-infrastructure-requirements-gathering/README.md)

---

### 2. Hybrid Connectivity (Cloud ↔ On-Prem)
**Why:** "Cloud-based AND on-premises infrastructure solutions."

📖 [Read: Cloud ↔ On-Prem Connectivity](module-l-hybrid-infrastructure-PPA/01-cloud-onprem-connectivity/README.md)  
📖 [Read: Direct Connect Advanced](module-b-aws-networking/17-direct-connect-advanced/README.md)  
📖 [Read: Direct Connect Scenarios](module-b-aws-networking/17-direct-connect-advanced/scenarios.md)

---

### 3. Cloud Transformation / Migration
**Why:** "Cloud transformation initiatives" - active work for this team.

📖 [Read: Cloud Transformation Patterns](module-l-hybrid-infrastructure-PPA/04-cloud-transformation-patterns/README.md)  
📖 [Read: Migration Strategies (6 Rs)](module-g-hybrid-multi-cloud/42-migration-strategies/README.md)  
📖 [Read: Hybrid & Multi-Cloud Scenarios](module-g-hybrid-multi-cloud/scenarios.md)

---

### 4. AWS Multi-Account (Landing Zone, SCPs, Organizations)
**Why:** Foundation for cloud infrastructure. Core architect knowledge.

📖 [Read: AWS Organizations](module-d-multi-account-enterprise/24-aws-organizations/README.md)  
📖 [Read: Organizations Scenarios](module-d-multi-account-enterprise/24-aws-organizations/scenarios.md)  
📖 [Read: Control Tower & Landing Zones](module-d-multi-account-enterprise/25-control-tower-landing-zones/README.md)  
📖 [Read: Control Tower Scenarios](module-d-multi-account-enterprise/25-control-tower-landing-zones/scenarios.md)  
📖 [Read: Cross-Account Access](module-d-multi-account-enterprise/26-cross-account-access/README.md)  
📖 [Quick Revision: Organizations](module-d-multi-account-enterprise/24-aws-organizations/quick-revision.md)  
📖 [Quick Revision: Control Tower](module-d-multi-account-enterprise/25-control-tower-landing-zones/quick-revision.md)  
📖 [Quick Revision: Cross-Account](module-d-multi-account-enterprise/26-cross-account-access/quick-revision.md)

---

### 5. Networking (VPC, TGW, Segmentation, DNS)
**Why:** Every infrastructure design needs networking. Interviewers always ask.

📖 [Read: VPC Architecture](module-b-aws-networking/09-vpc-architecture/README.md)  
📖 [Read: VPC Scenarios](module-b-aws-networking/09-vpc-architecture/scenarios.md)  
📖 [Read: Transit Gateway at Scale](module-b-aws-networking/14-transit-gateway-at-scale/README.md)  
📖 [Read: TGW Scenarios](module-b-aws-networking/14-transit-gateway-at-scale/scenarios.md)  
📖 [Read: Hybrid DNS Architecture](module-b-aws-networking/19-hybrid-dns-architecture/README.md)  
📖 [Read: Network Segmentation (PCI/HIPAA)](module-b-aws-networking/20-network-segmentation-compliance/README.md)  
📖 [Read: Centralized Inspection](module-b-aws-networking/15-centralized-network-inspection/README.md)  
📖 [Quick Revision: TGW](module-b-aws-networking/14-transit-gateway-at-scale/quick-revision.md)

---

### 6. Microsoft Copilot Deployment
**Why:** HM specifically mentioned. "AI product deployment" is a key focus.

📖 [Read: Microsoft Copilot Deployment](module-m-ai-deployment-infrastructure-PPA/01-microsoft-copilot-deployment/README.md)  
📖 [Read: AI Infrastructure Requirements](module-m-ai-deployment-infrastructure-PPA/03-ai-infra-requirements/README.md)

---

### 7. Jenkins + Bitbucket Pipelines
**Why:** Their exact toolchain. You WILL be asked.

📖 [Read: Jenkins Pipelines](module-n-cicd-jenkins-git-PPA/01-jenkins-pipelines/README.md)  
📖 [Read: Bitbucket & Git Workflows](module-n-cicd-jenkins-git-PPA/02-bitbucket-git-workflows/README.md)  
📖 [Read: Infrastructure Deployment via Jenkins](module-n-cicd-jenkins-git-PPA/03-infrastructure-deployment-via-jenkins/README.md)  
📖 [Read: Jenkins at Enterprise Scale](module-n-cicd-jenkins-git-PPA/05-jenkins-at-scale/README.md)

---

## 🟠 TIER 2: SHOULD KNOW WELL

### 8. On-Premises Infrastructure
📖 [Read: On-Prem Fundamentals (VMware, SAN, AD, Networking)](module-l-hybrid-infrastructure-PPA/05-on-prem-infrastructure-fundamentals/README.md)  
📖 [Read: Enterprise Workload Placement](module-l-hybrid-infrastructure-PPA/02-workload-placement-enterprise/README.md)

### 9. Security (IAM, Encryption, Zero-Trust)
📖 [Read: IAM Deep Dive](module-c-aws-core-services/20-iam-deep-dive/README.md)  
📖 [Read: IAM Scenarios](module-c-aws-core-services/20-iam-deep-dive/scenarios.md)  
📖 [Read: KMS & Encryption](module-c-aws-core-services/21-kms-encryption/README.md)  
📖 [Read: Zero-Trust Implementation](module-k-security-implementation-CPE-L7/03-zero-trust/README.md)

### 10. Cost Management
📖 [Read: Cost Management](module-d-multi-account-enterprise/28-cost-management/README.md)  
📖 [Read: Cost Scenarios](module-d-multi-account-enterprise/28-cost-management/scenarios.md)  
📖 [Quick Revision: Cost](module-d-multi-account-enterprise/28-cost-management/quick-revision.md)

### 11. High Availability & DR
📖 [Read: High Availability](module-h-resiliency-performance/44-high-availability/README.md)  
📖 [Read: Disaster Recovery](module-h-resiliency-performance/45-disaster-recovery/README.md)  
📖 [Read: Multi-Region Architecture](module-d-multi-account-enterprise/27-multi-region-architecture/README.md)  
📖 [Quick Revision: Multi-Region](module-d-multi-account-enterprise/27-multi-region-architecture/quick-revision.md)

---

## 🟡 TIER 3: AWARENESS LEVEL

### 12. Kubernetes (Basics)
📖 [Read: K8s Architecture](module-f-kubernetes/33-k8s-architecture/README.md)

### 13. Azure Fundamentals
📖 [Read: Azure Core](module-e-azure-fundamentals/29-azure-core/README.md)  
📖 [Read: Azure Networking](module-e-azure-fundamentals/30-azure-networking/README.md)

### 14. IaC (Terraform)
📖 [Read: Terraform at Scale](module-j-devops-iac-CPE-L7/02-terraform-at-scale/README.md)

### 15. TAD (Architecture Document)
📖 [Read: TAD Structure & Examples](tad-examples/README.md)  
📖 [Read: TAD-001 Enterprise Landing Zone](tad-examples/tad-001-enterprise-landing-zone.md)

---

## Top 10 Interview Questions (With Where to Find Answers)

### Q1: "Walk me through how you'd design infrastructure for a new application."
📖 [Answer: Requirements Gathering](module-l-hybrid-infrastructure-PPA/03-infrastructure-requirements-gathering/README.md)

### Q2: "How do you connect on-premises to cloud?"
📖 [Answer: Hybrid Connectivity](module-l-hybrid-infrastructure-PPA/01-cloud-onprem-connectivity/README.md)  
📖 [Answer: Direct Connect](module-b-aws-networking/17-direct-connect-advanced/README.md)

### Q3: "Tell me about a cloud migration you've done."
📖 [Answer: Transformation Patterns](module-l-hybrid-infrastructure-PPA/04-cloud-transformation-patterns/README.md)  
📖 [Answer: Migration Strategies](module-g-hybrid-multi-cloud/42-migration-strategies/README.md)

### Q4: "How do you design for security and compliance?"
📖 [Answer: SCPs](module-d-multi-account-enterprise/24-aws-organizations/README.md)  
📖 [Answer: Network Segmentation](module-b-aws-networking/20-network-segmentation-compliance/README.md)  
📖 [Answer: Zero-Trust](module-k-security-implementation-CPE-L7/03-zero-trust/README.md)

### Q5: "How would you support AI/Copilot deployment?"
📖 [Answer: Copilot Deployment](module-m-ai-deployment-infrastructure-PPA/01-microsoft-copilot-deployment/README.md)  
📖 [Answer: AI Infra Requirements](module-m-ai-deployment-infrastructure-PPA/03-ai-infra-requirements/README.md)

### Q6: "Describe your CI/CD approach for infrastructure."
📖 [Answer: Jenkins Pipelines](module-n-cicd-jenkins-git-PPA/01-jenkins-pipelines/README.md)  
📖 [Answer: Infra via Jenkins](module-n-cicd-jenkins-git-PPA/03-infrastructure-deployment-via-jenkins/README.md)  
📖 [Answer: Bitbucket Workflows](module-n-cicd-jenkins-git-PPA/02-bitbucket-git-workflows/README.md)

### Q7: "How do you handle multi-account governance?"
📖 [Answer: Organizations + SCPs](module-d-multi-account-enterprise/24-aws-organizations/README.md)  
📖 [Answer: Control Tower](module-d-multi-account-enterprise/25-control-tower-landing-zones/README.md)  
📖 [Answer: Scenarios](module-d-multi-account-enterprise/24-aws-organizations/scenarios.md)

### Q8: "What's your approach to high availability?"
📖 [Answer: HA Patterns](module-h-resiliency-performance/44-high-availability/README.md)  
📖 [Answer: Multi-Region](module-d-multi-account-enterprise/27-multi-region-architecture/README.md)

### Q9: "How do you manage costs in cloud?"
📖 [Answer: Cost Management](module-d-multi-account-enterprise/28-cost-management/README.md)  
📖 [Answer: Cost Optimization Methods](module-d-multi-account-enterprise/28-cost-management/deep-dives/cost-optimization-methods.md)

### Q10: "How do you work with programme teams?"
📖 [Answer: Requirements Gathering](module-l-hybrid-infrastructure-PPA/03-infrastructure-requirements-gathering/README.md)  
📖 [Answer: TAD Process](tad-examples/README.md)

---

## Quick Revision (Day Before Interview)

📖 [Organizations Quick Revision](module-d-multi-account-enterprise/24-aws-organizations/quick-revision.md)  
📖 [Control Tower Quick Revision](module-d-multi-account-enterprise/25-control-tower-landing-zones/quick-revision.md)  
📖 [Cross-Account Quick Revision](module-d-multi-account-enterprise/26-cross-account-access/quick-revision.md)  
📖 [Multi-Region Quick Revision](module-d-multi-account-enterprise/27-multi-region-architecture/quick-revision.md)  
📖 [Cost Quick Revision](module-d-multi-account-enterprise/28-cost-management/quick-revision.md)  
📖 [TGW Quick Revision](module-b-aws-networking/14-transit-gateway-at-scale/quick-revision.md)  
📖 [Network Firewall Quick Revision](module-b-aws-networking/15-centralized-network-inspection/quick-revision.md)  
📖 [PrivateLink Quick Revision](module-b-aws-networking/16-privatelink-vpc-endpoints/quick-revision.md)  
📖 [Direct Connect Quick Revision](module-b-aws-networking/17-direct-connect-advanced/quick-revision.md)
