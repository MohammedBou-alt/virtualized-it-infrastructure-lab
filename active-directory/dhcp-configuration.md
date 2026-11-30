# Windows DHCP Scopes, Exclusions and Reservations

| Scope | Documented details |
|---|---|
| LAN 192.168.10.0/24 | Active; exclusions not rechecked |
| CLIENTS 192.168.20.0/24 | Active; reserved Zorin address 192.168.20.100 |
| INFRASTRUCTURE 192.168.30.0/24 | Active; pool .100-.199; exclusions .1-.99 and .200-.254 |
| VOIP 192.168.50.0/24 | Active in historical notes; range .100-.200; PBX target .10 outside pool |

DHCP exclusions protect static infrastructure addresses. Reservations associate a client identifier with an IP; actual MAC addresses are omitted. Configure scope option 3 (router), 6 (DNS), 15 (domain) and lease duration appropriately. The Zorin lease was eight days. No DMZ DHCP scope or validation on every VLAN is claimed.

Inspect scope settings with these read-only PowerShell commands:
```powershell
Get-DhcpServerv4Scope
Get-DhcpServerv4ExclusionRange -ScopeId 192.168.30.0
Get-DhcpServerv4Reservation -ScopeId 192.168.20.0
Get-DhcpServerv4OptionValue -ScopeId 192.168.20.0
```
See [relay test](dhcp-relay.md).
