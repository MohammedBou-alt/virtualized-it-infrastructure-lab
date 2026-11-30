# pfSense Interface Assignments

| Interface | Virtual NIC / parent | Tag |
|---|---|---|
| WAN | vtnet0 | Untagged |
| LAN | vtnet1 | Untagged |
| INFRASTRUCTURE | vtnet2 | 10 |
| CLIENTS | vtnet2 | 20 |
| WEB_DMZ | vtnet2 | 30 |
| VOIP | vtnet2 | 40 |
| DC01_SERVER | vtnet3 | Dedicated, untagged |

VM 101 routes the segments and applies stateful rules. The VLAN interfaces are built on vtnet2; the dedicated DC01 network is not a VLAN. WAN is connected to an upstream bridge; no workplace addressing is published. In pfSense, inspect Interfaces > Assignments and interface IP settings to verify the live mapping.

See [VLAN setup](vlan-configuration.md).

## Visual evidence

![VLAN and dedicated interface mapping; MAC addresses redacted.](../screenshots/pfsense/pfsense-interface-assignments.png)

*VLAN and dedicated interface mapping; MAC addresses redacted.*
