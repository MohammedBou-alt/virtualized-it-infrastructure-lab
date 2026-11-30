# Troubleshooting Case Studies

Historical project observations, sanitized for public documentation. Diagnostic commands and policies are examples where exact outputs are unavailable.

## 1. Connectivity and DNS

| Aspect | Detail |
|---|---|
| Symptoms | Connectivity failed after network changes; ping and DNS lookups failed. |
| Diagnostic methods | Check NIC state, bridges, gateway, routes and resolver settings using ip, ping and nslookup. |
| Root cause / finding | Network connections/parameters required correction; no single cause claimed for all incidents. |
| Solution | Restore the correct connections and DNS settings; verify routing first. |
| Validation | Connectivity and DNS resolution recovered in the documented tests. |
| Lesson | Separate L2, L3 and DNS checks. |

## 2. Incorrect routes and asymmetric routing

| Aspect | Detail |
|---|---|
| Symptoms | Service access failed despite running containers. |
| Diagnostic methods | Compare client and LXC routing tables, source address selection and curl results. |
| Root cause / finding | Return traffic could leave through the upstream NIC instead of the pfSense path. |
| Solution | Add targeted host and return routes via the correct gateway; preserve default route. |
| Validation | Authorized service access recovered. |
| Lesson | Stateful firewalls require symmetric paths. |

## 3. DNS forwarding

| Aspect | Detail |
|---|---|
| Symptoms | Domain clients need AD resolution and external filtering. |
| Diagnostic methods | Inspect Windows DNS options/forwarders and Pi-hole query log. |
| Root cause / finding | A coherent DNS chain was required; direct Pi-hole use risks breaking AD lookup. |
| Solution | Use DC01 for domain clients; forward external queries to Pi-hole without loops. |
| Validation | Internal/external lookup and DC01-sourced queries documented. |
| Lesson | A DNS response alone does not prove filtering. |

## 4. DHCP Relay / UDP 67

| Aspect | Detail |
|---|---|
| Symptoms | Relay could not run correctly during the configuration. |
| Diagnostic methods | Inspect service status and UDP port usage. |
| Root cause / finding | A conflicting dhcpd process used UDP 67. |
| Solution | Resolve conflicting service, configure relay toward DC01 on lab interfaces only. |
| Validation | Zorin reconnect received the reservation and expected options. |
| Lesson | Test the lease end-to-end, not just relay configuration. |

## 5. Docker service accessibility and firewall

| Aspect | Detail |
|---|---|
| Symptoms | Some UIs were inaccessible; others risked access via the upstream NIC. |
| Diagnostic methods | Check published ports, listeners, routes, firewall chains and curl. |
| Root cause / finding | Multi-homed LXC and routing/filtering required explicit handling. |
| Solution | Restrict new upstream connections using local firewall rules; authorize necessary flows and fix return paths. |
| Validation | Authorized service responses were observed; complete isolation not independently audited. |
| Lesson | Docker published ports need their own security review. |

## 6. Persistent routing

| Aspect | Detail |
|---|---|
| Symptoms | Manual routes could disappear after restart. |
| Diagnostic methods | Inspect ip route and systemd service status after reboot. |
| Root cause / finding | Runtime route changes are not persistent by default. |
| Solution | Use idempotent startup scripts and oneshot services; order them with networking/Docker. |
| Validation | Route services and Docker firewall were documented active after reboot. |
| Lesson | Validate startup behavior, not just immediate success. |

## 7. LDAPS certificate validation

| Aspect | Detail |
|---|---|
| Symptoms | Secure AD integration needed working DNS, TCP 636 and trust. |
| Diagnostic methods | Test resolution, port connectivity and certificate verification. |
| Root cause / finding | Trust/connectivity issues were identified during setup. |
| Solution | Trust the appropriate certificate, enable verification and synchronize users. |
| Validation | Certificate trust and synchronization succeeded; audit permissions limited. |
| Lesson | Never bypass certificate validation as a fix. |

## 8. Nginx HTTP/HTTPS

| Aspect | Detail |
|---|---|
| Symptoms | Port 443 was not active. |
| Diagnostic methods | Inspect nginx -t, configuration filenames and listeners. |
| Root cause / finding | An included file had a .co suffix instead of .conf. |
| Solution | Correct the filename; install CA-signed certificate and trust the CA on the client. |
| Validation | HTTPS validated without bypass on November 12. |
| Lesson | Check include patterns as well as TLS settings. |

## 9. Homepage / Beszel outdated addresses

| Aspect | Detail |
|---|---|
| Symptoms | Widgets failed and agent disconnected after upstream address changed. |
| Diagnostic methods | Inspect dashboard/agent logs and configured service URLs. |
| Root cause / finding | Old upstream address remained in service configuration. |
| Solution | Update URLs to 192.168.30.10 and recreate/restart affected components only. |
| Validation | Widgets recovered; agent reconnected and fresh metrics appeared. |
| Lesson | Use stable service addresses, preserve data and avoid publishing tokens. |
