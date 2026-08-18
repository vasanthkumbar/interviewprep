# IPMI, ILOM, SNMP (Hardware Management & Monitoring)

## IPMI (Intelligent Platform Management Interface)
```
WHAT: hardware-level remote management of physical servers.
Works when: server OFF, OS crashed, disk failed.
Access: separate network port (out-of-band management).

CAN DO:
├── Power on/off/reboot remotely
├── Console access even when OS is dead
├── BIOS/firmware settings
├── Hardware health (temperature, fans, disks, PSU)
└── Mount virtual media (ISO for OS install)

VENDOR IMPLEMENTATIONS (same concept, different name):
├── Dell: iDRAC
├── HP: iLO
├── Oracle/Sun: ILOM
├── Supermicro: BMC
├── Lenovo: XCC/IMM
├── Cisco UCS: CIMC
└── All use IPMI underneath.

AWS: not needed. AWS manages hardware. You never touch it.
ON-PREM: essential for remote data center management.
```

## SNMP (Simple Network Management Protocol)
```
WHAT: monitor and manage network devices (routers, switches, firewalls, servers).
DOES: collect metrics (CPU, memory, bandwidth, errors, uptime, temperature).

HOW:
├── Agent: runs on device, exposes metrics
├── Manager (NMS): polls agents (Nagios, PRTG, SolarWinds)
├── Trap: device pushes alert to manager (link down, CPU critical)
└── OID/MIB: defines available metrics (tree structure)

VERSIONS:
├── v1/v2c: community string (plain text password). Insecure.
├── v3: encrypted + authenticated. Use only this.
└── Modern: replace with Prometheus/CloudWatch.

AWS EQUIVALENT: CloudWatch (no SNMP needed in cloud).
ON-PREM: Cisco/Juniper switches still use SNMP for metrics.
```
