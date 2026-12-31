# Pi-hole Setup and Testing

Ad and tracker blocking for my own devices with **Pi-hole**, running in a Docker container on my [second node](../second-node/).

**Status:** In progress. Pi-hole is running on the second node and passes its blocking tests. Pointing my devices at it is next.

## Design decisions

| Area | Decision | Why |
|---|---|---|
| Who it covers | Only my own devices, through Tailscale | A mistake or outage while I'm learning doesn't break the internet for everyone in the house |
| Where it runs | The second node, not the Minecraft server | DNS keeps working when the game server crashes or restarts |
| Container network | Host networking | The host's firewall rules apply directly to Pi-hole |
| Firewall | A `tailscale` zone allowing only SSH, DNS and HTTP | Pi-hole is reachable over Tailscale but not opened to the home network |
| Version | Pinned image version | It only changes when I choose to update it |
| Password | Set interactively inside the container | It never ends up in a file or this repo |

The Compose file is [docker-compose.yml](docker-compose.yml).

## Steps

| Step | Status |
|---|---|
| Run Pi-hole on the second node | Done |
| Test that normal sites resolve and ad domains are blocked | Done |
| Set it as the DNS server for my Tailscale network | Next |
| Retire the old Pi-hole on the first server | Planned |
