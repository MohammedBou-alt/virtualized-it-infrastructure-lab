# VLAN Configuration

| Network | VLAN | Lab subnet | Gateway |
|---|---|---|---|
| LAN | Untagged | 192.168.10.0/24 | 192.168.10.1 |
| INFRASTRUCTURE | 10 | 192.168.30.0/24 | 192.168.30.1 |
| CLIENTS | 20 | 192.168.20.0/24 | 192.168.20.1 |
| WEB_DMZ | 30 | 192.168.40.0/24 | 192.168.40.1 |
| VOIP | 40 | 192.168.50.0/24 | 192.168.50.1 |
| DC01_SERVER | Dedicated, untagged | 192.168.60.0/24 | 192.168.60.1 (documented; current verification pending) |

## Configuration workflow
1. Configure vmbr1 as a VLAN-aware bridge.
2. Attach a trunk NIC to pfSense and create VLANs on vtnet2.
3. Assign and enable each VLAN interface; configure its gateway address.
4. Apply the corresponding tag to the guest NIC and verify its subnet.
5. Add restrictive firewall rules; test allowed and denied traffic separately.

The LAN is a separate untagged interface. DC01 uses a dedicated connection. VLAN 40 is configured, but calls have not been validated. These are documented lab values, not instructions to overwrite an active network.

See [firewall policy](firewall-rules.md).
