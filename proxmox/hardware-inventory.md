# Physical Virtualization Host

| Component | Documented configuration |
|---|---|
| CPU | Intel Core i7-8700, 6 cores / 12 threads |
| RAM | Approximately 12 GB installed (about 11 GiB reported usable) |
| Storage | local and local-lvm |
| Hypervisor | Proxmox VE |

The physical host runs three VMs and two LXC containers. DC01 is a separate physical computer. The distinction between VMs and LXC containers helps allocate limited memory efficiently. Storage utilization varies over time; verify free space before adding guests.

Read-only inventory commands (run on an authorized host):
```sh
lscpu
free -h
pvesm status
qm list
pct list
```
Do not publish raw outputs containing upstream addresses, serial numbers or identities.

See [guest inventory](virtual-machines.md).

## Visual evidence

![Node resource utilization and inventory, historical snapshot.](../screenshots/proxmox/proxmox-node-overview.png)

*Node resource utilization and inventory, historical snapshot.*
