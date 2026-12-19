# Roadmap

What's built is in the [build log](04-build-log.md). This is what's coming, roughly in order.

## Next session

- Certificate autoenrollment GPO so Domain Computers and NPS01 pull their certs on their own, then verify the machine certs on DC01 and NPS01 and the server cert on NPS with certlm.msc.
- Build the SEC-Audit-Advanced GPO so the failure auditing from [issue #16](05-issues.md) is permanent instead of the manual auditpol change a GPO refresh can wipe.
- Finish the NPS role: add the RADIUS clients (switch, firewall, VyOS) and write the network policies.
- Get the 2TB USB detected ([issue #24](05-issues.md)) and set the 500GB USB as a vzdump backup target.

The CA itself is built (Enterprise Root CA, CDP/AIA over HTTP, Workstation Auth and RAS and IAS Server templates published). See the [build log](04-build-log.md), Day 6.

## Network access control

- 802.1X on the Zyxel with EAP-TLS and machine certs, NPS as the RADIUS server, dynamic VLAN assignment from RADIUS.
- A physical Linux client (CLIENT01) authenticating with a cert from the lab CA. Linux doing cert-based 802.1X against NPS is the harder and more realistic case than a Windows box with a GPO, which is why I'm doing it that way.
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
