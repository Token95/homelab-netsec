# Golden baseline: what healthy looks like

Taken Jan 1, 2027, after the move and the fixes that followed it. If something feels off, run these checks and compare. Anything that doesn't match is where to start.

## Rollback points

- Every running VM has a Proxmox snapshot named `golden-2027-01-01`. `qm listsnapshot <id>` shows it, and `qm rollback <id> golden-2027-01-01` goes back to it. These are rollback points, not backups, and they grow as the VMs change. Delete them when the redesign starts.
- Known-good Cisco configs: `/mnt/usb-backup/network/golden-2027-01-01-SW01-2027-01-01.cfg.gpg` and `golden-2027-01-01-RTR01-2027-01-01.cfg.gpg` on pve-client, gpg-encrypted like the nightly ones.

## Physical

From the management PC, these all answer ping: 192.168.86.1 (Google Wifi), .2 (SW01), .11 (pve-edge), .12 (pve-client), .13 (pve-sec), .14 (RTR01 WAN), .15 (RTR01 OOB).

SW01 `show interfaces status`:

| Port | What | State |
|---|---|---|
| Gi0/1 | Google Wifi uplink | connected, VLAN 86 |
| Gi0/2 | pve-edge | connected, trunk |
| Gi0/3 | pve-sec | connected, trunk |
| Gi0/4 | pve-client | connected, trunk |
| Gi0/5 | CLIENT01 USB adapter (a0ce.c889.d11d) | connected, VLAN 30, 802.1X |
| Gi0/6 | RTR01 Gi0/0/1, Po2 | connected, trunk |
| Gi0/7 | RTR01 WAN | connected, VLAN 86 |
| Gi0/9 | management PC | connected, VLAN 86 |
| Gi0/23 | RTR01 GE0 (OOB) | connected, VLAN 86 |
| Gi0/25 | RTR01 Gi0/0/2, Po2, 1000BaseSX | connected, trunk |
| Gi0/26 | CWDM-SFP-1610, parked | disabled, VLAN 999 |

- `show etherchannel summary` on SW01: Po2(SU) with Gi0/6(P) and Gi0/25(P). On RTR01: Po2(RU) with Gi0/0/1 and Gi0/0/2 bndl.
- `show version | include register` on RTR01: 0x2102. Anything else and it may boot blank ([#69](05-issues.md)).
- The Type column in `show interfaces status` says which optic sits in a port. 1000BaseSX belongs in Gi0/25, the ZX (CWDM) in Gi0/26.

## Network and firewall

- RTR01 `show ip interface brief`: Gi0/0/0 192.168.86.14, GE0 192.168.86.15, Port-channel2.10 10.10.10.1, .99 10.10.99.1, .100 10.10.100.1, all up/up.
- RTR01 `show ip ssh`: SSH enabled, version 2.0.
- FW02 GUI answers at 192.168.86.14:8444 from the management PC.

## Identity

- SW01 `show authentication sessions interface Gi0/5`: user client01.ad.homelab.internal, Authz Success.
- SW01 `show aaa servers`: 10.10.20.30 and 10.10.20.31 both "current UP".
- dc01 `samba-tool drs showrepl --summary`: `[ALL GOOD]`. Also logged hourly by drs-check on both DCs.
- Kea HA state on dc01 (`ha-heartbeat` to port 8001): hot-standby. dc02 reports the same.
- CLIENT01 holds 10.10.30.100 with dc01 and dc02 as DNS servers.

## Monitoring

SEC01 `agent_control -l`: 000 manager, 003 CLIENT01, 005 dc01, 006 ca01, 007 rad01, 008 dc02, 009 rad02, all Active.

Custom rules and what fires them: 100400 to 100402 (FreeRADIUS accept, reject, repeated rejects), 100411 and 100412 (Samba auth failures), 100420 (replication check failing), 100421 (Kea partner down), 100422 (an identity server's agent disconnected). 100300 to 100302 cover RED and firewall blocks.

## Backups

- pve-client: `findmnt /mnt/usb-backup` shows the ST500LM021 by UUID 86f7880d, mounted rw. If it shows the "shutdown" option or read errors, the disk dropped and came back under a new name ([#70](05-issues.md)).
- `pvesm status` on all three hosts: usb-backup active.
- /mnt/usb-backup/network gets SW01 and RTR01 configs every night at 1:15 AM. dc01's Samba backup runs at 9:30 PM, ca01's step-ca backup Saturdays at 9:45 PM, and vzdump Sundays at 3 AM.
