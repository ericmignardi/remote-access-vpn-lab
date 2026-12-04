# Network Tickets: Bayview Precision Fabrication (remote access)

Five remote-access and network tickets (NET-001 to NET-005), plus three **stretch goals** (NET-006 to NET-008) left for later. Users working from home can't reach the help desk portal (stretch goal NET-007), so these are **phoned in**: log them in osTicket from the host as `emignardi` with **Source: Phone**.

**How to use this file**

1. Make sure FW01, DC01 and CLIENT01 are running, and CLIENT01 is **at home** (VMnet3) unless the ticket says otherwise.
2. Do the **Lab setup** to create the problem. Note exactly what you changed, so you can undo it.
3. Troubleshoot **layer by layer** (below), yourself first. Open the hint only if you're stuck.
4. Fix it, run the **Undo** if the fix didn't already, and fill in every **Write-up** field.
5. End of session: CLIENT01 back on NAT (RUNBOOK 6.4).

**Layer-by-layer checklist for remote-access problems**

| Layer | Question | Quick test |
|---|---|---|
| Local network | Does the laptop have a working home connection? | `ipconfig`, `ping 192.0.2.10` |
| Reach the VPN | Can it reach the VPN port? | OpenVPN log; FW01 Live View for UDP 1194 |
| Authentication | Are the credentials accepted? | OpenVPN log; FW01 **Access → Tester**; DC01 Security log |
| Tunnel | Did it get a tunnel IP and routes? | `ipconfig` (`10.10.20.x`), `route print` |
| Routing | Do packets get there **and back**? | `ping 10.10.10.10`, `tracert -d` |
| DNS | Do names resolve? | `nslookup dc01.bayview.internal` |
| Service | Does the app/port answer? | `Test-NetConnection <host> -Port <n>` |

---

## NET-001: "The VPN won't connect"

| Field | Value |
|---|---|
| Reported by | Sarah Chen (by phone, from home) |
| Help topic / SLA | Network & Connectivity · Urgent |

**User's words:** "I click Connect and it just sits there trying, then gives up. It worked last week."

**Lab setup:** on FW01, **disable** the WAN rule `Allow OpenVPN` (toggle it off, Apply).

**Undo:** re-enable the rule.

**Write-up**

- **Layer-by-layer findings:**
  - *Local network:* OK. `ipconfig` showed `192.0.2.129` on the home network. Ping wasn't used as a test, because FW01's WAN doesn't answer ping even when everything works.
  - *Reach the VPN:* **failed here.** The client sent packets (486 bytes out) but received nothing (0 bytes in).
  - *Authentication and later layers:* never reached. The client never got far enough to send a username and password.
- **Evidence (client log, firewall log):**
  - The OpenVPN client log shows `TLS Error: TLS key negotiation failed to occur within 60 seconds`, then `TLS handshake failed`, and the client restarts and tries again. That means the server never replied. A password problem would show `AUTH_FAILED` instead. ([screenshot](screenshots/p8-net001-01-tls-timeout.png))
  - FW01 **Live View**, filtered on `1194`, shows `192.0.2.129` → `192.0.2.10:1194` UDP on **WAN**: **block**, labelled `Default deny / state violation rule`. ([screenshot](screenshots/p8-net001-02-liveview-blocked.png))
  - The FW01 OpenVPN server log had no entries from `192.0.2.129`. The packets were dropped before they reached the VPN service.
- **Root cause:** the WAN firewall rule `Allow OpenVPN` (UDP 1194 to the WAN address) had been **disabled**. With no rule allowing it, the default deny rule dropped every VPN connection attempt.
- **Fix + verification:** re-enabled `Allow OpenVPN` and applied the change. Sarah reconnected and the tunnel came up (green icon). Live View now shows the same traffic as **pass**, labelled `Allow OpenVPN`. ([screenshot](screenshots/p8-net001-03-fixed.png))
- **Prevention:** firewall changes go through a change ticket. Rule descriptions say what depends on the rule ("Remote-access VPN for all staff, do not disable"). Rule logging stays on, so blocked traffic is easy to spot. A config backup is taken before changes, and the change log under System → Configuration → History shows who changed what.

