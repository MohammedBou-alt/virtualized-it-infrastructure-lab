# Persistent Routing and Symmetric Return Paths

The Docker LXC uses multiple interfaces. A service request arriving via pfSense could receive a reply via its upstream interface instead, bypassing the stateful firewall. Targeted routes on the authorized management workstation and the LXC restored symmetry. Upstream host addresses are intentionally omitted.

Documented internal routes use VLAN 10 gateway 192.168.30.1 and source 192.168.30.10 for DC01 and VLAN 20. A oneshot systemd service restores internal routes after networking is ready; a separate service restores the management return path. The route and firewall services were enabled and observed after reboot.

Illustrative internal route commands only; confirm interface names before use:
```sh
ip route replace 192.168.60.10/32 via 192.168.30.1 dev eth2 src 192.168.30.10
ip route replace 192.168.20.0/24 via 192.168.30.1 dev eth2 src 192.168.30.10
```
Use an idempotent script, a network-online dependency and appropriate service ordering; avoid competing default gateways. Validate with `ip route get 192.168.60.10`, `ip route get 192.168.20.100` and application-level tests after reboot. Do not blindly apply routes to an active host.
