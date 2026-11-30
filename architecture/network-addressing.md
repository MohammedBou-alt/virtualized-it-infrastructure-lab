# Network Architecture and Addressing

## Overview

The network infrastructure uses pfSense as a virtualized firewall and router hosted on Proxmox VE. VLAN segmentation separates clients, infrastructure services, web servers and IP telephony.

## VLAN Configuration

| Interface | VLAN ID | Subnet | Gateway |
|---|---|---|---|
| LAN | Untagged | 192.168.10.0/24 | 192.168.10.1 |
| INFRASTRUCTURE | 10 | 192.168.30.0/24 | 192.168.30.1 |
| CLIENTS | 20 | 192.168.20.0/24 | 192.168.20.1 |
| WEB_DMZ | 30 | 192.168.40.0/24 | 192.168.40.1 |
| VOIP | 40 | 192.168.50.0/24 | 192.168.50.1 |
| DC01_SERVER | Dedicated interface | 192.168.60.0/24 | 192.168.60.1 (documented) |

## Internal Resources

| Resource | IP Address | Role |
|---|---|---|
| Docker Server | 192.168.30.10 | Containerized services |
| Zorin OS | 192.168.20.100 | Domain client |
| Web Server | 192.168.40.10 | Nginx HTTP/HTTPS |
| FreePBX | 192.168.50.10 (planned) | IP telephony |
| DC01 | 192.168.60.10 | AD DS, DNS and DHCP |

## Network Security

- VLAN segmentation.
- Inter-VLAN routing through pfSense.
- Firewall rules and network aliases.
- Selective authorization of network traffic.
- Dedicated DMZ for web hosting.
- Dedicated network connection for Active Directory.
- Restricted access to infrastructure services.

## Implementation Status

Network segmentation is configured. VoIP remains in progress.

This document describes the internal test lab. Upstream company network details and sensitive configurations are intentionally excluded.
