# Dockhand

Dockhand is a modern Docker management UI with real-time container management, Compose stack orchestration and multi-environment support.

* Start, stop, restart and monitor containers in real time
* Visual editor for Docker Compose stacks
* Deploy stacks from Git repositories with webhooks and auto-sync
* Manage the local Docker host and remote hosts through the [Hawser](../Hawser) agent
* Terminal, logs, container file browser, vulnerability scans and scheduled backups

Authentication is disabled on first start. Open Settings > Authentication right away to create the admin user, because Dockhand has full control over Docker on this host.

The data folder `/DATA/AppData/dockhand` is mounted at the same path inside the container, so stacks with relative bind mounts (e.g. `./config.yml`) work.

Dockhand is free for home labs and personal use. See the [license](https://github.com/Finsys/dockhand#license) for commercial use.

---

**Homepage:** https://dockhand.pro

**Documentation:** https://dockhand.pro/manual

**WebUI Port:** `3000`
