# 05 — Zero Trust & Microsegmentation (On-Prem + Cloud)

> Zero Trust is the strategy; microsegmentation is one technique that implements its network
> pillar. Know both, how they relate, the on-prem platforms, and the AWS-native approach.

---

## PART 1 — ZERO TRUST

### What it is
**Zero Trust** = a security model built on **"never trust, always verify."** No user, device,
or workload is trusted by default — inside or outside the network. Every access request is
authenticated, authorized, and continuously validated. Corollary: **"assume breach."**

### The problem it solves
Traditional security was **perimeter-based** (castle-and-moat): strong wall (firewall), and
anything inside is trusted. Flaws:
- Once an attacker gets inside (phishing, stolen creds), they roam freely.
- The perimeter has dissolved anyway — cloud, remote work, SaaS mean there's no clean "inside."

```
Traditional (perimeter):          Zero Trust:
┌────────────────────────┐        Every request verified,
│ strong wall (firewall) │        regardless of location.
│  inside = trusted      │        No implicit trust anywhere.
│  → breach = free roam  │        "Assume breach."
└────────────────────────┘
```

Zero Trust removes the trusted internal network. **Location no longer equals trust.**

### Core principles
1. **Verify explicitly** — authenticate/authorize on all signals (identity, device, location, behavior).
2. **Least privilege** — minimum access, just-in-time. Limit blast radius.
3. **Assume breach** — design as if attackers are already inside; contain damage.
4. **Verify continuously** — trust re-evaluated on every request, not once at login.
5. **Microsegment** — fine-grained boundaries so a breach can't move laterally.

### How to implement (by pillar)
- **Identity** — MFA everywhere, centralized SSO (Okta, Entra ID, IAM Identity Center), verify per request.
- **Devices** — verify device health/posture before access; only trusted devices connect.
- **Least-privilege access** — minimum scoped permissions, JIT/just-enough, short-lived credentials.
- **Network microsegmentation** — fine-grained isolation; control east-west, not just north-south.
- **Continuous monitoring** — log/inspect everything, detect anomalies, re-evaluate trust on risk.
- **Data protection** — encrypt in transit + at rest; classify and control by sensitivity.

### Implementation approach (a journey, not a switch)
```
1. Map the flows   → know users, devices, apps, data, and interactions
2. Identity first  → MFA + centralized SSO + least privilege
3. Segment         → microsegmentation to contain lateral movement
4. Enforce per-request → verify every access, continuously, with context
5. Monitor         → log, detect, respond; feed signals back
6. Iterate         → tighten progressively; assume breach and test
```
**Start with identity and least privilege** — highest-leverage first steps.

### How AWS enables Zero Trust
| Pillar | AWS services |
|---|---|
| Identity | IAM, IAM Identity Center, Cognito |
| Least privilege | Scoped IAM roles, permission sets, short-lived credentials |
| Microsegmentation | Security groups, Network Firewall, TGW route tables |
| Private access | PrivateLink, VPC endpoints (no internet exposure) |
| Continuous monitoring | CloudTrail, GuardDuty, Security Hub, Config |
| Data protection | KMS, ACM (encryption everywhere) |
| Verify per request | IAM policies evaluated on every API call |

**Nice point:** AWS IAM is inherently Zero-Trust-aligned — every API call is authenticated and
authorized against policy, every time. No "trusted inside."

---

## PART 2 — MICROSEGMENTATION

### What it is
**Microsegmentation** = dividing a network into **small, isolated segments** — often down to the
**individual workload** — and enforcing strict policy on the traffic *between* them. If an
attacker breaches one workload, they can't move laterally to others.

### The problem: lateral movement
Traditional = "hard shell, soft center." Strong perimeter, but once inside everything trusts
everything, so attackers move laterally. Microsegmentation kills that.

```
Traditional (flat):                Microsegmented:
┌──────────────────────┐          ┌────┐ ┌────┐ ┌────┐
│ everything trusts     │          │ A  │→│ B  │ │ C  │   ← each isolated,
│ everything inside     │          └────┘ └────┘ └────┘     only allowed
│ → breach spreads      │          only specific paths        paths open
└──────────────────────┘          allowed between them
```

