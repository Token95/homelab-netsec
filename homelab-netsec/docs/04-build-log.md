# Build Log

Chronological, oldest first. This is what actually happened each session, detours included.

---

## Day 1 — Planning

Scoped the lab: an isolated environment to practice AD, 802.1X and RADIUS, PKI, a next-gen firewall, and a SIEM.

The early calls that shaped everything after:

- Three laptops as Proxmox hosts instead of one big server, because that forces real networking between physical nodes.
- Start the Palo Alto trial last. The VM-50 trial runs 30 days, so building AD, PKI, NPS, and the SIEM behind a temporary VyOS edge first means the clock only burns on work that actually needs the firewall. OPNsense is the planned permanent replacement when the trial ends.
- Keep Duo off the wired 802.1X path. Full reasoning in [issue #0](05-issues.md).

## Day 2 — Hardware

Locked the specs: two Lenovo laptops at 16 GB, one ASUS at 24 GB, and a third Lenovo as the management PC that stays untouched.

The ASUS can't run Windows 11 (unsupported CPU, no TPM), so instead of being a client it became a Proxmox host and the home for the SIEM. With 24 GB there and 16 GB on each Lenovo, the full VM set fits across the three hosts.

## Day 3 — Platform and networking

Installed Proxmox VE 9 on all three hosts and built the switching layer.

- Proxmox installed on pve-edge, pve-client, pve-sec.
- Network cleanup. The first installs landed on the wrong subnet and one picked up a default hostname. Fixed both from the console. Issues [#2](05-issues.md), [#4](05-issues.md), [#5](05-issues.md).
- Zyxel configured: management IP, VLANs 10 through 200 created, ports 2-4 as tagged trunk members, port 1 to the home router as untagged VLAN 1, config saved.
- VLAN-aware bridges on all three hosts.
- Proved the trunk. Test containers on VLAN 10 across two different hosts pinged each other through the switch. This is the single most important check, because everything else depends on tagged traffic crossing the switch correctly.
- Built the VyOS edge: VLAN gateways for 10-99, source NAT for 10.10.0.0/16, default route to the home router. A test container on VLAN 20 reached the internet and resolved DNS through it.

## Day 4 — Active Directory

Built DC01 and stood up the domain.

- DC01 (Windows Server 2025) built, after a detour over the wrong Windows ISO and UEFI boot timing. Issues [#6](05-issues.md), [#7](05-issues.md), [#8](05-issues.md).
- Promoted to the first DC for ad.homelab.internal (NetBIOS HOMELAB), all FSMO roles.
- DNS: forwarders to public resolvers, reverse zones for VLANs 10-99.
- Time sync: the PDC emulator points at external NTP, which matters for Kerberos later.
- DHCP: scopes for VLANs 30, 50, and 99, relayed by VyOS. A VLAN 30 test client pulled an address and resolved names. Scope creation hit a typo, [issue #9](05-issues.md).
- OU structure and groups, built around a tiered admin model, plus a tier-0 admin account. Account and group name typos, issues [#10](05-issues.md) and [#11](05-issues.md).

## Day 5 — RADIUS server and SIEM

Built NPS01 and the Wazuh SIEM, and fought a flaky NIC the whole way.

- Fixed the NIC hang first. pve-edge's onboard Intel NIC threw constant "Detected Hardware Unit Hang" errors and dropped the host, which took VyOS and the whole lab's internet down with it. Moved the bridge to a USB adapter. [Issue #12](05-issues.md).
- NPS01 built and domain-joined into OU=Infrastructure,OU=Servers.
- SEC01 (Ubuntu plus Docker) built, after two failed network installs. Installed offline instead. [Issue #13](05-issues.md).
- Wazuh deployed single-node in Docker.
- Agents on DC01 and NPS01. The first attempt left the manager address at 0.0.0.0, [issue #14](05-issues.md), and the MSI needed a .msi extension, [issue #15](05-issues.md).
- Sysmon on both servers with the SwiftOnSecurity config, wired into the agents.
- Audit policy. DC01 was only logging successful logons, so I turned on failure auditing for Credential Validation and Kerberos. [Issue #16](05-issues.md).
- Proved detection end to end. A wrong-password test from NPS01 produced Kerberos failure events (4771) in Wazuh.
- Remote access. Set up RDP and SSH through VyOS port forwards, since the noVNC console can't paste. [Issue #18](05-issues.md).
- Changed the Wazuh admin password off the default, which turned into a fight over cert and config paths that don't match Wazuh's generic docs. [Issue #17](05-issues.md).

Snapshots taken across all the VMs.

## Day 6 — Certificate Authority

Built the CA and stood up PKI, with the revocation side done properly before issuing anything.

- Added two USB drives to the stack and parked them. The 2TB isn't detected yet, probably a power issue on a drive that size over USB. Both are spinning disks, so they're for backups and cold archive, not the live SIEM index. [Issue #24](05-issues.md).
- Built CA01 on Server 2025 Core. Domain-joined it with sconfig, which takes network settings one field at a time and wants the domain-qualified username for the join. Issues [#21](05-issues.md) and [#22](05-issues.md).
- Stood up an Enterprise Root CA (homelab-Root-CA, RSA 4096, SHA256, 10-year root). The config step needs Enterprise Admins, not just Domain Admins. [Issue #19](05-issues.md).
- Set up CDP and AIA over HTTP before issuing a single cert, so the URLs get baked into every certificate. Did it the other way and you're reissuing later. IIS on CA01 serves the CRL, with a pki DNS alias and double-escaping on for delta CRLs. [Issue #20](05-issues.md).
- Published two templates from DC01's management tools: a duplicated Workstation Authentication for machine certs, and the built-in RAS and IAS Server for NPS.
- Set CA01's timezone, which had defaulted three hours off and would have skewed its events in the SIEM. [Issue #23](05-issues.md).
- Added an RDP port forward for CA01 so the console stops being a bottleneck.

Snapshot taken. The audit GPO from Day 5 is still a manual auditpol change until it's turned into a GPO, which is first up next session.

---

Next up is the certificate autoenrollment GPO, then 802.1X with EAP-TLS. See the [roadmap](06-roadmap.md).
