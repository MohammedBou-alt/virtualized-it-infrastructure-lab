# Firewall Policy and Segmentation

The lab uses stateful pfSense filtering, ordered rules and aliases to authorize required traffic between segments. This is a summary of the design, not a verified export of the complete rule set.

| Flow | Intended policy |
|---|---|
| Domain clients to DC01 | Permit required AD, DNS and authentication traffic, scoped to intended hosts |
| Proxmox to DC01 | Permit LDAPS TCP 636 and necessary DNS |
| DC01 to Pi-hole | Permit DNS TCP/UDP 53 |
| Clients to Nginx DMZ | Permit approved HTTP/HTTPS traffic |
| Authorized management to services | Permit only approved sources and service ports |
| Unnecessary cross-segment access | Deny by default unless explicitly required |
| WAN DHCP relay | Not enabled |

Apply rules on the ingress interface and consider established state, DNS, NAT and return routes. Do not use broad allow-all rules as a fix. AD has additional protocol requirements, including Kerberos and potentially RPC; the table is not an exhaustive port list. Never expose DNS recursion or management UIs publicly.

The Docker LXC has a separate local firewall because it also touches the upstream network; pfSense alone cannot guarantee isolation. Audit IPv4 and IPv6, startup behavior, default policies and denied flows before claiming complete isolation.

See [aliases](aliases.md), [Docker security](../docker/security.md).

## Visual evidence

![Partial historical CLIENTS rule view; not a full policy export.](../screenshots/pfsense/pfsense-firewall-rules.png)

*Partial historical CLIENTS rule view; not a full policy export.*
