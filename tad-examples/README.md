# Technical Architecture Documents (TADs)

## What is a TAD?

The Technical Architecture Document is the **primary deliverable** of the Infrastructure Design Services team. It defines the end-to-end infrastructure design for an application, platform, or system before implementation begins.

## TAD Structure

Every TAD follows this structure:

| Section | Purpose |
|---------|---------|
| 1. Overview & Context | What's being built, why, business drivers |
| 2. Requirements | Functional, non-functional, constraints |
| 3. Current State | Existing architecture (if migration/upgrade) |
| 4. Target State Architecture | The design - logical and physical |
| 5. Network Architecture | VPCs, connectivity, DNS, load balancing |
| 6. Security Architecture | IAM, encryption, compliance controls |
| 7. Resiliency & DR | HA patterns, failover, RPO/RTO |
| 8. Deployment Architecture | CI/CD, environments, promotion strategy |
| 9. Observability | Logging, monitoring, alerting, tracing |
| 10. Cost Estimate | Monthly run-rate, scaling projections |
| 11. Risks & Mitigations | Technical risks, dependencies, assumptions |
| 12. Decision Log | Key decisions made and rationale |
| 13. Approvals | Sign-off from Security, SRE, Architecture |

## Examples in This Directory

| TAD | Scenario | Complexity |
|-----|----------|-----------|
| [TAD-001: Enterprise Multi-Account Landing Zone](tad-001-enterprise-landing-zone.md) | Greenfield AWS landing zone for global fintech with 200+ accounts, PCI/HIPAA compliance, centralized networking, and AI platform | High |
| [TAD-002: AI Developer Platform](tad-002-ai-developer-platform.md) | Enterprise rollout of Claude Code + Bedrock to 5000 developers with governance, cost attribution, and security guardrails | High |

## How to Use These for Interview Prep

1. **Read the structure** - understand how sections flow and reference each other
2. **Note the decision log** - interviewers love asking "why did you choose X over Y?"
3. **Practice writing one** - given a scenario, sketch a TAD in 30 minutes (whiteboard)
4. **Review process** - be ready to explain how you'd review someone else's TAD
