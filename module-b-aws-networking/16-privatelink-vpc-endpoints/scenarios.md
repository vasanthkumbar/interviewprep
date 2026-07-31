# PrivateLink & VPC Endpoints - Scenarios

## Scenario 1: Reduce NAT Gateway Costs

> "Your 50-account org spends $8K/month on NAT Gateway data processing. 60% of traffic through NAT is to S3 and ECR. How do you reduce this?"

**Answer:**
```
S3: add gateway endpoint (FREE, route-table based). Eliminates NAT for S3 traffic.
ECR: add interface endpoint (~$7/month/AZ). ECR image pulls bypass NAT.
CloudWatch Logs: add interface endpoint. Log shipping bypasses NAT.

Savings: 60% of $8K = $4,800/month eliminated.
Cost of endpoints: gateway (free) + 3 interface × 3 AZ × 50 accts... too expensive per-VPC.

Better: centralized endpoints in shared VPC (via VPC sharing or DNS tricks).
Or: centralized egress VPC with endpoints there (all traffic through one NAT + endpoints).
```

## Scenario 2: Expose Internal API to 30 Consumer Accounts

> "Your platform team runs an internal auth service. 30 application accounts need to call it. Should you use TGW routing or PrivateLink?"

**Answer:**
```
PrivateLink (recommended):
├── Producer: NLB in front of auth service → Endpoint Service
├── Consumers: create Interface Endpoint → get private IP in their VPC
├── Each consumer calls auth service via private IP (no TGW needed)
├── Pro: per-service access (consumers can't reach anything else in producer VPC)
├── Pro: works even with CIDR overlaps
└── Con: setup per consumer (automation helps)

TGW (alternative):
├── All 30 accounts already on TGW? They can just route to auth VPC.
├── Pro: simpler if TGW already exists and fully connected
├── Con: gives network-level access to entire auth VPC (not just the service)
└── Con: must manage SGs carefully to restrict

Decision: PrivateLink if you want surgical per-service access.
TGW if full VPC connectivity already exists and SGs are well-managed.
```

## Scenario 3: Prevent Data Exfiltration via S3

> "Security team is worried developers could create their own S3 bucket in a personal account and exfiltrate data via aws s3 cp. How do you prevent this at the network level?"

**Answer:**
```
S3 Gateway Endpoint with restrictive ENDPOINT POLICY:

{
  "Statement": [{
    "Effect": "Allow",
    "Principal": "*",
    "Action": ["s3:*"],
    "Resource": ["arn:aws:s3:::company-*", "arn:aws:s3:::company-*/*"]
  }]
}

Result:
├── VPC can ONLY access S3 buckets starting with "company-"
├── Developer tries: aws s3 cp secret.txt s3://attacker-bucket/
├── Endpoint policy: bucket name doesn't match "company-*" → DENIED
└── Data cannot leave to non-company buckets via this VPC

Additional layers:
├── SCP: deny s3:PutObject unless bucket is in org
├── Macie: detect sensitive data in S3 (alert if PII found in wrong bucket)
└── VPC Flow Logs: monitor for unusual S3 traffic patterns
```

## Scenario 4: Third-Party SaaS (Snowflake) Private Connectivity

> "Your data team uses Snowflake. Currently traffic goes over internet. Security wants private connectivity. How?"

**Answer:**
```
Snowflake supports AWS PrivateLink natively:

1. Enable PrivateLink on Snowflake account (Snowflake admin does this)
2. Snowflake provides: endpoint service name (com.amazonaws.vpce.us-east-1.vpce-svc-xxx)
3. You create: Interface Endpoint in your VPC pointing to that service
4. Configure DNS: snowflake-account.privatelink.snowflakecomputing.com → endpoint IP
5. Traffic: Your VPC → Interface Endpoint → AWS backbone → Snowflake (never internet)

Result:
├── No internet traversal (private path)
├── No NAT needed for Snowflake traffic
├── Security: no public endpoint exposure
└── Same pattern works for: Datadog, MongoDB Atlas, Confluent, etc.
```

## Scenario 5: PrivateLink vs TGW - Design Decision for Microservices

> "You have 20 microservices across 10 accounts. Most call 2-3 specific services. Some call many. What connectivity pattern do you use?"

**Answer:**
```
Hybrid approach:

High-traffic services called by MANY consumers (auth, config, logging):
└── PrivateLink: expose via endpoint service. Each consumer gets endpoint.
    Reason: surgical access, no full VPC connectivity needed.

Services that call MANY other services (orchestrator, API gateway):
└── TGW: full VPC connectivity via hub.
    Reason: needs to reach 10+ services, PrivateLink per-service is too many endpoints.

Same-domain tightly coupled (order + payment + inventory):
└── VPC Sharing: shared VPC, same network.
    Reason: thousands of req/sec between them, no TGW cost/latency.

Architecture:
├── Shared VPC: order-svc, payment-svc, inventory-svc (same domain)
├── TGW: connects shared VPC to other domains
├── PrivateLink: auth-service exposed to all 10 accounts
└── Result: right tool for each communication pattern
```
