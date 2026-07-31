# Lambda & Serverless

## When Lambda

```
Use Lambda:
├── Event-driven (S3 trigger, API call, queue message)
├── Short-lived (< 15 min execution)
├── Variable/spiky traffic (pay only when running)
├── Glue code (connect services together)
└── Backend for API Gateway

Don't use Lambda:
├── Long-running processes (> 15 min)
├── Steady high-volume traffic (EC2/Fargate cheaper when always busy)
├── Need persistent connections (WebSocket servers)
└── Large memory/compute requirements (> 10GB RAM)
```

## Key Concepts

```
Cold start: first invocation = slower (loading runtime, code, init)
├── Mitigate: provisioned concurrency (keep N instances warm)
├── Or: SnapStart (Java only - snapshot + restore)
└── Typical: 100-500ms for most runtimes, 1-10s for Java/VPC

VPC Lambda:
├── Needed if: Lambda must access VPC resources (RDS, ElastiCache)
├── No longer has ENI cold-start penalty (Hyperplane since 2019)
├── Still needs: NAT Gateway or VPC endpoint for internet/AWS services
└── Without VPC: Lambda can access internet + AWS services directly

Concurrency:
├── Account limit: 1,000 concurrent per region (can increase)
├── Reserved: guarantee N for this function (others can't take them)
├── Provisioned: keep N warm (eliminates cold starts, but costs $/hr)
```

## Event Sources

```
Synchronous (caller waits): API Gateway, ALB, direct invoke
Asynchronous (fire-and-forget): S3, SNS, EventBridge, SES
Stream (batch processing): DynamoDB Streams, Kinesis, SQS
```

## Key Interview Points

1. "Lambda for event-driven, short-lived, variable traffic. ECS/EC2 for steady high-volume."
2. "Cold starts: provisioned concurrency for production APIs needing consistent latency."
3. "VPC Lambda for accessing private resources. No longer has ENI cold start issue since 2019."
4. "15-minute max execution. For longer: Step Functions orchestrating Lambda or Fargate."
5. "Concurrency planning: reserve for critical functions, set account-level alarm at 80%."