<details><summary>Hint</summary>

The home connection is fine (`ping 192.0.2.10` may or may not reply depending on rules; don't rely on ping). The OpenVPN GUI log (right-click → View Log) shows repeated `TLS key negotiation failed to occur within 60 seconds`: no reply from the server at all, so it's not a password problem. FW01 **Live View**, filtered on port 1194, shows the packets **blocked** on WAN by the default deny. Re-enable the rule, reconnect. Prevention: firewall changes go through a ticket, and rule descriptions say what depends on them.

</details>

---

## NET-002: "VPN says connected but nothing works"

| Field | Value |
|---|---|
| Reported by | Tom Bergeron (by phone, from home) |
| Help topic / SLA | Network & Connectivity · Urgent |

**User's words:** "The VPN icon's green, but the S: drive and the shipping folder won't open."

**Lab setup:** on DC01 (admin): `route delete 10.10.20.0`

**Undo:** `route -p add 10.10.20.0 mask 255.255.255.0 10.10.10.3`

**Write-up**

- **Layer-by-layer findings:**
  - *Reach the VPN and authentication:* OK. The VPN connected (green icon) as `tbergeron`, so the WAN rule and his password were fine.
  - *Tunnel:* OK. The tunnel address was `10.10.20.5`, and there was a route to `10.10.10.0/24` via `10.10.20.1`.
  - *Routing:* **failed here.** `ping 10.10.10.10` lost 4 of 4.
  - *DNS and service:* also failed, but only as a **symptom**. DNS and the file share both live on DC01, the host that couldn't be reached.
- **What `tracert` and FW01 showed:**
  - `tracert -d 10.10.10.10`: hop 1, `10.10.20.1` (FW01's end of the tunnel), answered in under 1 ms. Every hop after it timed out. So the path breaks **after** FW01. ([screenshot](screenshots/p8-net002-01-tracert.png))
  - FW01 **Live View**, filtered on `10.10.10.10`, showed Tom's DNS queries from `10.10.20.5` to `10.10.10.10:53` **passed** twice: **in** on the VPN interface (rule `VPN users to office LAN`) and **out** on LAN. FW01 delivered the requests to DC01. ([screenshot](screenshots/p8-net002-02-liveview-pass.png))
  - On DC01, `route print -4` showed no `10.10.20.0` route, active or persistent. The only persistent route was the default `0.0.0.0 → 10.10.10.2`. `Find-NetRoute -RemoteIPAddress 10.10.20.2` picked that default route, so the next hop was **`10.10.10.2`**. ([screenshot](screenshots/p8-net002-03-dc01-route.png))
- **Root cause (explain the return path):**
  - DC01's persistent static route for `10.10.20.0/24` via FW01 (`10.10.10.3`) had been deleted.
  - Requests got there: client → tunnel → FW01 → DC01.
  - Replies didn't. DC01 has no specific route for the VPN subnet, so it sent replies for `10.10.20.x` to its **default gateway**, `10.10.10.2`. That's the VMware NAT device, which knows nothing about the VPN and dropped them.
  - The tunnel looked healthy because the outbound half worked. **Routing has to work in both directions.**
- **Fix + verification:**
  - On DC01 (elevated), added the route back as persistent: `route -p add 10.10.20.0 mask 255.255.255.0 10.10.10.3`.
  - From Tom's session, `ping 10.10.10.10` got 4 of 4 replies. TTL 127 means one router hop, through FW01.
  - `dir \\dc01.bayview.internal\Company` listed Management, Office, Production, Safety and Shipping, so name resolution and the file share work again. ([screenshot](screenshots/p8-net002-04-fixed.png))
- **Prevention:**
  - Record the static route in the network documentation and the DC build checklist, so a rebuild or cleanup doesn't remove it.
  - Longer term, put the route for `10.10.20.0/24` on the LAN's default gateway, or make FW01 the default gateway. Then each server doesn't need its own static route.

<details><summary>Hint</summary>

Tunnel is up (`10.10.20.x`, route to `10.10.10.0/24` present), so authentication and the tunnel are fine. `ping 10.10.10.10` times out. On FW01, **Live View** shows the ICMP **passing** from the OpenVPN interface to LAN, so the request reaches DC01. The reply is the problem: DC01 sends anything for `10.10.20.x` to its default gateway (`10.10.10.2`, VMware NAT), which drops it. `route print` on DC01 shows no route to `10.10.20.0/24`. Add it back (persistent). Interview line: "routing has to work in both directions."

</details>

---

## NET-003: "I can open things by IP but not by name"

| Field | Value |
|---|---|
| Reported by | Karen Walsh (by phone, from home) |
| Help topic / SLA | Network & Connectivity · Standard |

**User's words:** "If I type `\\10.10.10.10\Company` it opens, but the normal link with the server name says it can't be found."

**Lab setup:** on FW01, edit the OpenVPN instance: **clear the DNS servers and DNS domain** fields → Save → Apply. Have Karen reconnect.

**Undo:** put back DNS `10.10.10.10` and domain `bayview.internal`, Apply, reconnect.

**Write-up**

- **Layer-by-layer findings:**
  - *Reach the VPN, authentication and tunnel:* OK. The VPN connected as `kwalsh` with a `10.10.20.x` address.
  - *Routing and service:* OK. `dir \\10.10.10.10\Company` listed all five folders, so packets get to DC01 and back and the file share answers.
  - *DNS:* **failed here.** `dir \\dc01.bayview.internal\Company` failed with "Cannot find path … because it does not exist". It's the same server and the same share. Only the **name** differs, so the problem is name resolution, not the network. ([screenshot](screenshots/p8-net003-01-ip-vs-name.png))
- **`ipconfig /all` and `nslookup` output:**
  - The OpenVPN Data Channel Offload adapters had tunnel addresses (`10.10.20.6` and `10.10.20.2`; a second VPN session was also connected). Neither had a **DNS Servers** line, and **Connection-specific DNS Suffix** was blank. ([screenshot](screenshots/p8-net003-02-ipconfig-all.png))
  - `Resolve-DnsName dc01.bayview.internal` **timed out**. With no DNS from the VPN, Windows asked the home network's DNS (`192.0.2.1`), and nothing answered for an internal name.
  - `nslookup dc01.bayview.internal 10.10.10.10` answered at once: `Server: DC01.bayview.internal`, `Address: 10.10.10.10`. DC01's DNS works fine through the tunnel; the laptop just wasn't told to use it. ([screenshot](screenshots/p8-net003-03-nslookup.png))
- **Root cause:**
  - The DNS server (`10.10.10.10`), DNS default domain and search list (`bayview.internal`) had been removed from the OpenVPN instance on FW01.
  - The VPN server pushes these settings to the client at connect. Without them, the tunnel carried traffic correctly, but the laptop had no way to look up office names.
- **Fix + verification:**
  - Restored DNS `10.10.10.10` and domain and search list `bayview.internal` on the instance, applied, then reconnected the VPN and flushed the DNS cache.
  - `ipconfig /all` now shows **DNS Servers `10.10.10.10`**, suffix `bayview.internal` and search list `bayview.internal` on the VPN adapters.
  - `Resolve-DnsName dc01.bayview.internal` returns the A record **`10.10.10.10`**, and `dir \\dc01.bayview.internal\Company` lists the folders by name again. ([screenshot](screenshots/p8-net003-04-fixed.png))
- **Why opening by IP is a bad workaround (hint: Kerberos vs NTLM):**
  - Kerberos tickets are issued for a **service name** (`cifs/dc01.bayview.internal`). Connecting to `\\10.10.10.10` gives Windows no name to request a ticket for, so it falls back to **NTLM**, which is older and weaker and which many companies are disabling.
  - It also hides the real fault instead of fixing it. Anything else that relies on names keeps failing: Group Policy and drive maps, certificates (issued to names, not IPs), links in documents and shortcuts.
  - If the server's IP ever changes, every bookmark by IP breaks.

<details><summary>Hint</summary>

Routing works (by IP it opens), so it's DNS. `ipconfig /all`: the VPN adapter has no DNS server, so Windows asks the home network's DNS, which knows nothing about `bayview.internal`. `nslookup dc01.bayview.internal 10.10.10.10` works, which proves DC01's DNS is fine over the tunnel. Restore the pushed DNS settings, reconnect, verify `nslookup` and the S: path by name. Opening by IP forces **NTLM** instead of Kerberos and breaks anything that relies on names (GPO, certificates). Same lesson as BAY-009, over a VPN.

</details>

---

## NET-004: "VPN rejects my password, but it works for everyone else"

| Field | Value |
|---|---|
| Reported by | Priya Nair (by phone) |
| Help topic / SLA | Account & Password · Standard |

**User's words:** "Karen said I can work from home on Fridays now. I set up the VPN like Sarah showed me, but it says my password is wrong. It's the same password I use at work, and that works fine."

**Lab setup:** none. Priya isn't in `GG-VPN-Users`. Sign in to CLIENT01 as `pnair` **in the office** first (to cache her credentials), then move CLIENT01 home and try the VPN as her.

**Write-up**

- **Fault or request?:** a **request**, not a fault. Nothing was broken. Priya's password is correct (she signed in to Windows with it), and the VPN works for everyone else. She had never been given VPN access, so this is **authorization** (is she allowed?), not **authentication** (is the password right?).
- **Evidence (Tester, OpenVPN log, group membership):**
  - *OpenVPN client:* the connection reached the server and asked for credentials. After the attempt, the GUI showed **"Wrong credentials. Try again…"** and the client stayed at 0 bytes in. The server answered and rejected the sign-in, which is different from NET-001's silent timeout. ([screenshot](screenshots/p8-net004-01-auth-failed.png))
  - *FW01 System → Access → Tester* with `pnair`: **"Authentication failed. error: User DN not found"**. This is the key clue. FW01's LDAP search only looks for users who are members of `GG-VPN-Users` (the extended query). It didn't reject her password; it never found her account at all. The same test with `schen` succeeded. ([screenshot](screenshots/p8-net004-02-tester-failed.png))
  - *DC01:* `Get-ADPrincipalGroupMembership pnair` lists **Domain Users, GG-Office, GG-Contracts-Read**, and no `GG-VPN-Users`. ([screenshot](screenshots/p8-net004-03-not-in-group.png))
- **Approval obtained:** Priya said Karen had approved Fridays from home. Before any change, that was confirmed by phone with **Karen Walsh** and recorded as an internal note on the ticket. Access is never granted on the user's word alone.
- **Action + verification:**
  - Added Priya to the group on DC01: `Add-ADGroupMember -Identity GG-VPN-Users -Members pnair`. `Get-ADGroupMember GG-VPN-Users` now lists her.
  - The FW01 Tester now reports **"User: pnair authenticated successfully"**, with her DN `CN=Priya Nair,OU=Office,OU=Users,OU=Bayview,DC=bayview,DC=internal`. ([screenshot](screenshots/p8-net004-04-fixed.png))
  - Priya connected to the VPN from home without signing out, because FW01 checks the group at each VPN sign-in.
- **Prevention:**
  - VPN access requests go through a ticket with the manager's approval, so the access list is auditable.
  - The VPN deliberately gives the same generic "wrong credentials" message whether the account doesn't exist, isn't allowed, or has the wrong password, so as not to help attackers. The help desk should know that this message often means "not in the VPN group" and check the Tester first.

<details><summary>Hint</summary>

Her Windows password is fine, and FW01's **Tester** fails for `pnair` with the same password that works at the Windows sign-in, so it's not the password. It's **authorization**: the LDAP extended query only matches members of `GG-VPN-Users`, and `Get-ADPrincipalGroupMembership pnair` shows she isn't one. Like BAY-005, it's a request, not a fault: confirm Karen's approval (record it as an internal note), add Priya to the group, and have her reconnect. No sign-out needed this time: the firewall checks the group at each VPN sign-in. Prevention: tell users the error is generic on purpose (it doesn't reveal whether the account exists), and keep VPN approvals in tickets.

</details>

---

## NET-005: "Nobody can sign in to the VPN"

| Field | Value |
|---|---|
| Reported by | Karen Walsh and Tom Bergeron (both by phone) |
| Help topic / SLA | Network & Connectivity · Urgent |
| Priority | Emergency |

**User's words:** "None of us working from home can get on the VPN this morning. It says authentication failed."

**Lab setup:** on FW01, **System → Settings → General**: change the DNS server from `10.10.10.10` to **`8.8.8.8`** → Save. (Simulating someone "fixing" the firewall's DNS.)

**Undo:** set it back to `10.10.10.10`.

**Write-up**

- **Scope (who's affected, what still works):**
  - **Every** VPN user. Karen and Tom both reported it, and the FW01 Tester failed for more than one account, including accounts that had connected earlier the same day. So it isn't one user, one password or one group.
  - What still worked: office sign-ins (AD and DC01 were fine), and FW01 could still reach DC01 by IP. With everyone affected and AD healthy, the fault had to be in the shared piece between them: FW01's connection to AD.
- **Diagnostic steps (Tester, Diagnostics → DNS Lookup, logs):**
  - *System → Access → Tester* (`kwalsh`): **"Authentication failed. ldap_error: Can't contact LDAP server"**. This is a **connection** error. In NET-004 the error was "User DN not found", meaning FW01 reached AD and searched. Here FW01 never reached AD at all. ([screenshot](screenshots/p8-net005-01-tester-error.png))
  - *Interfaces → Diagnostics → DNS Lookup* for `dc01.bayview.internal`: **"Query failure: error sending query: Error creating socket"**. FW01 couldn't even send the query: it has no default gateway (by design), so it has no route to a public DNS server. ([screenshot](screenshots/p8-net005-02-dns-lookup-failed.png))
  - *System → Settings → General:* the DNS server was **`8.8.8.8`** instead of `10.10.10.10`. ([screenshot](screenshots/p8-net005-03-dns-setting.png))
- **Root cause:**
  - FW01's own DNS server had been changed from DC01 (`10.10.10.10`) to public DNS (`8.8.8.8`).
  - The `Bayview AD` authentication server is configured by name, `dc01.bayview.internal`. Each VPN sign-in makes FW01 look up that name before it opens the LDAPS connection, and the lookup failed.
  - Even if `8.8.8.8` had been reachable, public DNS can't answer for an internal domain like `bayview.internal`. With no name there was no LDAPS connection, and every VPN sign-in was rejected as "wrong credentials".
- **Fix + verification:**
  - Set FW01's DNS server back to `10.10.10.10` and saved.
  - The Tester now reports **"User: kwalsh authenticated successfully"**, with DN `CN=Karen Walsh,OU=Management,OU=Users,OU=Bayview,DC=bayview,DC=internal`. ([screenshot](screenshots/p8-net005-04-fixed.png))
  - Karen connected from home and opened `\\dc01.bayview.internal\Company`.
  - Why not just put DC01's IP in the LDAP server field? Its LDAPS certificate is issued to `dc01.bayview.internal`, so a connection by IP would fail the TLS name check. The name has to resolve.
- **Prevention:**
  - Firewall changes go through change control.
  - Document on FW01 (and in the network docs) that its DNS **must** be the internal DC, because VPN authentication depends on it.
  - Use System → Configuration → History and backups to find and roll back a bad change quickly.
  - A second DC as a second DNS server would also keep VPN sign-ins working if DC01 were down.
  - It's the same root cause as NET-003, a device using the wrong DNS server, this time on the firewall instead of the laptop.

<details><summary>Hint</summary>

Everyone's affected, so it's not one account. Users' passwords work at the office, so AD is fine. Test from the firewall itself: **System → Access → Tester** fails with a connection error, not invalid credentials. **Interfaces → Diagnostics → DNS Lookup** for `dc01.bayview.internal` fails: FW01 asks public DNS for an internal name. Without resolving the name, it can't open the LDAPS connection, so every VPN sign-in fails. Fix the DNS, re-test, reconnect a user. (Why not just use the IP in the LDAP server field? The DC's certificate is issued to the **name**, so TLS would fail.) Same root cause as BAY-009 and NET-003, on a different device.

</details>

---

# Stretch goals (optional, not yet worked)

These three tickets are written up as scenarios but haven't been worked yet. They can be done later with the same lab and the same process.

---

## NET-006: "My S: drive is missing when I work from home"

| Field | Value |
|---|---|
| Reported by | Sarah Chen (by phone, from home) |
| Help topic / SLA | Network & Connectivity · Standard |

**User's words:** "The VPN's connected and I can get to the folder if I type the path, but there's no S: drive like at the office."

**Lab setup:** none. It happens naturally: sign in at home, **then** connect the VPN.

**Write-up**

- **Why it happens (order of events at sign-in):**
- **Immediate fix for the user:**
- **Longer-term options and trade-offs:**

<details><summary>Hint</summary>

Drive maps are applied by Group Policy **at sign-in**. At home, Sarah signed in with cached credentials before the VPN existed, so the policy couldn't reach DC01 and S: wasn't mapped. After connecting, `gpupdate` usually maps S: without signing out (signing out would also drop the VPN here). If it doesn't, `net use S: \\dc01.bayview.internal\Company` maps it by hand. Longer term: a VPN that connects **before** sign-in (OpenVPN can run as a service; Windows "Always On VPN" with device tunnels does this in Microsoft shops), or a desktop shortcut that runs `gpupdate` after connecting. Write a short KB-style instruction for users (you'll reuse it in the KB article set).

</details>

---

## NET-007: "The help desk portal won't load from home"

| Field | Value |
|---|---|
| Reported by | Tom Bergeron (by phone, from home) |
| Help topic / SLA | Network & Connectivity · Standard |

**User's words:** "The VPN works and my files open, but `http://10.10.10.1:8080` just spins and times out."

**Lab setup:** none. It's broken from the start, for two reasons; find both.

**Write-up**

- **Layer-by-layer findings:**
- **Reason 1:**
- **Reason 2:**
- **Fix + verification:**
- **What you'd do differently in a real office:**

<details><summary>Hint</summary>

`Test-NetConnection 10.10.10.1 -Port 8080` fails from home but works from CLIENT01 in the office, so the portal is up. The portal runs on the **host**, which has two problems with VPN clients: **(1) return route:** the host's default gateway is your home router, so replies to `10.10.20.x` go the wrong way (same idea as NET-002); **(2) firewall scope:** the `Lab osTicket 8080` rule only allows `10.10.10.0/24`. Fix (on the host, admin): `route -p add 10.10.20.0 mask 255.255.255.0 10.10.10.3` and add `10.10.20.0/24` to the rule's Remote IP scope. In a real office the help desk server would sit on the LAN behind the same default gateway as everything else (the firewall), so there'd be one routing decision, not one per server. When you finish the project, decide whether to keep or remove the host route and note it in the README.

</details>

---

## NET-008: "My account keeps locking when I'm at home"

| Field | Value |
|---|---|
| Reported by | Karen Walsh (by phone) |
| Help topic / SLA | Account & Password · Urgent |
| Priority | High |

**User's words:** "I changed my password yesterday like the reminder said. Now my account keeps locking, even overnight when I'm not using anything."

**Lab setup:**
1. As `kwalsh` at home, connect the VPN and tick **Save password** in the OpenVPN prompt. Disconnect.
2. On DC01, reset `kwalsh`'s password (simulating her changing it). Record the new one.
3. As `kwalsh` on CLIENT01, connect the VPN a few times (it uses the saved, now-wrong password) until the account locks (5 bad attempts).

**Undo:** clear the saved password in OpenVPN GUI, unlock `kwalsh`, and note her current password.

**Write-up**

- **Evidence (Event 4740 and 4625/4771 on DC01, FW01 logs):**
- **How you found the source:**
- **Root cause:**
- **Fix + user advice:**

<details><summary>Hint</summary>

`Search-ADAccount -LockedOut` lists `kwalsh`. Event **4740** on DC01 shows the lockout, but the bad attempts didn't come from a workstation sign-in: the failed-logon events (**4625**, or **4771** for Kerberos) show the source address **`10.10.10.3`**, which is FW01. The firewall was passing the VPN's saved, outdated password to AD on her behalf. Unlock the account, have her **forget the saved password** in OpenVPN GUI and reconnect with the new one. User advice: after a password change, update it everywhere it's saved (VPN, phone email, mapped drives). Compare with BAY-003, where the source was her own PC.

</details>
