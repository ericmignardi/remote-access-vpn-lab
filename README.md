# Remote-Access VPN & Network Troubleshooting Lab

A remote-access VPN for a small manufacturer's staff working from home: an **OPNsense** firewall runs an **OpenVPN** server, staff sign in with their **Active Directory** credentials (limited to a VPN security group), and the VPN gives them the file shares, DNS and Group Policy they'd have in the office. The lab then breaks it in realistic ways and troubleshoots it layer by layer with `ipconfig`, `nslookup`, `Test-NetConnection`, route tables, firewall logs and **packet captures**. It extends the Bayview Precision Fabrication lab built in [Help Desk-in-a-Box](https://github.com/ericmignardi/helpdesk-in-a-box).

> **Status:** ✅ Complete (December 2026). Build steps are in [RUNBOOK.md](RUNBOOK.md), the network tickets in [TICKETS.md](TICKETS.md) and the packet captures in [captures/](captures/).
> **Lab, not production:** evaluation licences, fictional company, a simulated internet.

---

## Scenario

**Bayview Precision Fabrication Ltd.** (fictional, Hamilton, ON) lets office and management staff work from home a few days a week. They need the S: drive, the shared folders and the help desk portal from home, without exposing any of it to the internet. As the one-person IT team, I added a firewall/VPN gateway at the edge of the office network, tied VPN sign-in to AD so leavers lose VPN access the moment their account is disabled, and documented the problems users actually hit.

## What this lab demonstrates

| Area | What I built or did |
|---|---|
| Firewall | OPNsense with WAN and LAN interfaces, interface rules, logging, bogon/private-network filtering decisions |
| VPN | OpenVPN remote-access server ("road warrior"), its own certificate authority, client configuration export |
| AD integration | VPN sign-in against Active Directory over LDAPS, restricted to the `GG-VPN-Users` group, with a dedicated least-privilege service account |
| Routing | Tunnel network, pushed routes, and the **return route** the office network needs to answer VPN clients |
| DNS | Internal DNS and search domain pushed to VPN clients so `\\dc01.bayview.internal` works from home |
| Remote user experience | Cached sign-in off the network, connecting the VPN, mapped drives and Group Policy over VPN |
| Packet analysis | Wireshark captures of DHCP, DNS, the TCP handshake and SMB, a silently dropped port, and the VPN tunnel from outside (encrypted) and inside (readable) |
| Troubleshooting | 5 documented tickets, from "VPN won't connect" to "connected but nothing works" to a firewall that can't find its own domain controller, plus 3 stretch scenarios |

## Topology

```mermaid
flowchart LR
  subgraph HOME["Simulated internet / home (VMnet3) 192.0.2.0/24"]
    RC["CLIENT01 'at home'<br/>(NIC moved to VMnet3)<br/>DHCP 192.0.2.128–254"]
  end
  subgraph EDGE["FW01: OPNsense"]
    WAN["WAN 192.0.2.10<br/>OpenVPN UDP 1194"]
    LAN["LAN 10.10.10.3"]
  end
  subgraph OFFICE["Bayview office LAN (VMnet8) 10.10.10.0/24"]
    DC["DC01 10.10.10.10<br/>AD, DNS, DHCP, files<br/>route 10.10.20.0/24 → .3"]
    OST["osTicket on host<br/>10.10.10.1:8080"]
  end
  RC -- "OpenVPN tunnel<br/>10.10.20.0/24" --> WAN
  LAN --- DC
  LAN --- OST
  LAN -- "LDAPS 636<br/>svc-opnsense" --> DC
```

## Environment

| Machine | Role | Network | Resources |
|---|---|---|---|
| FW01 | OPNsense 26.x firewall + OpenVPN server | WAN: VMnet3 `192.0.2.10` · LAN: VMnet8 `10.10.10.3` | 1 vCPU, 3 GB to install (2 GB after), 20 GB thin |
| DC01 | AD, DNS, DHCP, file/print (unchanged except one route, one group, one service account) | VMnet8 `10.10.10.10` | as before |
| CLIENT01 | Remote worker's laptop: on VMnet8 "in the office", moved to VMnet3 "at home" | DHCP from DC01, or from VMware on VMnet3 | as before |

**Address plan**

| Network | Range | Notes |
|---|---|---|
| Office LAN (VMnet8) | `10.10.10.0/24` | Unchanged from Help Desk-in-a-Box |
| VPN tunnel | `10.10.20.0/24` | Handed out to connected VPN clients |
| Simulated internet (VMnet3) | `192.0.2.0/24` | RFC 5737 documentation range, so it can never clash with a real network |

## Tickets worked

Full write-ups in [TICKETS.md](TICKETS.md).

| # | Ticket | Skills |
|---|---|---|
| NET-001 | "The VPN won't connect" | Layered troubleshooting, firewall rules and logs |
| NET-002 | "VPN says connected but nothing works" | Routing, the missing return route, `tracert` |
| NET-003 | "I can open things by IP but not by name" | DNS over VPN, pushed DNS settings |
| NET-004 | "VPN rejects my password, but it works for everyone else" | Group-based access, AD authorization |
| NET-005 | "Nobody can sign in to the VPN" | The firewall's own DNS and LDAP connection |

**Stretch goals** (scenarios written, not yet worked):

| # | Ticket | Skills |
|---|---|---|
| NET-006 | "My S: drive is missing when I work from home" | Logon order, drive maps over VPN |
| NET-007 | "Help desk portal won't load from home" | Asymmetric routing, host firewall scope |
| NET-008 | "My account keeps locking when I'm at home" | Saved VPN credentials, Event 4740/4625, lockout source |

## Screenshots

| | |
|---|---|
| ![Firewall rules](screenshots/p5-03-openvpn-rule.png) | ![AD sign-in test](screenshots/p4-02-tester-success.png) |
| **Firewall rules:** OpenVPN allowed on WAN (UDP 1194 only), VPN users allowed to the office LAN | **AD over LDAPS:** FW01 checks a VPN user's password against Active Directory |
| ![Connected from home](screenshots/p6-02-connected.png) | ![S: drive from home](screenshots/p6-03-share-over-vpn.png) |
| **At home, connected:** tunnel address `10.10.20.2`, office DNS pushed, SMB port reachable through the tunnel | **The S: drive from home**, over the VPN |
| ![Non-VPN user rejected](screenshots/p6-05-drossi-rejected.png) | ![VPN from outside](screenshots/p7-05-vpn-outside.png) |
| **Group-based access:** a staff member who isn't in `GG-VPN-Users` gets `AUTH_FAILED` | **The tunnel from outside:** only encrypted UDP 1194 between the laptop and the firewall |
| ![Blocked by firewall](screenshots/p8-net001-02-liveview-blocked.png) | ![Missing return route](screenshots/p8-net002-01-tracert.png) |
| **NET-001:** the firewall log shows VPN packets hitting the default deny | **NET-002:** `tracert` reaches the firewall, then nothing: the return route is missing |
| ![IP works, name fails](screenshots/p8-net003-01-ip-vs-name.png) | ![User DN not found](screenshots/p8-net004-02-tester-failed.png) |
| **NET-003:** the share opens by IP but not by name, so it's DNS | **NET-004:** "User DN not found": the user isn't in the VPN group, so her password is never checked |
| ![Can't contact LDAP server](screenshots/p8-net005-01-tester-error.png) | |
| **NET-005:** "Can't contact LDAP server": the firewall itself can't resolve the DC's name | |

## Lessons learned

- **Getting the first VPN connection working took three fixes, and the server log found each one.**
  - The server certificate had no Common Name, so the client refused it (`could not extract CN`). I issued a new certificate with a CN.
  - The client profile was exported from the wrong row, so it carried the **server's** certificate and private key, and the server rejected it (`unsuitable certificate purpose`). I deleted every copy and exported a profile without a certificate. In production I'd treat that key as compromised and reissue the server certificate.
  - The server still expected per-user client certificates (`peer did not return a certificate`), while the design is AD username and password. I set certificate verification to match the design.
  - The client only said "connecting"; the server log said why.
- **A typo in a service account locks it out.** I typed the bind account as `svc-opnsense@bayview.interal`. Every test failed with `52e invalid credentials`, and five tries locked the account. Once locked, even the correct password fails, so fixing the typo wasn't enough until the account was unlocked. Now I check `LockedOut` and `badPwdCount` before chasing a password.
- **Routing has to work in both directions.** In NET-002 the tunnel was up and requests reached the server, but the server sent its replies to the wrong gateway. "Connected but nothing works" usually means the return path.
- **Name resolution sits underneath everything.** Two of the five tickets were a device using the wrong DNS server: the laptop in NET-003, the firewall in NET-005. Opening a share by IP "works", but it falls back from Kerberos to NTLM and hides the real fault.
- **The exact error tells you which layer failed.** Users described all of these as "the VPN doesn't work". The logs showed four different places: `TLS key negotiation failed` (never reached the server), `AUTH_FAILED` with "User DN not found" (reached AD, user not allowed), "Can't contact LDAP server" (the firewall couldn't reach AD), and a working tunnel with no replies (routing).
- **Check what's running, not just what's configured.** The setup wizard insisted on a WAN gateway. After I removed it, the gateway list was empty but a default route was still active until I deleted it under System → Routes → Status. A firewall alias named `openvpn` also matched a network group instead of the port, so the WAN rule uses the number `1194`.
- **Know your tools' quirks.** `nslookup` only asks the first DNS server, so at "home" it misleads; `Resolve-DnsName` follows the real resolver order. Windows keeps its SMB session to the DC open, so capturing a fresh SMB handshake meant connecting by a different server name.

## Limitations and honest notes

- **Simulated internet.** "Home" is a VMware host-only network, with no real ISP, home router or NAT in between. In a real deployment the VPN server would sit on a public IP or behind port forwarding, with a DNS name and a publicly trusted or private CA.
- **One firewall, no high availability**, and no IDS/IPS (Suricata), to keep RAM low.
- **No MFA on the VPN.** OPNsense supports TOTP; it's a stretch goal. Real companies should require MFA for remote access.
- **Password-only VPN sign-in.** Users sign in with their AD username and password. The shared tls-crypt key protects the connection, but there are no per-user client certificates (Verify Client Certificate: None). A production VPN would add per-user certificates or MFA, so a stolen password alone isn't enough.
- **Three of the eight planned tickets** (NET-006 to NET-008) are written as scenarios but not yet worked. They're listed above as stretch goals.
- **Packet captures** are from the lab only and contain no real data.
- **AI assistance:** the plan and documentation were drafted with AI assistance (Claude) and reviewed by me. All firewall, VPN, AD and network configuration was done by hand following the runbook.

## Repo structure

```
├── README.md          ← you are here
├── RUNBOOK.md         ← step-by-step build plan with checkboxes
├── TICKETS.md         ← 5 network tickets and write-ups, plus 3 stretch scenarios
├── captures/          ← sanitized .pcapng files and what each one shows
└── screenshots/
```
