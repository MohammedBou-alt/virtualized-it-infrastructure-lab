# HTTPS and Internal TLS

The Nginx server received a certificate signed by an internal CA. The CA was trusted on Zorin OS, and HTTPS to web.home.arpa was validated on November 12 without bypassing certificate checks.

## Illustrative configuration
```nginx
server {
    listen 80;
    server_name web.home.arpa;
    return 301 https://web.home.arpa$request_uri;
}
server {
    listen 443 ssl;
    server_name web.home.arpa;
    ssl_certificate /etc/nginx/tls/server.crt;
    ssl_certificate_key /etc/nginx/tls/server.key;
    root /var/www/html;
}
```
These paths and redirect behavior are examples, not a verified export. Ensure the certificate SAN matches the hostname, keep private keys restricted, and validate configuration before reload. Distribute only the CA public certificate through a trusted channel.

From a trusted client: `curl -I https://web.home.arpa`. Do not use insecure verification bypasses as evidence of successful TLS.
