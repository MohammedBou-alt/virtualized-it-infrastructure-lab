# Nginx Web Server in the DMZ

LXC 104 uses Debian 12 and Nginx on VLAN 30 WEB_DMZ, 192.168.40.10. The documented HTTPS hostname is web.home.arpa. A separate AD DNS A record for web-server.ad.home.arpa was also documented; do not assume both names are covered by the same certificate.

The lab configured HTTP and HTTPS, with selective access across pfSense. A configuration file mistakenly ending in .co instead of .conf prevented the HTTPS listener from loading. Fixing the filename and validating the certificate restored HTTPS.

Diagnostic commands:
```sh
nginx -t
ss -lntp
systemctl status nginx
```
See [TLS](https-tls.md). No production application or public exposure is claimed.

## Visual evidence

![Lab landing page; this capture alone does not validate HTTPS.](../screenshots/web-server/nginx-web-server.png)

*Lab landing page; this capture alone does not validate HTTPS.*
