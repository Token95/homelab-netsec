# MFA for admin logins

Decided Dec 31: admin logins get a second factor first. The 802.1X ports stay on EAP-TLS, because the machine cert already proves the device.

## Design

- mfa01, 10.10.20.40 on SERVERS, an Ubuntu 24.04 container on pve-sec. It runs privacyIDEA 3.14 (NetKnights community repo, nginx package) and its own FreeRADIUS with the `privacyidea-radius` plugin.
- The plugin takes over FreeRADIUS completely (it disables every other site and the eap module), so it can't go on rad01 or rad02, which serve 802.1X. mfa01 gets its own FreeRADIUS.
- Users come from AD: privacyIDEA reads users from dc01 and dc02 over LDAPS (the step-ca certs from Jan 1), so the login is the AD password followed by the TOTP code.
- Tokens: TOTP in an authenticator app. Recovery codes on paper.
- Admins only: a new AD group, Network-Admins, decides who may log in to the network gear.

## Rollout order

1. mfa01 up, privacyIDEA running, AD as the user store, one TOTP token enrolled, tested with `radtest` from mfa01 itself.
2. FW02: SW01 and RTR01 may reach mfa01 on UDP 1812.
3. SW01, then RTR01: `aaa authentication login` uses a RADIUS group for mfa01 first, then `local`. A local break-glass account with a long password stays, printed and kept offline. Keep a console session open while changing AAA, and test from a second session before saving.
4. Proxmox: a RADIUS realm is not built in, so Proxmox uses its own TOTP (done Jan 1). Revisit with privacyIDEA's PAM module later.
5. Server SSH: privacyIDEA's PAM module (privacyidea-pam) on the Linux servers, one box at a time, with a root console open.

## What can go wrong

- mfa01 down means no RADIUS answer, and the Cisco gear falls back to `local` only after a timeout. That's what the break-glass account is for. A second mfa server is a later step.
- A wrong `aaa` line can lock out SSH. The console cable and the OOB port on RTR01 are the way back in.
