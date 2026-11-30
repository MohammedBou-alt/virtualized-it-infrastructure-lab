# Network and security configuration patterns

Illustrative, not live configuration. Apply only from an authorized console after backing up settings. Verify interface identity and IPv6 separately.

## Proxmox internal bridge

```text
auto vmbr1
iface vmbr1 inet manual
    bridge-ports none
    bridge-stp off
    bridge-fd 0
    bridge-vlan-aware yes
    bridge-vids 10 20 30 40
```

Confirm the untagged LAN and VLAN/PVID behavior; do not overwrite upstream or DC01 bridges.

## Targeted return routes

```sh
ip route replace 192.168.60.10/32 via 192.168.30.1 src 192.168.30.10
ip route replace 192.168.20.0/24 via 192.168.30.1 src 192.168.30.10
ip route get 192.168.60.10
```

For persistence, use validated commands in a root-owned script called by a systemd oneshot unit after the interface is ready and before dependent services. Verify after reboot.

## Filtering policy example

| Ingress | Destination | Action |
|---|---|---|
| Approved domain clients | DC01 required AD/DNS ports | Scoped permit |
| DC01 | Pi-hole TCP/UDP 53 | Permit |
| Approved admin segment | Specific management UI ports | Permit |
| Untrusted upstream interface | New connections to published Docker services and local UI ports | Deny |
| Unnecessary cross-segment traffic | Any | Deny unless required |

Review Docker's forwarding path (DOCKER-USER for iptables backend) and host INPUT separately. Retain established flows and necessary return routes. Test denied and allowed flows, both IP versions and boot exposure. Pi-hole ALL listening mode requires host and firewall source restrictions; never expose recursive DNS publicly.
