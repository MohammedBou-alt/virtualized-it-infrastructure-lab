# Virtualized & Secure IT Infrastructure Lab

![Virtualization](https://img.shields.io/badge/Proxmox-VE-E57000)
![Firewall](https://img.shields.io/badge/pfSense-Firewall-265A8F)
![Directory](https://img.shields.io/badge/Windows_Server-2019-0078D4)
![Containers](https://img.shields.io/badge/Docker-Compose-2496ED)
![Status](https://img.shields.io/badge/VoIP-In_progress-DBA32A)

## Project Overview

An enterprise-style IT infrastructure built in a dedicated virtualized test environment during professional development and an internship period at Librairie Papeterie Nationale (LPN). The project demonstrates practical systems administration, networking, security, virtualization, centralized identity, containerization and technical troubleshooting. It is not a production deployment.

## Objectives and technology stack

- **Virtualization:** Proxmox VE, QEMU VMs and LXC on a physical Intel Core i7-8700 host (6 cores / 12 threads, approximately 12 GB RAM).
- **Networking:** pfSense, VLANs, inter-VLAN routing, aliases and stateful firewall policies.
- **Identity and network services:** physical Windows Server 2019, AD DS, LDAPS, Kerberos, DNS, DHCP and relay.
- **Linux and containers:** Debian 12, Zorin OS, Docker Compose, Portainer, Pi-hole, Homepage, Beszel.
- **Web and telephony:** Nginx, HTTPS/TLS; FreePBX 17, Asterisk and PJSIP (in progress).

## Project Showcase

Authentic November 2026 captures, cropped or permanently redacted; not live test results.

![Proxmox resource usage and guest inventory](screenshots/proxmox/proxmox-node-overview.png)

*Proxmox resource usage and guest inventory.*


<details>
<summary>pfSense interface and VLAN assignments; MAC addresses redacted</summary>

![pfSense interface and VLAN assignments; MAC addresses redacted](screenshots/pfsense/pfsense-interface-assignments.png)

*pfSense interface and VLAN assignments; MAC addresses redacted.*

</details>

<details>
<summary>Homepage dashboard and integrated services</summary>

![Homepage dashboard and integrated services](screenshots/docker/homepage-dashboard.png)

*Homepage dashboard and integrated services.*

</details>

<details>
<summary>Beszel historical monitoring metrics</summary>

![Beszel historical monitoring metrics](screenshots/docker/beszel-monitoring.png)

*Beszel historical monitoring metrics.*

</details>

<details>
<summary>Linux domain login and home directory creation, account identifiers redacted</summary>

![Linux domain login and home directory creation, account identifiers redacted](screenshots/active-directory/linux-domain-login.png)

*Linux domain login and home directory creation, account identifiers redacted.*

</details>

<details>
<summary>Nginx lab landing page; not proof of TLS</summary>

![Nginx lab landing page; not proof of TLS](screenshots/web-server/nginx-web-server.png)

*Nginx lab landing page; not proof of TLS.*

</details>
More evidence: [screenshot index](screenshots/README.md).

## Network Architecture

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

See [network architecture](architecture/network-architecture.md) and [network addressing](architecture/network-addressing.md). The topology is simplified; upstream details are intentionally omitted.

| Network | VLAN | Lab subnet | Gateway |
|---|---|---|---|
| LAN | Untagged | 192.168.10.0/24 | 192.168.10.1 |
| INFRASTRUCTURE | 10 | 192.168.30.0/24 | 192.168.30.1 |
| CLIENTS | 20 | 192.168.20.0/24 | 192.168.20.1 |
| WEB_DMZ | 30 | 192.168.40.0/24 | 192.168.40.1 |
| VOIP | 40 | 192.168.50.0/24 | 192.168.50.1 |
| DC01_SERVER | Dedicated, untagged | 192.168.60.0/24 | 192.168.60.1 (documented; current verification pending) |

## Resource inventory

| ID | Type | System / role | Status |
|---|---|---|---|
| 101 | VM | pfSense firewall/router | Configured |
| 102 | VM | Debian 12 / FreePBX | In progress |
| 103 | VM | Zorin OS domain client | Domain join validated |
| 100 | LXC | Debian 12 / Docker | Services deployed |
| 104 | LXC | Debian 12 / Nginx | HTTPS historically validated |
| — | Physical | Windows Server 2019 / DC01 | AD DS, DNS, DHCP |

## Containerized services

| Service | Lab port | Purpose |
|---|---|---|
| Portainer | TCP 9443 | Container management |
| Pi-hole | TCP/UDP 53; TCP 8080 | DNS and administration UI |
| Homepage | TCP 3000 | Dashboard |
| Beszel | TCP 8090 | Monitoring hub |

The Docker service address is 192.168.30.10. Access is intended for authorized lab clients only. See [Docker documentation](docker/README.md).

## Main achievements and validation

| Area | Documented outcome |
|---|---|
| Virtualization and network | VM/LXC deployment, VLAN segmentation and targeted routing configured |
| Centralized identity | Proxmox realm sync over verified LDAPS; Zorin domain join and Kerberos login tested |
| DNS | Internal/external resolution and forwarding from DC01 to Pi-hole tested; specific blocking efficacy not established |
| DHCP | Relay and reservation validated on Zorin OS (VLAN 20) |
| Docker | Services deployed; authorized access and route persistence tested |
| Monitoring | Homepage widget and Beszel agent connectivity restored |
| Web DMZ | Nginx HTTPS with trusted internal CA validated |
| VoIP | Network/VM prepared; FreePBX installation and calls remain in progress |

The outcomes reflect historical lab tests documented in November 2026, not a fresh production audit. See [validation results](troubleshooting/validation-tests.md) and [case studies](troubleshooting/problems-and-solutions.md).

## Security considerations

Use least privilege, source/destination scoped firewall rules, trusted TLS certificates and protected secrets. The multihomed Docker LXC also needs local firewall filtering. Do not infer complete isolation from successful allowed-flow tests. Audit denied flows, IPv6 and startup exposure. Real workplace network and remote access details are excluded.

## Documentation

| Section | Files |
|---|---|
| Architecture | [network-addressing](architecture/network-addressing.md) · [network-architecture](architecture/network-architecture.md) |
| Proxmox | [hardware-inventory](proxmox/hardware-inventory.md) · [virtual-machines](proxmox/virtual-machines.md) · [network-bridges](proxmox/network-bridges.md) |
| pfSense | [interface-assignments](pfsense/interface-assignments.md) · [vlan-configuration](pfsense/vlan-configuration.md) · [firewall-rules](pfsense/firewall-rules.md) · [aliases](pfsense/aliases.md) |
| Active Directory, DNS and DHCP | [windows-server](active-directory/windows-server.md) · [ldaps-integration](active-directory/ldaps-integration.md) · [linux-domain-join](active-directory/linux-domain-join.md) · [dns-configuration](active-directory/dns-configuration.md) · [dhcp-configuration](active-directory/dhcp-configuration.md) · [dhcp-relay](active-directory/dhcp-relay.md) |
| Docker services | [README](docker/README.md) · [networking](docker/networking.md) · [security](docker/security.md) · [portainer/README](docker/portainer/README.md) · [pihole/README](docker/pihole/README.md) · [homepage/README](docker/homepage/README.md) · [beszel/README](docker/beszel/README.md) |
| Web server | [nginx-configuration](web-server/nginx-configuration.md) · [https-tls](web-server/https-tls.md) |
| VoIP | [deployment-progress](voip/deployment-progress.md) |
| Troubleshooting | [persistent-routing](troubleshooting/persistent-routing.md) · [validation-tests](troubleshooting/validation-tests.md) · [problems-and-solutions](troubleshooting/problems-and-solutions.md) |
| Screenshots | [README](screenshots/README.md) |
| Presentation | [README](docs/README.md) |
| Examples | [Configuration examples](examples/README.md) |
| Security | [Publication guidance](SECURITY.md) |
| Review | [Portfolio audit](docs/portfolio-review.md) |

## Skills demonstrated

Systems administration, network engineering, virtualization, Linux and Windows Server, directory integration, VLAN and firewall management, Docker, monitoring, TLS, troubleshooting and technical documentation.

## Future improvements

- Complete FreePBX and validate internal calls.
- Confirm current DC01 gateway and bridge addressing; audit firewall rules and all relevant DHCP scopes.
- Test DNS blocking separately from forwarding; review denied flows and IPv6.
- Extend monitoring and backup/restore validation.
- Review image publication authorization and add a sanitized presentation when supplied.
- Revisit withheld photographs and the original architecture archive offline.

## Disclaimer

This repository documents a professional test lab, not LPN's production infrastructure. No confidential workplace information, credentials or private keys are intentionally included in the authored documentation. Example configurations are clearly marked and must be adapted before deployment. Original unredacted images remain in previous Git history; review authorization and historical exposure before sharing.
