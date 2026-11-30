# Virtual Machines and Containers

| ID | Type | System / role | Status |
|---|---|---|---|
| 101 | VM | pfSense firewall/router | Configured |
| 102 | VM | Debian 12 / FreePBX | In progress |
| 103 | VM | Zorin OS domain client | Domain join validated |
| 100 | LXC | Debian 12 / Docker | Services deployed |
| 104 | LXC | Debian 12 / Nginx | HTTPS historically validated |
| — | Physical | Windows Server 2019 / DC01 | AD DS, DNS, DHCP |

VMs provide independent guest kernels; LXC shares the host kernel and offers lightweight service hosting. LXC 100 and 104 were configured with Debian 12; the Docker container uses nesting. FreePBX is not yet an operational PBX.

To inspect guest allocation and interfaces, use `qm config 101` and `pct config 100` locally. Review the actual memory and storage before changes; do not publish unredacted configuration. See [network bridges](network-bridges.md).

## Visual evidence

![Earlier AD inventory; Ubuntu VM was subsequently replaced by the FreePBX VM.](../screenshots/proxmox/proxmox-ad-inventory.png)

*Earlier AD inventory; Ubuntu VM was subsequently replaced by the FreePBX VM.*
