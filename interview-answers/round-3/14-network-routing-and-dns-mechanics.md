# 14 — Network Routing & DNS Mechanics (How Traffic Reaches the Right VPC)

> The deep-dive that ties it together: how the destination IP is known (DNS first), then how
> Transit Gateway routes to the right account/VPC (association + propagation + CIDR). Key mantra:
> **name → IP (DNS) first, then route by that IP.**

---

## THE TWO-PHASE TRUTH

```
1. NAME RESOLUTION (DNS)  → turns a hostname into a destination IP    ("what IP?")
        │
2. ROUTING (route tables, TGW)  → uses that IP to move the packet     ("how to reach it?")
```

Routing never happens without an IP already in hand. DNS (or a pre-registered ALB target)
supplies the IP; routing moves the packet to it.

---

## PART 1 — HOW THE DESTINATION IP IS KNOWN (DNS first)

Every hop that crosses to a new destination starts with **name→IP resolution**, then routes.

### Sources of the destination IP
| Source | Example |
|---|---|
| **Public DNS (Route 53 public)** | User resolves `reservation.brand.com` → CloudFront / public ALB IP |
| **Private DNS (Route 53 private hosted zone)** | Service resolves `gdd.reservation.internal` → 10.1.8.30 |
| **ALB target group** | ALB already has backend targets' private IPs registered |
| **Service discovery** | Cloud Map / DNS returns service instance IPs |
| **Hybrid DNS (Route 53 Resolver)** | Resolves on-prem / cross-VPC names to their IPs |

All of these are fundamentally **name → IP resolution** (or pre-registration), which *precedes*
routing.

### The chain from the very start
```
User types  reservation.brand.com
   │
1. Public DNS (Route 53) → CloudFront / public ALB IP        [NAME→IP]
   │
2. Request routed to that public IP → hits ingress VPC ALB
   │
3. Ingress ALB → target group has backend IPs, OR private DNS
   resolves the workload's internal ALB name → 10.1.x.x       [NAME→IP]
   │
4. Now destination = 10.1.x.x → ingress route table → TGW
   │
5. TGW route table: 10.1.0.0/16 → reservation VPC attachment  [ROUTING]
   │
6. Inside reservation VPC → route table → internal ALB → presentation tier
   │
7. Presentation → business: private DNS resolves service names → IPs  [NAME→IP]
   → then routed
```

### Service-to-service (backend services)
```
Reservation service wants  gdd.reservation.internal
   │  Route 53 private hosted zone resolves it
   ▼
   internal ALB IP for GDD (e.g., 10.1.8.30)
   │  now it has the destination IP
   ▼
   routes to it
```
Even internal calls start with a **private DNS lookup**, then route.

---

## PART 2 — HOW TGW ROUTES TO THE RIGHT ACCOUNT/VPC

TGW routes by **destination IP** matched against its **route tables**, exactly like any router.
It "knows" because each VPC has a **unique CIDR** and the route table maps **CIDR → attachment**.

### The components
**Attachments** — each VPC connects to the TGW via an attachment (the "cable"):
```
TGW
 ├── Attachment 1 → Ingress VPC (Network account)
 ├── Attachment 2 → Reservation Workload VPC (10.1.0.0/16)
 ├── Attachment 3 → Other Workload VPC       (10.2.0.0/16)
 └── Attachment 4 → Shared Services VPC
```

**TGW route tables** — map destination CIDR → target attachment:
```
TGW Route Table (associated with ingress attachment):
  Destination        Target
  10.1.0.0/16   →    Attachment 2 (Reservation Workload VPC)
  10.2.0.0/16   →    Attachment 3 (Other Workload VPC)
```

### The path
```
Packet destined for 10.1.5.20
   → ingress VPC route table: "10.1.0.0/16 → TGW"
   → TGW route table: "10.1.0.0/16 → Attachment 2"
   → out Attachment 2 → Reservation Workload VPC
   → VPC route table + subnet routing → internal ALB → presentation tier
```

"How it knew" = the destination CIDR (10.1.0.0/16) matched a route pointing at the reservation
VPC's attachment.

---

## PART 3 — ASSOCIATION vs PROPAGATION (the precise mechanics)

Two concepts control TGW routing — and also enforce segmentation:

```
Association  = "which route table does this attachment look at?"
               (each attachment is associated with ONE TGW route table)

Propagation  = "which routes appear in that route table?"
               (attachments propagate their CIDRs into route tables,
                populating the destination→attachment entries)
```

- **Propagation** auto-advertises a VPC's CIDR into a route table (or add **static routes** for
  explicit control).
- **Association** decides which route table an attachment's incoming traffic is evaluated against.

### How this ENFORCES segmentation (the PCI pattern)
By controlling which attachments associate with / propagate into which route tables, you control
reachability:
```
Ingress route table:    has routes to ALL workload VPCs   → ingress can reach workloads
Workload route table:   ONLY routes to shared services /  → workloads canNOT reach
                        egress (NOT to other workloads)      each other
```
Everything attaches to the same TGW, but **route-table associations control actual
reachability** — so PCI can be physically unroutable to non-PCI. TGW "knows what's allowed" by
which routes exist in which table.

---

## PART 4 — THE CRITICAL PREREQUISITE: UNIQUE CIDRs

The entire mechanism depends on **non-overlapping CIDRs**. If two VPCs shared a CIDR, TGW
couldn't tell them apart (ambiguous destination) — the overlapping-CIDR problem. That's why
**IPAM and disciplined address planning** matter up front (retrofitting is painful).

Fixes when overlap exists: re-IP one side, NAT to present non-overlapping ranges, PrivateLink for
specific services, or isolate them (separate route tables) if they never need to talk.

---

## CRISP INTERVIEW LINES

**How is the destination IP known?**
> "Through DNS resolution, which always precedes routing. The user resolves the public name via
> Route 53 to the CloudFront or public ALB IP. At the ingress ALB, the backend IP comes from the
> ALB's target group or a Route 53 private hosted zone resolving the workload's internal ALB name
> to its private IP. Only once there's a destination IP does routing happen. Same for
> service-to-service — the Reservation service resolves GDD's private DNS name to an IP first,
> then routes. DNS answers 'what IP', routing answers 'how to reach it'."

**How does TGW reach the right VPC?**
> "TGW routes by destination IP against its route tables. Each VPC has a unique CIDR and attaches
> to the TGW; the route table maps CIDR to attachment, so traffic for 10.1.0.0/16 goes out the
> reservation VPC's attachment. Routes populate via propagation or static entries. Association
> decides which route table an attachment uses; propagation decides which routes are in it. That's
> also how I enforced segmentation — controlling associations and propagations so ingress could
> reach the workload but workloads couldn't reach each other. It all depends on non-overlapping
> CIDRs, which is why disciplined IP planning with IPAM matters."

---

## ONE-LINE TAKEAWAY

**Name→IP first (DNS: public Route 53 for the edge, private hosted zones / ALB target groups /
Route 53 Resolver internally), then route by that IP. TGW routes on destination CIDR via route
tables mapping CIDR→attachment; routes populate by propagation or static entries; association =
which table an attachment uses, propagation = which routes are in it. Controlling
association/propagation enforces segmentation (PCI unroutable to non-PCI). All requires
non-overlapping CIDRs — hence IPAM.**
