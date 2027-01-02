# Issues Log

Every real problem I hit, with the symptom, what caused it, and the fix. This is the file I'd have wanted before I started. Most of these aren't in any tutorial.

---

### #0 — Duo doesn't belong on wired 802.1X (design call, not a bug)

I wanted Duo MFA everywhere, including port authentication. It doesn't work that way. Duo's Authentication Proxy can't do EAP-TLS, and even if it could, a phone push on every port re-auth is unusable. So NPS handles 802.1X directly with EAP-TLS and machine certs, and Duo goes in front of admin logins (firewall, switch, VPN, RDP). That's also how you'd do it in production.

### #1 — Laptops have one NIC; the lab needs more

Each laptop has a single built-in Ethernet port. The lab needs each host trunked to the switch with multiple VLANs, plus a spare port to hand to the 802.1X client. I used ASIX AX88179A USB gigabit adapters. On Proxmox 9 they show up as `nic2` style names, not the `enx...` I expected, and they run on the generic `cdc_ncm` driver with no extra install.

### #2 — Hosts on the wrong subnet, couldn't reach anything

My management PC was on two networks at once: 192.168.0.x (Wi-Fi) and 192.168.86.x (wired, behind the Google router). I set the Proxmox hosts to 192.168.0.x to match the first one. They couldn't reach the gateway or each other, because the wired network the switch plugs into is 192.168.86.x. Fixed by moving all three hosts onto 192.168.86.x.

### #3 — Google Wifi can't do static routes

