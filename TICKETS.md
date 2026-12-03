# Network Tickets: Bayview Precision Fabrication (remote access)

Eight remote-access and network tickets. Users working from home can't reach the help desk portal (that's NET-007), so most of these are **phoned in**: log them in osTicket from the host as `emignardi` with **Source: Phone**.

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
- **Evidence (client log, firewall log):**
- **Root cause:**
- **Fix + verification:**
- **Prevention:**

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
- **What `tracert` and FW01 showed:**
- **Root cause (explain the return path):**
- **Fix + verification:**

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
- **`ipconfig /all` and `nslookup` output:**
- **Root cause:**
- **Fix + verification:**
- **Why opening by IP is a bad workaround (hint: Kerberos vs NTLM):**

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

- **Fault or request?:**
- **Evidence (Tester, OpenVPN log, group membership):**
- **Approval obtained:**
- **Action + verification:**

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
- **Diagnostic steps (Tester, Diagnostics → DNS Lookup, logs):**
- **Root cause:**
- **Fix + verification:**
- **Prevention:**

<details><summary>Hint</summary>

Everyone's affected, so it's not one account. Users' passwords work at the office, so AD is fine. Test from the firewall itself: **System → Access → Tester** fails with a connection error, not invalid credentials. **Interfaces → Diagnostics → DNS Lookup** for `dc01.bayview.internal` fails: FW01 asks public DNS for an internal name. Without resolving the name, it can't open the LDAPS connection, so every VPN sign-in fails. Fix the DNS, re-test, reconnect a user. (Why not just use the IP in the LDAP server field? The DC's certificate is issued to the **name**, so TLS would fail.) Same root cause as BAY-009 and NET-003, on a different device.

</details>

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
