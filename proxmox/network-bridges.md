# Proxmox Network Bridges

| Bridge | Purpose |
|---|---|
| vmbr0 | Upstream and host administration; addresses omitted |
| vmbr1 | VLAN-aware internal bridge; untagged LAN plus tagged VLANs 10, 20, 30, 40 |
| vmbr2 | Documented dedicated physical connection to DC01 via USB Ethernet |

pfSense uses separate virtual interfaces for untagged LAN and the VLAN trunk, even though both attach to vmbr1. A tagged guest interface is placed on its intended VLAN; the pfSense trunk transports tagged traffic. The Docker LXC also has untagged LAN and upstream attachments. These are exceptions to the simple segmented topology and require host/container filtering and symmetric routes.

Read-only checks: `ip -br addr`, `bridge vlan show`, `qm config 101`, `pct config 100`. Verify vmbr2 physical assignment and addressing from the live host; no unverified host IP is claimed.

See [interface assignments](../pfsense/interface-assignments.md).
