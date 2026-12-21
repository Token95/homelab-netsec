# Hardware

The whole lab runs on three laptops, one managed switch, and a few USB network adapters. A fourth laptop is my management machine and never gets touched by the lab.

## Compute

| Host | Hardware | RAM | Role | OS |
| --- | --- | --- | --- | --- |
| pve-edge | Lenovo laptop | 16 GB | Firewall, edge router, first DC, RADIUS | Proxmox VE 9 |
| pve-client | Lenovo laptop | 16 GB | CA, second DC, jump box, test clients | Proxmox VE 9 |
| pve-sec | ASUS laptop | 24 GB | SIEM, attack box | Proxmox VE 9 |
| Management PC | Lenovo laptop | n/a | Browser and SSH/RDP only | Windows, unchanged |

The three lab hosts run Proxmox VE 9 as standalone nodes right now. I'll cluster them once the networking settles, since three nodes keep quorum when one is down.

The ASUS has the most RAM, so it runs the SIEM. Keeping Wazuh on its own box means it keeps collecting logs even when I break one of the other two hosts, which is the whole point of having a SIEM.

The ASUS can't run Windows 11 (unsupported CPU, no TPM 2.0). Proxmox needs neither, so instead of being a client it became a full hypervisor.

## Networking

| Device | Details |
| --- | --- |
| Zyxel ES-2108 | 8-port managed Fast Ethernet switch. VLAN trunking, 802.1X authenticator, port mirroring. |
| USB Ethernet adapters (x3) | ASIX AX88179A chipset, generic cdc_ncm driver. |
| Home router | Google Wifi. It can't add static routes, and that single fact shaped the whole management design (see [issues](05-issues.md)). |

### Why the USB adapters

The laptops have one built-in Ethernet port each. The lab needs each host trunked to the switch with several VLANs on it, plus a spare physical port to pass through to the 802.1X test client. USB gigabit adapters cover the shortfall.

They also solved a problem I didn't expect. On pve-edge, the onboard Intel NIC (e1000e driver) threw constant "Detected Hardware Unit Hang" errors under load and dropped the entire host, which took VyOS and the whole lab's internet with it. Moving its bridge onto a Realtek USB adapter fixed it. The full story is [issue #12](05-issues.md).

## Cost

Close to nothing past what I already owned. The only money went on USB Ethernet adapters at about $15 each and some patch cables. Everything else is repurposed hardware and free or eval software.
