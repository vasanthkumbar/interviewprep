# EC2 - Scenarios

## Scenario 1: Choose Instance Type for New Java Microservice
> "Spring Boot app, 4GB heap, handles 500 req/sec, needs consistent performance."

**Answer:** M-series (general purpose). m6g.xlarge (Graviton): 4 vCPU, 16GB RAM. Java heap 4GB + OS overhead fits in 16GB. Graviton = 20% cheaper. NOT t-series (burstable): production needs consistent performance, not burst. Add to Savings Plan for 30% discount. If CPU > 70% consistently: move to c6g (compute optimized).

## Scenario 2: EC2 Instance Stuck in "Stopping" State
> "Instance won't stop. Been 'Stopping' for 30 minutes."

**Answer:** Force stop: `aws ec2 stop-instances --instance-ids i-xxx --force`. If still stuck: AWS underlying hardware issue. Try: `aws ec2 terminate-instances` (if you can rebuild). If data on instance store: it's already lost (stopping = instance store wiped). If EBS-backed: data safe, force stop then start on new host. Prevention: design for instance replacement (auto-scaling, stateless, EBS for data).

## Scenario 3: Surprise CPU Credit Charges on T3 Instances
> "Bill shows $500 in 'CPUSurplusCredits' for dev accounts."

**Answer:** T3 defaults to UNLIMITED mode (bills for burst above baseline). Dev instances running at 40% CPU constantly (above baseline of ~20% for t3.medium). Fix: (1) Switch to STANDARD mode (throttles instead of billing). (2) Right-size: if consistently above baseline, move to m-series (fixed performance, no surprises). (3) SCP: enforce standard mode in non-prod OUs. Prevention: Compute Optimizer recommendations + budget alarm for CPU credit charges.

## Scenario 4: Instance Can't Be Launched - InsufficientInstanceCapacity
> "ASG can't launch new m5.2xlarge in us-east-1a. InsufficientInstanceCapacity error."

**Answer:** This is NOT a quota issue (it's physical capacity). AWS doesn't have that instance type available in that AZ right now. Fix: (1) Try different AZ (ASG should already span multiple). (2) Try similar instance type (m5.xlarge, m5a.2xlarge, m6i.2xlarge). (3) Use ASG mixed instances policy (multiple types + AZs). Best practice: always configure ASG with 3+ instance types across 3 AZs. Never depend on single type in single AZ.

## Scenario 5: IMDSv2 Breaking Containerized Applications
> "After enforcing IMDSv2, apps in Docker containers on EC2 can't get credentials from metadata."

**Answer:** IMDSv2 uses a token (PUT request + response). Default hop limit = 1. Container adds a network hop (bridge/awsvpc). Token response dies at hop 1, never reaches container. Fix: increase hop limit to 2: `aws ec2 modify-instance-metadata-options --instance-id i-xxx --http-put-response-hop-limit 2 --http-tokens required`. Set in launch template for all future instances. This is a MUST-KNOW gotcha for containers on EC2.
