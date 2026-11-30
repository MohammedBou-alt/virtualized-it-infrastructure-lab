# Physical Windows Server 2019

DC01 is an independent physical domain controller, not a Proxmox guest. It uses 192.168.60.10/24 on the dedicated DC01_SERVER network and provides AD DS, DNS and DHCP for ad.home.arpa. The documented gateway is 192.168.60.1; check the current configuration.

AD DS centralizes users and groups; DNS resolves domain and service records; DHCP supplies network parameters to supported lab segments. The DHCP relay forwards requests from other subnets. Keep domain time synchronized for Kerberos and manage accounts with least privilege.

Administration checks (PowerShell on authorized DC01):
```powershell
Get-ADDomain
Get-DnsServerZone
Get-DhcpServerv4Scope
```
Review output before publication; never publish account identifiers or exports of the directory.

See [LDAPS](ldaps-integration.md), [Linux join](linux-domain-join.md), [DNS](dns-configuration.md), [DHCP](dhcp-configuration.md).
