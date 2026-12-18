# Home Network Security Lab

I'm building an enterprise-style security lab on four old laptops and a managed switch, and documenting it as I go. Active Directory, 802.1X with RADIUS, PKI, a Palo Alto firewall, and a Wazuh SIEM.

This repo is the build log. What I built, what it runs on, and every problem I hit with the fix that actually worked. It's a work in progress and it updates as the lab grows.

Status: the platform, Active Directory, and the SIEM are up. Certificate services, GPO hardening, and 802.1X are next.

A note on values: usernames and passwords are placeholders or left out, and the subnets are RFC1918 lab addresses. Swap in your own.

## Why I'm building it

I wanted hands-on reps with the things I operate as a network security engineer, in an environment I can break without consequences:

- Active Directory done properly: forest design, OUs, a tiered admin model, DNS, DHCP
- Network access control with 802.1X and EAP-TLS, NPS as the RADIUS server, dynamic VLAN assignment, and a quarantine VLAN for failures
- MFA with Duo in front of admin logins and VPN. I deliberately kept it off the wired 802.1X path, and there's a reason, in the [issues log](docs/05-issues.md)
- PKI with AD Certificate Services: machine and user certs, auto-enrollment, and cert-based auth for a Linux client, which is the harder and more realistic case
- A Palo Alto VM as the gateway between every VLAN, with VyOS standing in until I start the 30-day trial
- OSPF and BGP between VyOS and containerized FRR routers
- Detection with Wazuh collecting Windows events, Sysmon, and firewall logs, then building detections and proving them against real attacks

## How it's wired

```
                 Home router / internet
                          |
         +----------------+----------------+
         |        802.1Q trunk (VLAN 1 + lab VLANs)
   +-----------+     +-----------+     +-----------+
   | pve-edge  |     | pve-client|     |  pve-sec  |
   | Lenovo A  |     | Lenovo B  |     |   ASUS    |
   | 16 GB     |     | 16 GB     |     |   24 GB   |
   +-----------+     +-----------+     +-----------+
   PA / VyOS /       CA / DC02 /       Wazuh SIEM /
   DC01 / NPS01      JUMP / client     Kali
         |                |                 |
         +--------- Zyxel ES-2108 ----------+
                    (managed switch,
                 802.1X authenticator)
                          |
                 CLIENT01 (physical 802.1X client, port 5)
```

Every VLAN routes through the firewall, so all the inter-VLAN traffic hits a security policy and shows up in the logs and the SIEM. The full plan is in [network design](docs/02-network-design.md).

## What's in here

| File | What it covers |
| --- | --- |
| [docs/01-hardware.md](docs/01-hardware.md) | The physical kit and what each box does |
| [docs/02-network-design.md](docs/02-network-design.md) | VLANs, IP plan, topology, and the Google Wifi routing problem |
| [docs/03-software.md](docs/03-software.md) | Operating systems, versions, the VM list, tooling |
| [docs/04-build-log.md](docs/04-build-log.md) | Day-by-day account of what got built |
| [docs/05-issues.md](docs/05-issues.md) | Every problem I ran into, with the symptom, the cause, and the fix |
| [docs/06-roadmap.md](docs/06-roadmap.md) | What's coming next |

## Following along

The [build log](docs/04-build-log.md) and the [issues log](docs/05-issues.md) change the most. If you're building something similar, read the issues log first. That's where the time actually went, and most of it isn't in anyone's tutorial.

## One rule

This is an isolated lab. The attack tooling in [software](docs/03-software.md) runs inside it and nowhere else.
