# MagicMirror²

MagicMirror² is an open source modular smart mirror platform. With a growing list of installable modules, it turns your hallway or bathroom mirror into your personal assistant.

This app runs MagicMirror² in server-only mode. Open the web interface in any browser (for example a tablet or a Raspberry Pi in kiosk mode behind a two-way mirror) to display it.

* On first start a default `config.js` is created in `/DATA/AppData/magicmirror/config`. It listens on all interfaces and allows all IP addresses (`ipWhitelist: []`), so only use it on a trusted network.
* Third-party modules go to `/DATA/AppData/magicmirror/modules`.
* Restart the app after changing `config.js`.

---

**Homepage:** https://magicmirror.builders

**Documentation:** https://docs.magicmirror.builders

**Docker image:** https://khassel.gitlab.io/magicmirror/

**WebUI Port:** `8085`
