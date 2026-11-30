# Portainer

Portainer provides container, stack, image and network administration. The lab accessed its HTTPS UI at 192.168.30.10:9443. Persistent Portainer data must be backed up before maintenance. The dashboard integration later recovered after updating an outdated service URL.

Illustrative Compose example (not the deployed stack; choose and set a reviewed image tag locally):
```yaml
services:
  portainer:
    image: portainer/portainer-ce:${PORTAINER_TAG:?set a reviewed version}
    ports:
      - "192.168.30.10:9443:9443"
    volumes:
      - portainer_data:/data
      - /var/run/docker.sock:/var/run/docker.sock
    restart: unless-stopped
volumes:
  portainer_data:
```
Docker socket access is highly privileged. Only deploy on a trusted host, restrict the UI, and use valid authentication and certificate trust. Verify local HTTPS response and container state.

## Visual evidence

![Historical environment and container counts.](../../screenshots/docker/portainer-environments.png)

*Historical environment and container counts.*
