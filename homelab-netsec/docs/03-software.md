# Software

## Platform

| Software | Version | Role |
| --- | --- | --- |
| Proxmox VE | 9.x | Hypervisor on all three hosts |
| VyOS | 1.5 (rolling) | Temporary edge router and NAT, routing lab |
| PAN-OS (Palo Alto VM-Series) | 11.1 | Firewall (VM-50, 30-day trial, deployed last) |

## Virtual machines

| VM | Host | OS | vCPU | RAM | VLAN | Role |
| --- | --- | --- | --- | --- | --- | --- |
| PA-VM01 | pve-edge | PAN-OS 11.1 (VM-50 Lite) | 2 | 4.5 GB | WAN, 10, 100 | Firewall |
| VYOS01 | pve-edge | VyOS 1.5 | 1 | 1 GB | 10, 100, 200 | Edge router / NAT |
| DC01 | pve-edge | Windows Server 2025 (Desktop) | 2 | 3 GB | 20 | First DC, DNS, DHCP |
| NPS01 | pve-edge | Windows Server 2025 (Desktop) | 2 | 3.5 GB | 20 | RADIUS + Duo proxy |
| CA01 | pve-client | Windows Server 2025 (Core) | 2 | 2 GB | 20 | AD Certificate Services |
| DC02 | pve-client | Windows Server 2025 (Core) | 2 | 2.5 GB | 20 | Second DC |
| JUMP01 | pve-client | Windows 11 Enterprise + RSAT | 2 | 4 GB | 30 | Admin jump box |
| CLIENT01 | pve-client | Ubuntu 24.04 Server | 2 | 2 GB | 30 | 802.1X test client (USB NIC passed through to switch port 5) |
| LNX01 | pve-client | Ubuntu 24.04 Server | 1 | 1.5 GB | 20 | AD-joined Linux member |
| SEC01 | pve-sec | Ubuntu 24.04 Server + Docker | 4 | 12 GB | 40 | Wazuh SIEM |
| KALI01 | pve-sec | Kali Linux | 2 | 4 GB | 50 | Attack box |

Every Windows VM uses the VirtIO SCSI controller, so you load that driver during install, and the QEMU guest agent.

## SIEM and detection

| Tool | Where | Purpose |
| --- | --- | --- |
| Wazuh | SEC01 (Docker, single-node) | SIEM: Windows events, Sysmon, firewall syslog |
| Sysmon (SwiftOnSecurity config) | DC01, NPS01, Windows clients | Process, network, and DNS telemetry |
| Suricata | SEC01 (planned) | IDS on the switch mirror port |

## Identity and access

| Tool | Purpose |
| --- | --- |
| Microsoft NPS | RADIUS server for wired 802.1X (EAP-TLS) and device admin auth |
| AD Certificate Services | Machine and user certs, EAP-TLS, auto-enrollment |
| Duo Authentication Proxy | MFA for admin logins and VPN, kept off the wired 802.1X path on purpose |

## Attack and validation (lab-only, on Kali)

Standard open-source AD assessment tooling, used to build detections and prove they fire. It stays inside the lab. I'll add the specific repos here as each one goes into use, next to the detection it's meant to trigger.

## Why these

Proxmox over ESXi or Hyper-V: it's free, the Linux bridge and Open vSwitch support give me something real to practice on, and it handles USB NICs better than Hyper-V does on a laptop.

Wazuh over Splunk Free or a vendor SIEM: no daily ingest cap, agents for Windows and Linux, and it already ships rules for Windows events, Sysmon, and PAN-OS.

Server 2025, Windows 11 Enterprise, and Ubuntu LTS: all free or free evals, and current enough to look like a real environment.
