# Lambda & Serverless - Scenarios

## Scenario 1: Lambda Cold Start Causing API Timeout
> "API Gateway → Lambda. P99 latency spikes to 5 seconds. Happens after idle periods. Users see timeouts."

**Answer:** Cold start. Lambda must initialize runtime + load code + execute init. Fix: (1) Provisioned concurrency: keep N instances warm (eliminates cold start, costs $/hr). (2) SnapStart (Java): snapshot after init, restore from snapshot (sub-second cold start for Java). (3) Smaller package: reduce deployment size (fewer dependencies to load). (4) Increase memory: cold start is faster with more memory (more CPU allocated). (5) Keep warm: scheduled ping every 5 min (hack, not reliable at scale). Production: provisioned concurrency for latency-critical APIs.

## Scenario 2: Lambda Can't Connect to RDS After VPC Configuration
> "Added Lambda to VPC for RDS access. Now Lambda can't reach internet (external APIs fail) AND RDS connections timeout."

**Answer:** Two issues: (1) Internet: Lambda in VPC loses internet access. Needs NAT Gateway or VPC endpoints (S3, STS, etc.). Add NAT in private subnet + route table update. (2) RDS timeout: Security group on RDS doesn't allow Lambda's SG. Fix: RDS SG inbound → allow from Lambda's SG on port 5432. Also check: RDS in same VPC/subnets reachable from Lambda's subnets? Route table correct? Common gotcha: people add Lambda to VPC but forget both NAT and SG rules.

## Scenario 3: Lambda Hitting Concurrency Limit During Peak
> "Order processing Lambda: 1000 concurrent invocations during flash sale. Getting throttled (429). Orders lost."

**Answer:** Default account limit: 1000 concurrent per region. Flash sale hitting it. Fix: (1) Request limit increase (can get 10K+ with business justification). (2) Reserved concurrency for critical function: guarantee 500 for order processing. (3) SQS buffer: instead of synchronous invoke, orders go to SQS → Lambda processes from queue (auto-throttles, no lost orders). (4) For future: scale architecture for peak (SQS + Lambda is inherently scalable, never loses messages). Pattern: API Gateway → SQS → Lambda (decoupled, resilient to spikes).

## Scenario 4: Lambda Function Running Close to 15-Minute Timeout
> "ETL Lambda processes large files. Some take 14 minutes. Approaching 15-min limit. What do you do?"

**Answer:** Options: (1) Split: break large file into chunks, process in parallel (fan-out with Step Functions or S3 event per chunk). (2) Move to Fargate: no time limit, same code, container-based. (3) Step Functions: orchestrate multiple Lambda invocations (each handles a portion, checkpoints between). (4) Optimize: streaming instead of loading entire file into memory. Best: Step Functions with map state → parallel Lambda executions (each handles chunk, total time = longest chunk not sum). If consistently > 10 min: migrate to Fargate (designed for long-running).

## Scenario 5: Cost Optimization - Lambda Bill Doubled
> "Lambda bill went from $500 to $1000/month. No code changes. Investigate."

**Answer:** Lambda cost = requests × duration × memory. Check: (1) Invocation count: did traffic double? (check CloudWatch Invocations metric). (2) Duration: did execution time increase? (check Duration metric - P99). (3) Memory: was memory increased? (higher memory = higher cost per ms). (4) Common cause: downstream dependency became slower (external API timeout increased from 1s to 5s → 5x duration → 5x cost). (5) Fix: add timeout on external calls (don't wait forever), add caching (reduce calls). (6) Memory optimization: Power Tuning tool (find cheapest memory setting for your workload).
