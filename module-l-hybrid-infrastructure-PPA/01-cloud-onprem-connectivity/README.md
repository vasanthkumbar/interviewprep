# Cloud ↔ On-Prem Connectivity

## Connection Options

| Method | Bandwidth | Latency | Privacy | Cost | Use |
|--------|-----------|---------|---------|------|-----|
| Site-to-Site VPN | 1.25 Gbps/tunnel | Variable (internet) | Encrypted | Low ($0.05/hr) | Backup, small workloads |
| Direct Connect | 1-100 Gbps | Consistent low | Private fiber | Medium-High | Primary enterprise |
| ExpressRoute (Azure) | 50M-100 Gbps | Consistent low | Private | Medium-High | Azure connectivity |
| SD-WAN overlay | Varies | Optimized | Encrypted | Varies | Multi-site, multi-cloud |

## Enterprise Hybrid Pattern

```
On-Premises Data Center
├── Core switches / routers
├── Firewalls (Palo Alto, Fortinet)
├── DNS (Active Directory DNS)
├── Identity (Active Directory)
│
├── Direct Connect (primary) → AWS (TGW → VPCs)
├── ExpressRoute (primary) → Azure (VNet Hub → VNets)
├── VPN (backup for both) → auto-failover via BGP
│
└── Shared services (both directions):
    ├── On-prem AD → cloud SSO (federation)
    ├── On-prem DNS ↔ cloud DNS (resolver endpoints)
    ├── On-prem monitoring → cloud dashboards (hybrid observability)
    └── On-prem CMDB → cloud asset registration
```

## Hybrid DNS (Critical for Enterprise)

```
On-prem apps need to resolve cloud hostnames:
└── Conditional forwarder → Route53 Inbound Endpoint / Azure Private DNS

Cloud apps need to resolve on-prem hostnames:
└── Route53 Outbound / Azure DNS forwarder → On-prem DNS servers

Split-horizon: same name resolves differently inside vs outside
```

## Hybrid Identity

```
Active Directory (on-prem) ← sync/federate → Cloud IdP

AWS: AD Connector or AWS Managed AD + IAM Identity Center
Azure: Entra Connect (sync AD to Entra ID) - native

Users: single identity, access both on-prem and cloud
MFA: enforced at IdP level (applies to all access)
```

## Key Interview Points

1. "Direct Connect/ExpressRoute for primary (consistent, private). VPN always-on backup."
2. "Hybrid DNS is critical: resolver endpoints bridge on-prem ↔ cloud name resolution."
3. "Identity federation: one AD, access everywhere. Never duplicate user management."
4. "Cloud transformation doesn't mean on-prem disappears. Design for coexistence (years)."
5. "Network team owns connectivity. Platform team ensures apps work across both."
