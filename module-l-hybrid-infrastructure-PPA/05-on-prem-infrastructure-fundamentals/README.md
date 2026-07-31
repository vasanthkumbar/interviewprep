# On-Premises Infrastructure Fundamentals

## Why You Need This

```
This role: "cloud-based AND on-premises infrastructure solutions"
You MUST understand both sides to design hybrid architectures.
```

## Compute (Servers)

```
Physical servers:
├── Rack servers (1U, 2U): Dell PowerEdge, HPE ProLiant
├── Blade servers: dense, shared chassis (HPE BladeSystem, Cisco UCS)
├── Converged/HCI: compute + storage + networking in one box
│   ├── Nutanix (most popular HCI)
│   ├── Dell VxRail (VMware + Dell)
│   └── HPE SimpliVity
└── GPU servers: NVIDIA DGX for AI training

Virtualization:
├── VMware vSphere/ESXi: 80% market share in enterprise
├── vCenter: management plane (like AWS console for VMware)
├── Clusters: multiple ESXi hosts pooled
├── vMotion: live migrate VMs between hosts (no downtime)
├── HA: auto-restart VMs on another host if one fails
├── DRS: distribute VMs across hosts for balance
└── Templates: golden images (like AMIs)
```

## Storage

```
Types:
├── SAN (Storage Area Network): block storage over FC or iSCSI
│   ├── Dell PowerStore, NetApp, Pure Storage
│   ├── High performance (databases, VMs)
│   └── Expensive, requires expertise
├── NAS (Network Attached Storage): file storage over NFS/CIFS
│   ├── NetApp, Dell Isilon
│   ├── File shares, home drives, media
│   └── Simpler than SAN
└── HCI (Hyper-Converged): storage built into compute nodes
    ├── Nutanix, vSAN
    ├── Scales by adding nodes
    └── Simpler, modern approach

Cloud equivalent mapping:
├── SAN block → EBS / Azure Managed Disk
├── NAS file → EFS / Azure Files
├── Object → S3 / Azure Blob
└── HCI → not directly mapped (cloud is already converged)
```

## Networking (On-Prem)

```
Architecture: spine-leaf (modern) or core/distribution/access (traditional)

Spine-leaf:
├── Spine switches (top): high-bandwidth interconnect
├── Leaf switches (bottom): connect to servers
├── Every leaf connects to every spine (non-blocking)
└── Scales horizontally (add more leafs for more servers)

Key components:
├── Core switches: backbone (high-speed, L3)
├── Distribution switches: VLAN routing, policy
├── Access switches: server connectivity (L2)
├── Firewalls: Palo Alto, Fortinet (L7 inspection)
├── Load balancers: F5 BIG-IP, Citrix ADC (on-prem LB)
├── WAN routers: connect to internet/MPLS/DX
└── Out-of-band management: iDRAC, iLO (remote console)

VLANs: network segmentation (like subnets in cloud)
├── VLAN 10: production servers
├── VLAN 20: development
├── VLAN 30: management
├── VLAN 100: DMZ (internet-facing)
└── Firewall rules between VLANs (like NACLs/SGs)
```

## Enterprise Services (On-Prem)

```
Active Directory:
├── User authentication + authorization
├── Group Policy: enforce settings on all domain PCs
├── DNS: AD-integrated (servers register automatically)
├── Certificate Authority: internal PKI
└── Syncs to cloud: Entra Connect (Azure) / AD Connector (AWS)

Patching:
├── WSUS (Windows Server Update Services): Windows patches
├── SCCM/Intune: endpoint management (deploy software, patches)
├── Satellite/Ansible: Linux patching
└── Cloud equivalent: SSM Patch Manager, Azure Update Management

Backup:
├── Veeam: VMware backup (most popular in enterprise)
├── Commvault: multi-platform (physical, virtual, cloud)
├── NetBackup: legacy enterprise (Veritas)
└── Cloud equivalent: AWS Backup, Azure Backup

Monitoring:
├── Zabbix: open-source (infrastructure monitoring)
├── Nagios: open-source (legacy, still widely used)
├── SolarWinds: commercial (network + server monitoring)
├── PRTG: network monitoring
└── Cloud equivalent: CloudWatch, Azure Monitor, Datadog
```

## Key Interview Points

1. "I understand both sides: VMware/vSphere on-prem, and AWS/Azure in cloud. I design the bridge."
2. "VMware is 80% of enterprise virtualization. I know vCenter, vMotion, DRS, HA, templates."
3. "On-prem networking: VLANs for segmentation, spine-leaf for scale, Palo Alto for inspection."
4. "AD is the identity bridge: on-prem source of truth, synced to cloud (Entra Connect / AD Connector)."
5. "Storage: SAN for databases (performance), NAS for file shares, HCI for modern converged."
6. "Migration: VMware VM → EC2 (rehost), or VM → container (modernize). Both paths valid."
