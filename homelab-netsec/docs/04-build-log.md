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

## Day 7 — Autoenrollment, audit policy, and 802.1X end to end (almost)

Got PKI handing out certs on its own, finished the audit GPO, configured both ends of 802.1X, and built the Linux client. The last step, the client actually authenticating on port 5, didn't land before I stopped.

- Autoenrollment GPO (SEC-PKI-Autoenrollment) linked at the domain root, AEPolicy 7. It didn't issue anything at first because the CA was publishing the built-in Workstation Authentication template instead of my duplicate. [Issue #26](05-issues.md).
- The built-in RAS and IAS Server template is version 1 and can't autoenroll, so I duplicated it as Homelab NPS Server. NPS01 also turned out never to have been in the RAS and IAS Servers group. Issues [#25](05-issues.md) and [#27](05-issues.md).
- Verified: CA01 has its Homelab Workstation Auth cert, NPS01 has both the workstation cert and the NPS server cert, all chaining to homelab-Root-CA.
- Finished SEC-Audit-Advanced. It existed from an earlier session but was missing process creation, account management, policy change, privilege use, DS access, and CA auditing. Turning on the subcategory override switched off the old defaults, so everything has to be in the GPO. Turned on CA auditing with `certutil -setreg CA\AuditFilter 127`. [Issue #28](05-issues.md).
- Proved it with a create, add-to-Domain-Admins, remove, delete chain on a throwaway account (4720, 4728, 4729, 4726).
- Switch: changed the admin password, found its home-LAN management IP had never actually been set (still the factory 192.168.1.1), fixed it, and gave it a second management IP on VLAN 10 (10.10.10.2) so it can reach NPS01 through VyOS. [Issue #29](05-issues.md).
- NPS: added the switch as a RADIUS client and wrote the Wired-8021X-EAP-TLS network policy. AD group NAC-Wired-Computers, NAS port type Ethernet, EAP-TLS only, and the three tunnel attributes for dynamic VLAN 30.
- Switch side: RADIUS server pointed at NPS01, 802.1X on globally and active on port 5 only. The trunks stay out of it. [Issue #30](05-issues.md).
- CLIENT01 built as an Ubuntu 24.04 Server VM on pve-client with a USB Ethernet adapter passed straight through, so it owns a physical switch port like a real desktop would. Built it on port 6 as a VLAN 30 staging port.
- Joined it to AD with realmd/sssd after a wrong-password detour, and fixed the computer object's short dNSHostName. Issues [#31](05-issues.md) and [#32](05-issues.md).
- Machine cert the way you do it for non-Windows devices: key and CSR generated on the client, submitted by an admin against a Linux Homelab Machine template, signed cert copied back. The private key never left the box. Then mapped it to the computer account with altSecurityIdentities, because offline-request certs fail the 2025 strong-mapping enforcement without it. [Issue #33](05-issues.md).
- netplan wired 802.1X config with the cert, key, and root CA. [Issue #34](05-issues.md).
- Wazuh agent on CLIENT01, pinned to the manager's version (4.14.9) with `apt-mark hold` so a routine upgrade can't push it ahead of the manager. It's reading the systemd journal, so the 802.1X supplicant's logs land in the SIEM next to NPS's, and the CIS Ubuntu 24.04 benchmark ran on first start.
- Stopped at the test. The client times out with no EAP request from the switch, and NPS logged nothing. [Issue #35](05-issues.md), still open.

Snapshots taken.

## Day 8 — 802.1X works, and the SIEM gets fixed

Finished the 802.1X test, then found out the SIEM hadn't been indexing alerts, and spent a good part of the night on that.

- 802.1X EAP-TLS works on port 5. CLIENT01 authenticates with its machine cert, validates NPS01's cert against the lab root, and NPS logs 6272. It took three fixes: removing a second NIC that bypassed NAC, fixing the switch's per-interface routing so RADIUS could leave on VLAN 10, and applying the missing HOST SPN. [Issue #35](05-issues.md), closed.
- Port 5 fails closed. With no auth, the client gets nothing.
- Wrote custom Wazuh rules for NPS grants (100200) and denials (100201). [Issue #36](05-issues.md).
- Found the SIEM wasn't indexing anything. Filebeat was getting a 401 from the indexer because the admin password had drifted between three places. Reset it properly and alerts flowed again. [Issue #37](05-issues.md).
- Negative test: pulled CLIENT01 from NAC-Wired-Computers, it got denied and the level 8 alert fired, then put it back and it was granted again.
- Account lockout policy: 10 attempts, 15-minute lockout and window. Tested on a throwaway account and 4740 reached Wazuh. The test showed DC01 isn't auditing failed Kerberos and NTLM password checks. [Issue #38](05-issues.md).
- Rotated the RADIUS shared secret, which had been exposed. NPS needed a service restart to pick up the new one. [Issue #39](05-issues.md).

## Day 9 — The Palo Alto goes in

Closed out the audit gap from Day 8, got CA01 into the SIEM, then put the Palo Alto in front of every server and client VLAN.

- Added the Account Logon subcategories and Network Policy Server to SEC-Audit-Advanced. Bad Kerberos passwords sent from CLIENT01 with `kinit` now log 4771 on DC01. Bad passwords from an LDAP bind run on DC01 itself still log nothing, so test from a real client. [Issue #38](05-issues.md), closed.
- Wazuh agent (pinned to 4.14.9) and Sysmon on CA01. Process creation events are reaching the SIEM.
- Deployed the PA VM-50 as FW01 (VM 150) on pve-client. pve-edge only had 5.4 GB free and the PA needs 5.5 GB. It also keeps the firewall and the SIEM on different hosts. [Issue #40](05-issues.md).
- PA management sits on VLAN 10 (10.10.10.4), reached from my PC through a VyOS port forward. At first I put it on VLAN 99, but that's the quarantine VLAN in my own design doc, so I moved it. [Issue #41](05-issues.md).
- Transit link on VLAN 100 (10.10.100.0/29): VyOS .1, PA .2. VyOS keeps the home-network edge, NAT, the port forwards, VLAN 10 (management) and VLAN 99 (quarantine). The PA takes the gateway for every server and client VLAN.
- Cut over one VLAN at a time. For each one I removed the vif on VyOS, added a static route via 10.10.100.2, added a PA subinterface and zone, then tested before saving.
  - **VLAN 30 (CLIENTS):** the PA relays DHCP to DC01. CLIENT01 got a new lease (10.10.30.100), and its traffic was the first logged inter-VLAN traffic in the lab.
  - **VLAN 50 (RED):** internet only. A rule allows RED to anything except 10.10.0.0/16.
  - **VLAN 40 (SECURITY):** Wazuh agents, the dashboard and SSH forwards all still worked.
  - **VLAN 20 (SERVERS):** RDP, 802.1X (switch, then VyOS, then the PA, then NPS), AD lookups from CLIENT01, the Wazuh agents and DC01's internet all passed. VyOS's DHCP relay for VLAN 99 had used eth0.20 as its path to DC01, so I moved it to the transit link first. [Issue #42](05-issues.md).
- Turned on logging for the built-in interzone-default deny, so blocked traffic shows up in the traffic log.
- Inter-zone traffic currently passes through one temporary, logged allow rule (LAB-temp-allow). Next session I'll replace it with exact rules built from the traffic log.
- Syslog from the PA to Wazuh isn't working yet. The config is committed, but a capture on the PA's own management port shows it isn't sending anything. [Issue #43](05-issues.md), open.

## Dec 24 — Removing the Palo Alto

The PA was never licensed, and the only way to license it was through my employer's Palo Alto account, which I won't use for a personal lab. So it's gone. I shut FW01 down, gave the 10.10.x.1 gateways and DHCP relays back to VyOS, removed the static routes and the PA's management forward, then destroyed VM 150 and deleted the image. VLAN 100 stays for the next firewall. OPNsense replaces it, using the same design and the same one-VLAN-at-a-time cutover.

The home router also had an outage overnight. My PC came back with a different address, and since every VyOS port forward only allows the management PC's address, the lab looked down when it wasn't. That needs a DHCP reservation for the management PC.

## Day 10 (Dec 24 and Dec 26) — OPNsense in front of every VLAN

Built OPNsense 26.7 as FW02 (VM 150 on pve-client, 4 GB, starts on boot) and moved VLANs 30, 50, 40 and 20 behind it. VyOS now only owns eth0 (home side), VLAN 10, VLAN 99 and the transit link.

- The console's VLAN setup wouldn't create a VLAN on the trunk NIC, so I let Proxmox do the tagging instead: one virtio NIC per VLAN. net0 tag 10 = LAN (management, 10.10.10.4), net1 tag 100 = WAN (transit, 10.10.100.2/29), net2 tag 30 = CLIENTS, net3 tag 50 = RED, net4 tag 40 = SECURITY, net5 tag 20 = SERVERS. [Issue #46](05-issues.md).
- The WAN static IP was saved in config.xml but wasn't applied after the first reboot. `configctl interface reconfigure wan` fixed it. [Issue #47](05-issues.md).
- GUI reached from my PC through VyOS on 8444. VyOS masquerades that traffic onto VLAN 10 so replies come back the same way, and OPNsense needed 192.168.86.14 added as an alternate hostname before it would accept the login. [Issue #48](05-issues.md).
- WAN is a private transit link, so I turned off *Block private networks* and *Block bogons* on it and disabled outbound NAT. VyOS does the only NAT, so Wazuh sees real client addresses.
- The rollback from the Palo Alto on Dec 24 had silently left VyOS without its VLAN 20 and 40 addresses. RADIUS from the switch and the DHCP relay looped between VyOS and OPNsense, 802.1X failed, and CLIENT01 couldn't even reach its gateway. The OPNsense live log showed switch-to-NPS traffic arriving on WAN, which gave it away. [Issue #45](05-issues.md).
- Cutover order was 30, 50, 40, 20. Each VLAN: add the NIC, assign the interface and save without applying, remove the vif on VyOS and route the subnet to 10.10.100.2, apply on OPNsense, then `show interfaces` on VyOS.
- Rules right now: a logged temp allow on CLIENTS, SERVERS and SECURITY; DHCP (68 to 67) on CLIENTS and RED; RED gets DNS from OPNsense, a block to all RFC1918 space (lab and home network), then internet. WAN only lets in RDP and the Wazuh dashboard and SSH from my PC, RADIUS from the switch (10.10.10.2) to NPS01, and ICMP from VyOS. Two temp rules I made had the wrong source or a source port set, which blocked SERVERS and SECURITY from the internet and cut the Wazuh agents off. The live log showed it. [Issue #49](05-issues.md).
- RED isolation is configured but not tested yet. A ping that the firewall sends itself skips the RED rules, so it needs a real VM on VLAN 50.
- OPNsense remote logging to SEC01 on UDP 514. tcpdump shows the packets arrive and keep their real source (10.10.40.1) through Docker. Wazuh was rejecting them because `allowed-ips` still had the Palo Alto's address. Fixed and restarted. Firewall events still don't show up as alerts. [Issue #50](05-issues.md), open.

## Day 11 (Dec 27) — Firewall alerts and exact rules

- Firewall block alerts now land in Wazuh. OPNsense wasn't sending the `filter` log at all, and the built-in pfSense rule 87701 has `no_log`. Fixed both ([issue #50](05-issues.md)).
- Replaced every temporary allow rule with exact rules, one interface at a time: add the exact rules above the temp allow, watch what still hits the temp allow, fill the gaps, then disable it.
  - **CLIENTS:** AD to DC01 (DNS, Kerberos, LDAP, SMB, RPC, kpasswd, GC, NTP), PKI and CRL to CA01, Wazuh agent ports to SEC01, web and ping to the internet only (destination is "not RFC1918").
  - **SERVERS:** Wazuh agent ports to SEC01, web and ping to the internet only, DNS and NTP out from DC01 only, SSH to CLIENTS.
  - **SECURITY:** DNS to DC01, web, NTP and ping to the internet only.
  - Disabled the WAN temp rules too. Every agent is still Active, and DNS, internet, RDP, SSH and the dashboard all work.
- Two finds along the way. CA01 had 1.1.1.1 as a second DNS server and SEC01 had it too, so they were quietly skipping DC01 ([issue #52](05-issues.md)). And CA01 was activated against an unofficial public KMS server, checking in over TCP 1688 every two hours. DC01 and NPS01 run the legitimate evaluation edition ([issue #53](05-issues.md)).
- DNS for the whole lab broke when I turned off the SERVERS temp allow, because DC01-dns-out didn't match. dig over TCP answered for the internal zone but google.com got SERVFAIL, which pointed at DC01's forwarding, not at UDP. Rebuilt the rule with the source as 10.10.20.10/32 ([issue #54](05-issues.md)).
- Live View sorts by timestamp, and FW02's clock was 5 hours fast until I set the timezone, so old entries dated Dec 28 sat on top of every real one ([issue #51](05-issues.md)).
- Evening: cleaned the KMS activator off CA01. Cleared the KMS host and key, removed the `\Activation-Renewal` scheduled task and its folder, ran a Defender full scan, and added a logged block for TCP 1688 on SERVERS ([issue #53](05-issues.md)).
- Went through the critical and high Wazuh alerts. The critical ones were Vulnerability Detector findings on CLIENT01's kernel (linux-image-6.8.0-163), which need a patch and reboot. The highs were false positives: rule 92058 is `sdbinst.exe -m -bg` from the Program Compatibility service, and rule 61640 is `explorer.exe /NoUACCheck`, which starts at every RDP logon. Wrote tuning rules 100310 and 100311 (level 3, matched on parent command line) and a 1688 alert, 100320. None of them are in yet.
- Then DC01 and NPS01 started shutting down every hour. The event log pointed at `wlms.exe` with "license period expired", and `slmgr /dlv` showed no product key at all. The evaluation key had been removed the same evening, most likely by running the `/upk` cleanup on more than CA01. Rearm was used up, and the in-place repair on NPS01 only offered a clean install ([issue #55](05-issues.md)).
- Decided to rebuild identity on free software instead of Windows Server: Samba AD with DNS and Kea DHCP on dc01, step-ca on ca01, and FreeRADIUS on rad01, keeping the same IPs and domain name. Plan in [07](07-linux-identity-rebuild.md).

## Day 12 (Dec 28) — Cisco switch and router replace the Zyxel and VyOS

- New hardware: a Catalyst WS-C3560G-24PS (IOS 12.2(55)SE12, the last release for it, IP Base) and an ISR4331 (IOS XE 16.6.4, securityk9 enabled).
- SW01: wiped it (`write erase`, deleted vlan.dat), then built a baseline on the bench. VLANs 10, 20, 30, 40, 50, 99 and 100, plus 86 HOME (native on the Proxmox trunks, so nothing lives on VLAN 1) and 999 BLACKHOLE for unused ports, which are also shut. `no vstack` (Smart Install, CVE-2018-0171), HTTP and HTTPS servers off, SSH v2 only with an ACL, local login on console and vty. It reuses the Zyxel's addresses, 192.168.86.2 and 10.10.10.2, so the RADIUS rule on FW02 still matches. Port 5 is plain VLAN 30 until FreeRADIUS exists. My PC is on Gi0/9 in VLAN 86, the home side, with nothing on the lab VLANs.
- RTR01: wiped it and rebuilt the VyOS job with the same addresses. Gi0/0/0 is the WAN (192.168.86.14), Gi0/0/1 is a trunk with .10, .99 and .100 subinterfaces, static routes for 10.10.20-50 to FW02, PAT for 10.10.0.0/16, and static NAT for the six port forwards. An inbound ACL on the WAN lets only the management PC use the forwards and SSH. The web UI is off (CVE-2023-20198). The FW02 GUI forward (8444) now goes to FW02's WAN address instead of its LAN with source NAT, and a new FW02 WAN rule (MGMT-PC-to-FW02-GUI) allows it.
- Cutover: moved the cables from the Zyxel to the same SW01 ports, then shut VyOS down (onboot off, kept as rollback) and cabled RTR01. RTR01 got no ARP replies on either link at first. CDP on SW01 showed the router's trunk port in the VLAN 86 access port: the two cables were swapped ([issue #56](05-issues.md)). After the swap, everything passed: internet from the lab, Wazuh, SSH to SEC01, the FW02 GUI and SSH to both Cisco boxes.

## Day 12, continued (Dec 28 into Dec 29) — Identity rebuild, phases 0 to 3

- Phase 0: exported the NPS config with `netsh nps export` and copied it off the VM (it holds the RADIUS secret in plain text, so it stays off GitHub). Shut down DC01, NPS01 and CA01 with onboot off. They're kept, not deleted, until the new stack has run for a few days.
- dc01 (VM 125 on pve-edge, Ubuntu 24.04.3, 10.10.20.10): Samba AD DC for ad.homelab.internal with internal DNS forwarding to 1.1.1.1 and 9.9.9.9. The SRV records resolve, `kinit administrator` works, and `samba-tool dbcheck` found 0 errors in 282 objects. Provisioned without `--interactive`, because that flag overrides the NetBIOS name. SSH now comes in through RTR01 on port 2220, which replaced the old DC01 RDP forward; the other lab servers are reached by jumping through dc01 (`ssh -J`).
- Snags: the installer saw 10.10.20.10 in use because the old DC01 was still running, so I installed offline and set the address with netplan afterwards. Netplan only reads files ending in `.yaml`, and my first file was `.ymal`.
- Phase 2: Kea DHCP on dc01 with the CLIENTS and RED scopes. FW02's relay already pointed at 10.10.20.10, and CLIENT01 got 10.10.30.100 from Kea on the first renew. RED clients get FW02 as their DNS server. VLAN 99 gets no scope on purpose.
- Phase 3: ca01 (VM 131 on pve-client, 10.10.20.20) running step-ca 0.31 as its own `step` user on port 8443, with a root and an intermediate. Certs are 90 days. The CRL is on, with a 7-day life, and regenerates on every revoke. Issued a test cert, verified it against the root, revoked it, and found its serial in the CRL. The systemd unit needs `ReadWritePaths=/etc/step-ca/db`, because `ProtectSystem=full` makes /etc read-only and step-ca crashed on start without it. The root key is still on the VM and moves offline later.
- Phase 4: rad01 (VM 126 on pve-edge, 10.10.20.30) runs FreeRADIUS with EAP-TLS only, TLS 1.2, a CA bundle of root plus intermediate, and `check_cert_cn = %{User-Name}` so a machine can only log in with its own cert. Successful logins get VLAN 30. SW01 is the RADIUS client (`aaa new-model` with local login kept, dot1x on Gi0/5, source interface Vlan10). CLIENT01 got a new cert from ca01, and port 5 now shows Authz Success with VLAN 30 from the server.
- Two snags on the way ([issue #57](05-issues.md)). CLIENT01's netplan file still had the NPS-era supplicant settings (`host/client01...` and the old cert), so it kept offering the wrong identity. And rad01 dropped every request with "invalid Message-Authenticator": the shared secret differed between the switch and clients.conf. A fresh hex secret, pasted into both rather than typed, fixed it.


## Day 13 (Dec 29) — SSH, Wazuh agents, backups, NTP and syslog

- SSH to SW01 and RTR01 from PuTTY with saved sessions. ca01, rad01 and CLIENT01 go through PuTTY's "SSH to proxy" setting, using dc01 on 192.168.86.14:2220 as the jump.
- Wazuh agents on dc01 (005), ca01 (006) and rad01 (007), pinned with apt-mark hold. Removed the old Windows agents 001, 002 and 004. New log sources: Samba's log.samba (with `auth_audit:3`), FreeRADIUS radius.log (`auth = yes`) and step-ca from journald. New rules 100400 to 100402 for FreeRADIUS logins and 100411/100412 for Samba auth failures, and all of them fired in a test.
- Backups:
  - dc01 runs `samba-tool domain backup offline` nightly, gpg-encrypted, with 14 days kept. ca01 tars /etc/step-ca weekly, also encrypted, with 30 days kept. Both ran by hand. The VMs run on UTC, so dc01's "02:30" is 9:30 PM Eastern.
  - The 500GB USB is now ext4 on pve-client at /mnt/usb-backup, with a folder per host. pve-edge and pve-sec reach it over NFS. Weekly vzdump jobs on all three hosts on Sunday at 3:00, 3:30 and 4:00 AM with 2 copies kept, skipping the parked Windows VMs.
  - SW01 and RTR01 configs are pulled nightly at 1:15 AM from pve-client by a `cfgbackup` user over SSH, encrypted and kept for 30 days. SW01's first file was empty: with `aaa new-model`, IOS ignores `privilege 15` on a local user until `aaa authorization exec default local` is set. SW01 needs legacy SSH key exchange and ciphers from the client side.
  - The backup passphrases are saved off the boxes.
  - Restore test: restored a rad01 backup as VM 926 with its NIC link down. It booted with the right hostname, but FreeRADIUS wasn't running in the copy. The live rad01 shows the service active and enabled, so the likely reason is the unplugged network, but that's not proven. Destroyed it afterwards.
- The "2TB" USB is counterfeit. f3probe found 61.75GB of real flash behind a 1.91TB claim (controller ID 048d:1234). Not used for backups ([issue #58](05-issues.md)).
- The first rad01 vzdump at 7 PM hung for three hours in an NFS write and ignored `kill -9`. A lazy force-unmount freed it, and the reruns took 3 minutes each. Cause not found ([issue #59](05-issues.md)).
- NTP: RTR01 syncs to Cloudflare (162.159.200.123 and .1) at stratum 4, with NTP-PEERS and NTP-CLIENTS ACLs and two WAN-IN lines for the replies. SW01 syncs from RTR01 at stratum 5. Both on EST/EDT. SW01 had been running on March 1, 1993.
- Syslog: SW01 and RTR01 log to Wazuh at informational, with `login on-success/on-failure log` and `archive log config` for config changes. This needed a FW02 WAN rule (CISCO-syslog-to-SEC01 with alias CISCO_MGMT, and the alias only loaded after Apply) and the two IPs in Wazuh's `allowed-ips`. Wazuh's built-in Cisco IOS rules decode them: "Router configuration changed" and "Successful login to the router" both fire. The syslog `<remote>` block existed only in the container's ossec.conf, not in the host copy, so I added it to both.
- LACP between RTR01 and SW01 is on hold: RTR01's Gi0/0/2 only takes an SFP, and the slot is empty. The change got applied anyway with one link. VLAN 100 passed but VLAN 10 didn't, and I rolled back ([issue #60](05-issues.md)).
- Out-of-band management: RTR01's GE 0 port (Mgmt-intf VRF) at 192.168.86.15, cabled to SW01 Gi0/23 on VLAN 86, with `vrf-also` on the vty ACL. SSH works through it even if routing or the trunk breaks.
- pve-edge's USB network adapter reset at 10:30 PM and came back outside vmbr0, which took dc01 and rad01 offline until 11:59. Added a one-minute watchdog that runs `ifreload -a` if nic0 leaves vmbr0, plus a udev rule to keep the Realtek adapter from autosuspending ([issue #61](05-issues.md)).


## Day 14 (Dec 30) — LACP between RTR01 and SW01, done in stages

- Got SX fiber SFPs. RTR01 Gi0/0/2 (SFP only) to SW01 Gi0/25, over multimode LC-LC. SW01 also has a CWDM-SFP-1610 in Gi0/26, which is a long-haul single-mode optic. It can't talk to an SX, and two of them on a short patch would need an attenuator, so it stays shut.
- Did it in stages this time, checking each one before moving on:
  1. Hardware: both ends show 1000BASE-SX, and the link came up at 1 Gbps on its own, with no trunk or channel config yet.
  2. Test bundle: Po2 on the fiber link only, carrying a throwaway VLAN 98 with 10.10.98.1 and .2. LACP bundled and the ping worked, so a tagged subinterface on a Port-channel works on this router. `show etherchannel load-balancing` on RTR01 says flow-based, which rules out my per-VLAN pinning guess from [issue #60](05-issues.md).
  3. Moved VLANs 10, 99 and 100 off the Gi0/0/1 subinterfaces onto Po2.10/.99/.100, still on the fiber alone. SW01 reached 10.10.10.1 and RTR01 reached FW02 and 10.10.10.2. Set `port-channel load-balance src-dst-ip` on SW01 (the default was src-mac).
  4. Added the copper link (RTR01 Gi0/0/1, SW01 Gi0/6) to Po2. SW01 showed Gi0/25 as (H) hot-standby for a moment, then both links went to bundled with LACP state 0x3D on both ends.
  5. Failover: pulled the fiber, then the copper, each during a 3000-ping run from SW01 to RTR01. Zero lost.
- Saved on both. The trunk is now Po2 = Gi0/0/1 + Gi0/0/2 on RTR01 and Gi0/6 + Gi0/25 on SW01. Gi0/22 and Gi0/10 stay shut in VLAN 999.


## Day 14, continued — CRL checking on rad01 and a revoked-cert test

- rad01 now pulls ca01's CRL every hour (/usr/local/sbin/update-crl.sh from cron). The script checks the CRL's signature against the CA bundle, builds ca-crl.pem (root, intermediate and CRL in one file), and restarts FreeRADIUS only when the CRL changed. That matters because the CRL is only good for 7 days, and with checking on, an expired CRL locks everyone out.
- The first try with `check_crl = yes` rejected CLIENT01 with "OpenSSL says error 44: different CRL scope". step-ca puts an Issuing Distribution Point in its CRL (by default `https://ca01.ad.homelab.internal/1.0/crl`), and CLIENT01's cert had no CRL Distribution Point, so OpenSSL treated the CRL as not covering it ([issue #62](05-issues.md)). Rolled back, then fixed it on ca01: set `crl.idpURL` to `https://ca01.ad.homelab.internal:8443/1.0/crl`, and gave the admin provisioner a template (/etc/step-ca/templates/x509/leaf-crl.tpl) that puts the same URL in every new cert.
- Issued CLIENT01 a new cert (with the URL, 90 days) and a test cert, swapped the new one in behind the same file names netplan uses, and revoked the old cert as superseded, which also made ca01 rebuild its CRL with the new URL. With `check_crl = yes` back on, CLIENT01 logs in.
- Revoked-cert test: switched CLIENT01 to the test cert, revoked it on ca01 as key compromise, pulled the CRL on rad01, and re-authenticated port 5. rad01 refused it with "OpenSSL says error 23: certificate revoked". Switched back to the good cert, Login OK, and shredded the test key.
- `step ca certificate` and `step ca token` read the provisioner password from /etc/step-ca/password.txt (`--provisioner-password-file`), which is the same password step-ca uses at startup. Revoking goes through a revoke token: `step ca token <serial> --revoke`, then `step ca revoke <serial> --token`.


## Day 14, late — CLIENT01 lockout, then both joins

- After the revoked-cert test, CLIENT01 lost the network. Its old IP was still on the NIC but it got "Destination Host Unreachable" for its own gateway, and after a DHCP retry it had no address at all. SW01 showed Gi0/5 stuck at "Running" and "Unsecure". The supplicant log had the real answer: "BIO routines::system lib" and "Private key passphrase needed", which is OpenSSL failing to open a file. client01.crt and client01-good.crt were both gone. Somewhere in the swaps a file got moved instead of copied ([issue #63](05-issues.md)). The 03:04 Login OK only worked because the supplicant still had the old files loaded. The next `netplan apply` made it read them from disk.
- Break-glass fix: on SW01, `no authentication port-control auto` and `switchport access vlan 30` on Gi0/5 to open the port, then a fresh cert from ca01 pushed over SSH, installed as real files (with a copy in /etc/ssl/homelab/old), and `authentication port-control auto` back on. Login OK.
- CLIENT01: `realm leave` (local only, since the old DC is gone), removed the old keytab and the sssd cache, and `realm join` to the new domain. The keytab has CLIENT01$ at KVNO 2, and the domain user dbrown logs in with a home folder made by mkhomedir.
- On dc01: created the domain user dbrown and the group NAC-Wired-Computers, with CLIENT01$ in it.
- SEC01: DNS worked but 88, 389, 445 and 464 to dc01 were blocked. FW02's Live View filtered on 10.10.40.10 showed default deny on the SECURITY interface. Added one TCP/UDP rule from the SEC01 alias to DC01 on a new AD_JOIN port alias. The join still failed with "Cannot join this realm" and no password prompt, because 389 was missing from the alias ([issue #64](05-issues.md)). Fixed the alias, joined, and dbrown@ad.homelab.internal resolves.
- Two things found along the way. First, CLIENTS-temp-allow on FW02 passes the CLIENTS network to anything, so every CLIENTS rule above it does nothing yet. It gets turned off once the AD rules are tested on their own. Second, Live View showed ca01 (10.10.20.20) blocked trying to reach public NTP servers, so the CA's clock may not be syncing. It needs an internal time source.
- Turned off CLIENTS-temp-allow. Live View right away showed CLIENT01's NTP to public servers blocked, the same as ca01. Fixed both the enterprise way: dc01's chrony now serves the lab (`allow 10.10.0.0/16`), 123 is in FW02's AD_UDP alias, and CLIENT01 and ca01 use systemd-timesyncd pointed at 10.10.20.10 with no fallback. ca01 had drifted 2.4 seconds. CLIENT01 is now within 5 ms. CLIENT01 had synced over IPv6 before the outage, which is worth knowing because IPv6 can get around IPv4-only rules. It has no global IPv6 address or route now.
- To look at tomorrow: CLIENT01's console shows "audit: backlog limit exceeded", so the kernel audit queue is dropping events.


## Day 14, near midnight — 802.1X group check on rad01

- rad01 now checks group membership after EAP-TLS passes. The cert proves which machine it is, and the group in AD decides whether it gets on the network. Pulling a machine out of NAC-Wired-Computers locks it out without revoking anything.
- On dc01: a service account, svc-radius, with a random 32-character password that never showed on screen. It went to rad01 by scp and lives in /etc/freeradius/3.0/ldap-secret.conf (root:freerad 640), pulled into the module with `$INCLUDE`. rad01 trusts Samba's self-signed LDAPS cert (/etc/freeradius/3.0/certs/samba-ca.pem). Swapping that for a step-ca cert is on the list.
- The first manual ldapsearch from rad01 found nothing. CLIENT01's dNSHostName was the short name `client01`, because its `hostname -f` returned the short name when it joined ([issue #65](05-issues.md)). Fixed /etc/hosts on CLIENT01, then `adcli update --host-fqdn=client01.ad.homelab.internal`, which also added the full-name SPNs. After that the search returned CLIENT01 with memberOf NAC-Wired-Computers.
- FreeRADIUS: a trimmed mods-available/ldap (ldaps to dc01, chase_referrals off), policy.d/nac_group, and `nac_group_check` at the top of post-auth in the default site. The policy runs one LDAP query for a computer with that dNSHostName and memberOf NAC-Wired-Computers. If nothing comes back, it rejects.
- It took a few tries ([issue #66](05-issues.md)). The first edits ran in my home folder because I can't `cd` into /etc/freeradius/3.0. Then a rollback line got pasted along with the test and removed mods-enabled/ldap, so the next config check failed with "Unknown attribute 'LDAP-Group'", and `sed -i` replaced the sites-enabled/default symlink with a plain file. Put the link and the module back, and `freeradius -XC` passed.
- Tests: with CLIENT01 removed from the group, rad01 logged "Rejected in post-auth" and Login incorrect, with a valid cert. Added back, Login OK.
- Found along the way: rad01 runs kernel 6.8.0-71 with 6.8.0-155 installed, so it needs a reboot in a quiet window. With only dc01 behind it, the group check fails closed: if dc01 is down, nobody gets on port 5. dc02 goes in the ldap module as a second server when it exists.


## Day 15, just after midnight — dc02 joined

- dc02 is VM 132 on pve-client (2 cores, 2 GB, 20 GB disk, VLAN 20, start on boot), Ubuntu 24.04.3, 10.10.20.11. pve-client had 7.3 GB free before it went in.
- Baseline before the join: timezone, the installer's `127.0.1.1` line replaced with `10.10.20.11 dc02.ad.homelab.internal dc02` so `hostname -f` is the full name (dc01 fix 3 and #65), chrony synced to dc01, packages installed with `DEBIAN_FRONTEND=noninteractive` so krb5-user doesn't stop to ask.
- Cleared the way for a DC join: disabled smbd, nmbd and winbind, moved the default smb.conf and krb5.conf aside, and turned off systemd-resolved's stub listener so Samba can have port 53.
- `samba-tool domain join ad.homelab.internal DC` with rfc2307 idmap and the same DNS forwarders as dc01. It registered its own A record on dc01 during the join. The first `drs showrepl` right after starting samba-ad-dc got connection refused because LDAP wasn't up yet. Twenty seconds later it said ALL GOOD, and dc02's own DNS listed both DCs in the _ldap SRV record. Test users made on each DC showed up on the other and deleted cleanly.
- The #54 trap, on schedule: dc02 couldn't resolve internet names, and Live View showed its queries to 1.1.1.1 and 9.9.9.9 hitting default deny. Added 10.10.20.11 to the DC01 alias. The first rule I changed was the wrong one. DC01-dns-out is lab-to-lab, and the internet rule is DC01-dns, which still had 10.10.20.10/32 as its source. Switched that to the alias, and dc02 resolves. DC01-ntp-out already used the alias.

- rad01 now has dc02 as a second LDAP server. dc02 made its own self-signed LDAPS cert when Samba first started, so rad01 got a combined CA file (samba-dcs-ca.pem) with both DCs' CAs. Tested a manual ldapsearch against dc02 first, which also showed that svc-radius and CLIENT01's fixed dNSHostName had replicated. Config check passed, restart, Login OK. The actual failover test, with dc01 stopped, is for phase 9.
- Wazuh agent 4.14.9 on dc02, held at that version, connected to SEC01.
- Copied dc01's idmap.ldb to dc02 (`tdbbackup` on dc01, swapped in on dc02 with Samba stopped, original kept as idmap.ldb.orig), then `net cache flush` and `samba-tool ntacl sysvolreset`. BUILTIN\Administrators now maps to the same gid on both DCs, so sysvol file permissions survive the copy. Replication still ALL GOOD.
- sysvol sync: dc02 pulls dc01's sysvol every 5 minutes with rsync (/etc/cron.d/sysvol-sync), keeping ACLs and xattrs. It uses a root SSH key that dc01 only accepts from 10.10.20.11 and only for read-only rsync of /var/lib/samba/sysvol (`command="/usr/bin/rrsync -ro ..."`, `from=`, `restrict`). Dry run first, then the real run brought over both default GPOs. Trying to get a shell with the key gets "rrsync error: SSH_ORIGINAL_COMMAND does not run rsync". A failed sync logs to syslog as sysvol-sync. GPOs only get edited on dc01.

- Rebooted rad01 onto the new kernel in the midnight quiet window, after a Proxmox snapshot (pre-kernel-155 on VM 126, to delete after a day). FreeRADIUS came back on its own and CLIENT01 got Login OK.
- CLIENT01's "audit: backlog limit exceeded": auditd wasn't installed, so nothing drained the kernel's 64-slot audit queue. The events were AppArmor bursts. Most were profile_replace from package installs reloading profiles (tonight's sssd and adcli), plus ALLOWED lines from sssd's complain-mode profile. Installed auditd, set `-b 8192` in /etc/audit/rules.d/00-backlog.rules, and added /var/log/audit/audit.log to the Wazuh agent with its own `<ossec_config>` block. Backlog sits at 0 now. dc01, dc02, ca01 and rad01 don't run auditd either, so it goes in the baseline for every new VM.

## Day 15 (Jan 1) — Kea hot standby, phase 6 done

- Housekeeping: deleted rad01's pre-kernel snapshot. Old Wazuh agents 001, 002 and 004 were already gone, and dc02 is agent 008. pve-edge's weekly vzdump job uses "all", so new VMs get picked up automatically.
- Kea 2.4.1 in hot standby. Both DCs run the same config with the HA hook (libdhcp_ha plus libdhcp_lease_cmds): dc01 primary, dc02 standby, peers talking over Kea's own HTTP listener on port 8001 (multi-threaded, dedicated listener, so no kea-ctrl-agent). heartbeat-delay 10 s, max-response-delay 60 s, max-unacked-clients 0, so dc02 takes over a minute after dc01 stops answering. The DNS option now hands out both DCs. dc01's old config is saved as kea-dhcp4.conf.pre-ha.
- dc02 failed to start the first time with "syntax error, unexpected end of file" at 1.1. Its config file had been truncated to zero bytes after the copy to dc01 was made, probably by a tee line pasted again without its heredoc. Copied dc01's working file back and changed this-server-name. I now check configs with `kea-dhcp4 -t ... && echo CONFIG OK || echo CONFIG BAD` instead of reading log lines.
- dc02 went WAITING, SYNCING, READY, HOT-STANDBY and pulled CLIENT01's lease from dc01. Added 10.10.20.11 to FW02's DHCRelay destination. A renew on CLIENT01 now gives it both DNS servers. FW02's CLIENTS rules already point at the DC01 alias, which includes dc02.
- The HA listener on 8001 has no authentication, and it takes lease commands. The SERVERS VLAN only holds servers, but TLS with step-ca certs on that channel goes on the list.

## Day 15 (Jan 1) — rad02, phase 7 done

- rad02 is VM 133 on pve-client (1 core, 1 GB, 16 GB), 10.10.20.31. The installer left no netplan file, so I wrote /etc/netplan/50-cloud-init.yaml by hand in the console, same name the installer uses elsewhere. Baseline: timezone, /etc/hosts with the full name, chrony from both DCs, auditd with `-b 8192`, guest agent. dc02 wasn't serving time yet, so it got the same `allow 10.10.0.0/16` as dc01.
- Copied rad01's whole /etc/freeradius plus update-crl.sh and its cron to rad02 with tar over SSH, leaving out rad01's private key. ca01 issued rad02 its own 90-day cert (the template adds the CRL URL), and the eap module points at rad02.crt and rad02.key. The ldap module already lists dc01 and dc02.
- rad02 has its own shared secret for SW01. SW01 got a second `radius-server host 10.10.20.31` line after rad01's, plus `radius-server dead-criteria time 5 tries 2` and `radius-server deadtime 2`, so a dead server gets skipped for 2 minutes instead of timing out on every login. 10.10.20.31 went into FW02's NPS01 alias.
- The secret step first ran in the rad01 window ([issue #67](05-issues.md)). It changed rad01's secret on disk, and the new secret got echoed into my notes, along with the old one as SW01's type 7 string. Rotated both. rad01 and rad02 each got a fresh secret that was only ever printed on my own terminal, as a ready-made `radius-server host` line pasted straight into SW01. Every block from then on checks `hostname` first and refuses to run on the wrong box.
- Test: stopped FreeRADIUS on rad01 and re-authenticated port 5. rad02 answered with Login OK, then rad01 went back on. rad01 was still logging in UTC while everything else is Eastern, so I fixed its timezone. Wazuh agent on rad02, reading radius.log and audit.log.

## Day 15 (Jan 1) — phase 9: pve-edge "dies"

- First, a second way in. Every SSH session jumped through dc01 on RTR01 port 2220, so losing dc01 would have cut me off from the lab exactly when I needed it. Added RTR01 port 2221 to dc02 (static NAT, a WAN-IN permit for my PC at sequence 16, and a logged deny at 26), and FW02's MGMT-PC SSH rule uses the DC01 alias.
- The test: `qm shutdown` on dc01 and rad01 together, since both live on pve-edge and that host has failed before (#61). Results, with both off:
  - DNS: works. The first lookup from CLIENT01 timed out on dc01, then the resolver moved to dc02.
  - Kerberos: CLIENT01 got a fresh TGT from dc02 (`kinit -k` with its keytab).
  - 802.1X: SW01 marked rad01 dead and rad02 gave Login OK, with the group check answered by dc02. rad02's LDAP tried dc01 first and waited out its 3-second timeout, long enough that the switch resent the request ("Ignoring duplicate packet ... unfinished request in ... ldap"). It worked, but slowly.
  - DHCP: failed at first ([issue #68](05-issues.md)). CLIENT01 came back with only an IPv6 link-local address. dc02 logged "communication interrupted" but never moved to PARTNER-DOWN. tcpdump on dc02 showed FW02 relaying only to 10.10.20.10. dc02 could see those packets at all only because SW01 was flooding frames for dc01's aged-out MAC. The dc02 addition to the relay never took effect. Fixed the DHCRelay destination and applied it. dc02 then allocated 10.10.30.100 within seconds.
  - Wazuh: dc01 and rad01 showed Disconnected on SEC01.
  - SEC01: lost DNS completely, because its resolver only lists dc01.
- Recovery: started both VMs. dc01's Kea synced from dc02, outage lease included, and both went back to HOT-STANDBY. SW01 shows both RADIUS servers UP, with rad01's "previous duration 120s" being the deadtime. `drs showrepl` ALL GOOD, and both Wazuh agents Active.
- Found along the way: dc01 and ca01 were on UTC, like rad01. Set them to Eastern and rewrote the backup cron lines so they still run at the same real time. dc01's Samba backup went from `30 2 * * *` to `30 21 * * *`. ca01's step-ca backup went from `45 2 * * 0` to `45 21 * * 6`, a day change, since Sunday 02:45 UTC is Saturday evening in Eastern.


## Day 15 (Jan 1) — fixes, MFA on Proxmox, phase 10 rules

- Phase 9 fixes: SEC01's resolver lists dc01 and dc02, and rad01 and rad02 give up on an LDAP server after 1 second instead of 3.
- TOTP on the web UIs of pve-edge, pve-client and pve-sec, with recovery keys on paper. If a phone is lost, `pveum user tfa delete root@pam` from the host console removes it.
- auditd on dc01, dc02, ca01 and rad01, with `-b 8192`, and audit.log shipped by each Wazuh agent. Every Linux box in the lab now has it.
- Phase 10 rules on SEC01, group identity_ha:
  - 100420: replication check failing. Each DC runs /usr/local/sbin/drs-check.sh at 7 past the hour. It runs `samba-tool drs showrepl --summary` and logs `drs-check: OK` or `drs-check: FAILED ...` to syslog, and the agents pick it up through journald. My first version matched `drs-check:` in a regex, which never fires, because Wazuh strips the program name off a syslog line before the rules see it. The working rule uses `<program_name>drs-check</program_name>` plus `<match>FAILED</match>`. Tested with wazuh-logtest.
  - 100421: Kea moved to PARTNER-DOWN, so DHCP failover is live. Kea logs to syslog, and the journal already had today's real transition, which matched in wazuh-logtest.
  - 100422 (level 12): a DC, RADIUS server or ca01 agent disconnected, built on rule 504. It got a real test sooner than planned, because it fired for rad01 and dc02 when the lab went down during the move below.
  - The old Windows rules 100200 and 100201 were already gone. 100310 and 100311 stay for when a Windows machine joins. 100001 is the sample rule from the Wazuh docs and only fires for 1.1.1.1. It sits alone in its group, so it stays until I clean up that group properly.
- dc02 didn't have `log level = 1 auth_audit:3 auth_json_audit:3` in smb.conf, and its agent didn't read log.samba, so the Samba auth-failure rules only covered dc01. smb.conf is local to each DC and doesn't replicate. Added both on dc02.

## Day 15 (Jan 1) — moving the lab, and RTR01 booting blank

- Moved all the hardware. Afterward pve-client, RTR01 and port 5 were down.
- RTR01 came up as "Router" with an empty config. The config register was 0x2142, which skips the saved config at boot. It was likely left over from a previous owner's password recovery, and it never showed up before because RTR01 hadn't rebooted since I set it up. The startup config was fine. `copy startup-config running-config` brought everything back, then `config-register 0x2102` and `write memory`. SSH was off because the RSA keys hadn't loaded, so I generated new ones ([issue #69](05-issues.md)).
- CLIENT01's USB adapter went back into SW01 Gi0/4, a Proxmox trunk, and pve-client's own NIC ended up somewhere else. Found it by matching MACs: the adapter's MAC (the one in the RADIUS Login OK lines) showed on Gi0/4. Moved the cables around and restarted wpa_supplicant on CLIENT01. Port 5 is back to Authz Success.
- Health check after: 802.1X authorized, both RADIUS servers UP, all 7 Wazuh agents Active, `drs showrepl` ALL GOOD, Kea in hot-standby.
- The fiber half of Po2 was down too. The two SFPs on SW01 had swapped places: Gi0/25 held the CWDM-SFP-1610 long-haul optic (Tx +1.9 dBm into RTR01's SX, and err-disabled for link-flap), and the SX sat in Gi0/26. Swapped them back, and both Gi0/6 and Gi0/25 are bundled again. `show interfaces Gi0/25 transceiver` gave it away: an SX doesn't send at +1.9 dBm. The Type column in `show interfaces status` says which optic is in a port.


## Day 15 (Jan 1) — golden baseline

- Snapshot `golden-2027-01-01` on every running VM across the three hosts.
- The backup disk on pve-client had dropped during the move and its mount pointed at a device that no longer existed ([issue #70](05-issues.md)). Checked it with fsck (clean), remounted, and the NFS shares came back on pve-edge and pve-sec.
- Cleared RTR01's old host key on pve-client (it changed with the new RSA keys), ran the Cisco backup once, and kept copies as golden-2027-01-01 files. Sizes match earlier nights.
- Wrote down what healthy looks like: [09-healthy-baseline.md](09-healthy-baseline.md).

## Day 15 (Jan 1) — cleanup and Wazuh passwords

- Removed the last two RDP forwards from RTR01 (33892 and 33893). After the rebuild they pointed at rad01 and ca01, which took over the old Windows IPs. WAN-IN entries 30 and 60 got rewritten as 31 and 61 with only 8443, 2240 and 8444. The new entries went in before the old ones came out, so access never dropped.
- Rotated the two Wazuh passwords that were still defaults: kibanaserver (the dashboard's indexer account) and wazuh-wui (the dashboard's API account). Both new passwords are random and were never printed. This 4.14 docker layout keeps the indexer certs and security config under /usr/share/wazuh-indexer/config/, not where older guides put them, so the first securityadmin run failed with "Could not find certificate file". Checked the mounts in docker-compose.yml, reran against config/certs and config/opensearch-security, and got "Done with success". Before that I confirmed internal_users.yml already held a non-default admin hash, since securityadmin loads every user in that file and could have reset admin. Both old defaults now get 401.

## Day 15 (Jan 1) — step-ca certs for LDAPS

- Until now each DC served the self-signed cert Samba made on first start, and rad01 and rad02 trusted a bundle of the two. ca01 issued 90-day certs for dc01 and dc02 with the short name, FQDN and IP as SANs. The .crt from `step ca certificate` includes the intermediate.
- Order, so 802.1X never broke: added the step-ca root to the rads' existing trust file (samba-dcs-ca.pem) and restarted them, switched dc02 (the standby), checked from rad01 that its bundle verified dc02, switched dc01, then cut the trust file down to the step-ca root alone.
- Samba: files in /var/lib/samba/private/tls (key 600 root), and `tls enabled`, `tls keyfile`, `tls certfile` and `tls cafile` in [global]. smb.conf.pre-ldaps is the rollback. `openssl s_client -connect <dc>:636 -CAfile <root>` gives "Verify return code: 0 (ok)" on both DCs.
- Port 5 re-authenticated after the trim: Login OK at 7:05 PM, so the group lookup now runs over LDAPS with only my CA trusted.
- The DC certs expire April 1. They need a renewal timer before then.

## Day 15 (Jan 1) — RED isolation test

- Built red01, a Debian 12 container (CT 500 on pve-sec, 512 MB, VLAN 50, no password, driven with `pct exec`).
- It took four fixes to get a lease and an alert ([issue #71](05-issues.md)): RED's interface on FW02, a DHCRelay relay for RED, dnsmasq disabled (it was holding the DHCP port), and logging on RED-block-private.
- Result: red01 reached none of dc01, ca01, rad01, SEC01, CLIENT01, SW01 and RTR01 management, the Google Wifi, pve-edge or RTR01's WAN side. The internet stays open for tool updates. Every attempt raised 100300 (RED to lab) or 100301 (RED to home) at level 12.
- Also spotted in FW02's live log: CLIENT01 keeps trying to reach ca01 on 8443 and hits default deny. Something there is trying to talk to step-ca. To look at.

## Day 15 (Jan 1) — backups that can't fail quietly (#70 follow-up)

- pve-client already had `is_mountpoint /mnt/usb-backup` on the usb-backup storage, and cisco-backup.sh already checked `mountpoint -q`. Neither would have caught today's failure, because the dead disk still counted as mounted.
- cisco-backup.sh now also proves it can write (touch and remove a test file) and logs `cisco-backup: FAILED` if not. The NFS exports for pve-edge and pve-sec got `mp=/mnt/usb-backup`, so they're only served while the disk is mounted, instead of exporting a bare folder on pve-client's system disk.
- dc01 and ca01 back up to /var/backups on the VMs themselves (vzdump carries those to USB weekly). Their cron lines now end in `&& logger -t <job> OK || logger -t <job> FAILED`. Ran both once by hand.
- Wazuh rule 100423 (level 10): program samba-backup, stepca-backup or cisco-backup with FAILED. Tested with wazuh-logtest.
- Gap: the Proxmox hosts have no Wazuh agent, so a cisco-backup failure only lands in pve-client's journal. Agents on the hypervisors go on the roadmap.
---

Next up: CLIENT01's blocked calls to ca01:8443, the new SSDs (the enclosures can't read them), delete the parked Windows VMs after Jan 4, then the redesign. See the [roadmap](06-roadmap.md).
