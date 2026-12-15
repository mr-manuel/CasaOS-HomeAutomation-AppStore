# Clipboard Bridge

Share text, photos and files across Windows, Android and Apple Shortcuts through your home server. The web interface includes persistent history, grouped uploads and optional isolated accounts. No cloud account is required.

* Windows: choose Client mode and enter `http://YOUR_SERVER_IP:5088/`.
* Android: use the same base address and space/account.
* Apple Shortcuts: POST to `/clipboard`, GET from `/clipboard/latest/raw`, with the same optional credentials on both.

Authentication is disabled by default: with empty settings the shared clipboard is open to everyone who can reach the port. The web password and the API token are separate protections. HTTP is not encrypted, so use it only on a trusted LAN or private VPN and do not expose port `5088` to the internet.

---

**Homepage:** https://mattboxx.github.io/Clipboard-Bridge/

**Documentation:** https://github.com/Mattboxx/Clipboard-Bridge/blob/main/DOCKER.md

**WebUI Port:** `5088`
