# Roadmap

What's built is in the [build log](04-build-log.md). This is what's coming, roughly in order.

## Next session

- Finish the 802.1X test: confirm which port CLIENT01's MAC is on, move it to port 5, get `CTRL-EVENT-EAP-SUCCESS` on the client and event 6272 on NPS01, and confirm it lands in VLAN 30 ([issue #35](05-issues.md)).
- Add Audit Network Policy Server (Success and Failure) to SEC-Audit-Advanced so NPS01 logs its decisions permanently ([issue #28](05-issues.md)).
- Fail a test on purpose (pull CLIENT01 from NAC-Wired-Computers) and confirm the 6273 shows up in Wazuh.
- Account lockout policy in the Default Domain Policy ([issue #31](05-issues.md)).
- Wazuh agent and Sysmon on CA01, which has neither yet.
- Rotate the RADIUS shared secret on NPS01 and the switch ([issue #30](05-issues.md)).
- Get the 2TB USB detected ([issue #24](05-issues.md)) and set the 500GB USB as a vzdump backup target.

Done on Day 7: autoenrollment, the full audit GPO, the switch and NPS sides of 802.1X, and CLIENT01 built with its cert. See the [build log](04-build-log.md).

## Network access control

- 802.1X on the Zyxel with EAP-TLS and machine certs, NPS as the RADIUS server, dynamic VLAN assignment from RADIUS.
- A Linux client (CLIENT01, a VM with a passed-through USB NIC on its own switch port) authenticating with a cert from the lab CA. Linux doing cert-based 802.1X against NPS is the harder and more realistic case than a Windows box with a GPO, which is why I'm doing it that way.
- A quarantine VLAN for failed auth, with DHCP and internet blocked.

## PKI

- Certificate auto-enrollment via GPO for Windows, and certmonger plus cepces for the Linux client.
- CRL published over HTTP so the firewall and switch can check revocation.
- Later: rebuild as a proper two-tier PKI (offline root plus issuing CA) as a drill.

## Firewall

- Deploy the Palo Alto VM-50, move the gateways from VyOS to the PA, and build the security policy so every inter-VLAN flow is logged.
- User-ID reading the DCs, security profiles, and syslog to Wazuh.
- GlobalProtect with Duo RADIUS.
- Translate the whole policy to OPNsense before the trial ends, as practice moving config between vendors.

## Routing

- OSPF and then eBGP between VyOS and the Palo Alto.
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
