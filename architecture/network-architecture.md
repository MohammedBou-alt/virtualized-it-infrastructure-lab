# Logical Network Architecture

```mermaid
flowchart TB
  UP["Upstream network - details omitted"]
  subgraph HOST["Physical Proxmox VE host"]
    B0["vmbr0 - upstream bridge"]
    P["VM 101 - pfSense"]
    B1["vmbr1 - VLAN-aware bridge"]
    B2["vmbr2 - dedicated bridge"]
    LAN["Untagged LAN"]
    V10["VLAN 10 - INFRASTRUCTURE"]
    V20["VLAN 20 - CLIENTS"]
    V30["VLAN 30 - WEB_DMZ"]
    V40["VLAN 40 - VOIP"]
    subgraph CT["LXC 100 - Debian 12 / Docker"]
      D["Docker Engine / Compose"]
      D --> PO["Portainer"] & PI["Pi-hole"] & HP["Homepage"] & BE["Beszel"]
    end
    Z["VM 103 - Zorin OS"]
    W["LXC 104 - Nginx"]
    F["VM 102 - Debian / FreePBX planned"]
    B0 ---|vtnet0| P
    P ---|"vtnet1 LAN / vtnet2 trunk"| B1
    B1 --- LAN
    B1 --- V10 & V20 & V30 & V40
    V10 --- D
    V20 --- Z
    V30 --- W
    V40 --- F
    P ---|vtnet3| B2
    B0 ---|"Additional NIC - filtered"| D
    LAN ---|"Additional NIC"| D
  end
  DC["Physical DC01 - Windows Server 2019<br/>AD DS / DNS / DHCP"]
  UP --- B0
  B2 ---|"Dedicated USB Ethernet link"| DC
  HOST -. "LDAPS authentication" .-> DC
  Z -. "Domain authentication" .-> DC
```

Solid links indicate network attachment; dotted links represent authentication dependencies, not physical cables. The enclosing box indicates hosting. DC01 is an independent physical machine. The Docker box shows a single LXC with containerized services and additional network attachments; the upstream addresses and host-management details are intentionally omitted. VoIP is a planned service on an existing VM. The DC01 bridge and dedicated USB link were documented in November; confirm the current physical connection and gateway before rebuilding.

See [addressing](network-addressing.md) and [bridges](../proxmox/network-bridges.md).
