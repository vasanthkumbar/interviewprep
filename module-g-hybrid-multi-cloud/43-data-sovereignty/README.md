# Data Sovereignty & Regional Builds

## What It Is

Laws requiring data to stay within geographic boundaries. Different from DR (which replicates across regions).

```
GDPR (EU): personal data of EU residents processed/stored in EU
PDPA (Singapore): personal data in Singapore unless exempted
LGPD (Brazil): similar to GDPR for Brazilian residents
Data Localization (India, Russia, China): strict local storage
```

## Implementation on AWS

```
Approach 1: Geolocation DNS + Region-specific accounts
├── Route53 geolocation: EU users → eu-west-1
├── Separate account per region (payments-eu-prod, payments-us-prod)
├── SCPs lock each account to its region only
├── No cross-region replication of user data
└── DR stays within geography (eu-west-1 → eu-central-1 for EU)

Approach 2: Single account, tag-based data classification
├── One account, multiple regions
├── Tag data with classification (EU-personal, US-personal)
├── S3 bucket policies restrict cross-region copy
├── Less isolation than account separation
└── Harder to audit, easier to make mistakes
```

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│  Route53 (Geolocation)                                   │
│  ├── Europe → eu-west-1                                 │
│  ├── Americas → us-east-1                               │
│  └── Asia → ap-southeast-1                              │
└───────────┬──────────────┬──────────────┬───────────────┘
            ▼              ▼              ▼
     ┌──────────┐   ┌──────────┐   ┌──────────┐
     │ EU Acct  │   │ US Acct  │   │ APAC Acct│
     │ eu-west-1│   │ us-east-1│   │ ap-se-1  │
     │ eu-cent-1│   │ us-west-2│   │ ap-ne-1  │
     │ (DR)     │   │ (DR)     │   │ (DR)     │
     └──────────┘   └──────────┘   └──────────┘
     
     NO replication between regions.
     Each geography is self-contained.
     DR stays within same geography.
```

## Key Interview Points

1. "Separate accounts + region-locking SCPs for strict data sovereignty. Not just routing."
2. "DR stays within geographic boundary: eu-west-1 → eu-central-1 (never to US)."
3. "Geolocation routing ensures users hit the correct region. But DNS can be bypassed - SCP is the real enforcement."
4. "Shared global data (product catalog, config) CAN replicate everywhere. Only user PII is restricted."
5. "Audit evidence: show SCPs blocking cross-region + no CRR configured + Flow Logs showing no cross-region traffic."
