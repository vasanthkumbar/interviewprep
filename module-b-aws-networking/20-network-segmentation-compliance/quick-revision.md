# Network Segmentation - Quick Revision

## One-Liner

Divide network into compliance zones (PCI, HIPAA, standard). TGW route tables enforce isolation. No route = unreachable. Multiple layers for defense in depth.

## Key Facts

- PCI: isolate CDE from everything else → reduces audit scope
- TGW route table: primary segmentation (no route = can't reach)
- 5 layers: account + TGW RT + firewall + SG + NACL
- PCI VPCs: no internet, no non-PCI routes, separate DX path
- Auditors want: route table exports + firewall logs + flow logs + pen test
- HIPAA: encrypt in transit, log all access, isolate PHI systems

## Architecture
```
RT-PCI: PCI VPCs only + PCI shared + PCI on-prem (NO non-PCI routes)
RT-Standard: everything except PCI (NO PCI routes)
RT-Shared: all routes (shared services reaches both zones)
```

## Talking Points
1. "Segmentation reduces PCI scope from 500 to 20 servers"
2. "TGW route table = structural isolation (no route = unreachable)"
3. "Defense in depth: 5 layers must ALL fail for breach"
4. "PCI: no internet, no non-PCI routes, separate DX path"
5. "Evidence for auditors: route exports, deny logs, flow logs, pen test"