This one's structural. My home router is Google Wifi, which has no option for static routes. That means the management PC on the home LAN can't reach the lab VLANs behind the firewall. I worked around it by keeping Proxmox management on the home LAN permanently and reaching everything else through port forwards on VyOS (see [#18](#18--novnc-console-cant-paste)). If I ever swap the router for something that routes, this goes away.

### #4 — A sed typo broke the network config

Fixing #2, I ran a search-and-replace that was missing a character, so `192.168.0.13` became `192.168.13`, which isn't a valid address. The interface wouldn't come up. Lesson: check the replacement string before you run sed across your network config, and keep a console open so you can fix it when it bites.

### #5 — Default hostname `pve` on a fresh install

One host installed with the default hostname `pve` instead of `pve-edge`. Proxmox uses the hostname as the node name and it's a pain to change once VMs exist, so fix it early. `hostnamectl set-hostname`, correct `/etc/hosts`, then remove the stale node directory under `/etc/pve/nodes/`.

### #6 — Downloaded the wrong Windows Server ISO

The DC install kept dropping to PXE boot. The "ISO" I'd downloaded had the volume label `SERVER_FOD_LP_X64FRE_MULTI_DV9`, which is the Features on Demand / Language Pack disc, not the installer. It isn't bootable. The tell: `file your.iso` prints `(bootable)` for a real install ISO and doesn't for this one. Got the actual eval ISO from the Microsoft Evaluation Center and it booted.

### #7 — UEFI "press any key" and the boot falling through to PXE

Even with a good ISO, the VM dropped to network boot because the UEFI firmware only waits a few seconds for a keypress at "Press any key to boot from CD or DVD." Two fixes: remove `net0` from the boot order so a miss is obvious instead of hiding behind PXE, and send the keypress reliably with `qm sendkey <vmid> ret` from the host shell, or pick the DVD from the UEFI boot menu directly.

### #8 — Windows Setup shows no disk

Windows Setup has no driver for Proxmox's VirtIO SCSI controller, so the install disk is invisible until you load one. At the disk screen, Load driver, browse the VirtIO CD to `vioscsi\2k25\amd64` (or `2k22`), pick the Red Hat VirtIO SCSI controller, and the disk appears. After first login, run `virtio-win-guest-tools.exe` to get the network driver and guest agent.

### #9 — DHCP scope created on the wrong network

A PowerShell loop built the scopes as `101.10.x.0` instead of `10.10.x.0`. An extra `1` slipped into the start-range address, and because the first run created them, every re-run then failed with "ResourceExists" while the option-set commands couldn't find the correct `10.10.x.0` scopes. Deleted the bad scopes by ID and recreated them one line at a time instead of in a loop.

### #10 — Admin account typo: `to-admin` vs `t0-admin`

Created the tier-0 admin with SamAccountName `to-admin` (letter o) instead of `t0-admin` (zero). `Add-ADGroupMember` then couldn't find `t0-admin`. Fixed the logon name with `Set-ADUser -SamAccountName` and the UPN to match. A zero and an o look identical in a lot of console fonts, which is exactly how this happens.

### #11 — Group name typo: missing hyphen and wrong case

A group came out as `GG8021X-Users` for the display name and `GG-8021x-Users` for the logon name, instead of `GG-8021X-Users`. Windows ignores case on the logon name, so only the display name actually mattered, but I fixed both with `Rename-ADObject` (display name) and `Set-ADGroup -SamAccountName` (logon name) so later NPS policies find it by the right name.

### #12 — Intel e1000e NIC "Detected Hardware Unit Hang"

The big one. pve-edge kept losing its network, which dropped VyOS and so the whole lab's internet. The kernel log showed `e1000e ... nic1: Detected Hardware Unit Hang` repeating every two seconds. It's a known Proxmox problem with that Intel chip's hardware offloads hanging under load. I tried turning off the offloads (`ethtool -K nic1 tso off gso off gro off`, then `tx off rx off`, plus EEE off), and it kept hanging. The fix that worked was moving the bridge onto a Realtek USB adapter and leaving the Intel port unused. The lab now runs pve-edge on `nic0` (USB) by design.

### #13 — Ubuntu install failing at apt, then at kernel

The SEC01 install failed twice: first at "configuring apt," then at "installing kernel." Both download steps. SEC01's internet routes through VyOS on pve-edge, and pve-edge was the host with the flapping NIC from #12, so the downloads kept getting cut off. After fixing the NIC I did an offline install (disable network in the installer, install from the ISO) and configured netplan afterward. The offline route also removed the dependency on pve-edge's network entirely during install.

### #14 — Wazuh agent: "Invalid server address found: '0.0.0.0'"

The Windows agents installed but never checked in. The agent log showed `Invalid server address found: '0.0.0.0'`, which means it had no manager to connect to. The first install command had `WAZUH_MANGER` instead of `WAZUH_MANAGER`, so the address never got written to the config and later reinstalls inherited the broken file. Clean fix: uninstall, delete `C:\Program Files (x86)\ossec-agent`, reinstall with the parameter spelled correctly.

### #15 — Wazuh agent MSI saved without a .msi extension

`Invoke-WebRequest -OutFile $env:tmp\wazuh-agent` saved the installer with no extension, and msiexec wouldn't register the service from it. The file downloaded fine (right size), it just needed the `.msi` on the name. Rename it, install with `Start-Process msiexec -Wait`, and the service shows up.

### #16 — DC only logging successful logons

I ran the wrong-password test and nothing showed in Wazuh. `auditpol /get /category:"Account Logon"` showed the DC was auditing Success only, so failed Kerberos and NTLM events (4771, 4776) were never written. Turned on failure auditing for Credential Validation and the Kerberos subcategories, and the 4771s appeared. One catch: `auditpol` changes get overwritten by a Group Policy refresh, so this has to move into the audit GPO to stay. It's on the [roadmap](06-roadmap.md).

### #17 — Changing Wazuh's default admin password

This took way longer than it should have, because Wazuh's generic docs don't match the wazuh-docker layout. `securityadmin.sh` failed three times on wrong paths:

1. Certs aren't at `/usr/share/wazuh-indexer/certs/`. In wazuh-docker they're at `/usr/share/wazuh-indexer/config/certs/`.
2. The security config directory isn't `/usr/share/wazuh-indexer/opensearch-security/`. It's `/usr/share/wazuh-indexer/config/opensearch-security/`.

The working reload used both corrected paths. Also worth stating plainly: the bcrypt hash you generate is not reversible, so write down the password when you set it. I burned time trying to recover a password from its hash before remembering that's the whole point of bcrypt.

### #18 — noVNC console can't paste

The Proxmox web console can't paste into a Windows VM out of the box, which made every long command a retype. Rather than fight it, I set up proper remote access: RDP for the Windows VMs and SSH for Linux, forwarded through VyOS and locked to my management PC's address. Copy and paste works normally after that, and it's how you'd administer these in real life anyway.

### #19 — Enterprise CA install needs Enterprise Admins

Installing the AD CS role is fine as any admin, but configuring an Enterprise Root CA failed as my tier-0 admin account. An Enterprise CA writes into the Configuration partition of the forest, which needs Enterprise Admins membership, and my t0-admin was only in Domain Admins. Ran the `Install-AdcsCertificationAuthority` step as the forest Administrator instead, which is in Enterprise Admins by default.

### #20 — Set CDP and AIA before you issue any certificates

The CRL and AIA URLs get written into every certificate at the moment it's issued. The default config only publishes the CRL to LDAP, which domain machines can read but a Linux client or a firewall can't. If you add the HTTP location later, every cert issued before then is missing it and has to be reissued. So I stood up IIS on the CA, added the HTTP CDP and AIA, and published the CRL there before issuing a single cert. Two snags along the way: IIS blocks the `+` in delta CRL filenames until you enable double-escaping on the virtual directory, and `certutil -crl` throws "RPC server unavailable" if you run it while the CA service is still restarting. Give the service a few seconds and it works.

### #21 — sconfig takes network settings one field at a time

On Server Core, sconfig's network menu asks for each value separately. The first prompt wants a single `S` for static, not the whole config on one line. Then it asks for the IP, the mask, and the gateway in turn, each on its own prompt, and DNS is a separate menu option after that. Pasting "static, IP x, mask y, gateway z" just gets rejected over and over.

### #22 — Domain join needs the domain-qualified username

The sconfig domain join failed with "user name or password is incorrect" when I gave a bare username. The prompt asks for `domain\user`, and a bare name gets read against the local machine. Prefixing it with the NetBIOS domain fixed it. The useful part of the error: it had already reached the DC and the DC rejected the credential, which meant DNS and connectivity were fine and it was purely a credential problem.

### #23 — Server Core VM defaulted to the wrong timezone

CA01's event log timestamps were three hours behind real time. The VM had come up on the default timezone, not mine, so its events would have looked skewed against every other host in the SIEM. The UTC clock was correct (Kerberos and the domain join worked), it was only the display timezone. `Set-TimeZone -Id "Eastern Standard Time"` fixed it. Worth checking on every new VM, because skewed timestamps make correlation in the SIEM a nightmare.

### #24 — 2TB USB drive not detected (closed Dec 29, see #58)

Added a 2TB and a 500GB USB drive to the stack. The 500GB shows up fine; the 2TB doesn't appear at all. Nothing in `lsblk` is the right size and the kernel doesn't log it on plug-in. Most likely a power problem, since a 2TB USB disk often needs more than a laptop port delivers and wants its own power adapter or a powered hub. Parked for now, since it's not blocking anything. Both USB drives turned out to be spinning disks, so the plan is backups and cold log archive on them, not the live Wazuh index, which belongs on faster storage.

### #25 — RAS and IAS Server template can't autoenroll

The plan was to publish the built-in RAS and IAS Server template and let NPS01 autoenroll. It never would have worked. That template is schema version 1, and v1 templates don't support autoenrollment at all. Duplicated it as Homelab NPS Server (Server 2016 compatibility), gave RAS and IAS Servers Read, Enroll, and Autoenroll, published the duplicate, and stopped issuing the original.

### #26 — Published the built-in template instead of my duplicate

Autoenrollment GPO applied, AEPolicy was 7, and still no certs. `certutil -CATemplates` on the CA showed the problem: it was issuing the built-in `Workstation` template, not my `HomelabWorkstationAuth` duplicate. The built-in one only grants Domain Computers Enroll, not Autoenroll, so nothing gets pushed. Easy to do in the "Certificate Template to Issue" picker because the names are close. Fixed with `certutil -SetCATemplates +HomelabWorkstationAuth` and `-Workstation`. Side note: the "Auto-Enroll: Access is denied" on every line of that output is about the logged-in admin, not the computer. Ignore it.

### #27 — NPS01 was never registered in AD

`Get-ADGroupMember "RAS and IAS Servers"` came back empty. Without that membership NPS can't read accounts' dial-in properties, and the server cert template's permissions wouldn't apply to it either. Added `NPS01$` to the group and rebooted it, since a computer only picks up new group membership at boot.

### #28 — Subcategory override switched off auditing I didn't set

After turning on "Force audit policy subcategory settings to override audit policy category settings," `auditpol` on DC01 showed No Auditing for User Account Management, Security Group Management, Audit Policy Change, and the rest. The override means the advanced policy is the only policy, so anything not set in the GPO is off. Built out the full list: account management, policy change, sensitive privilege use, DS access, process creation with command line, certification services, and account lockout with Failure (lockouts are failure events, so Success alone records almost nothing). Also found NPS01 showing No Auditing for Network Policy Server even after a gpupdate, so that subcategory has to be added to the GPO as well.

### #29 — Switch management IP wasn't what my docs said

`show ip` on the Zyxel listed VLAN 1 as 192.168.1.1, the factory default, not the 192.168.86.2 in my design. That address is the switch's "inband default" and can't be removed with `no ip address`. It's replaced with `ip address default-management <ip> <mask>` in VLAN 1. The default gateway is set per VLAN on this firmware, so it went under VLAN 10. I also added a second management IP, 10.10.10.2 on VLAN 10. The switch has to reach NPS01 for RADIUS, and Google Wifi can't route from the home LAN to the lab. Lesson: run `show ip` before trusting your own notes.

### #30 — Zyxel shows the RADIUS shared secret in plain text

`show radius-server` prints the key in clear text. Blank it out before pasting switch output anywhere, and assume anyone with read access to the switch has the secret. Rotate it on both NPS and the switch if it ever leaks.

### #31 — realm join: "Preauthentication failed"

`realm join` failed with `Couldn't authenticate as: t0-admin@AD.HOMELAB.INTERNAL: Preauthentication failed`. That's Kerberos saying the password was wrong. Clock skew gives a different error, and DNS was already fine because discovery worked. `kinit t0-admin@AD.HOMELAB.INTERNAL` isolates it from the join. The Proxmox noVNC console can mistype symbols because of keyboard-layout mismatches, so I reset the password to something the console can type and SSHed in for everything after. Side finding: five bad attempts and the account wasn't locked, so the domain has no lockout threshold. That's on the hardening list.

### #32 — Linux join left a short dNSHostName

After the join, `Get-ADComputer CLIENT01` showed dNSHostName as `client01`, not `client01.ad.homelab.internal`, because the VM's hostname had no domain. NPS matches machine certs against that name. Fixed it with `Set-ADComputer -DNSHostName`, added the `HOST/` SPN with `setspn -S`, and added the FQDN to `/etc/hosts` on the client so `hostname -f` returns the full name.

### #33 — Certs from offline requests need a strong mapping

Since Microsoft's certificate-based authentication hardening (KB5014754) hit full enforcement, a cert that only names an account isn't enough. It has to be strongly tied to the AD object. Autoenrolled Windows certs carry a SID extension that does this. A cert built from a CSR off a Linux box doesn't. Mapped it explicitly by setting `altSecurityIdentities` on the computer account to `X509:<I>issuer<SR>serial`, with the issuer DN in reverse order and the serial number byte-reversed. A lot of NPS deployments broke on this one.

### #34 — netplan apply hung on the 802.1X config

`netplan apply` sat forever starting `netplan-wpa-…`. The interface name in the YAML was still the placeholder from my notes, so wpa_supplicant was waiting on a NIC that didn't exist. Put in the real `enx…` name from `ip -br link` and it came up. Even with the right name, apply can wait a while on a port with no 802.1X authenticator, and Ctrl+C there leaves the config in place.

### #35 — Client gets no EAP request (closed, Day 8)

On the test, the supplicant shows "Associated," then exactly 60 seconds of silence, then `EAP-FAILURE`. There's never an `EAP-STARTED`. So the switch never answered, nothing reached NPS, and NPS logged nothing.

It turned out to be three problems stacked on top of each other:

1. **CLIENT01 had a second NIC that bypassed 802.1X.** Besides the passed-through USB adapter, the VM still had its default Proxmox virtual NIC, which reached the network over pve-client's trunk port. That's why SSH kept working while the "real" port was blocked. Removed it with `qm set 140 --delete net0`. If a test client has any other path to the network, you aren't testing NAC.
2. **The switch couldn't reach NPS.** ZyNOS keeps a separate routing table per IP interface, and traffic the switch originates, RADIUS included, leaves from the default-management IP. That was VLAN 1, which has no route to the lab, so the switch couldn't even ping its own VLAN 10 gateway. Fixed by making the VLAN 10 address the default-management IP with the gateway on it, and putting 192.168.86.2 back as a plain IP on VLAN 1. `pktmon` on NPS01 confirmed RADIUS packets from 10.10.10.2 arriving after that.
3. **NPS rejected the machine with Reason Code 8.** The packets arrived and NPS sent back Access-Rejects (6273, reason 8: the user account doesn't exist). The `HOST/` SPN fix from #32 had never actually been applied. Once it was, the next attempt got EAP-TLS method 13, the client validated NPS01's cert against homelab-Root-CA, `EAP-SUCCESS`, and NPS logged 6272 under Wired-8021X-EAP-TLS on NAS port 5.

Port 5 blocked traffic before auth (apt failed), so it fails closed. Dynamic VLAN assignment isn't proven yet, because port 5's PVID is statically 30 anyway.

### #36 — Wazuh doesn't alert on NPS out of the box

NPS01's agent was forwarding 6272 fine, but nothing showed in the dashboard. The stock ruleset has no rule for 6272/6273, and the dashboard only shows alerts, not raw events. Wrote two custom rules in `local_rules.xml`: 100200 (6272 granted, level 3) and 100201 (6273 denied, level 8), both mapped to T1078. To check what the manager actually receives, turn on `logall_json` temporarily and grep `archives.json`. Turn it back off after, because it fills the disk. Also, a rule can't match an event that happened before it existed. I had to replug the client to generate a new 6272 before there was anything to test against.

The negative test worked: pulled CLIENT01 from NAC-Wired-Computers, it got denied and rule 100201 fired, put it back, and the next 6272 fired 100200. The supplicant retries every few seconds after a reject, so one denied device made 101 alerts. That needs a frequency rule.

### #37 — The SIEM was quietly not indexing anything

Even with the rule firing (it was in `archives.json` and `alerts.json`), the dashboard showed nothing. `filebeat test output` inside the manager container returned `401 Unauthorized` from the indexer. Filebeat ships alerts from the manager to the indexer, so no alerts of any kind were being indexed.

The cause was three copies of the indexer admin password that didn't agree. The indexer's security index held a hash from an earlier change, docker-compose.yml had a different password, and Filebeat's own `/etc/filebeat/filebeat.yml` had a third. That file is on the `filebeat_etc` Docker volume, so editing compose and recreating the container never changed it. Fixed it with the full procedure: new hash from `hash.sh` into `internal_users.yml`, recreate the indexer, run `securityadmin.sh` to load it, update compose, update `filebeat.yml` on the volume, and recreate the manager and dashboard. Afterward the dashboard threw a 500 until I cleared the browser cookie from the old session.

The part that matters: the dashboard looked healthy the whole time, because agent status comes from the Wazuh API, not the indexer. A SIEM can be dead and still look fine. It needs a health check that alerts when no new alerts have been indexed for a while.

### #38 — DC01 wasn't auditing failed passwords (closed, Day 9)

Tested the new lockout policy (10 attempts, 15 minutes) by sending bad passwords to a throwaway account. It locked out and 4740 reached Wazuh. But DC01 logged zero 4771 or 4776 events for the bad passwords before the lockout. `auditpol` showed Credential Validation and Kerberos Authentication Service at No Auditing. Logon was on, but that's 4625 on the machine being logged into, not the DC checking the password. Same mistake as #28: with the subcategory override on, anything not in the GPO is off. A password spray would have shown up only as the final lockouts. Adding the Account Logon subcategories to SEC-Audit-Advanced.

Day 9 follow-up: added Credential Validation, Kerberos Authentication Service and Kerberos Service Ticket Operations to the GPO. The first retest still showed nothing, because it was an LDAP bind run on DC01 against itself. The DC counted the bad passwords (BadLogonCount went up) but logged no 4771, 4776 or 4625. The same test from CLIENT01 with `kinit` produced six 4771s and two 4768s. Run audit tests from a separate client.

### #39 — NPS kept the old RADIUS secret until it was restarted

Rotated the shared secret on NPS01 (`Set-NpsRadiusClient`) and the switch. Auth stopped, and NPS's System log filled with Event 18 every 30 seconds ("Message-Authenticator attribute that is not valid"), which is NPS's signal for a shared-secret mismatch. I exported the NPS config and compared, and the two secrets were identical. `Restart-Service IAS` fixed it on the spot. The cmdlet changes the stored config, but the running service keeps the old secret until it restarts. NPS drops mismatched packets without writing anything to the Security log, so Event 18 in the System log is the only place it shows up.


### #40 — Not enough RAM on pve-edge for the firewall

The PA VM-50 needs 2 vCPU, 5.5 GB RAM and a 60 GB disk. pve-edge runs VyOS, DC01 and NPS01 and only had 5.4 GB available. Every host's vmbr0 is VLAN-aware and the switch trunks carry every VLAN, so the firewall can run on any host. It went on pve-client, which had 9.1 GB free.

### #41 — Firewall management on the quarantine VLAN

I put the PA's management port on VLAN 99, assuming that was management. My own design doc says 99 is QUARANTINE (802.1X failures, no internet), and management is VLAN 10. I moved it to 10.10.10.4 on VLAN 10 and kept VLAN 10 on VyOS, so management stays out of band and a bad PA policy can't lock me out. Lesson: check the design doc before choosing a VLAN.

### #42 — VyOS DHCP relay was tied to the VLAN being moved

VyOS relays DHCP for VLANs 30, 50 and 99 to DC01, with `upstream-interface eth0.20`. Deleting vif 20 would have broken the commit and the relay. I set the upstream to eth0.100 (transit) first, then removed the listen interfaces for each VLAN as it moved. On the PA, the relay is set per subinterface under Network > DHCP > DHCP Relay.

### #43 — PA isn't sending syslog (closed, PA removed)

The syslog server profile (10.10.40.10, UDP 514, BSD), the System and Config log settings and the `default` forwarding profile (traffic and threat) all send to WAZUH, and it's committed. Wazuh has a syslog `<remote>` on 514/udp allowed from 10.10.10.4. Management can ping SEC01. But tcpdump on SEC01, on VyOS eth0.10 and on the PA's own management port (`tcpdump filter "udp port 514"`) all show zero packets, and the config log has every commit. So the logs exist and aren't being sent. `show system info` shows `serial: unknown` and `vm-license: none` on PAN-OS 11.2.3-h3, so the firewall was never licensed. Next step is activating the auth code (Device > Licenses), then retesting. If syslog still doesn't send after that, check the syslog service route. The match lists first had no `send-syslog` action at all, because the profile has to be added inside each match list's Syslog box.

Closed Dec 24: the PA was removed instead of licensed (see the build log). Lessons for any firewall: confirm the license before building on it, and on PAN-OS the syslog profile has to be added inside each log-settings match list.

### #44 — Management PC changed address after a router outage

Google Wifi went down overnight. My PC came back on .20/.21 instead of .250, and every VyOS destination NAT rule is limited to source .250, so all the lab forwards stopped working from my PC. The fix is a DHCP reservation for the management PC on the home router. Restricting the forwards to one address is right, but that address has to be pinned.

### #45 — Rollback left VyOS without two gateways

After removing the Palo Alto I re-added the VLAN 20, 30, 40 and 50 addresses on VyOS, but 20 and 40 never came back. Nothing obvious broke at first. Then the switch's RADIUS packets to NPS01 and the DHCP relay to DC01 started looping between VyOS and OPNsense, so 802.1X failed and port 5 never opened. Fix: re-add the vifs and delete the stale static routes. Lesson: run `show interfaces` and `show ip route` after every gateway change, not just after the ones that feel risky.

### #46 — OPNsense console wouldn't create a VLAN on a trunk NIC

Option 1 asked for VLANs, took vtnet1 and tag 100, but never offered the VLAN as a WAN choice. I stopped fighting it and gave the VM one Proxmox NIC per VLAN with the tag set on the NIC. It's easier to read in the GUI anyway, and each interface name matches a VLAN.

### #47 — WAN static IP saved but not applied

After a reboot WAN came up with no address, even though config.xml had 10.10.100.2/29. Setting it by hand proved layer 2 was fine, and `configctl interface reconfigure wan` made OPNsense apply its own config. Watch it after the next reboot.

### #48 — OPNsense GUI refused logins through the port forward

"HTTP_REFERER does not match." The browser shows VyOS's address (192.168.86.14), which OPNsense doesn't know about. Added it under alternate hostnames from the console shell (the console mangled a long sed line, so type it carefully or use vi). Also needed a VyOS source NAT rule so replies to my PC go back through VLAN 10 and don't leak out WAN.

### #49 — Temp allow rules with the wrong source

SERVERS-temp-allow had source SECURITY net, and one SECURITY rule had a source port set. Inbound on both interfaces hit the default deny, so DC01, NPS01 and SEC01 lost the internet and the agents lost the manager. RDP and the dashboard still worked because they come in on WAN, which made it look like a routing problem. The live log showed the default deny on SERVERS and SECURITY in a few seconds.

### #50 — OPNsense logs reach Wazuh but don't alert (mostly fixed Dec 27)

Two parts. First, `allowed-ips` in ossec.conf still had the Palo Alto's address, so remoted logged `Message from '10.10.40.1' not allowed`. That's fixed in the container copy and the host copy, and the manager restarted. Also, my user isn't in the docker group, so the restart I thought I ran never happened without sudo.

Second, the built-in pfSense rule that OPNsense filter logs land on (87701, drop event) has `no_log`, so a single block never becomes an alert. Only 18 blocks from one source in 45 seconds trip 87702. Fix: override 87701 without `no_log` and add lab-specific rules (see the roadmap).

Dec 27 update: the remote log target on OPNsense only had configd and audit picked, so no `filterlog` lines were being sent at all. Added "filter". wazuh-logtest decodes them as `pf` with srcip, dstip and action. Overrode 87701 without `no_log` in local_rules.xml, restarted the manager (logtest loads rules fresh, the running manager doesn't), and 24 block alerts landed in the indexer. Still to do: my burst rule 100302 never fires because the built-in 87702 catches the same burst first, so 100302 gets removed. The RED escape rules 100300/100301 are untested until there's a VM on VLAN 50. Also FW02's clock was 5 hours ahead until I set the timezone to America/New_York. Turning logall on means editing the host copy (config/wazuh_cluster/wazuh_manager.conf), because a restart reloads it.

### #51 — Live View showed hours-old entries on top

FW02's clock was 5 hours ahead of real time until I set the timezone. Those entries are stamped Dec 28, so Live View's newest-first sort kept them above everything logged after the fix, and twice I read stale data as "nothing is hitting the temp rule". Filter Live View by rule name, IP or date (`2026-12-27T19`) instead of trusting the top of the list. Set the timezone at install.

### #52 — Servers using 1.1.1.1 as a second DNS server

CA01 had 10.10.20.10 and 1.1.1.1, and SEC01 had the same. Domain members should only use the DC: anything answered by 1.1.1.1 can't resolve AD names, and those lookups never reach DC01's logs. Fixed with Set-DnsClientServerAddress on CA01 and netplan on SEC01. DC01 points at itself, which is correct.

### #53 — CA01 activated against an unofficial KMS server (cleaned up Dec 27)

`slmgr /dlv` on CA01 showed VOLUME_KMSCLIENT with a KMS host of 108.181.4.2:1688. Microsoft doesn't run public KMS servers, so this is a third-party activation host, and CA01 was contacting it every two hours. DC01 and NPS01 run the Windows Server 2025 evaluation edition (TIMEBASED_EVAL). Plan: clear it with `slmgr /ckms`, `/upk` and `/cpky`, block TCP 1688 outbound with logging, and rebuild CA01 from the evaluation ISO at some point. The exact rules already stop it from reaching that host.

### #54 — Lab DNS broke when the SERVERS temp rule went away

DC01 forwards to 1.1.1.1 and 9.9.9.9, and the DC01-dns-out rule wasn't matching. With the temp rule gone, internal names still resolved but every internet name got SERVFAIL. At first it looked UDP-specific, because the dig that worked over TCP happened to ask for an internal name. Changing one thing at a time (same name over UDP, internet name over TCP) showed it was the forwarders. Rebuilt the rule with source 10.10.20.10/32, TCP/UDP, destination not PRIVATE_NETS, port 53.

Dec 27 cleanup for #53: cleared the KMS host and removed the key (`slmgr /ckms`, `/upk`, `/cpky`). Found the activator's persistence, a non-Microsoft scheduled task `\Activation-Renewal` running `C:\Program Files\Activation-Renewal\Activation_task.cmd`, and removed the task and folder. No SppExtComObjHook.dll and no IFEO hook. Ran a Defender full scan. Added `block-KMS-1688` (logged) at the top of SERVERS so any return shows up by name. CA01 now runs unactivated. A rebuild from the evaluation ISO is on the roadmap.

### #55 — DC01 and NPS01 shutting down every hour (Dec 27)

Both servers started powering off about once an hour. The System log showed event 1074 from `C:\Windows\system32\wlms\wlms.exe` with "The license period for this installation of Windows has expired", and the WLMS entries in the Application log said the same. `slmgr /dli` and `/dlv` on DC01 returned "product key not found", so the evaluation key was gone. The shutdowns start at 7:32 PM, the same evening as the #53 cleanup, so the likely cause is the `slmgr /upk` step being run on the wrong servers as well as CA01. `/rearm` and `/ato` can't work with no key installed.

One server then showed ServerStandard with a VOLUME_KMSCLIENT GVLK (hostname not confirmed yet) and `/ato` failing with 0x8007232B, since the lab has no KMS host. An in-place repair from the evaluation ISO on NPS01 offered only "Nothing" (a clean install), so it was cancelled. Clean options were a snapshot, an in-place repair or a reinstall. Decided instead to move identity to Samba AD, FreeRADIUS and step-ca (see [07](07-linux-identity-rebuild.md)).

Lesson: activation and licensing commands change the machine they run on with no confirmation. Check `hostname` before running them, and snapshot first.

### #56 — RTR01 up/up on both links but no ARP replies (Dec 28)

After the cutover RTR01 couldn't ping the Google Wifi or FW02, and `show arp` showed 10.10.100.2 as Incomplete and nothing for 192.168.86.1. Both interfaces were up/up, so it looked fine at layer 1. `show cdp neighbors` on SW01 showed the router's Gi0/0/1 (the trunk) on Gi0/7 (the VLAN 86 access port), so the cables were swapped: the untagged WAN landed in native VLAN 999 and the tagged subinterfaces hit an access port. Swapped them and both pinged. Label the cables, and check CDP and the MAC table before debugging anything above layer 2.

Two other things from the same night. A ping sourced from an inside interface (`ping 8.8.8.8 source Gi0/0/1.100`) fails even when NAT works, because IOS XE doesn't NAT traffic the router generates itself. Test NAT from a host behind it. And the FW02 GUI forward now needs a WAN rule; to add it the first time, I disabled pf from the FW02 console shell (`pfctl -d`), added the rule in the GUI, then turned pf back on with `pfctl -e`.

### #57 — 802.1X on the new FreeRADIUS failed twice before it worked (Dec 29)

First, SW01 showed User-Name `host/client01.ad.homelab.internal` and Authz Failed. That's the NPS-era identity: CLIENT01's supplicant is run by netplan (`/etc/netplan/60-8021x.yaml`, service `netplan-wpa-<interface>`), not by the `wpa_supplicant-wired@` unit I added, and it still pointed at the old cert. Updating the identity and cert paths in the netplan file fixed that side. Second, `freeradius -X` showed "invalid Message-Authenticator! (Shared secret is incorrect.)" for every request. The request was arriving from the right address and matching the right client, so only the secret could be wrong. Generated a hex secret with `openssl rand -hex 16` and pasted it into both clients.conf and the switch; FreeRADIUS only reads clients.conf at start, so the debug had to be restarted too. Run `freeradius -X` for the first test of anything: it names the exact failure.

### #58 — The "2TB" USB drive is counterfeit (Dec 29)

The drive showed up on pve-edge as `sda 1.9T usb` with the model string "ProductCode", which is a placeholder that cheap fakes often carry. `f3probe --destructive --time-ops /dev/sda` reported "a counterfeit of type limbo": 61.75GB usable out of 1.91TB announced, with a USB ID of 048d:1234. A drive like that accepts writes past its real size and loses them without an error, so backups would look fine until a restore. Ran `f3fix --last-sec=129507839` so the partition matches the real size, then unplugged it. It isn't used for backups. A second backup copy needs a real external disk from a known brand. Test any new drive with f3probe before trusting it.

### #59 — vzdump stuck for three hours in an NFS write (Dec 29, open)

The first test backup of rad01 to the NFS share started at 7 PM and stopped growing within a minute. A Ctrl+C left the task running, holding the global vzdump lock and `lock: backup` on VM 126, so later backups just waited. The kernel log showed the task and its zstd child blocked in `nfs_wb_all` and `nfs4_file_flush`, and `ps` showed state D, so `kill` and `kill -9` did nothing. `umount -f -l /mnt/pve/usb-backup` failed the hung write, and the process exited. Then `qm unlock 126`. Proxmox remounted the share by itself, and the next two backups each finished in about 3 minutes. The guest agent showed rad01's filesystem thawed throughout.

Cause unknown. The stall began around 7:01 PM. The fake drive was plugged into pve-edge at 7:04, after it. There were no "server not responding" messages, no errors on pve-client's 500GB disk, and no network adapter events on pve-edge in that window. The NFS mount is `hard`, so any stall turns into an unkillable process. Watch the Sunday jobs. If it happens again, check the pve-client side first (`journalctl -k`, nfsd, `ip -s link`).

### #60 — LACP to RTR01: VLAN 10 stopped passing (Dec 29, resolved Dec 30)

The plan was Port-channel1 from RTR01 Gi0/0/1 + Gi0/0/2 to SW01 Gi0/6 + Gi0/22, with the .10, .99 and .100 subinterfaces moved onto Po1. Gi0/0/2 on the ISR4331 is SFP only and has no module yet, but the change was applied anyway. Po1 came up on one link with Gi0/6 bundled, and VLAN 100 worked: RTR01 still reached FW02. VLAN 10 didn't. SW01's MAC table only learned RTR01 on VLAN 100, and RTR01 never answered ARP on VLAN 10. SW01's management address is on VLAN 10, so it lost RADIUS, NTP and syslog until I rolled back. Gi0/10 had also joined the bundle from an earlier version of the commands.

My best guess is that IOS XE on the ISR4000 pins each Port-channel subinterface to one member link, and VLAN 10 landed on the dead Gi0/0/2. I didn't capture `show etherchannel load-balancing` to confirm it. Rolled back to the Gi0/0/1 subinterfaces and a plain trunk on Gi0/6. Gi0/10 and Gi0/22 are shut in VLAN 999. Next try: SFP in first, both links up, check the load-balancing mapping before moving VLAN 10, and don't save until VLAN 10 pings. Also, hold back the full change until the hardware check passes, so nothing gets applied early.

### #61 — pve-edge's USB NIC dropped out of vmbr0 (Dec 29)

SSH to dc01 on port 2220 timed out. pve-edge's console showed vmbr0 up but its USB adapter (r8152, nic0) wasn't in the bridge. dmesg: at 10:30 PM vmbr0 port nic0 went disabled, another USB device (usb 3-5) disconnected at the same moment, and the adapter reset and came back as eth0, renamed nic0, outside the bridge. dc01 and rad01 were cut off from 10:30 PM until I reseated the adapter at 11:56 and ran `ifreload -a`, which put nic0 back in vmbr0 at 11:59. My guess is that unplugging the fake drive (#58) jolted the adapter, but that's not proven. Fixes: a cron watchdog (/etc/cron.d/nic-watchdog) that runs `ifreload -a` within a minute if nic0 isn't in vmbr0, and a udev rule that keeps Realtek (0bda) USB devices from autosuspending. A `modprobe.d` usbcore option does nothing, because usbcore is built into the Proxmox kernel. Long term, these laptops need a better NIC or a powered USB hub.

Dec 30 update for #60: redone in stages with SX fiber in Gi0/0/2 and SW01 Gi0/25. RTR01's load balancing is flow-based, so the per-VLAN pinning guess was wrong. With a live link in the bundle, VLAN 10 passed on the first try, and both links now carry Po2 with zero loss when either one is pulled. The most likely cause on Dec 29 was the bundle running with Gi0/0/2 configured as a member with no module in it, but I never confirmed it. Lesson: bring the link up and test a throwaway VLAN over the bundle before moving production onto it.

### #62 — CRL checking rejected a valid cert: "different CRL scope" (Dec 30)

With `check_crl = yes` on rad01, CLIENT01 got "Login incorrect (OpenSSL says error 44 : different CRL scope)". step-ca's CRL carries a critical Issuing Distribution Point extension naming the URL it covers. CLIENT01's cert had no CRL Distribution Point extension, and OpenSSL only applies a CRL with an IDP to certs whose CDP matches, so it treated the cert as out of scope and failed closed. `openssl crl -text` on the CRL showed the IDP; `openssl x509 -ext crlDistributionPoints` on the cert showed nothing. Fix on ca01: set `crl.idpURL` explicitly in ca.json and add the same URL as `crlDistributionPoints` in an x509 template on the provisioner, then reissue the client cert. Any cert issued before the template still lacks the URL and will fail the same way, so every older cert needs reissuing before CRL checking goes on. Also: a revoke only reaches rad01 when the CRL is fetched again, which happens hourly, or right away by running update-crl.sh.

### #63 — CLIENT01 locked out after the cert test: missing cert file (Dec 30)

After swapping test and good certs back and forth, CLIENT01 lost its 802.1X session. The NIC was up, the gateway was unreachable, and SW01 showed Gi0/5 at Status Running with Security Status Unsecure. rad01 logged nothing new, because the supplicant never started TLS: wpa_supplicant said "OpenSSL: error:10080002:BIO routines::system lib" and "Private key passphrase needed". That pair means OpenSSL couldn't open a file. `ls -l /etc/ssl/homelab/` showed client01.crt and client01-good.crt were both gone. One of the swaps moved a file instead of copying it, and then the test key got shredded. The supplicant kept working off the copy in memory until a `netplan apply` reloaded it. Fix: opened Gi0/5 with `no authentication port-control auto`, issued a new cert from ca01, installed it as real files, kept a copy in /etc/ssl/homelab/old, and turned port control back on. Lesson: a Login OK in the RADIUS log doesn't prove the files on disk are good. Check them before restarting anything. And keep a backup pair before swapping certs.

### #64 — SEC01 join: "Cannot join this realm" (Dec 30)

`realm join` failed right away with no password prompt. That means realmd quit during discovery, before it ever authenticated. `realm discover -v` showed "Can't contact LDAP server", and the port loop showed 389 blocked. FW02's SECURITY interface only had a DNS rule to dc01, so the first fix was a TCP/UDP rule from SEC01 to DC01 on a new AD_JOIN alias. 389 was missing from that alias. After adding it (the alias is 88, 389, 445, 464, 636 and 3268), the join worked. realmd's first lookup is CLDAP on UDP 389, so the rule has to cover UDP as well as TCP.

### #65 — CLIENT01's computer object had a short dNSHostName (Dec 30)

An ldapsearch from rad01 for `(dNSHostName=client01.ad.homelab.internal)` returned nothing, even though CLIENT01 was joined and in the group. `samba-tool computer show CLIENT01` showed `dNSHostName: client01`. realmd and adcli take the name from `hostname -f`, and on CLIENT01 that returned the short name because /etc/hosts had `127.0.1.1 client01`. Windows always writes the full name. Fix: `127.0.1.1 client01.ad.homelab.internal client01` in /etc/hosts, then `sudo adcli update --host-fqdn=client01.ad.homelab.internal`, which also added host/ and RestrictedKrbHost/ SPNs with the full name. For the next Linux join: check `hostname -f` first.

### #66 — FreeRADIUS group check: edits that didn't land (Dec 30)

Three separate problems made the group check look broken. First, my user can't enter /etc/freeradius/3.0, so a `cd` there failed silently in a pasted block and the relative-path commands wrote into my home folder, including a file with the service account password (shredded). Second, a rollback line meant for "if this fails" got pasted with the test, which removed mods-enabled/ldap. After that, the config check failed with "Unknown attribute 'LDAP-Group'", because that attribute only exists when the ldap module loads, and the `&&` meant freeradius never restarted onto the new config. Third, `sed -i` on sites-enabled/default replaced the symlink with a plain copy (GNU sed does that unless given `--follow-symlinks`). How it got found: debug mode showed an empty post-auth, the request counter reset showed the restart, and `ls -l` showed the missing link. Lessons: use full paths with sudo, never put a rollback in the same block as the change, run `freeradius -XC` and read the result before restarting, and edit the file in sites-available, not the link.

### #67 — RADIUS secret change ran on the wrong server, secrets exposed (Jan 1)

The block meant to give rad02 a new SW01 secret ran in the rad01 window. It rewrote the secret in rad01's clients.conf and echoed it to the screen, and that output got shared. While checking SW01's RADIUS lines, its type 7 key for rad01 got shared too, and type 7 is reversible. rad01 kept running on the old secret in memory, so nothing broke right away, but the next restart (including the hourly CRL script's) would have cut 802.1X off. Fix: a fresh secret on rad01 and a matching SW01 line, then restart. Then rad02 got its own fresh secret the same way. Both were printed only as a ready-made `radius-server host ... key` line on the admin's terminal and pasted straight into the switch. Lessons: wrap pasted blocks in `if [ "$(hostname)" = target ]; then ... else echo WRONG HOST; fi`. Never share output that contains a key. Filter it first with `show run | include` and cut everything after `key`, or use `show radius server-group all`, which doesn't show keys.

### #68 — DHCP failover: the relay only pointed at dc01 (Jan 1)

With dc01 shut down, CLIENT01 couldn't get a lease, even though dc02's Kea was configured as hot standby. dc02's log showed "HA_COMMUNICATION_INTERRUPTED" every 14 seconds but no state change. In hot-standby, Kea won't declare its partner down from missed heartbeats alone. It also wants to see clients the partner isn't answering, and it only checks when a DHCP packet actually arrives. `tcpdump -ni ens18 'udp port 67 or udp port 68'` on dc02 showed FW02 relaying only to 10.10.20.10. dc02 could see those packets at all because SW01 was flooding frames for dc01's aged-out MAC, and Kea ignores packets addressed to someone else. The earlier change adding 10.10.20.11 to the DHCRelay destination never took effect. After fixing and applying it, dc02 moved over and handed out the lease. Lesson: a standby only counts once a failover test proves it, and a sniffer on the standby shows where requests actually go.

### #69 — RTR01 booted with a blank config after a move (Jan 1)

After the hardware move, RTR01 came up as "Router" with no interfaces, NAT or Port-channel, and the whole lab lost its way out. SW01 showed Gi0/6 as (I), meaning link with no LACP partner. `show version` showed the config register at 0x2142, which tells IOS to ignore the startup config. `show startup-config | include hostname` still said RTR01, so nothing was lost. Fix: `copy startup-config running-config`, then `config-register 0x2102` and `write memory`. The SSH host keys didn't load on that boot, so SSH stayed disabled until `crypto key generate rsa modulus 2048`. The register was probably set by a previous owner doing password recovery, and it stayed hidden until the first reboot. Lessons: check `show version | include register` on any used Cisco gear before trusting it, and never `write memory` on a router that booted blank until you've checked the startup config. That would have saved the empty config over the good one.

### #70 — Backup disk dropped during the move, mount left pointing at nothing (Jan 1)

The usb-backup storage showed inactive with "Input/output error" on pve-edge and pve-sec. On pve-client, `findmnt /mnt/usb-backup` still showed /dev/sda1 with the option "shutdown", and dmesg had ext4 "error -5 reading directory block". The disk had been unplugged while mounted during the move and came back as sdb. The old mount stayed on the missing sda1, and ext4 shut the filesystem down. Nothing would have written a backup until someone noticed. Fix: `exportfs -ua`, `umount -l`, `e2fsck -p` by UUID (clean), mount from fstab (which uses the UUID), `exportfs -ra`, then `umount -f -l /mnt/pve/usb-backup` on the NFS clients so Proxmox remounts. To do: make each backup script check `mountpoint -q` and log a failure Wazuh can alert on, instead of failing quietly.

### #71 — RED had never worked, and its blocks were silent (Jan 1)

The first thing ever placed on VLAN 50 (container red01, CT 500 on pve-sec) got no DHCP lease. Four problems were stacked. First, ARP for 10.10.50.1 came back INCOMPLETE while SW01 carried VLAN 50 fine on both trunks. FW02 logged a link-up on opt2 (RED) only after I opened that interface's page, and ARP worked after that. Second, DHCRelay only had a relay for CLIENTS. Third, the new RED relay stayed red because dnsmasq, enabled on LAN by OPNsense's default install, was fighting it for port 67. dnsmasq had been failing to start ("failed to bind DHCP server socket: Address already in use") and served nothing, so I disabled it. The relay turned green, and red01 got 10.10.50.100 from Kea. Fourth, the isolation test passed (12 of 12 lab, management and home targets blocked, internet open), but Wazuh raised nothing, because RED-block-private didn't have logging on. After ticking "Log packets", rules 100300 and 100301 fired at level 12 for every attempt. Lesson: a segment with nothing on it is untested, and a block that isn't logged is invisible to the SIEM.

