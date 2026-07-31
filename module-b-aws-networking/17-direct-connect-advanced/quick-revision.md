# Direct Connect - Quick Revision

## One-Liner

Dedicated private fiber from on-prem to AWS. Use Transit VIF → DX Gateway → TGW to serve all VPCs. Dual location + VPN backup for production.

## Must-Remember

- Transit VIF: connects to TGW (enterprise). Private VIF: connects to one VPC (legacy).
- DX Gateway: global, connects 1 DX to up to 3 TGWs in different regions.
- Redundancy: dual locations minimum for production. VPN backup always.
- Failover: BGP-based, 10-90 seconds. BFD for sub-second.
- MACsec: Layer 2 encryption at wire speed. 10G/100G dedicated only.
- LAG: bundle same-speed connections at same location. Max 4 per LAG.
- Cost: 10G = ~$1,643/month per port. Data out = $0.02/GB (vs $0.09 internet).
- Max 200 prefixes per Transit VIF (plan route announcements carefully).

## Redundancy Levels
```
Dev:        single DX + VPN backup
Production: dual DX, dual locations + VPN
Critical:   4× DX, 4 locations, 2 DCs + VPN
```

## Architecture
```
On-prem → DX → Transit VIF → DX Gateway → TGW → all VPCs
                                          → TGW (region 2)
                                          → TGW (region 3)
```

## Talking Points
1. "Transit VIF → DX Gateway → TGW. One DX serves entire org."
2. "Dual location for production. Single location = single failure point."
3. "VPN always-on backup. BGP failover 10-30 sec. DX preferred when up."
4. "DX Gateway is global - one connection reaches 3 regional TGWs."
5. "MACsec for regulated. Wire-speed encryption, no perf penalty."
