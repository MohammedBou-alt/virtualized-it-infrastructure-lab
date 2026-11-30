# Containerized Infrastructure

LXC 100 is Debian 12 with Docker Engine and Docker Compose. The stable lab service address is 192.168.30.10 (VLAN 10). Portainer, Pi-hole, Homepage and Beszel were deployed, alongside a Beszel agent. Each stack has configuration and persistent data; preserve volumes when upgrading.

| Service | Lab port | Purpose |
|---|---|---|
| Portainer | TCP 9443 | Container management |
| Pi-hole | TCP/UDP 53; TCP 8080 | DNS and administration UI |
| Homepage | TCP 3000 | Dashboard |
| Beszel | TCP 8090 | Monitoring hub |

Service ports are local lab bindings, not public endpoints. Management access is restricted. See [networking](networking.md), [security](security.md), [Portainer](portainer/README.md), [Pi-hole](pihole/README.md), [Homepage](homepage/README.md) and [Beszel](beszel/README.md).

For deployment examples, choose reviewed image versions, keep secrets outside Git, inspect `docker compose config --quiet`, and confirm firewall policies before starting a stack. The examples in this repository are illustrative, not verbatim live configurations.
