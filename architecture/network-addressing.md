# Network Architecture and Addressing

The lab uses pfSense for routing and selective firewall policy. VLAN IDs do not necessarily match the third octet of the subnet. LAN is untagged; DC01 is physically separate.

| Network | VLAN | Lab subnet | Gateway |
|---|---|---|---|
| LAN | Untagged | 192.168.10.0/24 | 192.168.10.1 |
| INFRASTRUCTURE | 10 | 192.168.30.0/24 | 192.168.30.1 |
| CLIENTS | 20 | 192.168.20.0/24 | 192.168.20.1 |
| WEB_DMZ | 30 | 192.168.40.0/24 | 192.168.40.1 |
| VOIP | 40 | 192.168.50.0/24 | 192.168.50.1 |
| DC01_SERVER | Dedicated, untagged | 192.168.60.0/24 | 192.168.60.1 (documented; current verification pending) |

| Resource | Lab service address | Role |
|---|---|---|
| Docker Server | 192.168.30.10 | Containerized services |
| Zorin OS | 192.168.20.100 | Reserved domain client address |
| Web Server | 192.168.40.10 | Nginx HTTP/HTTPS |
| FreePBX | 192.168.50.10 (target) | IP telephony |
| DC01 | 192.168.60.10 | AD DS, DNS, DHCP |

## Security and status
Routing and filtering are configured; permit only required flows, with specific source/destination and port aliases. The DMZ is separate from infrastructure and clients. Full isolation has not been audited; the Docker LXC has additional interfaces. The VoIP service is unfinished. Upstream addresses and real MAC addresses are excluded.

See [logical topology](network-architecture.md), [firewall policy](../pfsense/firewall-rules.md) and [DHCP validation](../active-directory/dhcp-relay.md).
