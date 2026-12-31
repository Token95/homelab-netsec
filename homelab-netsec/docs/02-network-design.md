# Network Design

## VLANs and the IP plan

The firewall is the gateway for every user and server VLAN, so all the inter-VLAN traffic crosses a security policy and lands in the logs. Since Day 10, OPNsense (FW02) is the gateway for VLANs 20, 30, 40 and 50, over transit VLAN 100 (VyOS 10.10.100.1, FW02 10.10.100.2). VyOS kept the home-network edge, NAT, VLAN 10 (management) and VLAN 99 (quarantine) until Dec 28, when a Cisco ISR4331 (RTR01) took over the same job with the same addresses. A Catalyst 3560G (SW01) replaced the Zyxel the same day. The Palo Alto ran for one night (Day 9) and was removed on Dec 24.

Since Dec 30, RTR01 reaches SW01 over an LACP bundle, Po2: RTR01 Gi0/0/1 (copper) and Gi0/0/2 (SX fiber) to SW01 Gi0/6 and Gi0/25. The .10, .99 and .100 subinterfaces sit on Po2. Either link can drop without losing traffic. RTR01's management port (GE 0, Mgmt-intf VRF, 192.168.86.15) goes to SW01 Gi0/23 for out-of-band SSH.

| VLAN | Name | Subnet | Gateway | What lives there |
| --- | --- | --- | --- | --- |
| 10 | MGMT | 10.10.10.0/24 | 10.10.10.1 | Hypervisor mgmt, switch, firewall mgmt |
| 20 | SERVERS | 10.10.20.0/24 | 10.10.20.1 | DC01 .10, DC02 .11, CA01 .20, NPS01 .30 |
| 30 | CLIENTS | 10.10.30.0/24 | 10.10.30.1 | Workstations (802.1X authorized), jump box |
| 40 | SECURITY | 10.10.40.0/24 | 10.10.40.1 | Wazuh (SEC01) .10 |
| 50 | RED | 10.10.50.0/24 | 10.10.50.1 | Kali, attack VMs |
| 99 | QUARANTINE | 10.10.99.0/24 | 10.10.99.1 | 802.1X failures. DHCP and internet blocked |
| 100 | TRANSIT | 10.10.100.0/29 | n/a | Firewall to VyOS, OSPF/BGP |
| 200 | ROUTE-LAB | 172.16.0.0/16 | VyOS | Containerlab FRR routers |

The domain is ad.homelab.internal. The .internal suffix is reserved for private use, so it can never collide with a real public domain.

## Topology

```
Home router / internet
        |
        | WAN (untagged, VLAN 1)
        |
   +---------+   802.1Q trunk    +------------- Zyxel ES-2108 -------------+
   | pve-edge|===================| mgmt 192.168.86.2 (V1), 10.10.10.2 (V10)|
   | nic0    |                   | ports 2-4: trunk (VLAN1 untag + tagged) |
   +---------+                   | port 1: home router (VLAN1 untag)       |
     | PA = gateway for          | port 5: CLIENT01 (802.1X)              |
     | VLANs 10-99               | port 6: VLAN 30 staging (no 802.1X)    |
     |                           | port 8: mirror (IDS, later)            |
     | VyOS = temp edge + NAT    +----------------------------------------+
     |                                 |                    |
   DC01, NPS01                    pve-client            pve-sec
   (VLAN 20)                      CA, DC02, JUMP,       SEC01 (Wazuh, VLAN 40)
                                  CLIENT01              Kali (VLAN 50)
```

Each host's single trunk cable carries the home LAN untagged on VLAN 1 plus every lab VLAN tagged. The firewall's outside interface sits on the untagged home LAN, and its inside interfaces are tagged subinterfaces.

## The Google Wifi problem

The home router is Google Wifi, and it can't add static routes. That's a real constraint, because my management PC lives on the home LAN (192.168.86.0/24) and can't reach the lab VLANs behind the firewall without a route the router refuses to accept.

Two things work around it:

1. Proxmox management stays on the home LAN permanently instead of moving onto VLAN 10. The three hypervisors are reachable straight from the management PC.
2. Everything else goes through port forwards on VyOS, locked to the management PC's address. RDP to the Windows VMs, SSH to the Linux VMs, and the Wazuh dashboard each forward from the VyOS edge address to the right internal host.

If I move the lab onto a router that supports static routes, or put a real firewall at the edge as the only gateway, this workaround goes away.

## Addressing

Host addresses mirror their final VLAN address where I can manage it. pve-edge is .11 on the home LAN and maps to 10.10.10.11 on MGMT, so the relationship stays obvious while I'm moving things around.
