# 08 — Network monitoring and port mapping (goal and outline)

This is the goal and outline only. The actual plan gets written when the build is done and I'm ready to start testing.

## Goal

Build a network monitoring appliance for the lab that I could take into an enterprise network and point at a few hundred switches. It should tell me what every switch is, how healthy it is, how it's configured, and what's plugged into every port, without logging in to each one.

## What I want it to do

- Map every switch: model, serial, current firmware, and its neighbors, so I get a topology without drawing it by hand.
- Pull down each switch's configuration on a schedule, keep the history, and show what changed and when.
- Show what's plugged into every port: MAC, IP, hostname where it can find one, and VLAN. Find any device by MAC or IP and get back the switch and port it's on.
- Watch the hardware: fans, power supplies, temperature, CPU and memory.
- Watch the ports: up or down, speed, errors, traffic, and SFP modules (type, plus light levels on modules that report them).
- Watch PoE: power drawn per port and the switch's remaining power budget.
- Alert when something fails or drifts (fan or PSU down, port flapping, CPU high, config changed), and send those alerts to Wazuh so they sit next to the security events.

## Where it fits

1. Finish the build (802.1X checks, domain joins, dc02 and rad02 with failover tests, LACP, cleanup).
2. Golden baseline: snapshots, known-good configs, and a page of what healthy looks like.
3. This appliance (MON01).
4. Break/fix tickets, where things get broken on purpose and I work them from symptom to fix. The monitoring is one of the main tools for that.

## Direction, not a plan

One VM, MON01, reading the switches, router and firewall over SNMPv3 (read-only, encrypted, ACL'd), with a read-only SSH account for config pulls. Likely tools are LibreNMS for monitoring and alerts, Netdisco for port mapping, and Oxidized for config history. It would replace the nightly config script on pve-client and the old Prometheus and Grafana idea for MON01. All of this gets confirmed or changed when the plan is written.

Known limit already: copper SFPs like the GLC-T don't report light levels, only fiber modules do.
