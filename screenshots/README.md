# Lab screenshot evidence

These authentic November 2026 PNGs were cropped or opaque-redacted and re-encoded as RGB PNGs containing only IHDR, IDAT and IEND chunks. Browser chrome, remote access URLs, account identifiers and MAC addresses were removed where present. Private lab addressing already documented in the repository was retained. Metrics are historical.

| Evidence | File |
|---|---|
| proxmox node overview | [proxmox-node-overview.png](proxmox/proxmox-node-overview.png) |
| pfsense interface assignments | [pfsense-interface-assignments.png](pfsense/pfsense-interface-assignments.png) |
| homepage dashboard | [homepage-dashboard.png](docker/homepage-dashboard.png) |
| beszel monitoring | [beszel-monitoring.png](docker/beszel-monitoring.png) |
| linux domain login | [linux-domain-login.png](active-directory/linux-domain-login.png) |
| nginx web server | [nginx-web-server.png](web-server/nginx-web-server.png) |
| proxmox ad sync | [proxmox-ad-sync.png](active-directory/proxmox-ad-sync.png) |
| proxmox ad inventory | [proxmox-ad-inventory.png](proxmox/proxmox-ad-inventory.png) |
| pfsense firewall rules | [pfsense-firewall-rules.png](pfsense/pfsense-firewall-rules.png) |
| pfsense dhcp relay | [pfsense-dhcp-relay.png](pfsense/pfsense-dhcp-relay.png) |
| pihole dashboard | [pihole-dashboard.png](docker/pihole-dashboard.png) |
| portainer environments | [portainer-environments.png](docker/portainer-environments.png) |

The older Proxmox AD inventory predates replacement of the Ubuntu VM with Debian/FreePBX; it is not the final inventory. The sync-options screenshot shows a configuration dialog, not successful synchronization. The Pi-hole screenshot does not prove blocking efficacy.

Three images are withheld pending further processing: the second Linux domain validation PNG (redacted blob failed verification) and two Windows Server JPEGs (DHCP reservation and DHCP/DNS validation; pixel and EXIF/GPS removal pending). Intended paths: `active-directory/linux-domain-validation.png`, `validation/windows-dhcp-reservation.jpg`, `validation/windows-dhcp-dns-validation.jpg`. See [validation notes](../troubleshooting/validation-tests.md).

Original captures remain in earlier Git history. Deleting files in a new commit does not sanitize history. Obtain publication authorization and inspect pixels and metadata before sharing.
