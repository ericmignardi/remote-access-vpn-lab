# Remote-Access VPN & Network Troubleshooting Lab

A remote-access VPN for a small manufacturer's staff working from home: an **OPNsense** firewall runs an **OpenVPN** server, staff sign in with their **Active Directory** credentials (limited to a VPN security group), and the VPN gives them the file shares, DNS and Group Policy they'd have in the office. The lab then breaks it in realistic ways and troubleshoots it layer by layer with `ipconfig`, `nslookup`, `Test-NetConnection`, route tables, firewall logs and **packet captures**. It extends the Bayview Precision Fabrication lab built in [Help Desk-in-a-Box](https://github.com/ericmignardi/helpdesk-in-a-box).

> **Status:** 🚧 Planned. Build steps are in [RUNBOOK.md](RUNBOOK.md) and the network tickets in [TICKETS.md](TICKETS.md).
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
| Packet analysis | Captures (Wireshark/pktmon) of DHCP, DNS, the TCP handshake, SMB and the encrypted VPN tunnel |
| Troubleshooting | 8 documented tickets, from "VPN won't connect" to "connected but nothing works" to repeat lockouts caused by a saved VPN password |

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
| NET-006 | "My S: drive is missing when I work from home" | Logon order, drive maps over VPN |
| NET-007 | "Help desk portal won't load from home" | Asymmetric routing, host firewall scope |
| NET-008 | "My account keeps locking when I'm at home" | Saved VPN credentials, Event 4740/4625, lockout source |

## Screenshots

_To be added as phases are completed._

## Lessons learned

_To be written at the end of the project._

## Limitations and honest notes

- **Simulated internet.** "Home" is a VMware host-only network, with no real ISP, home router or NAT in between. In a real deployment the VPN server would sit on a public IP or behind port forwarding, with a DNS name and a publicly trusted or private CA.
- **One firewall, no high availability**, and no IDS/IPS (Suricata), to keep RAM low.
- **No MFA on the VPN.** OPNsense supports TOTP; it's a stretch goal. Real companies should require MFA for remote access.
- **Packet captures** are from the lab only and contain no real data.
- **AI assistance:** the plan and documentation were drafted with AI assistance (Claude) and reviewed by me. All firewall, VPN, AD and network configuration was done by hand following the runbook.

## Repo structure

```
├── README.md          ← you are here
├── RUNBOOK.md         ← step-by-step build plan with checkboxes
├── TICKETS.md         ← 8 network tickets and write-ups
├── captures/          ← sanitized .pcapng files and what each one shows
└── screenshots/
```
