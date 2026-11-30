# Beszel

Beszel is used to monitor CPU, RAM, disk and container metrics. The hub uses 192.168.30.10:8090 and the agent was deployed inside the Docker LXC, not directly on the Proxmox host. The agent's documented listening port is 45876.

When an upstream address changed, the agent could not connect to its old hub URL. Updating HUB_URL to the stable service address and recreating only the agent restored connectivity; the November 27 notes record a WebSocket connection and fresh metrics. A stale displayed system address was still pending confirmation.

Keep agent registration material and tokens private. Inspect Compose configuration, agent logs and the hub's fresh metrics before claiming monitoring of a specific physical host.

## Visual evidence

![Historical resource monitoring metrics.](../../screenshots/docker/beszel-monitoring.png)

*Historical resource monitoring metrics.*
