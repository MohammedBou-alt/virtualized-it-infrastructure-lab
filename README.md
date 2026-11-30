# Virtualized & Secure IT Infrastructure Lab

## Project Overview

This project focuses on designing and implementing an enterprise-style IT infrastructure in a virtualized test environment. Its purpose is to develop practical skills in systems administration, networking, cybersecurity, virtualization and infrastructure management.

## Technologies Used

- Proxmox VE
- pfSense
- Windows Server 2019
- Active Directory, LDAPS and Kerberos
- Debian 12 and Zorin OS
- Docker and Docker Compose
- Portainer
- Pi-hole
- Homepage
- Beszel
- Nginx
- FreePBX 17 and Asterisk (in progress)

## Network Architecture

| Network | VLAN | Purpose |
|---|---|---|
| LAN | Untagged | Internal network |
| INFRASTRUCTURE | 10 | Docker services and monitoring |
| CLIENTS | 20 | Client workstations |
| WEB_DMZ | 30 | Web server hosting |
| VOIP | 40 | IP telephony |
| DC01_SERVER | Dedicated interface | Active Directory, DNS and DHCP |

## Main Achievements

- Deployment of a Proxmox virtualization environment.
- Network segmentation and inter-VLAN routing using pfSense.
- Configuration of firewall rules and network aliases.
- Integration of Proxmox with Active Directory through LDAPS.
- Successful integration of a Linux client into an Active Directory domain.
- Centralized DNS and DHCP services.
- Validation of DHCP Relay and IP reservation on Zorin OS.
- Deployment and management of Docker services.
- DNS filtering using Pi-hole.
- Infrastructure monitoring using Beszel.
- Deployment of an Nginx web server with HTTPS and TLS.
- Network troubleshooting and persistent routing configuration.

## Project Status

- Virtualization: Completed
- Network segmentation: Configured
- Active Directory integration: Validated
- DNS and DHCP integration: Tested
- Docker services: Deployed
- Web server: HTTPS validated
- VoIP infrastructure: In progress

## Skills Developed

Systems administration, network engineering, virtualization, network security, Linux, Windows Server, containerization, monitoring and technical troubleshooting.

## Documentation

This repository documents the architecture, configurations, troubleshooting procedures and technical validation of the project.

## Disclaimer

This project represents a test infrastructure for professional development. It does not represent a company's production environment. Sensitive information and credentials are excluded from this repository.
