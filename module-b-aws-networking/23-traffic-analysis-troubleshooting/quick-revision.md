# Traffic Analysis - Quick Revision

## One-Liner
Flow Logs = metadata (who talked to whom). Traffic Mirroring = content (packet payload). Reachability Analyzer = "can A reach B?" without sending traffic.

## Key Facts
- Flow Logs: src/dst IP, port, protocol, ACCEPT/REJECT, bytes
- Flow Logs to S3 (cheap, Athena) for compliance. CloudWatch for real-time.
- Traffic Mirroring: copies actual packets to IDS tool (Suricata, Zeek)
- Reachability Analyzer: path analysis showing exactly where blocked
- Network Access Analyzer: finds unintended access paths (audit tool)

## Troubleshooting Order
```
1. Reachability Analyzer (where is it blocked?)
2. Flow Logs (is traffic flowing? ACCEPT or REJECT?)
3. TGW route tables (association + propagation correct?)
4. VPC route tables (route to TGW exists?)
5. Security Groups (inbound/outbound rules?)
6. NACLs (stateless - both directions?)
7. DNS (resolving correctly?)
8. Application (port, TLS, auth?)
```

## Talking Points
1. "Reachability Analyzer first - no traffic needed, shows exact blocker"
2. "Flow Logs to S3 + Athena for compliance (cheap, queryable)"
3. "Traffic Mirroring only for forensics/IDS (not always-on)"
4. "Network Access Analyzer monthly as security audit"
