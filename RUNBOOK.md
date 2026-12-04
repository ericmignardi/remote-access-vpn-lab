# RUNBOOK: Remote-Access VPN & Network Troubleshooting Lab

Step-by-step build plan. **You do every step yourself.** Each step has a check (✔) and screenshot checkpoints (📸) named `pN-NN-short-name.png`.

**Pace:** about 5–7 days at 3–4 hours a day.
**Deadline:** CLIENT01's Windows 11 evaluation ends around **late February 2027** (`slmgr /dlv` shows the exact date).

---

## Rules for the whole project

1. **End every session with a `git push`.**
2. **Disk floor: 40 GB free.** FW01 adds about 3–5 GB.
3. **At most 2 snapshots per VM.** Keep `*-lab-complete`. Take `DC01-pre-vpn` and `CLIENT01-pre-vpn` in Phase 0.
4. **Never delete files inside a VM's folder by hand.**
5. **FW01 must never hand out DHCP on the office network (VMnet8).** DC01 is the only DHCP server there. A second one would break the whole lab the way BAY-009 broke DNS. Phase 2 keeps FW01's LAN cable unplugged until DHCP is off, and checks it afterwards.
6. **Don't change VMnet8.** All the new networking is on a new network, VMnet3.
7. **CLIENT01 goes back to the office network at the end of every session** (Phase 6.4). If you forget, the next project starts with a "broken" client.
8. **RAM:** DC01 4 GB + CLIENT01 4 GB + FW01 2–3 GB is tight on 16 GB. While FW01 is running, stop the Snipe-IT stack completely and stop osTicket unless you're logging tickets (`docker compose stop` keeps all data). Close Chrome.
9. **No secrets in the repo.** The exported `.ovpn` file contains the VPN's keys, and OPNsense backups contain password hashes and private keys. Both are ignored by Git.
10. **Stuck for more than 30 minutes?** Note what you tried, then ask Claude with the exact error and a screenshot.

### Lab values

| Item                            | Value                                                                 |
| ------------------------------- | --------------------------------------------------------------------- |
| Office LAN (VMnet8)             | `10.10.10.0/24`, gateway `10.10.10.2`, DHCP from DC01 (`.100–.199`)   |
| Host on VMnet8                  | `10.10.10.1` (osTicket `:8080`, Snipe-IT `:8081`)                     |
| DC01                            | `10.10.10.10`                                                         |
| **FW01 LAN**                    | **`10.10.10.3`** (outside the DHCP range)                             |
| **Simulated internet (VMnet3)** | **`192.0.2.0/24`**, VMware DHCP `.128–.254`, host adapter `192.0.2.1` |
| **FW01 WAN**                    | **`192.0.2.10`** (the "public" VPN address)                           |
| **VPN tunnel network**          | **`10.10.20.0/24`**                                                   |
| VPN                             | OpenVPN, UDP `1194`                                                   |
| VPN group / service account     | `GG-VPN-Users` / `svc-opnsense`                                       |

---

## Phase 0: Prep, repo and safety · ~0.5 day

- [x] Write down your free disk space: `111 GB`
- [x] Create a **public** GitHub repo `remote-access-vpn-lab`. `git init` here and add the remote. First commit: `Initial plan`
- [x] Shut down both VMs → snapshots **`DC01-pre-vpn`** and **`CLIENT01-pre-vpn`** (delete any non-`lab-complete` snapshot first to stay at 2)
- [x] Download the **OPNsense DVD image** (`OPNsense-26.x-dvd-amd64.iso.bz2`) from opnsense.org → Download (architecture amd64, image type **dvd**). Also download the checksum file.
- [x] Check the hash in PowerShell and compare it with the checksum file:
  ```powershell
  Get-FileHash .\OPNsense-26.*-dvd-amd64.iso.bz2 -Algorithm SHA256
  ```
- [x] Extract it (7-Zip, or right-click → Extract All if your Windows supports `.bz2`) to get the `.iso`. Keep the ISO with your other ISOs, **not** in this repo.
- ✔ The hashes match
- [x] `git push`

