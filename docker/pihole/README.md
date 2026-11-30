# Pi-hole

Pi-hole filters external DNS requests forwarded by Windows DNS. The lab exposed TCP/UDP 53 and the administration UI on 192.168.30.10:8080. The November 27 handover records requests arriving from DC01; the forwarding path was tested. A specific blocking test is separate and not claimed.

Illustrative Pi-hole v6 Compose example, not the exact lab stack:
```yaml
services:
  pihole:
    image: pihole/pihole:${PIHOLE_TAG:?set a reviewed v6 version}
    environment:
      FTLCONF_webserver_api_password: ${PIHOLE_PASSWORD:?set locally}
      FTLCONF_dns_listeningMode: ALL
    ports:
      - "192.168.30.10:53:53/tcp"
      - "192.168.30.10:53:53/udp"
      - "192.168.30.10:8080:80"
    volumes:
      - pihole_data:/etc/pihole
    restart: unless-stopped
volumes:
  pihole_data:
```
Restrict DNS to intended clients using firewall rules; configure an approved external resolver rather than creating a DC01 forwarding loop. Never commit the password or query logs. Review port conflicts with existing DNS services before deployment.

## Visual evidence

![DNS dashboard; blocking efficacy not proven.](../../screenshots/docker/pihole-dashboard.png)

*DNS dashboard; blocking efficacy not proven.*
