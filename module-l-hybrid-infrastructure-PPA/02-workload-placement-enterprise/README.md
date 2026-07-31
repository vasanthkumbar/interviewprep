# Enterprise Workload Placement

## Decision Framework (Real Enterprise)

```
For each workload, answer:

1. CAN it run in cloud? (technical feasibility)
   ├── Application compatible? (OS, dependencies, licensing)
   ├── Data allowed in cloud? (regulatory, sovereignty)
   ├── Network latency acceptable? (how far from on-prem dependencies?)
   └── If NO to any: stays on-prem (retain)

2. SHOULD it run in cloud? (business case)
   ├── Elasticity needed? (variable demand → cloud wins)
   ├── Innovation needed? (managed services, AI, analytics → cloud wins)
   ├── Cost comparison: on-prem TCO vs cloud monthly?
   ├── Hardware refresh due? (avoid CapEx by migrating)
   └── If benefits outweigh effort: migrate

3. HOW should it run in cloud? (approach)
   ├── As-is? → Rehost (VM → EC2)
   ├── With improvements? → Replatform (self-managed DB → RDS)
   ├── Completely redesigned? → Refactor (monolith → containers)
   └── Replaced by SaaS? → Repurchase (on-prem Exchange → M365)
```

## Common Enterprise Workload Types

| Workload | Typical Decision | Why |
|----------|-----------------|-----|
| Web applications | Cloud (replatform) | Elastic, managed services |
| Databases | Cloud (replatform to managed) | Automated backups, scaling, HA |
| File shares | Cloud (S3/EFS) or retain (if latency-sensitive) | Depends on access patterns |
| Active Directory | Hybrid (on-prem + cloud sync) | Foundation for both environments |
| Mainframes | Retain (or long-term modernize) | Too complex to migrate quickly |
| Dev/test | Cloud (first candidates) | Easy, low risk, cost savings |
| Batch processing | Cloud (spot/preemptible) | 70-90% cost savings |
| AI/ML | Cloud (GPU on demand) | No GPU CapEx, scale for training |
| VDI (virtual desktops) | Cloud (WorkSpaces/AVD) or retain | Depends on latency + licensing |
| ERP (SAP, Oracle) | Case-by-case | Complex, specialist required |
| VOIP/telephony | Often retain | Latency-sensitive, physical PBX |
| IoT/manufacturing | Edge + cloud (hybrid) | Real-time local, analytics in cloud |

## On-Prem Infrastructure Knowledge (Must Know)

```
Physical layer:
├── Data centers: power, cooling, physical security
├── Servers: rack-mount, blade, converged (VxRail, Nutanix)
├── Storage: SAN (FC, iSCSI), NAS (NFS, CIFS), hyper-converged
├── Networking: core/distribution/access switches, spine-leaf
└── Firewalls: Palo Alto, Fortinet, Checkpoint (L7 inspection)

Virtualization:
├── VMware vSphere/ESXi (dominant in enterprise)
├── Hyper-V (Microsoft shops)
├── KVM (Linux, open-source)
├── vCenter: management, vMotion, DRS, HA
└── Cloud extension: VMware Cloud on AWS, Azure VMware Solution

Enterprise services:
├── Active Directory: identity, DNS, Group Policy
├── DNS: AD-integrated, split-horizon
├── DHCP: IP assignment
├── Certificate Authority: internal PKI (cert issuance)
├── SCCM/Intune: endpoint management, patching
├── Backup: Veeam, Commvault, NetBackup
└── Monitoring: Zabbix, Nagios, SolarWinds, PRTG
```

## VMware to Cloud Migration Patterns

```
VMware is the most common on-prem platform in enterprise.

Options:
├── Rehost: VMware VM → EC2 (AWS Application Migration Service)
│   └── Same OS/app, different hypervisor. Minimal change.
│
├── VMware Cloud on AWS (VMC):
│   ├── Run vSphere IN AWS (same tools, same VMs)
│   ├── Pro: no refactoring, familiar management (vCenter)
│   ├── Con: expensive, still managing VMs (not cloud-native)
│   └── Use: quick migration with minimal change
│
├── Azure VMware Solution (AVS):
│   ├── Same concept on Azure
│   └── If Microsoft-heavy environment
│
├── Modernize: VM → Container (ECS/EKS/AKS)
│   ├── Re-package app into container
│   ├── Biggest long-term benefit
│   └── Most effort (but eliminates VM management)
│
└── Lift-and-optimize: VM → EC2 + managed services
    ├── VM → EC2 (compute)
    ├── Self-managed DB → RDS (database)
    ├── Self-managed middleware → managed equivalent
    └── Best balance of effort vs benefit
```

## Key Interview Points

1. "Not everything goes to cloud. Design for coexistence. Hybrid is permanent for most enterprises."
2. "VMware is dominant on-prem. I know: vSphere, vCenter, vMotion. Migration paths: VMC, rehost, modernize."
3. "Decision framework: CAN it move (technical), SHOULD it move (business), HOW does it move (strategy)."
4. "First candidates: dev/test (easy win), web apps (elastic), batch (Spot savings)."
5. "Retain: mainframes, latency-sensitive manufacturing, regulatory-locked. Connect via DX/ER."
6. "Active Directory is the hybrid linchpin: on-prem + cloud sync (Entra Connect / AD Connector). Identity bridges both worlds."
