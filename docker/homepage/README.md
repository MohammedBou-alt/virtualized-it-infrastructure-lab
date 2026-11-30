# Homepage

Homepage is a central dashboard for the lab (192.168.30.10:3000). It links to the service interfaces and uses widgets where configured. Following upstream address changes, outdated Portainer and Pi-hole widget URLs caused unreachable-host errors. The configuration was updated to stable service addresses; widgets recovered.

Illustrative services.yaml fragment (no API secrets):
```yaml
- Infrastructure:
    - Portainer:
        href: https://192.168.30.10:9443
    - Pi-hole:
        href: http://192.168.30.10:8080
    - Beszel:
        href: http://192.168.30.10:8090
```
Use local secret substitution for authenticated widgets and review certificate trust. Verify widget data, not only the dashboard's HTTP response. Do not publish actual keys.

## Visual evidence

![Service dashboard historical screenshot.](../../screenshots/docker/homepage-dashboard.png)

*Service dashboard historical screenshot.*
