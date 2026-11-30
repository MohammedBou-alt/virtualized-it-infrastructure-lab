# Centralized DNS and Forwarding

```mermaid
flowchart LR
  C["Domain client"] --> DC["DC01 DNS - 192.168.60.10"]
  DC -->|"Internal names"| AD["ad.home.arpa zone"]
  DC -->|"External queries"| PI["Pi-hole - 192.168.30.10"]
  PI --> U["External resolver"]
```

DC01 answers internal Active Directory records and forwards external queries to Pi-hole. Domain clients should use DC01, not Pi-hole directly, so AD service discovery works. Pi-hole must not forward the same external queries back to DC01.

The November 27 handover records the Windows forwarder as 192.168.30.10 and A/AAAA queries from DC01 observed in Pi-hole's query log. Internal and external resolution succeeded. This confirms forwarding, not the efficacy of every blocklist.

Diagnostics:
```powershell
Get-DnsServerForwarder
Resolve-DnsName dc01.ad.home.arpa -Server 192.168.60.10
Resolve-DnsName example.com -Server 192.168.60.10
```
Use an authorized unique test query and inspect the Pi-hole log locally if revalidating forwarding. Do not publish live query logs or client identities.
