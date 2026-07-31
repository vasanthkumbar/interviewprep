# Microsoft Copilot Deployment - Infrastructure Requirements

## What Microsoft 365 Copilot Needs

```
Microsoft 365 Copilot = AI assistant built into Word, Excel, Teams, Outlook.
Uses: Azure OpenAI (GPT-4) + Microsoft Graph (your org's data) + M365 apps.

It's NOT self-hosted. It's a Microsoft cloud service.
YOUR job: ensure your infrastructure supports it (identity, network, data, security).
```

## Infrastructure Requirements

### Identity (Entra ID)
```
├── All users must have Entra ID accounts (synced from on-prem AD)
├── Proper licensing: Microsoft 365 E3/E5 + Copilot add-on
├── Conditional Access policies: MFA required, compliant devices only
├── User provisioning: who gets Copilot access? (phased rollout)
└── Groups: security groups for Copilot-enabled users (license assignment)
```

### Data Governance (Critical)
```
Copilot searches YOUR org's data (SharePoint, OneDrive, Teams, Email).
├── Sensitivity labels: classify documents (confidential, internal, public)
├── Data Loss Prevention (DLP): prevent Copilot from surfacing restricted data
├── Permissions: Copilot respects existing file permissions
│   ├── If user can't access a file normally → Copilot can't access it either
│   └── BUT: over-permissioned SharePoint sites = Copilot exposes too much
├── Review: audit SharePoint permissions BEFORE enabling Copilot
│   (common issue: sites shared with "Everyone" → Copilot surfaces to all)
└── Information Barriers: prevent Copilot from crossing business boundaries
```

### Network
```
├── Copilot calls Microsoft cloud APIs (not on-prem hosted)
├── Network path: user device → internet/ExpressRoute → Microsoft 365 cloud
├── If split-tunnel VPN: M365 traffic should go direct (not through VPN)
├── Microsoft 365 endpoints must be reachable (URLs + IPs published by Microsoft)
├── Bandwidth: incremental (Copilot adds ~5-10% to existing M365 traffic)
└── Proxy: if using web proxy, ensure M365 endpoints are excluded/allowed
```

### Security
```
├── Data residency: where is M365 tenant data stored? (must align with policy)
├── Audit logs: Copilot interactions logged in Microsoft Purview
├── Responsible AI: review Copilot responses for accuracy (hallucination risk)
├── Disable for sensitive groups: legal, HR may be excluded initially
└── Compliance: ensure Copilot usage meets industry regulations (financial services)
```

## Deployment Phases

```
Phase 1: Prerequisites (2-4 weeks)
├── Verify: Entra ID healthy, licenses available
├── Audit: SharePoint permissions (fix over-sharing)
├── Enable: sensitivity labels + DLP policies
└── Network: verify M365 endpoints reachable

Phase 2: Pilot (4-6 weeks)
├── 50-100 users (tech-savvy, non-sensitive roles)
├── Monitor: usage, feedback, data exposure incidents
├── Refine: DLP rules based on pilot findings
└── Measure: productivity impact

Phase 3: Expand (4-8 weeks)
├── 500-1000 users (broader business units)
├── Training: how to use Copilot effectively
├── Governance: review and adjust sensitivity labels
└── Monitor: cost, adoption, support tickets

Phase 4: General Availability
├── All licensed users
├── Ongoing: audit, optimize, respond to issues
└── Exclude: specific groups if compliance requires
```

## Key Interview Points

1. "Copilot is a Microsoft cloud service - I don't host it. I ensure our infrastructure SUPPORTS it: identity, data governance, network, security."
2. "Biggest risk: over-permissioned SharePoint. Copilot surfaces data users technically have access to but shouldn't see. Audit permissions BEFORE rollout."
3. "Phased deployment: pilot (50 users) → expand (500) → GA. Never big-bang for AI tools."
4. "Data governance is the infrastructure challenge: sensitivity labels, DLP, Information Barriers."
5. "Network: M365 endpoints must be reachable. If on-prem with proxy/firewall: ensure allowed."