### North-south vs east-west
- **North-south** = in/out of the data center (client ↔ servers). Traditional firewalls.
- **East-west** = between internal workloads (server ↔ server). **Microsegmentation focuses here.**

---

## PART 3 — MICROSEGMENTATION ON-PREM

Harder on-prem — networks were built flat, so it's a bolt-on.

1. **VLANs + firewalls** — coarse; segment-level, doesn't scale for all east-west. Not truly "micro."
2. **Hypervisor-based (real microseg)** — VMware NSX enforces a distributed firewall at each
   VM's virtual NIC; per-VM policy that follows the workload.
3. **Agent-based** — agents on each host (Illumio, Guardicore) enforce at OS level and map flows.
4. **Internal / next-gen firewalls** — Palo Alto, Fortinet, F5 AFM inspecting east-west.

**Challenges:** legacy flat networks, physical firewalls don't scale, must map app dependencies
first (hardest part), policy complexity.

### Major on-prem platforms
| Platform | Approach | Known for |
|---|---|---|
| **VMware NSX** | Hypervisor distributed firewall | Dominant on-prem choice (VMware shops) |
| **Illumio** | Agent-based | Dependency mapping, identity-based Zero Trust |
| **Akamai Guardicore** | Agent-based | Flow visualization, breach/ransomware containment |
| **Cisco Secure Workload (Tetration)** | Agent + sensor | Deep telemetry, auto policy (Cisco shops) |
| **Cisco ACI** | Network fabric (SDN) | Fabric-level segmentation via EPGs |
| **Palo Alto NGFW** | Internal firewalls | East-west inspection + NGFW |
| **Fortinet FortiGate** | Internal firewalls (ISFW) | Cost-effective internal segmentation |

**Lead with two:** VMware NSX (hypervisor-enforced) + Illumio (agent-enforced) — they cover the
two main approaches.

> **NSX** isn't a strict acronym — VMware branding; N = Network, SX signals software-defined
> networking. It's VMware's network virtualization & security platform enabling the distributed
> firewall. Describe what it does rather than assert an acronym.

---

## PART 4 — MICROSEGMENTATION IN AWS (native)

The cloud is software-defined from the ground up — microseg is native, not bolted on.

1. **Security groups (primary)** — stateful firewalls at instance/ENI level = per-workload
   firewall. **Powerful trick: reference other security groups as the source, not IPs.** Identity-based.
   ```
   Web SG ──(443)──▶ App SG ──(8080)──▶ DB SG
      │                 │                  │
   only from ALB    only from Web SG   only from App SG
   ```
2. **NACLs** — stateless, subnet-level (coarser complement).
3. **AWS Network Firewall** — deeper east-west inspection between VPCs/subnets (IDS/IPS).
4. **VPC/subnet + TGW routing** — hard isolation; PCI physically unroutable to non-PCI.
5. **PrivateLink** — service-level access without opening network routes.
6. **Kubernetes Network Policies / service mesh** — pod-to-pod microseg within EKS.

### On-prem vs cloud
| Aspect | On-Prem | AWS/Cloud |
|---|---|---|
| Foundation | Flat networks, retrofit | Software-defined, native |
| Primary tool | VMware NSX, Illumio, Guardicore | Security groups (per-instance) |
| Enforcement point | Hypervisor vNIC / host agent | Instance/ENI (security group) |
| Identity-based rules | Via agents/NSX tags | SG-to-SG references (native) |
| East-west inspection | Palo Alto, F5 | AWS Network Firewall |
| Hard isolation | VLANs + firewalls | VPC/subnet + TGW route tables |
| Container-level | Harder | K8s Network Policies / service mesh |
| Difficulty | Harder (bolt-on) | Easier (built-in) |

**Key insight:** on-prem microseg is a bolt-on; in AWS it's native and default-capable. Shared
hardest step: **mapping app dependencies** before locking down.

---

## PART 5 — ZERO TRUST vs MICROSEGMENTATION

- **Zero Trust** = the overall security **philosophy/strategy** (identity, devices, access,
  data, network).
- **Microsegmentation** = one **technique** implementing the **network pillar** of Zero Trust.

**Microsegmentation is a subset of Zero Trust** — necessary but not sufficient. You could
microsegment perfectly and still fail Zero Trust with weak identity/over-privileged access.

