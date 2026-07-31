# Hybrid Connectivity Patterns

## Options Compared

| Method | Bandwidth | Latency | Cost | Failover |
|--------|-----------|---------|------|----------|
| Site-to-Site VPN | Up to 1.25 Gbps/tunnel | Variable (internet) | $0.05/hr | BGP or static |
| Direct Connect 1G | 1 Gbps dedicated | Consistent low | ~$220/month | VPN backup |
| Direct Connect 10G | 10 Gbps dedicated | Consistent low | ~$1,640/month | Dual DX |
| Direct Connect 100G | 100 Gbps dedicated | Consistent low | ~$16,400/month | Dual DX |
| AWS Outposts | Local AWS in your DC | <1ms (local) | Hardware + usage | On-prem |

## Enterprise Pattern

```
Primary: Direct Connect (2 connections, 2 locations)
Backup: Site-to-Site VPN (always-on, auto-failover via BGP)
Architecture: DX → DX Gateway → Transit VIF → TGW → all VPCs

On-prem router → DX (10G) → DX Location A → AWS
On-prem router → DX (10G) → DX Location B → AWS (redundant)
On-prem router → VPN (internet) → TGW → AWS (backup)
```

## Key Interview Points

1. "DX for bandwidth and consistency. VPN as always-on backup. Both with BGP."
2. "Dual DX, dual locations for production. Single location = single failure point."
3. "Transit VIF → DX Gateway → TGW: one DX serves entire org."
4. "VPN failover: 10-30 seconds via BGP. BFD for sub-second if needed."
