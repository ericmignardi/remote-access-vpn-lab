# captures/

Packet captures from RUNBOOK Phase 7, taken on CLIENT01 with Wireshark and Npcap. All traffic is from the isolated lab (fictional company, simulated internet), so there's no real data.

**How these files were made safe to publish:** each capture was saved with **File → Export Specified Packets → Displayed**, so a file holds only the packets that match its filter, not everything the adapter saw. Each exported file was then checked with the display filter `ntlmssp or kerberos` and committed only if nothing matched. Captures 3 and 6 are named `local-*`, which `.gitignore` excludes: capture 3 contains a Kerberos exchange, and authentication traffic can be attacked offline even from a lab. Screenshots show what those two contain.

| # | File | Where | Filter | What it shows |
|---|---|---|---|---|
| 1 | [`01-dhcp-dora.pcapng`](01-dhcp-dora.pcapng) | Office, Ethernet0 | `dhcp` | DC01 hands out the lease and the domain's network settings |
| 2 | [`02-dns-query.pcapng`](02-dns-query.pcapng) | Office, Ethernet0 | `dns` | DC01 answers internal names and forwards internet names |
| 3 | _(local only)_ | Office, Ethernet0 | `tcp.port == 445` | TCP handshake, SMB negotiation and sign-in to the file share |
| 4 | [`04-firewall-drop.pcapng`](04-firewall-drop.pcapng) | Office, Ethernet0 | `tcp.port == 8443` | A port silently dropped by a firewall: SYNs and retries, no reply |
| 5 | [`05-vpn-outside.pcapng`](05-vpn-outside.pcapng) | Home, Ethernet0 | `udp.port == 1194` | The VPN from outside: encrypted UDP only, nothing readable |
| 6 | _(local only)_ | Home, VPN adapter | `dns` | The VPN from inside: ordinary DNS, readable, from the tunnel address |

---

## 1. DHCP: Discover, Offer, Request, ACK

![DHCP ACK with options](../screenshots/p7-01-dhcp-dora.png)

- **Did:** `ipconfig /release` then `ipconfig /renew` on CLIENT01 in the office.
- **Shows:** a Release to `10.10.10.10`, then the four-step DORA exchange. The client starts with no address (`0.0.0.0` broadcasting to `255.255.255.255`), and the Offer and ACK come from DC01, which leases `10.10.10.100`.
- **The ACK carries the settings a domain PC needs:** option 3 router `10.10.10.2`, option 6 DNS `10.10.10.10`, option 15 domain `bayview.internal`, option 54 DHCP server `10.10.10.10`.
- **Two notes.** The full capture also held Kerberos traffic: a domain-joined PC contacts its DC as soon as it has an address, which is why only the DHCP packets were exported. Option 6 lists `10.10.10.10` **twice**, so DC01's scope has the same DNS server entered twice. That's harmless but untidy; a real network would have a second DNS server there.

## 2. DNS: one lookup, four questions

![DNS query and answer](../screenshots/p7-02-dns.png)

- **Did:** `ipconfig /flushdns`, then `nslookup dc01.bayview.internal`.
- **Shows:** `nslookup` asks four things: a reverse lookup of its own server (`10.10.10.10` → `DC01.bayview.internal`), the name with the search suffix appended (`dc01.bayview.internal.bayview.internal` → *No such name*), the real **A record → `10.10.10.10`**, and an AAAA lookup that returns only the zone's SOA (no IPv6).
- **Also visible:** DC01 forwarding internet names (Edge and Microsoft telemetry lookups) to `10.10.10.2`, the VMware NAT gateway's DNS. DC01 answers `bayview.internal` itself and **forwards everything else**.

## 3. SMB: TCP handshake, negotiation, sign-in _(local only)_

![SMB handshake and negotiate](../screenshots/p7-03-smb.png)

- **Did:** `net use \\DC01\Company /user:BAYVIEW\schen *`, then `dir \\DC01\Company`.
- **Shows:** **SYN → SYN,ACK → ACK** (DC01 answers in about 0.6 ms), then a two-step negotiation (a multi-protocol request, DC01 replying "SMB2 wildcard", then the exact SMB 3 dialect with **signing required**), then **Session Setup** (the Kerberos sign-in), then **Tree Connect** to `\\DC01\Company`.
- **Troubleshooting note:** the first attempt showed **no handshake at all**, only keep-alives on an already open connection. Windows keeps an SMB session to its DC open for Group Policy, and `net use * /delete` doesn't close it. Connecting by a different server name (`\\DC01` instead of `\\dc01.bayview.internal`) forced a fresh connection.
- **Kept local** because the Session Setup contains a Kerberos exchange.

## 4. A silently dropped port

![SYN retransmissions with no reply](../screenshots/p7-04-firewall-drop.png)

- **Did:** `Test-NetConnection 10.10.10.10 -Port 8443` (nothing listens on 8443).
- **Shows:** five SYNs at **0, 1, 3, 7 and 15 seconds** and **no reply of any kind**. The gaps double each time (TCP's exponential backoff), which is why the test takes about 20 seconds to fail.
- **Compare with capture 3:** same server, but there the SYN,ACK came back in under a millisecond. DC01's **Windows Firewall dropped these SYNs silently**. With no firewall in the way, a closed port answers at once with **RST**.
- **Rule of thumb:** a connection that fails slowly points to a firewall; one that fails instantly means nothing is listening.

## 5. The VPN from outside

![Encrypted UDP 1194 only](../screenshots/p7-05-vpn-outside.png)

- **Did:** at "home" (VMnet3), started capturing on the physical adapter, connected the VPN as `schen`, then opened `\\dc01.bayview.internal\Company\Office`.
- **Shows:** 276 packets, **every one UDP between `192.0.2.129` (the laptop) and `192.0.2.10:1194` (FW01's WAN)**. Filtering for `dns or smb2` on this adapter finds nothing, even though a name lookup and a file-share session both happened during the capture.
- **Checked:** the raw bytes contain no readable hostnames, share names or authentication data.
- **tls-crypt** hides even the TLS handshake. Without it, the server certificate (which names "Bayview Precision Fabrication") would cross the network in clear text, and a scanner could tell the server was OpenVPN.

## 6. The VPN from inside _(local only)_

![DNS inside the tunnel](../screenshots/p7-06-inside-tunnel.png)

- **Did:** with the VPN still connected, captured on the **OpenVPN Data Channel Offload** adapter and ran `nslookup dc01.bayview.internal 10.10.10.10`.
- **Shows:** ordinary, readable DNS from the tunnel address **`10.10.20.2` to DC01**. It's the same lookup sequence as capture 2, but from the VPN subnet. Encryption only exists on the outside (capture 5); inside the tunnel it's normal office traffic.
- **Also visible:** **every** lookup, including `www.bing.com`, goes through the tunnel to DC01 while connected. DC01 serves all of the laptop's DNS and forwards internet names on.
- **Limitation:** the SMB connection made during this session wasn't captured, so this file shows DNS only. Npcap captured the OpenVPN 2.6+ DCO adapter without any changes.
