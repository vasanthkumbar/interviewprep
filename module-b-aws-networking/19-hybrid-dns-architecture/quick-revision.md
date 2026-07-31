# Hybrid DNS - Quick Revision

## One-Liner

Inbound endpoint = on-prem resolves AWS names. Outbound endpoint = AWS resolves on-prem names. Resolver rules shared via RAM to all accounts.

## Key Facts

- Inbound: on-prem forwards to these IPs → resolves AWS private zones
- Outbound: AWS forwards *.corp.company.com → on-prem DNS servers
- Both endpoints in shared services VPC (network hub account)
- Resolver rules shared via RAM (automatic for org accounts)
- Split-horizon: same name, different IPs (public vs private hosted zone)
- Private zone wins inside VPC over public zone
- Subdomain delegation: teams own their subdomain records

## Architecture
```
On-prem DNS → Inbound Endpoint → Route53 Private Zone (resolves AWS names)
AWS VPC → Outbound Endpoint → On-prem DNS (resolves corp names)
Resolver Rules (RAM shared): *.corp → on-prem, everything else → Route53
```

## Talking Points
1. "Inbound = on-prem resolves AWS. Outbound = AWS resolves on-prem."
2. "Resolver rules shared via RAM. All accounts get forwarding automatically."
3. "Split-horizon: public externally, private internally. Private zone wins in VPC."
4. "Subdomain delegation for team autonomy."
5. "Centralize in network hub. Share via RAM. Teams never manage endpoints."
