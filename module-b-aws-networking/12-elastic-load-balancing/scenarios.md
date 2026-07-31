# Elastic Load Balancing - Scenarios

## Scenario 1: 502 Bad Gateway from ALB - Systematic Debug

> "ALB returning 502 to all users. Started 10 minutes ago after a deployment."

**Answer:** 502 = ALB can't get valid response from targets. Check in order: (1) Target health: all unhealthy? → new deployment crashed the app. Rollback. (2) SG: target SG allows from ALB SG on correct port? (3) Port mismatch: target group port matches what app is listening on? (4) Health check: /health returning non-200? Most common after deploy: app crashing on startup (check ECS stopped task reason or EC2 logs). Fix: rollback deployment.

## Scenario 2: NLB vs ALB for PrivateLink Endpoint Service

> "Team wants to expose their service via PrivateLink. They currently use ALB. Do they need to change?"

**Answer:** Yes. PrivateLink Endpoint Service requires NLB (not ALB). Pattern: keep ALB for HTTP features (path routing, WAF) but put NLB in FRONT of ALB. NLB → ALB → targets. NLB provides the PrivateLink endpoint. Or: redesign to NLB directly if HTTP routing not needed. This is a common architecture question - know that PrivateLink = NLB required.

## Scenario 3: ALB Session Stickiness Breaking After Scale-Out

> "Users report losing their shopping cart after auto-scaling adds new instances. Sticky sessions are enabled on ALB."

**Answer:** Sticky sessions bind user to specific target via cookie. When new targets added, existing sessions stay on old targets (correct). Problem is likely: target was REPLACED (not added). Unhealthy target removed → session lost. Fix: don't use sticky sessions. Store session externally (Redis/DynamoDB). Sessions survive any target change. For interview: "sticky sessions are an anti-pattern. External session store is the correct architecture."

## Scenario 4: Cross-Zone Load Balancing Causing Uneven Costs

> "Two AZs: AZ-a has 2 instances, AZ-b has 8 instances. With cross-zone enabled, AZ-a instances are overloaded."

**Answer:** Cross-zone distributes evenly across ALL targets (10 total). Each gets 10% traffic. AZ-a instances: 2 × 10% = 20% of traffic. AZ-b: 8 × 10% = 80%. AZ-a is fine (10% each). If AZ-a instances are smaller, that's the problem. Fix: same instance size across AZs, or balance instance count. Alternative: disable cross-zone (each AZ handles its own traffic proportionally) but then AZ failure impacts more.

## Scenario 5: Design Load Balancing for gRPC Microservices

> "Microservices use gRPC (HTTP/2). Need load balancing between them. ALB or NLB?"

**Answer:** ALB supports gRPC natively (since 2020). Use ALB with: target group protocol = gRPC, health check = gRPC health check protocol. ALB handles HTTP/2 multiplexing correctly. NLB also works (TCP level, doesn't inspect gRPC) but no gRPC-aware routing or health checks. Recommendation: ALB for gRPC (content-based routing, gRPC health checks, CloudWatch gRPC metrics). NLB only if extreme performance needed (millions req/sec).
