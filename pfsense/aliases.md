# IP and Port Aliases

Aliases group hosts and ports so that rules can be reviewed and maintained consistently. The lab used IP and port aliases; exact production-like names and rule exports are intentionally not reproduced.

Illustrative names, not a live configuration:

| Example alias | Type | Example value |
|---|---|---|
| LAB_DC01 | Host | 192.168.60.10 |
| LAB_DOCKER | Host | 192.168.30.10 |
| LAB_WEB | Host | 192.168.40.10 |
| DNS_PORT | Port | 53 |
| LDAPS_PORT | Port | 636 |
| WEB_PORTS | Ports | 80, 443 |

Use Firewall > Aliases, then reference the relevant alias in a narrow rule. A port alias does not set the protocol; select TCP/UDP as needed. Review rule order and test both permitted and denied requests. Avoid putting private tokens or real employee details in alias descriptions.
