# Traffic Analysis & Troubleshooting - Scenarios

## Scenario 1: Mysterious Data Exfiltration Alert

> "GuardDuty flags: 'Unusual outbound data transfer from instance i-abc123.' 50GB sent to external IP in 2 hours. Investigate."

**Answer:** (1) VPC Flow Logs: filter source=instance ENI, dest=external IP. Confirm volume and timing. (2) What port/protocol? If TCP 443: HTTPS to unknown destination (possible exfil). If TCP 22: SCP/SFTP (very suspicious). (3) Reverse lookup: what's the external IP? Known service or unknown? (4) Traffic Mirroring (if enabled): capture actual payload. (5) Instance investigation: what process is making these connections? (ps aux, netstat). (6) If confirmed malicious: isolate instance (change SG to deny-all), preserve for forensics, incident response.

## Scenario 2: VPC Reachability Analyzer Says Path Exists But Traffic Fails

> "Reachability Analyzer shows path from Lambda to RDS is valid. But Lambda still can't connect. What's the Analyzer missing?"

**Answer:** Reachability Analyzer checks NETWORK path only (routes, SGs, NACLs). It does NOT check: (1) DNS resolution (Lambda resolving wrong endpoint?). (2) RDS accepting connections (max_connections reached?). (3) Authentication (wrong password/user?). (4) TLS version mismatch. (5) Application timeout (Lambda 3-sec timeout but RDS cold-starts in 5 sec). If Analyzer says path is valid: problem is above Layer 4. Check DNS → then application-level.

## Scenario 3: Identifying Top Talkers for Cost Optimization

> "TGW data processing is $2K/month. Identify which VPC-pairs are transferring the most to optimize."

**Answer:** VPC Flow Logs (logged at TGW level): query with Athena: `SELECT srcaddr, dstaddr, SUM(bytes) FROM flow_logs WHERE interface_id LIKE 'tgw%' GROUP BY srcaddr, dstaddr ORDER BY SUM(bytes) DESC LIMIT 20`. Shows top source-destination pairs by volume. Result: "VPC-A ↔ VPC-B = 3TB/month." Optimization: move these to VPC sharing (zero TGW cost) or add VPC peering (no processing fee).

## Scenario 4: Intermittent Connectivity Loss Between VPCs

> "Every few hours, VPC-A loses connectivity to VPC-B for 30 seconds, then recovers. Hard to reproduce."

**Answer:** (1) VPC Flow Logs: look for REJECT entries during failure window. If REJECTs appear: SG or NACL intermittently blocking (dynamic SG update? automation changing rules?). (2) If no REJECT (traffic just disappears): routing issue. Check TGW route changes (CloudTrail for CreateRoute, ReplaceRoute events during failure times). (3) TGW CloudWatch: check packet drops metric. (4) Network Firewall: check if new rules being applied during those windows (rule deployment = brief traffic drop). Most common cause: automated security tool updating SG/NACL rules periodically.

## Scenario 5: Flow Logs Showing Traffic to Unknown External IPs

> "Security audit of Flow Logs shows production VPC sending traffic to 3 external IPs not on any known allow-list. Investigate."

**Answer:** (1) Identify: which instances are sending? (source ENI → instance → team). (2) What port? If 443: likely calling external API (check app config). If 53: DNS to external resolver (misconfigured). If non-standard (4444, 6667): suspicious (C2, IRC). (3) Reverse DNS: who owns these IPs? (could be legitimate: monitoring agent calling home, NTP, OS updates). (4) Ask team: "do you expect outbound to these IPs?" If yes: document and add to allow-list. If no: potential compromise, isolate and investigate. (5) Prevention: domain allow-list on Network Firewall. Only approved domains reachable.
