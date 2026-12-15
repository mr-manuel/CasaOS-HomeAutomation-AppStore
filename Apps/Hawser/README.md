# Hawser

Hawser is the remote Docker agent for [Dockhand](../Dockhand). Install it on every Docker host you want to manage from your Dockhand server.

## Standard mode (default)

Dockhand connects to the agent on port `2376`. Use it on a LAN or homelab.

1. Install Hawser and leave `TOKEN` empty. A random token is generated on first start in `/DATA/AppData/hawser/config/token`.
2. In Dockhand, go to Settings > Environments and add an environment with the connection type "Hawser Standard", this host's address, port `2376` and that token.

## Edge mode

The agent connects out to Dockhand over a WebSocket. Use it behind NAT, with a dynamic IP or on a VPS. Dockhand must be reachable from this host.

1. In Dockhand, go to Settings > Environments, add an environment with the connection type "Hawser Edge" and click Generate Token (it is shown only once).
2. In this app's settings, set `TOKEN` to that token and `DOCKHAND_SERVER_URL` to `wss://your-dockhand/api/hawser/connect`.

## Notes

* The agent has full control over Docker on this host. Only expose port `2376` on a trusted network.
* The stacks folder `/DATA/AppData/hawser/stacks` is mounted at the same path inside the container, so stacks with relative bind mounts (e.g. `./config.yml`) work.

---

**Homepage:** https://github.com/Finsys/hawser

**Documentation:** https://dockhand.pro/manual

**Agent Port:** `2376`