---

## Phase 1: A second network for "home" (VMnet3) · ~0.25 day

- [x] VMware → **Edit → Virtual Network Editor → Change Settings** → **Add Network… → VMnet3**
  - Type: **Host-only**
  - Subnet IP `192.0.2.0`, mask `255.255.255.0`
  - **Tick "Use local DHCP service"** → DHCP Settings → start `192.0.2.128`, end `192.0.2.254`
  - "Connect a host virtual adapter to this network": ticked (the host gets `192.0.2.1`)
  - Apply / OK
- ✔ VMnet8 is **unchanged**: still NAT, subnet `10.10.10.0`, DHCP **unticked**
- ✔ On the host, `ipconfig` shows **VMware Network Adapter VMnet3** with `192.0.2.1` and VMnet8 still `10.10.10.1`
- 📸 `p1-01-vmnet3.png` (Virtual Network Editor showing VMnet3 and VMnet8)

> **Why `192.0.2.0/24`?** It's reserved for documentation (RFC 5737), so it can never collide with your home Wi-Fi or a real public address. Real VPN servers face the internet on a public IP.

---

## Phase 2: Build FW01 (OPNsense) · ~1 day

### 2.1 Create the VM

- [x] **File → New Virtual Machine → Typical** → "I will install the operating system later"
- [x] Guest OS: **Other → FreeBSD (newest 64-bit version listed)**
- [x] Name `FW01`, keep it in your VMs folder. Disk **20 GB**, single file.
- [x] **Customize Hardware:**
  - Memory **3 GB** (the installer needs it; you'll lower it to 2 GB after installing)
  - Processors **1**
  - CD/DVD → the OPNsense ISO
  - **Network Adapter (1st) → Custom: VMnet3** → this will be **WAN**
  - **Add → Network Adapter (2nd) → Custom: VMnet8** → this will be **LAN** → **untick "Connect at power on"**
  - Remove sound card, printer and USB controller
- ✔ The second adapter shows as **not connected**. That's on purpose (rule 5).

### 2.2 Install

- [x] Power on. At the login prompt use **`installer`** / **`opnsense`**
- [x] Choose the keymap → **Install (UFS)** (lighter than ZFS on low RAM) → select the 20 GB disk → confirm
- [x] Set a strong **root** password (password manager) → **Complete install** → the VM reboots
- [x] VM → Settings → CD/DVD → untick **Connected** (so it doesn't boot the installer again)
- [x] Shut down → Memory **2 GB** → power on. (Below OPNsense's official 3 GB VM minimum, but fine for this small lab with no IDS. If the web UI gets sluggish or services crash, go back to 3 GB and stop the Docker stacks.)

### 2.3 Console setup (interfaces and IPs)

- [x] Log in at the console as `root`
- [x] **Option 1 (Assign interfaces):** no LAGGs, no VLANs. WAN = the **first** NIC, LAN = the **second** NIC. Check the MAC addresses against VM → Settings → Network Adapter → Advanced if you're unsure.
- [x] **Option 2 (Set interface IP address) → LAN:**
  - Configure IPv4 via DHCP? **No** → `10.10.10.3`, subnet bits **24**, upstream gateway: **none** (press Enter)
  - IPv6: **No** / none
  - **Enable the DHCP server on LAN? → No** ⚠️
  - Change web GUI protocol to HTTP? **No** (keep HTTPS)
- [x] **Option 2 → WAN:** no DHCP → `192.0.2.10`, bits **24**, no upstream gateway, no IPv6, **no DHCP server**
- [x] **Now plug in the LAN:** VM → Settings → Network Adapter 2 → tick **Connected**
- ✔ From the host: `ping 10.10.10.3` replies
- ✔ **Core lab check (do not skip):** on CLIENT01, as `.\localadmin` in an admin PowerShell: `ipconfig /release` then `ipconfig /renew`, then `ipconfig /all` → **DHCP Server `10.10.10.10`**, address in `.100–.199`, DNS `10.10.10.10`. If the DHCP server shows `10.10.10.3`, unplug FW01's LAN adapter immediately and turn off DHCP on FW01's LAN.
- 📸 `p2-01-console-interfaces.png` · `p2-02-client-dhcp-still-dc01.png`

### 2.4 Web setup wizard (host browser → `https://10.10.10.3`)

Accept the self-signed certificate warning (lab only), sign in as `root`.

- [x] **General:** hostname `fw01`, domain `bayview.internal`, DNS server **`10.10.10.10`**, **untick** "Override DNS" (don't let WAN DHCP replace it)
- [x] **Time:** time server **`10.10.10.10`** (DC01 is the domain's time source; certificates and LDAPS need correct time), time zone **America/Toronto**
- [x] **WAN:** Static, `192.0.2.10/24`, no gateway. **Untick "Block RFC1918 Private Networks"** and **untick "Block bogon networks"**
  - Why: `192.0.2.0/24` is a documentation range, which OPNsense's bogon list blocks. On a real WAN with a public IP you'd leave both ticked.
- [x] **LAN:** `10.10.10.3/24` (already set)
- [x] Change the root password if prompted → Reload
- [x] **Interfaces → Settings:** confirm hardware CRC, TSO and LRO offloading are **disabled** (OPNsense's advice for VMs)
- [x] In DC01's DNS Manager, add an A record `fw01` → `10.10.10.3` (tick "Create associated PTR record")
- ✔ **Interfaces → Overview** shows WAN `192.0.2.10` and LAN `10.10.10.3`, both up
- ✔ **Services → DHCPv4 / Dnsmasq** (whichever your version shows): nothing enabled on LAN
- ✔ `nslookup fw01.bayview.internal` on CLIENT01 returns `10.10.10.3`
- [x] Shut down FW01 → **Snapshot `FW01-clean`**
- 📸 `p2-03-wizard-wan.png` · `p2-04-interfaces-overview.png`
- [x] `git push`

---

## Phase 3: Prepare DC01 · ~0.5 day

Three small, additive changes to the core lab, as `adm-emignardi`:

- [x] **VPN group:** in `Bayview\Groups`, create Global Security group **`GG-VPN-Users`**, description `Allowed to connect to the remote-access VPN`. Members: `kwalsh`, `schen`, `tbergeron`, `emignardi`. (Production staff work on site; Priya's request comes in NET-004.)
- [x] **Service account:** in `Bayview\Service Accounts`, create **`svc-opnsense`**: standard user (Domain Users only), long random password (password manager), **Password never expires** ✓, **User cannot change password** ✓, description: `Used by FW01 (OPNsense) for VPN sign-in LDAP lookups. Owner: IT. Do not disable.` (the BAY-010 lesson, applied from day one)
- [x] **Return route:** DC01's default gateway is the VMware NAT (`10.10.10.2`), which knows nothing about VPN clients. Tell DC01 to send replies for the tunnel network back through FW01:
  ```powershell
  route -p add 10.10.20.0 mask 255.255.255.0 10.10.10.3
  ```
- ✔ `route print 10.10.20.*` shows the route under **Persistent Routes**
- ✔ `Get-ADGroupMember GG-VPN-Users` lists the 4 members
- 📸 `p3-01-vpn-group.png` · `p3-02-route-print.png`

> **Interview point:** "Routing is two-way." Traffic from a VPN client reaches DC01 fine, but if DC01 doesn't know the way back, the reply goes to its default gateway and is lost. The symptom is "connected but nothing works" (NET-002).

---

## Phase 4: Sign in to the VPN with AD (LDAPS) · ~0.5 day

### 4.1 Trust the lab's root CA

- [x] Open `certs\bayview-root-ca.crt` from your **Help Desk-in-a-Box** folder in Notepad and copy all of it (`-----BEGIN CERTIFICATE-----` to `-----END CERTIFICATE-----`)
- [x] OPNsense → **System → Trust → Authorities → Add** → Method **Import an existing Certificate Authority** → name `Bayview-Root-CA` → paste the certificate (leave the private key **empty**) → Save

### 4.2 Add AD as an authentication server

- [x] **System → Access → Servers → Add:**
  - Descriptive name `Bayview AD` · Type **LDAP**
  - Hostname `dc01.bayview.internal` · Port **636** · Transport **SSL - Encrypted** (choose `Bayview-Root-CA` if a CA field is shown)
  - Protocol version 3
  - Bind credentials: `svc-opnsense@bayview.internal` + its password
  - Search scope **Entire subtree** · Base DN `DC=bayview,DC=internal`
  - Authentication containers `OU=Users,OU=Bayview,DC=bayview,DC=internal`
  - Extended query: `memberOf=CN=GG-VPN-Users,OU=Groups,OU=Bayview,DC=bayview,DC=internal`
  - User naming attribute `sAMAccountName`
  - Save
- [x] **System → Access → Tester:** server `Bayview AD`
- ✔ `schen` + her password → **authentication succeeded**
- ✔ `drossi` + his password → **fails** (not in `GG-VPN-Users`: the group restriction works)
- 📸 `p4-01-ldap-server.png` (hide the password) · `p4-02-tester-success.png` · `p4-03-tester-drossi-denied.png`

If the tester fails for everyone: the error usually points to one of three things. **Can't contact server** → FW01 can't resolve `dc01.bayview.internal` (System → Settings → General DNS = `10.10.10.10`?) or reach port 636 (`Interfaces → Diagnostics → Port Probe`). **Certificate error** → the root CA wasn't imported, or you used an IP instead of the name. **Invalid credentials** → the `svc-opnsense` password.

---

## Phase 5: OpenVPN server · ~1 day

Menu names below follow OPNsense's current **VPN → OpenVPN → Instances** pages. If yours differ, screenshot what you see and match by meaning.

### 5.1 VPN certificates (separate from the AD CA on purpose)

- [x] **System → Trust → Authorities → Add** → Create an internal CA → `Bayview-VPN-CA`, RSA 2048+, SHA256, lifetime 3650 days
- [x] **System → Trust → Certificates → Add** → Create an internal certificate → type **Server**, issuer `Bayview-VPN-CA`, common name `fw01-vpn`
- [x] (Recommended) **VPN → OpenVPN → Instances → Static Keys → Add** → mode **crypt (tls-crypt)** → generate → name `bayview-tls`

### 5.2 The server instance

- [x] **VPN → OpenVPN → Instances → Add:**
  - Role **Server** · Description `Bayview Remote Access` · Enabled
  - Protocol **UDP (IPv4)** · Port **1194** · Bind address `192.0.2.10` · Type **tun** · Topology **subnet**
  - Server (IPv4) **`10.10.20.0/24`**
  - Certificate `fw01-vpn` · TLS static key `bayview-tls`
  - **Verify client certificate: none** (sign-in is AD username + password; each user doesn't need their own certificate)
  - Authentication **`Bayview AD`**
  - Local network **`10.10.10.0/24`** (pushed to clients as a route)
  - DNS servers **`10.10.10.10`** · DNS default domain **`bayview.internal`** · DNS search domain `bayview.internal`
  - Save → Apply
- ✔ **VPN → OpenVPN → Connection Status** shows the server as running

### 5.3 Firewall rules

- [x] **Firewall → Rules → WAN → Add:** Pass · IPv4 UDP · source any · destination **WAN address** · port **1194** · description `Allow OpenVPN` · **Log** ✓ → Save → Apply
- [x] **Firewall → Rules → OpenVPN → Add:** Pass · IPv4 any · source **OpenVPN net** · destination **LAN net** · description `VPN users to office LAN` · Log ✓ → Save → Apply
- 📸 `p5-01-instance.png` · `p5-02-wan-rule.png` · `p5-03-openvpn-rule.png`

> **Stretch (least privilege):** replace the broad OpenVPN rule with specific ones: DC01 for DNS (53), Kerberos (88), LDAP (389), SMB (445) and the host for `8080`. Document what broke while you tightened it.

### 5.4 Export the client profile

- [x] **VPN → OpenVPN → Client Export:** server `Bayview Remote Access` · export type **File only** · hostname **`192.0.2.10`** · port 1194
- [x] You'll download it from CLIENT01 in Phase 6, so there's no need to save it on the host. If you do, keep it outside the repo (`*.ovpn` is ignored).

If export insists on a client certificate, the instance is still set to require one: set **Verify client certificate** to none, or create one certificate per user from `Bayview-VPN-CA` and note which you chose.

- [x] `git push`

---

## Phase 6: Work from "home" · ~1 day

### 6.1 Prepare CLIENT01 while it's still in the office

- [x] Sign in as `.\localadmin`. Download the **OpenVPN Community** Windows installer from openvpn.net (Community Downloads, 64-bit MSI) and install it with the defaults.
- [x] In Edge, browse to `https://10.10.10.3` (accept the warning), sign in as `root`, and download the client export. Then copy the `.ovpn` file into **`C:\Program Files\OpenVPN\config\`**. Profiles in this global folder can be used by standard users, which is how IT would deploy it.
- [x] Sign out. Sign in once as **`schen`**, then as **`drossi`**, then sign out. (This caches their credentials, so they can sign in at home with no domain controller in sight.)

### 6.2 Go home

- [x] Shut down CLIENT01 → VM → Settings → Network Adapter → **Custom: VMnet3** → power on
- [x] Sign in as `schen`. It works with **cached credentials**.
- ✔ `ipconfig /all` → address `192.0.2.1xx` from VMware's DHCP; no `bayview.internal` suffix
- ✔ `ping 10.10.10.10` and `nslookup dc01.bayview.internal` **fail**: the office is out of reach, as it should be
- 📸 `p6-01-at-home-no-access.png`

### 6.3 Connect

- [x] System tray → **OpenVPN GUI** → right-click → **Connect** → username `schen` + her AD password
- ✔ The icon turns green; `ipconfig` shows the VPN adapter with `10.10.20.x` and DNS `10.10.10.10`
- ✔ `ping 10.10.10.10` replies · `nslookup dc01.bayview.internal` works · `Test-NetConnection dc01.bayview.internal -Port 445` → `TcpTestSucceeded : True`
- ✔ `\\dc01.bayview.internal\Company\Office` opens · `gpupdate /force` completes
- ✔ OPNsense **Connection Status** lists `schen` with her `10.10.20.x` address; **Firewall → Log Files → Live View** shows the allowed UDP 1194 traffic
- ✔ Disconnect, sign out, sign in as `drossi`, try the VPN: **authentication fails** (not in the group)
- 📸 `p6-02-connected.png` · `p6-03-share-over-vpn.png` · `p6-04-connection-status.png` · `p6-05-drossi-rejected.png`

### 6.4 Come back to the office (every session)

- [x] Disconnect the VPN → shut down CLIENT01 → Network Adapter → **NAT** → power on
- ✔ `ipconfig /all` → DHCP Server `10.10.10.10`, DNS `10.10.10.10`, address `.100–.199`
- [x] `git push`

---

## Phase 7: Packet captures · ~0.5–1 day

- [x] On CLIENT01 as `.\localadmin`, install **Wireshark** (it includes Npcap; free)
- [x] Shared folder for saving captures: CLIENT01 → VM → Settings → Options → Shared Folders → Add → this repo's `captures` folder, name `captures` (**not** read-only, since captures are saved into it)

Capture each of these, save as `.pcapng`, and write 3–5 lines per capture in `captures/README.md`: what you did, the display filter, and what the packets prove.

| #   | Where             | Do this while capturing                     | Filter                   | What to point out                                                                                                                                                                                                                                  |
| --- | ----------------- | ------------------------------------------- | ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Office, Ethernet0 | `ipconfig /release` then `/renew` (admin)   | `dhcp`                   | Discover → Offer → Request → ACK; options 3 (router), 6 (DNS), 15 (domain) come from DC01                                                                                                                                                          |
| 2   | Office, Ethernet0 | `nslookup dc01.bayview.internal`            | `dns`                    | Query and response, which server answered                                                                                                                                                                                                          |
| 3   | Office, Ethernet0 | Open `\\dc01.bayview.internal\Company`      | `tcp.port == 445`        | SYN / SYN-ACK / ACK, then SMB2 negotiate                                                                                                                                                                                                           |
| 4   | Office, Ethernet0 | `Test-NetConnection 10.10.10.10 -Port 8443` | `tcp.port == 8443`       | Only SYNs and **retransmissions**, no reply: DC01's Windows Firewall **silently dropped** them, which is why the test takes ~20 seconds to fail. Compare with #3. (A closed port with no firewall in front answers with an immediate RST instead.) |
| 5   | Home, Ethernet0   | Connect the VPN, open the S: share          | `udp.port == 1194`       | Only encrypted UDP 1194 to `192.0.2.10`: no SMB, no DNS visible                                                                                                                                                                                    |
| 6   | Home, VPN adapter | Same as #5                                  | `dns or tcp.port == 445` | Inside the tunnel, the same DNS and SMB traffic as in the office                                                                                                                                                                                   |

**Before committing any capture:** apply the filter `ntlmssp or kerberos`. If it matches anything, **don't commit that file.** Authentication exchanges can be cracked offline, even lab ones, and publishing them is a bad habit. Captures 1, 2, 4 and 5 are safe to publish; keep 3 and 6 local and use screenshots instead.

- 📸 One screenshot per capture showing the key packets
- [x] `git push`

> `pktmon` is built into Windows and captures without installing anything (`pktmon start --capture`, `pktmon stop`, `pktmon etl2pcap`). It's worth knowing for servers where you can't install Wireshark.

---

## Phase 8: Work the tickets · ~1–1.5 days

Work through NET-001 to NET-005 in [TICKETS.md](TICKETS.md), in order (NET-006 to NET-008 are stretch goals for later). For each: do the lab setup, have the user report it (from home, they phone it in; you log it in osTicket from the host as `emignardi`, Source: Phone), troubleshoot it layer by layer, fix it, undo the setup, and fill in the write-up.

- 📸 At least 2 per ticket
- [x] **End of every session:** CLIENT01 back on NAT (Phase 6.4)
- [x] Push after every 2–3 tickets

---

## Phase 9: Wrap up · ~0.5 day

- [x] CLIENT01 back on **NAT**, lease from DC01 confirmed
- [x] FW01: export a config backup (System → Configuration → Backups) and keep it **outside** the repo. Shut FW01 down when you're not using it. Leaving it off doesn't affect the rest of the lab (DC01's route to `10.10.20.0/24` is simply unused).
- [x] Add your best 8–12 screenshots to the README; write **Lessons learned**; status → ✅ Complete
- [x] Snapshots: back to 2 per VM
- [x] Final `git push`, pin the repo
- [x] Tell Claude "the VPN lab is finished" → final resume bullets + profile update

---

## Quick reference

| Task                       | Command / place                                                                               |
| -------------------------- | --------------------------------------------------------------------------------------------- |
| Is the tunnel up?          | OPNsense **VPN → OpenVPN → Connection Status** · client: `ipconfig` shows `10.10.20.x`        |
| What's the firewall doing? | **Firewall → Log Files → Live View** (filter by interface or port)                            |
| Test a port from FW01      | **Interfaces → Diagnostics → Port Probe**                                                     |
| Test a port from Windows   | `Test-NetConnection <host> -Port <n>`                                                         |
| Trace the path             | `tracert -d 10.10.10.10`                                                                      |
| Route table                | `route print` (Windows) · **System → Routes → Status** (OPNsense)                             |
| Which DNS server answered? | `nslookup <name>` (first two lines) · `Resolve-DnsName <name>`                                |
| AD sign-in test from FW01  | **System → Access → Tester**                                                                  |
| Lockout source             | DC01 Security log, Event **4740** (caller computer) and **4625** / **4771** (failed sign-ins) |
| Back to the office         | Shut down → CLIENT01 NIC = NAT → boot → `ipconfig /all`                                       |
