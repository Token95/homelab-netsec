# Roadmap

What's built is in the [build log](04-build-log.md). This is what's coming, roughly in order.

## Next session

- Identity rebuild ([plan](07-linux-identity-rebuild.md)): phase 6 (dc02), then add it to rad01's ldap module. Phase 6 done Jan 1. Phases 7 and 9 done Jan 1. Fixes from the failover test done. Phase 10 rules done Jan 1. Parked VMs 120, 121 and 130 get deleted after Jan 4. Then the golden baseline. After phase 10: redesign to match a common enterprise layout (decided Jan 1). SW01 routes the VLANs with ACLs for east-west traffic, FW02 takes NAT and the internet edge, and RTR01 stays as the WAN router or retires. Sensitive flows into SERVERS and SECURITY stay on the firewall, since switch ACLs are stateless and log very little. After rad02: MFA for admin logins (decided Dec 31). privacyIDEA as a self-hosted MFA server, with FreeRADIUS asking it for the one-time code, so SSH and console logins to SW01 and RTR01, the Proxmox UIs and the servers need a password plus a code. The 802.1X ports stay EAP-TLS, because the cert already proves the device. TOTP on the Proxmox web UIs is done (Jan 1). Small stuff: Wazuh agents on the three Proxmox hosts (so cisco-backup failures and host events reach SEC01), automatic renewal for the dc01 and dc02 LDAPS certs before April 1 (step-ca certs went in Jan 1), TLS for the Kea HA channel. Then dc02 and rad02, and failover tests. CRL checking and the revoked-cert test are done.
- Backups: watch the first Sunday vzdump jobs (3:00 to 4:00 AM) for another NFS hang ([issue #59](05-issues.md)). Copy the dc01 and ca01 backups off the VMs. Get a real second backup disk ([issue #58](05-issues.md)). Redo the restore test on an isolated VLAN so services can start.
- pve-edge's USB NIC: check the watchdog log (`journalctl -t nic-watchdog`) and plan a better adapter or a powered hub ([issue #61](05-issues.md)).
- Delete the VyOS VM, the old Windows VMs and their snapshots once the new stack has run a week.
- Firewall alert cleanup ([issue #50](05-issues.md)): remove rule 100302, add a saved Discover view for FW02 blocks, tune noisy blocks.
- RED isolation proven Jan 1 with red01 (CT 500), alerts 100300 and 100301 fire (#71).
- Change the Wazuh API (wazuh-wui) and kibanaserver passwords from the shipped defaults.
- DHCP reservation for the management PC at 192.168.86.250 ([issue #44](05-issues.md)). Its wired link dropped once tonight, and on Wi-Fi it gets a different address that the ACLs block.
- Reboot FW02 once and confirm WAN keeps 10.10.100.2 ([issue #47](05-issues.md)).
- Move VLAN 99 (QUARANTINE) to the firewall with deny-all, and prove dynamic VLAN assignment.
- Later: zone-based firewall or VPN on RTR01 (securityk9 is enabled).

## After the build

1. Golden baseline: snapshot every VM, save known-good configs for SW01 and RTR01, and write one page of what healthy looks like.
2. Network monitoring and port mapping appliance, MON01 ([goal and outline](08-network-monitoring.md)). The plan gets written when I get there.
3. Break/fix tickets: something gets broken on purpose, the ticket only gives the symptom, and I work it from scope, bottom-up checks and splitting the path to the fix, then write it up. The weekly ticket task comes back on here.

## Network access control

- 802.1X on the Zyxel with EAP-TLS and machine certs, NPS as the RADIUS server, dynamic VLAN assignment from RADIUS.
- A Linux client (CLIENT01, a VM with a passed-through USB NIC on its own switch port) authenticating with a cert from the lab CA. Linux doing cert-based 802.1X against NPS is the harder and more realistic case than a Windows box with a GPO, which is why I'm doing it that way.
- A quarantine VLAN for failed auth, with DHCP and internet blocked.

## Automation

- Script RADIUS shared-secret rotation from NPS01: generate a random secret, push it to the switch over SSH, update NPS with `Set-NpsRadiusClient`, restart IAS, then confirm a fresh 6272 and no Event 18, and roll back if the check fails. Keep the secret in a vault, never in the script, and log every rotation to Wazuh.

## Federation (AD FS)

- ADFS01 on Server 2025 with a cert from the lab CA, a gMSA service account, and WID.
- First relying party: SAML login to the Wazuh dashboard, so the SIEM uses domain accounts and AD groups.
- Web Application Proxy in a DMZ once the firewall exists.
- Detection: AD FS auditing (1200/1202 token events), plus the Golden SAML angle, which means protecting the token-signing cert and alerting on its export.

## PKI

- Certificate auto-enrollment via GPO for Windows, and certmonger plus cepces for the Linux client.
- CRL published over HTTP so the firewall and switch can check revocation.
- Later: rebuild as a proper two-tier PKI (offline root plus issuing CA) as a drill.

## Firewall

- ~~OPNsense as the lab firewall~~ Done Day 10: FW02 is the gateway for VLANs 20, 30, 40 and 50. Still to do: exact rules in place of the temp allows. (The Palo Alto was dropped on Dec 24 because licensing it would have meant using my employer's account.)
- User-ID reading the DCs, security profiles, and syslog to Wazuh.
- Remote-access VPN with Duo RADIUS: a Duo Authentication Proxy VM doing primary auth against DC01 over LDAPS (cert from the lab CA), with the firewall (OPNsense) as its RADIUS client; GlobalProtect is gone with the PA, so the VPN becomes WireGuard or OpenVPN on OPNsense. Same proxy for MFA on firewall admin logins. Proxy logs to Wazuh to detect push spam (T1621).
- Translate the whole policy to OPNsense before the trial ends, as practice moving config between vendors.

## Routing

- OSPF and then eBGP between VyOS and OPNsense.
- Containerlab with FRR routers on SEC01, peering with VyOS, for convergence and failover drills.

## Detection

Build and prove a detection for each of these, then fix the finding and confirm the attack fails:

- Kerberoasting (4769 with RC4 encryption)
- AS-REP roasting (4768 with no pre-auth)
- Password spray (clustered 4771 and 4625)
- Changes to privileged groups
- 802.1X failures
- Firewall admin logins outside normal hours
- LSASS access on a DC via Sysmon

Each one gets mapped to MITRE ATT&CK, so the end result is a detection library I can actually reuse.

## Hardening

- The rest of the GPO set: PowerShell logging, LAPS, SMB and LDAP signing, LLMNR and NBT-NS off, NTLM auditing then restriction, and the Microsoft Security Baseline.
- PingCastle and BloodHound against the domain to check the tier model holds, then fix whatever they find.
