# pfSense DHCP Relay

```mermaid
flowchart LR
  Z["Zorin OS - VLAN 20"] <-->|"DHCP exchange"| P["pfSense DHCP Relay"]
  P <-->|"Relayed requests and replies"| DC["DC01 Windows DHCP"]
```

The relay forwards client requests to 192.168.60.10; Windows DHCP selects the scope using relay information. Enable the relay only on intended lab interfaces, not WAN. Avoid running a conflicting DHCP service on the same interface.

## Validated client results (November 27)
| Parameter | Observed |
|---|---|
| Client IP | 192.168.20.100/24 |
| Gateway | 192.168.20.1 |
| DHCP server | 192.168.60.10 |
| DNS server | 192.168.60.10 |
| Domain | ad.home.arpa |
| Lease | 8 days |
| Reservation status | ActiveReservation |

The client reconnected and received the reserved address and options. A local DHCP daemon conflict involving UDP 67 was resolved during the project. Validation is specific to VLAN 20, not all scopes.

Use `nmcli device show` on the client and Windows DHCP reservation/lease inspection to revalidate. Review pfSense service status and relay logs if no offer is received.

## Visual evidence

![Relay configuration screenshot; not proof of a lease.](../screenshots/pfsense/pfsense-dhcp-relay.png)

*Relay configuration screenshot; not proof of a lease.*
