# Docker Networking

The LXC has several network interfaces: upstream (address omitted), untagged LAN, and VLAN 10 with stable service IP 192.168.30.10. Its upstream default route provides connectivity, while targeted internal routes ensure traffic towards DC01 and VLAN 20 uses the VLAN 10 gateway (192.168.30.1). Docker Compose creates separate project networks; service ports are published on the host as needed.

Pi-hole's DNS and UI bindings were limited to the stable service IP. Other service bindings require explicit filtering. Do not assume a bridge network prevents access through published ports.

The lab fixed asymmetric routing between an authorized administration workstation and the service address using targeted host/return routes. Upstream specifics are redacted.

Read-only diagnostics: `ip -br addr`, `ip route`, `docker network ls`, `docker ps`, `ss -lntup`. See [persistent routing](../troubleshooting/persistent-routing.md).
