# Docker Security

The LXC's additional network interfaces require defense in depth. The project used iptables filtering for IPv4 and IPv6, including DOCKER-USER rules for forwarded container traffic and INPUT rules for host services. A systemd service reapplies restrictions when Docker starts. Authorized management and DC01 DNS traffic were allowed through targeted rules.

- Restrict new connections arriving from the upstream interface; don't rely on pfSense alone.
- Keep management UI access limited to trusted lab sources and use HTTPS where available.
- Bind ports to the intended lab address when practical.
- Keep tokens, passwords, private keys and Docker volumes outside Git.
- Review Docker socket exposure: even read-only mounts may provide powerful access.
- Test allowed and denied flows, IPv6 and reboot persistence before claiming full isolation.

Local diagnostics: `iptables -S INPUT`, `iptables -S DOCKER-USER`, `ip6tables -S`, `systemctl status docker-firewall.service`. These are inspection commands; no live firewall rules are published.
