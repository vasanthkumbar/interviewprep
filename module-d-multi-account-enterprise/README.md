# Module D: AWS Multi-Account & Enterprise Patterns

## Overview

How enterprises structure, govern, and connect hundreds of AWS accounts. This module covers the organizational backbone that makes large-scale AWS deployments manageable, secure, and auditable.

---

## Topics

| # | Topic | Status |
|---|-------|--------|
| 24 | [AWS Organizations - OUs, SCPs, Consolidated Billing](24-aws-organizations/README.md) | ✅ Complete |
| 25 | [Control Tower & Landing Zones](25-control-tower-landing-zones/README.md) | ✅ Complete |
| 26 | [Cross-Account Access - Role Assumption, Resource Policies, RAM](26-cross-account-access/README.md) | ✅ Complete |
| 27 | [Multi-Region Architecture](27-multi-region-architecture/README.md) | 🔲 Placeholder |
| 28 | [Cost Management](28-cost-management/README.md) | 🔲 Placeholder |

---

## Key Themes Across This Module

- **Isolation**: Account boundaries as security and blast-radius controls
- **Governance**: SCPs as preventive guardrails that IAM cannot override
- **Automation**: Everything via IaC - account creation, baselines, networking
- **Centralization**: Networking hub, logging hub, security hub - shared via RAM
- **Progressive compliance**: Start permissive, tighten over time during migrations
