# Principal Platform Architect - Interview Preparation

## Role: Principal Platform Architect (Infrastructure Design Services)

This repository contains structured, in-depth preparation material for the Principal Platform Architect role. Each module builds from foundational to advanced, covering Cloud & Hybrid Infrastructure, Security, Architecture Lifecycle, and Enterprise Patterns.

---

## Study Priority Matrix

| Priority | Area | Why |
|----------|------|-----|
| 🔴 Critical | AI/GenAI Platforms (Bedrock, Claude Code, MCP, RAG) | Unique to this role - differentiator |
| 🔴 Critical | Networking & cross-account connectivity | Heavily tested in interviews |
| 🔴 Critical | TAD lifecycle & architecture governance | Primary deliverable of the role |
| 🟠 High | AWS deep + Azure working knowledge | Core infrastructure requirement |
| 🟠 High | Security & Zero Trust for AI + Cloud | Woven throughout the JD |
| 🟡 Medium | Kubernetes & containerization | Part of hybrid cloud stack |
| 🟡 Medium | IaC (Terraform/Ansible) | Required but table stakes at this level |
| 🟢 Prepare stories | Leadership, influence, mentoring | Behavioral + TAD rounds |

---

## Modules

### [Module AI: AI & GenAI Platforms](module-ai-genai-platforms/README.md)
Amazon Bedrock, Claude Code, MCP, RAG, AI Governance, Agentic Workflows

### [Module A: Networking Fundamentals](module-a-networking-fundamentals/README.md)
OSI model, DNS, IP addressing, routing, load balancing, firewalls, TLS/SSL

### [Module B: AWS Networking](module-b-aws-networking/README.md)
VPC architecture, security groups, Transit Gateway, PrivateLink, Direct Connect, Route 53, ELB

### [Module C: AWS Core Services](module-c-aws-core-services/README.md)
EC2, EBS, S3, IAM, KMS, EKS, Lambda

### [Module D: AWS Multi-Account & Enterprise Patterns](module-d-multi-account-enterprise/README.md)
AWS Organizations, Control Tower, cross-account access, multi-region, cost management

### [Module E: Azure Fundamentals](module-e-azure-fundamentals/README.md)
Azure core, networking, identity, Azure OpenAI

### [Module F: Kubernetes](module-f-kubernetes/README.md)
Architecture, networking, multi-tenancy, GitOps, service mesh, security

### [Module G: Hybrid & Multi-Cloud](module-g-hybrid-multi-cloud/README.md)
Workload placement, hybrid connectivity, consistent policy, migration strategies

### [Module H: Resiliency & Performance](module-h-resiliency-performance/README.md)
HA patterns, disaster recovery, capacity planning, caching, observability

---

## How to Use This Repo

1. **Study phase**: Read the full topic README for deep understanding
2. **Scenario practice**: Work through the 5 scenario Q&As per topic (cover the answer, try yourself first)
3. **Quick revision**: Before the interview, use the `quick-revision.md` file in each topic for a crisp refresher

---

## File Structure Per Topic

```
topic-name/
├── README.md              # Full detailed study material
├── scenarios.md           # 5 scenario-based interview Q&As with detailed answers
└── quick-revision.md      # 1-2 page crisp summary for last-minute review
```
