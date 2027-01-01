# Rebuild on free equivalents (Samba AD, FreeRADIUS, Linux CA)

This is the pivot point for the lab. Up to Dec 27 I was copying a Windows enterprise. From here I'm building the same functions on software I can afford to keep running.

## The breaking point

The Windows side worked: AD, certificate autoenrollment, 802.1X through NPS, and Wazuh watching all of it. The licensing is what gave out:

- **Dec 24:** I removed the Palo Alto firewall. The only way to license it was through my employer's account, which I won't use for a personal lab. OPNsense replaced it.
- **Dec 27:** CA01 turned out to be activated against an unofficial KMS server, so I cleaned that off ([issue #53](05-issues.md)).
- **Same evening:** DC01 and NPS01 started shutting down about once an hour. Their evaluation keys were gone, most likely because the CA01 cleanup command got run on them too. Rearm was used up, and a repair install on NPS01 only offered to wipe it ([issue #55](05-issues.md)).

The cleanup probably set it off, but evaluation licenses would have run out sooner or later. I don't have the budget to license Windows Server for a lab.

## What it showed about home labs

A home lab can copy how an enterprise is designed. VLANs, 802.1X, PKI, exact firewall rules and a SIEM all worked on old laptops. It can't copy what an enterprise pays for:

| An enterprise has | This lab had |
|---|---|
| Volume licensing and support contracts | Evaluation keys and trials that expire |
| At least two domain controllers and RADIUS servers | One of each, so losing them took out identity for the whole lab |
| Tested backups | VM snapshots, but no tested backup |
| Spare hardware | Three laptops, a switch and a router |

Money decides the first and last rows. The middle two I can fix for free, and this plan does.

## The decision

The identity stack moves to open source with nothing to license, every identity role gets a second server, and backups get tested. The network, firewall and Wazuh stay as they are. On Dec 28 a Cisco ISR4331 (RTR01) and Catalyst 3560G (SW01) also replaced VyOS and the Zyxel, with the same addresses. The Windows build was still worth doing, because I now know what each replacement has to do.

Decided Dec 27, revised Dec 28 with the second servers, backups, failover tests, and fixes to phase 1.

## Status (Dec 29, evening)

| Phase | State |
|---|---|
| 0. Preserve | Done. NPS exported, DC01, NPS01 and CA01 shut down and kept |
| 1. dc01 | Done. Samba AD, SRV records, Kerberos and dbcheck all pass |
| 2. DHCP | Done. Kea gave CLIENT01 10.10.30.100 through FW02's relay |
| 3. ca01 | Done. step-ca issues 90-day certs, revoke shows in the CRL |
| 4. rad01 | Done (Dec 30). EAP-TLS on port 5 with VLAN 30, CRL checking (a revoked cert is refused), and the NAC-Wired-Computers group check over LDAPS (a machine outside the group is rejected) |
| 5. Join | Done. CLIENT01 and SEC01 joined to the new domain (Dec 30). Wazuh agents on every server, old agents removed |
| 6. dc02 | Done. Joined Dec 31. Replication passes both ways, internet DNS through FW02, idmap copied, sysvol pulled from dc01 every 5 minutes, second LDAP server on rad01, Wazuh agent, Kea hot standby (Jan 1) |
| 7. rad02 | Done (Jan 1). Own cert and secret, second server on SW01 with deadtime, passed a test with rad01 stopped |
| 8. Backups | Mostly done. Nightly Samba and weekly step-ca backups, weekly vzdump of every host to the 500GB USB, nightly Cisco configs. Restore boots, with the service start unverified offline. Still to do: copies off the VMs, a real second disk (#58), watch for the NFS hang (#59) |
| 9. Failover | Done (Jan 1). dc01 and rad01 shut down together: DNS, Kerberos, 802.1X and DHCP kept working on dc02 and rad02 after fixing the relay (#68). Recovery clean |
| 10. Rules and cleanup | Mostly done (Jan 1). Rules for failed replication, Kea failover and identity servers going quiet, tested. Still to do: delete parked VMs 120, 121 and 130 after Jan 4 |

Details are in the [build log](04-build-log.md) and issues #55 to #68.

## What replaces what

Windows needed separate roles. On Linux, one Samba server is both the DC and AD, and one FreeRADIUS server does what NPS did. So the four roles need two pairs of VMs.

| Old (Windows) | First server | Second server | How the second takes over |
|---|---|---|---|
| DC and AD DS | dc01, 10.10.20.10, Samba AD | dc02, 10.10.20.11 | Both hold a live copy of the directory. Clients find either one through DNS |
| DNS | dc01 | dc02 | Clients get both addresses |
| DHCP | dc01, Kea | dc02, Kea | Hot standby. dc02 answers when dc01 stops |
| NPS (RADIUS) | rad01, 10.10.20.30, FreeRADIUS | rad02, 10.10.20.31 | The switch tries rad01 first, then rad02 |
| AD CS | ca01, 10.10.20.20, step-ca | none | Existing certs keep working while it's down. Covered by backups |

All of them run Ubuntu Server 24.04. The first servers keep the old IPs, so most of FW02, the DHCP relay and the switch config carries over.

The domain stays `ad.homelab.internal` (NetBIOS HOMELAB). It's a new domain with the same name, so the old DC must be powered off before the new one is provisioned. Nothing joined to the old domain carries over.

## Where the VMs go

The two servers in a pair never share a host.

| Host | RAM | VMs after the rebuild | VM total |
|---|---|---|---|
| pve-edge | 16 GB | dc01 2, rad01 1 (VyOS stopped, kept as rollback) | 3 GB |
| pve-client | 16 GB | FW02 4, CLIENT01 2, ca01 1, dc02 2, rad02 1 | 10 GB |
| pve-sec | 24 GB | SEC01 12, Kali 4 (planned) | 16 GB |

It fits. Parking DC01, NPS01 and CA01 gives back about 8.5 GB, and the five new VMs need 7 GB. The RAM figures come from [03-software](03-software.md), so confirm with `free -h` and check disk space with `pvesm status` on pve-edge and pve-client first.

## What this does and doesn't survive

| Failure | Result |
|---|---|
| dc01 or rad01 crashes, or is down for patching | Logins, DNS, DHCP and 802.1X carry on |
| All of pve-edge goes down | dc02 and rad02 stay up. RTR01 is physical now, so the internet stays up too. The switch reaches RADIUS through RTR01 and FW02, which are both still up |
| All of pve-client goes down | FW02 is gone, so VLANs 20 to 50 lose their gateway. A second DC can't fix that |

A second firewall is the next step after this if I want to survive a whole host failing.

## Baseline for every new VM

- SSH keys only, unattended security updates, QEMU guest agent, timezone America/New_York.
- Static IP. DNS points at dc01, then dc02 once it exists. No public resolvers on servers ([issue #52](05-issues.md)).
- Wazuh agent pinned to 4.14.9, and auditd with `-b 8192`, with audit.log fed to the agent.
- Configs go in this repo with secrets removed. dc01 and rad01 get built by hand first. Then I turn those steps into Ansible and use it for dc02 and rad02, so the second pair also proves the notes are right.

## Phases

### 0. Preserve
Export the NPS config, record the DHCP scopes and DNS records from DC01, then shut down and keep VMs 120, 121 and 130 with `onboot 0`. The old DC must never run at the same time as the new one.

Expect an outage from here. The lab has no internal DNS or DHCP until phase 2, and port 5 has no 802.1X until phase 4.

### 1. dc01
Ubuntu VM, 2 cores, 2 GB, VLAN 20, 10.10.20.10. Samba AD DC with internal DNS, forwarders 1.1.1.1 and 9.9.9.9, chrony for time.

Three fixes to the first version of these steps:

1. Provision without `--interactive`. With it, samba-tool ignores `--domain=HOMELAB`, asks again, and offers `AD` as the default. Reproduced on Samba 4.19.5.
   ```
   sudo samba-tool domain provision --realm=AD.HOMELAB.INTERNAL --domain=HOMELAB --server-role=dc --dns-backend=SAMBA_INTERNAL --use-rfc2307 --option="dns forwarder = 1.1.1.1 9.9.9.9"
   sudo samba-tool user setpassword administrator
   ```
2. Open SSH before typing long commands, because the console can't paste. On RTR01 the old DC01 RDP forward (33891) became 2220 to 10.10.20.10:22, with a matching WAN-IN ACL entry and an FW02 WAN rule for MGMT_PC. The other lab servers are reached by jumping through dc01 (`ssh -J`).
3. The Ubuntu installer adds a `127.0.1.1 dc01` line to /etc/hosts. Delete it so the name resolves to 10.10.20.10.

Then:
- Put back the account lockout policy:
  ```
  sudo samba-tool domain passwordsettings set --account-lockout-threshold=10 --account-lockout-duration=15 --reset-account-lockout-after=15
  ```
- Recreate the OUs, the tiered admin accounts and the NAC-Wired-Computers group.
- Set up signed time in chrony. The main laptop will need it when it joins later.

Done when: `kinit administrator` works, the SRV records resolve, internet names resolve, and `samba-tool dbcheck` shows 0 errors.

### 2. DHCP on dc01
Kea with the CLIENTS (10.10.30.0/24) and RED (10.10.50.0/24) scopes. The relay on FW02 already points at 10.10.20.10. DC01 also had a VLAN 99 scope. I'm leaving it out, because quarantine is meant to have no DHCP.

Done when: a client gets a lease from Kea.

### 3. ca01
step-ca with a root and an intermediate. Move the root key off the VM to offline storage. That covers the two-tier PKI item on the roadmap.

- step-ca limits certs to 24 hours by default. Raise it to 90 days for the RADIUS and client certs and renew them with a timer. A client whose cert expires can't get on the network to renew it.
- Turn on the CRL and give it a 7-day life. step-ca still marks CRL support as experimental. If the CRL expires, FreeRADIUS rejects everyone, so each RADIUS server pulls a fresh copy every hour and Wazuh alerts if the pull fails.

Done when: a test cert verifies against the root, and a revoked cert shows up in the CRL.

### 4. rad01
FreeRADIUS with EAP-TLS. SW01 (10.10.10.2) is the client, with a new shared secret. VLAN 30 on success.

Don't accept a cert only because ca01 signed it, or the RADIUS server's own cert would also open a port. Check that the computer is in NAC-Wired-Computers over LDAPS, which is the same check NPS did.

CLIENT01 needs its new cert before port 5 will let it in, so load the cert while it's on port 6.

Done when: CLIENT01 gets VLAN 30 on port 5, and is refused with a revoked cert and when it's out of the group.

### 5. Join and monitor
Run `realm leave` on CLIENT01 to clear the old domain, then join it and SEC01 to the new one. Install Wazuh agents on dc01, ca01 and rad01, and remove old agents 001, 002 and 004.

### 6. dc02
Ubuntu VM on pve-client, 10.10.20.11, joined as a second DC:
```
sudo samba-tool domain join ad.homelab.internal DC -U"HOMELAB\administrator" --dns-backend=SAMBA_INTERNAL --option="idmap_ldb:use rfc2307 = yes"
sudo samba-tool drs showrepl
```
- Point its DNS at dc01 for the join, then at itself.
- Samba doesn't replicate sysvol (the GPO files). Copy it one way from dc01 to dc02 on a timer, and only edit GPOs on dc01. Copy idmap.ldb across once as well, so IDs match.
- Kea in hot standby with dc01. Add 10.10.20.11 to the relay destinations on FW02 and hand out both DNS servers.
- FW02: add 10.10.20.11 to the DC01 alias, and change the DC01-dns-out source from 10.10.20.10/32 to that alias. Without that, dc02 can't resolve internet names (same trap as [issue #54](05-issues.md)).

Done when: a user made on dc01 shows up on dc02, and the reverse.

### 7. rad02
Ubuntu VM on pve-client, 10.10.20.31. Same FreeRADIUS config, its own server cert and its own shared secret. Both RADIUS servers look up the group on dc01 first, then dc02.

- Add it to SW01 as a second `radius-server host`. IOS tries servers in the order they're configured, so rad01 stays first. Set `radius-server deadtime` so a dead rad01 is skipped instead of timing out on every login.
- Add 10.10.20.31 to the NPS01 alias on FW02.
- SW01 reaches RADIUS through RTR01 and FW02. If pve-edge goes down, rad02 on pve-client still answers. If pve-client goes down, FW02 goes with it and so does every path to RADIUS.

### 8. Backups
A second DC copies mistakes too. If I delete an OU, it's gone from both. Backups cover that, and they would have fixed #55.

- Nightly on dc01: `samba-tool domain backup online`. The file holds every password hash, so encrypt it and never commit it.
- Weekly: vzdump of every VM to the 500 GB USB drive.
- Keep a second copy of the domain backup, the step-ca files and the FW02, RTR01 and SW01 configs (with secrets removed) off the lab hosts.
- With two DCs running, never roll one back from a snapshot or a vzdump. It comes back with old data and replication breaks. Remove the broken DC and join a fresh one. The domain backup is only for losing both.
- Restore one VM and one domain backup in an isolated network before calling this done.

### 9. Failover tests

| Test | Pass |
|---|---|
| Stop samba-ad-dc on dc01 | `kinit` and DNS still work from CLIENT01 |
| Stop Kea on dc01 | CLIENT01 gets a lease from dc02 |
| Stop FreeRADIUS on rad01 | CLIENT01 reauthenticates on port 5 through rad02 |
| Shut down dc01 and rad01 together | All of the above at once |
| Bring them back | `samba-tool drs showrepl` is clean, Kea returns to hot standby |

If dc01 is ever lost for good, run `samba-tool fsmo seize --role=all` on dc02 and never boot the old dc01 again.

### 10. Wazuh rules, then clean up
Rules for Samba auth failures, FreeRADIUS accept and reject, failed replication, and a DC or RADIUS server going quiet. These replace 100200 and 100201. Once everything has run for a week, delete VMs 120, 121 and 130.

## What changes in what I learn

- GPOs still exist in Samba. Linux clients get config from sssd and Ansible instead, but the main laptop can still use GPOs once it joins.
- No autoenrollment. step-ca with a renewal timer does that job.
- NPS network policies become FreeRADIUS config. The VLAN attributes are the same (Tunnel-Type, Tunnel-Medium-Type, Tunnel-Private-Group-Id).
- The Duo Authentication Proxy still works later, in front of FreeRADIUS.
- AD FS on the roadmap needs Windows Server. Keycloak is the free swap for the Wazuh SAML login.

## Sources

- [Ubuntu: Samba AD DC](https://ubuntu.com/server/docs/how-to/samba/provision-samba-ad-controller/)
- [Samba wiki: joining a second DC](https://wiki.samba.org/index.php/Join_a_domain_as_a_DC)
- [Samba wiki: backup and restore](https://wiki.samba.org/index.php/Backup_and_restore_an_Samba_AD_DC)
- [ISC: Kea high availability](https://kb.isc.org/docs/kea-ha-quickstart-guide)
- [OPNsense: DHCP relay](https://docs.opnsense.org/manual/dhcrelay.html)
- [step-ca configuration](https://smallstep.com/docs/step-ca/configuration)
