# Oracle TDE & NNE (Encryption + KMS Integration)

## TDE (Transparent Data Encryption) - At Rest

```
WHAT: Oracle's built-in encryption for data on disk. Transparent to app.
App reads/writes normally. Oracle encrypts/decrypts automatically.

TWO MODES:
├── Column-level: encrypt specific columns (credit_card, SSN)
├── Tablespace-level: encrypt entire tablespace (common, simpler)

HOW IT WORKS (envelope encryption, same concept as KMS):
├── Master Encryption Key (MEK): protects table keys. Stored in WALLET.
├── Table Encryption Key (TEK): per-table. Encrypts actual data.
├── MEK encrypts TEKs. TEKs encrypt data.
├── Data on disk: encrypted. Data in memory (SGA): decrypted for queries.
└── Transparent: SQL works normally. No app changes.

WALLET (where master key lives):
├── Oracle Wallet: file on disk (ewallet.p12) password-protected
├── Oracle Key Vault: centralized (Oracle's KMS equivalent)
├── AWS CloudHSM: master key in HSM hardware (FIPS 140-2 L3)
└── Wallet must be OPEN for DB to start (auto-login or password at boot)
```

## NNE (Native Network Encryption) - In Transit

```
WHAT: Oracle's proprietary encryption for data moving between client and DB.
Like TLS but Oracle-specific.

CONFIGURED IN: sqlnet.ora (SQLNET.ENCRYPTION_SERVER = REQUIRED)
ALGORITHMS: AES256, AES192, AES128
NO CERTS NEEDED: simpler than TLS but less identity verification.

TWO OPTIONS for Oracle in-transit:
├── NNE: proprietary, simple, no certs
├── TLS (TCPS): standard TLS, needs certs, identity verified
└── Modern: use TLS. Standard. Interoperable. NNE is legacy.
```

## TDE + AWS (Different Scenarios)

### RDS Oracle
- TDE available on Enterprise Edition
- Master key stored in AWS KMS (not Oracle Wallet)
- RDS manages wallet auto-open, rotation
- Double encryption: TDE (Oracle level) + EBS (disk level)
- Most on RDS just use EBS encryption and skip TDE (sufficient)
- TDE on RDS mainly for: migrating from on-prem that already had TDE

### Oracle on EC2 (Self-Managed)
- TDE master key → CloudHSM (PKCS#11 integration)
- Master key generated/stored in CloudHSM (never leaves)
- Oracle calls CloudHSM for key operations
- NOT KMS directly (TDE doesn't integrate natively with KMS, needs CloudHSM)
- OR: Oracle Key Vault (Oracle's own)

### RDS Oracle In-Transit
- NNE: enable via option group (NATIVE_NETWORK_ENCRYPTION)
- TLS/SSL: also supported
- Choose one. TLS preferred (standard).

## Mapping to AWS-Native

```
ON-PREM ORACLE          →    AWS EQUIVALENT
─────────────────            ──────────────
TDE (at rest)           →    EBS encryption via KMS (automatic on RDS)
Oracle Wallet           →    KMS (managed key storage)
Oracle Key Vault        →    KMS or CloudHSM
NNE (in transit)        →    TLS (sslmode=require)
TDE + Key Vault         →    KMS CMK + CloudTrail audit

MIGRATING ORACLE → AURORA POSTGRESQL:
├── TDE becomes irrelevant (Aurora uses KMS for at-rest)
├── NNE becomes irrelevant (Aurora uses TLS for in-transit)
├── Wallet/Key Vault → replaced by KMS entirely
└── Simpler. Managed. Same security. Less Oracle licensing.
```

## Interview One-Liner

> "On-prem Oracle used TDE with wallet for at-rest and NNE for in-transit. Migrating to RDS: KMS replaces the wallet, EBS encryption covers at-rest at disk level, TLS replaces NNE for in-transit. On EC2 self-managed: TDE master key in CloudHSM for FIPS L3. Migrating to Aurora PostgreSQL: all Oracle-specific encryption (TDE, NNE, wallet) replaced by KMS + TLS natively. Simpler, managed, same outcome."
