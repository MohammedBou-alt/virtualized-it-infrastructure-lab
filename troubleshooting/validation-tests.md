# Technical Validation

These are historical observations from November 2026 lab notes, not new tests run for this repository.

| Test | Recorded result | Boundary |
|---|---|---|
| Proxmox AD realm | LDAPS certificate trust and user sync succeeded | Audit-only test account |
| Zorin domain join | AD computer object, domain login, fresh Kerberos TGT | Tested client |
| Internal DNS | DC01 and lab names resolved | Tested names |
| External DNS | External resolution and forwarded queries observed from DC01 | Blocklist efficacy not established |
| DHCP Relay | Zorin obtained reserved .20.100, gateway .20.1 and DC01 DNS/DHCP | VLAN 20 only |
| Docker access | Service interfaces returned successful responses after route repair | Authorized lab access |
| Startup persistence | Route/firewall services active after reboot; services available | Historical observation |
| Homepage | Widgets recovered after stable address update | Tested integrations |
| Beszel | Agent connected and fresh metrics visible | Agent inside LXC |
| HTTPS | Trusted internal CA; HTTPS succeeded on Zorin, Nov 12 | Tested hostname |
| VoIP | Not validated | Installation in progress |

Revalidation tools: ping, nslookup, Resolve-DnsName, curl, ip route, ss, openssl, realm list, kinit/klist, DHCP lease inspection and service logs. Record date, source segment, expected result, actual result and whether the test was positive or negative. No fabricated transcripts are included.

See [troubleshooting case studies](problems-and-solutions.md).
