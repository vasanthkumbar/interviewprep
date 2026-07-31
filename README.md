# Platform & Cloud Architecture - Interview Preparation

## Roles

| Role | Level | Focus |
|------|-------|-------|
| [Principal Platform Architect](role-overview/job-description.md) | Principal (senior leadership) | Design, govern, mentor, TADs |
| [Cloud Platform Engineer L7](role-overview/cloud-platform-engineer-l7.md) | Senior (hands-on lead) | Build, automate, operate Landing Zones |

---

## Study Priority

| Priority | Area | Applies To |
|----------|------|-----------|
| 🔴 Critical | AWS Multi-Account, Landing Zones, SCPs | Both roles |
| 🔴 Critical | Networking (TGW, VPC, inspection, DX) | Both roles |
| 🔴 Critical | AI/GenAI Platforms (Bedrock, Claude Code) | Principal Architect |
| 🔴 Critical | IaC (CloudFormation/Terraform), DevOps pipelines | CPE-L7 |
| 🟠 High | Security (IAM, zero-trust, encryption) | Both roles |
| 🟠 High | SRE (SLIs/SLOs, observability, incident mgmt) | CPE-L7 |
| 🟠 High | TAD lifecycle, architecture governance | Principal Architect |
| 🟡 Medium | Cost Management | Both roles |
| 🟡 Medium | Kubernetes | Both roles |
| 🟡 Medium | Multi-region / DR | Both roles |

---

## Modules

### Shared (Both Roles)

#### [Module A: Networking Fundamentals](module-a-networking-fundamentals/README.md)
OSI model, DNS, CIDR, routing, load balancing, TLS

#### [Module B: AWS Networking Advanced](module-b-aws-networking/README.md)
VPC, TGW, PrivateLink, Direct Connect, Network Firewall, hybrid DNS

#### [Module C: AWS Core Services](module-c-aws-core-services/README.md)
EC2, EBS, S3, IAM, KMS, EKS, Lambda

#### [Module D: AWS Multi-Account & Enterprise Patterns](module-d-multi-account-enterprise/README.md) ✅
Organizations, Control Tower, cross-account access, multi-region, cost management

#### [Module E: Azure Fundamentals](module-e-azure-fundamentals/README.md)
Azure core, networking, identity

#### [Module F: Kubernetes](module-f-kubernetes/README.md)
Architecture, networking, multi-tenancy, GitOps, service mesh

#### [Module G: Hybrid & Multi-Cloud](module-g-hybrid-multi-cloud/README.md)
Workload placement, migration strategies, consistent policy

#### [Module H: Resiliency & Performance](module-h-resiliency-performance/README.md)
HA, DR, capacity planning, caching, observability

### Principal Architect Specific

#### [Module AI: AI & GenAI Platforms](module-ai-genai-platforms/README.md)
Amazon Bedrock, Claude Code, MCP, RAG, AI Governance, Agentic Workflows

#### [TAD Examples](tad-examples/README.md)
Full Technical Architecture Documents (Landing Zone, AI Platform)

### Cloud Platform Engineer (CPE-L7) Specific

#### [Module: SRE & Reliability](module-i-sre-reliability-CPE-L7/README.md) [CPE-L7]
SLIs/SLOs, incident management, toil reduction, observability, resilience

#### [Module: DevOps & IaC](module-j-devops-iac-CPE-L7/README.md) [CPE-L7]
CloudFormation, Terraform, pipelines, GitOps, landing zone automation

#### [Module: Security Implementation](module-k-security-implementation-CPE-L7/README.md) [CPE-L7]
IAM, SCPs, zero-trust, encryption, compliance automation, monitoring

---

## How to Use

1. **Study phase**: Read topic READMEs for deep understanding
2. **Scenario practice**: Work through scenario Q&As (cover answer, try yourself first)
3. **Quick revision**: Before interview, use `quick-revision.md` per topic
4. **TAD practice**: For Principal Architect, practice writing/explaining a TAD structure

---

## File Structure Per Topic

```
topic-name/
├── README.md              # Full detailed study material
├── scenarios.md           # 5+ scenario-based interview Q&As
├── quick-revision.md      # Crisp summary for last-minute review
└── deep-dives/            # Extra detail on specific sub-topics
```

### Principal Platform Architect - Role Specific (Hiring Manager Intel)

#### [Module L: Hybrid Infrastructure](module-l-hybrid-infrastructure-PPA/README.md) [PPA]
Cloud + on-prem connectivity, workload placement, requirements gathering, cloud transformation

#### [Module M: AI Deployment Infrastructure](module-m-ai-deployment-infrastructure-PPA/README.md) [PPA]
Microsoft Copilot deployment, Azure OpenAI, AI infra requirements, MLOps, GPU compute

#### [Module N: CI/CD - Jenkins, Bitbucket, Git](module-n-cicd-jenkins-git-PPA/README.md) [PPA]
Jenkins pipelines, Bitbucket workflows, infrastructure deployment via Jenkins, pipeline security
