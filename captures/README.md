# captures/

Packet captures from RUNBOOK Phase 7, taken on CLIENT01 with Wireshark. All traffic is from the isolated home lab.

**Before adding a file:** open it, apply the display filter `ntlmssp or kerberos`, and only commit it if **nothing** matches. Authentication exchanges can be cracked offline, so captures 3 and 6 stay local (screenshots only).

| # | File | Where | Filter | What it shows |
|---|---|---|---|---|
| 1 | `01-dhcp-dora.pcapng` | Office, Ethernet0 | `dhcp` | _to be written_ |
| 2 | `02-dns-query.pcapng` | Office, Ethernet0 | `dns` | _to be written_ |
| 3 | _(local only)_ | Office, Ethernet0 | `tcp.port == 445` | _to be written_ |
| 4 | `04-firewall-drop.pcapng` | Office, Ethernet0 | `tcp.port == 8443` | _to be written_ |
| 5 | `05-vpn-outside.pcapng` | Home, Ethernet0 | `udp.port == 1194` | _to be written_ |
| 6 | _(local only)_ | Home, VPN adapter | `dns or tcp.port == 445` | _to be written_ |
