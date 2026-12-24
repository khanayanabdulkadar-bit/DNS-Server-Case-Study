# DNS-Server-Case-Study
BIND9 DNS server on Ubuntu with locked-down recursion and zone transfers
# BIND9 DNS Server on Ubuntu

I set up an authoritative DNS server for a practice domain (`example.test`) using BIND9 on Ubuntu Server, then restricted who can use it. A second computer on the network (a Windows laptop) resolved names through it successfully.

## What I built

- **Authoritative zone** for `example.test` with A, CNAME, MX, NS and TXT (SPF) records
- **Tested from a second machine** (Windows `nslookup`) as well as locally with `dig`

## Security settings

- **Zone transfers disabled**, so no one can download the full list of records
- **Recursion limited to the local network**, which stops the server being abused by outsiders
- **BIND version hidden** from queries
- **Firewall (UFW):** port 53 open only to the local network, SSH still allowed
- Configuration checked with `named-checkconf` and `named-checkzone` before every reload

## Problems I fixed along the way

- A syntax error stopped the service from starting. I found it with `named-checkconf` and fixed it
- The server's clock was behind, which caused DNSSEC signature errors. I fixed the time sync
- The server's address changed after a network change, so lookups timed out. I updated the records and the serial number
- I lost the setup after a VM snapshot restore and rebuilt it from my notes

## What I'd do next

Static IP for the server, a secondary DNS server for redundancy, DNSSEC signing for the zone, query logging.

## Tools
Ubuntu Server, BIND9, dig, nslookup, UFW