```
┌─────────────────────────────────────────────────┐
│  ZERO TRUST (whole strategy) "never trust..."     │
│   ├─ Identity (MFA, SSO)                          │
│   ├─ Least privilege access                       │
│   ├─ Device verification                          │
│   ├─ Continuous monitoring                        │
│   ├─ Data protection                              │
│   └─ MICROSEGMENTATION ◀── the network pillar     │
└─────────────────────────────────────────────────┘
```

Analogy: Zero Trust = the whole building security policy (verify IDs at every door, keys only
to needed rooms, cameras everywhere); microsegmentation = specifically putting locked doors
between every room so a breach in one can't spread.

---

## PART 6 — MICROSEGMENTATION'S SIBLINGS IN ZERO TRUST

Other techniques at the same level, each implementing a different pillar:

| Pillar | Techniques (siblings of microsegmentation) |
|---|---|
| **Identity** | MFA, SSO, identity federation |
| **Access** | Least privilege (IAM), JIT access, PAM, ZTNA/SDP |
| **Device** | Device posture / endpoint compliance |
| **Network** | **Microsegmentation**, ZTNA |
| **Verification** | Continuous / adaptive (risk-based) authentication |
| **Data** | Encryption, data classification |
| **Visibility** | Continuous monitoring, analytics, logging |

- **MFA** — multiple proofs of identity (identity pillar).
- **Least privilege / JIT / PAM** — minimum, time-bound, and vaulted privileged access.
- **ZTNA / SDP** — replaces VPNs; users connect to specific apps, not the whole network. The
  closest cousin to microsegmentation (user→app vs microseg's workload→workload).
- **Device posture** — verify device health before access.
- **Adaptive auth** — re-evaluate trust on behavior/risk signals continuously.
- **Encryption** — protect the data itself.
- **Continuous monitoring** — log, detect, feed back into decisions.

Common thread: **remove implicit trust and limit what any entity can reach or do.**

---

## PIN TO YOUR PCI STORY

> "My PCI design is Zero Trust in practice — least-privilege IAM roles, short-lived SSO
> credentials, microsegmentation via security groups referencing each other and Transit Gateway
> route isolation so PCI can't reach non-PCI, east-west Network Firewall inspection assuming
> breach, and continuous monitoring with GuardDuty and CloudTrail. No implicit trust for internal
> traffic — every path is explicitly allowed and verified."

---

## CRISP INTERVIEW LINES

**Zero Trust:**
> "Zero Trust is 'never trust, always verify' — no user, device, or workload trusted by default,
> every request authenticated, authorized, and continuously verified. It replaces castle-and-moat,
> which failed because once inside, everything trusts you. Implement across pillars: identity
> (MFA/SSO), least privilege (short-lived, scoped), microsegmentation, continuous verification,
> and monitoring, assuming breach. In AWS: IAM Identity Center, scoped roles, security groups,
> Network Firewall, PrivateLink, GuardDuty. IAM itself is Zero-Trust-aligned — every call verified."

**Zero Trust vs microsegmentation:**
> "Zero Trust is the strategy across identity, access, devices, data, and network.
> Microsegmentation is one technique implementing the network pillar — isolating workloads to
> stop lateral movement. It's a subset: necessary but not sufficient. Zero Trust is the doctrine;
> microsegmentation is one weapon in it."

**On-prem platforms:**
> "Big on-prem microseg platforms: VMware NSX (hypervisor distributed firewall — the dominant
> one), agent-based Illumio and Akamai Guardicore (identity-based with flow mapping), and
> firewall/fabric-based Cisco ACI, Palo Alto, Fortinet. Lead with NSX and Illumio."

---

## ONE-LINE TAKEAWAYS

- **Zero Trust** = "never trust, always verify; assume breach." Pillars: identity (MFA/SSO),
  least privilege, microsegmentation, continuous verification, monitoring, data protection.
- **Microsegmentation** = fine-grained per-workload network isolation to stop lateral movement
  (east-west). On-prem: NSX/Illumio (bolt-on). AWS: security groups referencing each other +
  Network Firewall + TGW isolation (native).
- **Relationship** = microsegmentation is the network pillar of Zero Trust — necessary but not
  sufficient. Closest sibling = ZTNA (user→app vs workload→workload).
