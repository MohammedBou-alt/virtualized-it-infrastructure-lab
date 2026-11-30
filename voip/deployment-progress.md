# VoIP Extension — In Progress

| Item | Status |
|---|---|
| VLAN 40, subnet 192.168.50.0/24, gateway 192.168.50.1 | Configured |
| VM 102, Debian 12 | Prepared |
| PBX address 192.168.50.10 | Target |
| FreePBX 17 installation | Not finalized |
| Asterisk / PJSIP | Planned |
| MicroSIP (Windows), Linphone (Linux/mobile) | Planned |
| Extensions and internal call tests | Pending |

Next steps: complete installation on the existing VM, restrict SIP and media to intended peers, configure two test extensions with strong credentials, register softphones and test two-way audio. Review firewall policy and logs before expanding access. No SIP ports are exposed publicly; no operational telephony or completed calls are claimed.
