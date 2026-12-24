# Roadmap

What's built is in the [build log](04-build-log.md). This is what's coming, roughly in order.

## Next session

- DHCP reservation for the management PC at 192.168.86.250 ([issue #44](05-issues.md)).
- OPNsense as the lab firewall: VM on pve-client, management on VLAN 10, transit on VLAN 100 (10.10.100.2), then move VLANs 30, 50, 40 and 20 off VyOS one at a time with DHCP relay to DC01. Same steps as the Day 9 PA cutover.
- Policy: start with one logged temporary rule, then replace it with exact rules from the firewall log. RED gets internet only. Log the default deny.
- Firewall syslog into Wazuh, and confirm the decoders parse it.
- Move VLAN 99 (QUARANTINE) to the firewall with deny-all, and prove dynamic VLAN assignment.
- Wazuh rule work: auth groups on 100200/100201, a frequency rule for repeated denials, NPS Event 18 ([issues #36](05-issues.md), [#39](05-issues.md)).
- SIEM health check for indexing stalls ([issue #37](05-issues.md)).
- Change the Wazuh API (wazuh-wui) and kibanaserver passwords from the shipped defaults.
- Zyxel firmware: only V3.80(ABK.x) builds fit this switch. Back up the config first, and give it its own session.
- Get the 2TB USB detected ([issue #24](05-issues.md)) and set the 500GB USB as a vzdump backup target.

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

- OPNsense as the lab firewall (the Palo Alto was dropped on Dec 24 because licensing it would have meant using my employer's account). Move the gateways from VyOS and build the policy so every inter-VLAN flow is logged.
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
