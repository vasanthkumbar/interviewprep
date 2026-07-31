# DNS (Domain Name System)

## How Resolution Works

```
User asks: "What's the IP of api.company.com?"

1. Browser cache (already resolved recently?)
2. OS resolver cache (local DNS cache)
3. Recursive resolver (ISP or corporate DNS)
4. Root nameserver → "ask .com nameservers"
5. TLD nameserver (.com) → "ask company.com's nameservers"
6. Authoritative nameserver (Route53) → "52.1.2.3"
7. Answer cached at each level (based on TTL)
```

## Record Types

| Type | What | Example |
|------|------|---------|
| A | Domain → IPv4 address | api.company.com → 52.1.2.3 |
| AAAA | Domain → IPv6 address | api.company.com → 2600:1f00::1 |
| CNAME | Domain → another domain (alias) | www.company.com → company.com |
| ALIAS/ANAME | Like CNAME but at zone apex | company.com → d123.cloudfront.net |
| MX | Mail server | company.com → mail.company.com (priority 10) |
| TXT | Arbitrary text (verification, SPF) | company.com → "v=spf1 include:..." |
| NS | Nameserver delegation | company.com → ns-1.awsdns-01.com |
| SRV | Service location (port + host) | _sip._tcp.company.com → 5060 sip.company.com |

## TTL (Time to Live)

```
TTL = how long DNS answer is cached (seconds)

High TTL (3600 = 1 hour):
├── Less DNS traffic
├── Slower failover (clients use stale IP for up to 1 hour)
└── Use for: stable records that rarely change

Low TTL (60 = 1 minute):
├── More DNS traffic (more queries)
├── Faster failover (clients get new IP within 60 seconds)
└── Use for: records behind failover (Route53 health checks)

Before migration: lower TTL days before (so old answer expires fast)
After migration: can raise TTL back
```

## Key Interview Points

1. "TTL determines failover speed. Low TTL = faster failover but more DNS queries."
2. "CNAME can't be at zone apex (company.com). Use ALIAS record (Route53 specific)."
3. "Route53 health checks + failover routing: auto-switch DNS when primary fails (~60 sec)."
4. "Split-horizon: same name, different answers (public vs private hosted zone)."
