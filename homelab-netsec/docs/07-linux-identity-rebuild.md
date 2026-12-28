# Rebuild on free equivalents (Samba AD, FreeRADIUS, Linux CA)

Decided Dec 27 after [issue #55](05-issues.md). DC01 and NPS01 lost their evaluation keys, rearm is used up, and CA01 was never properly licensed. Instead of reinstalling Windows Server, the identity stack moves to open source. The network, firewall, switch and Wazuh stay as they are.

## What replaces what

| Old (Windows) | New (Ubuntu Server 24.04) | IP | Notes |
|---|---|---|---|
| DC01: AD DS, DNS, DHCP | dc01: Samba AD DC, internal DNS, Kea DHCP | 10.10.20.10 | Same IP, so FW02 aliases, DHCP relay and DNS settings don't change |
| CA01: AD CS, autoenrollment | ca01: step-ca (or an OpenSSL CA) | 10.10.20.20 | Issues the EAP-TLS client certs and the RADIUS server cert |
| NPS01: NPS RADIUS | rad01: FreeRADIUS | 10.10.20.30 | Same IP, so the Zyxel RADIUS client config only needs the new secret |

Domain stays `ad.homelab.internal` (NetBIOS HOMELAB). It's a new domain with the same name, so the old DCs must be powered off before the new one is provisioned. Nothing joined to the old domain carries over.

## What changes in what I learn

- GPOs still exist in Samba, but there's no Windows client left to apply them to. Linux clients get config from sssd/realmd instead.
- No autoenrollment. Certs get issued by hand or with step-ca's ACME/provisioners, which is closer to how a lot of Linux shops do it.
- NPS network policies become FreeRADIUS `sites-enabled` and `users`/LDAP group checks. VLAN assignment uses the same Tunnel-Type / Tunnel-Medium-Type / Tunnel-Private-Group-Id attributes.
- Wazuh: Windows event channels go away. Samba auth audit logs, FreeRADIUS logs and auditd take their place, so the NPS rules (100200/100201) need Linux versions.
- Duo later: the Duo Authentication Proxy works in front of FreeRADIUS the same way it would in front of NPS.

## Phases

0. Preserve. Export the NPS config, record DHCP scopes and DNS records from DC01, then shut down and keep the old VMs (120, 121, 130). Don't delete them until the new stack works.
1. dc01: Ubuntu VM, VLAN 20, static 10.10.20.10. Samba AD DC with internal DNS, forwarders 1.1.1.1 and 9.9.9.9, chrony for time. Test kinit, DNS SRV records, `samba-tool dbcheck`.
2. DHCP: Kea on dc01 with the CLIENTS (10.10.30.0/24) and RED (10.10.50.0/24) scopes. FW02's relay already points at 10.10.20.10.
3. ca01: step-ca, root and intermediate, RADIUS server cert, CLIENT01 client cert.
4. rad01: FreeRADIUS with EAP-TLS, Zyxel 10.10.10.2 as a client with a new shared secret, VLAN 30 on success. Retest port 5 with CLIENT01.
5. Join SEC01 and CLIENT01 to the new domain with realmd/sssd. Wazuh agents on dc01, ca01, rad01. Remove old agents 001, 002 and 004.
6. Wazuh rules for Samba auth failures and FreeRADIUS accept/reject.
7. Delete the old Windows VMs once everything above has run for a few days.
