
![CasaOS HomeAutomation AppStore](./banner.png)

# ZimaOS / CasaOS HomeAutomation AppStore

A ZimaOS / CasaOS custom Appstore containing some additional images needed to make your home smart.


## Supporting/Sponsoring this project

You like the project and you want to support me?

[<img src="https://github.md0.eu/uploads/donate-button.svg" height="50">](https://www.paypal.com/donate/?hosted_button_id=3NEVZBDM5KABW)


## 📃 Table of Contents

> ⚠ The information below is updated for **v0.4.4**.

- [Introduction](#-introduction)
- [Installation](#-installation)
- [List of Applications](#-list-of-applications)
- [Frequently Asked Questions / FAQs](#-frequently-asked-questions)
    - [How to Upgrade CasaOS](#-how-to-upgrade-casaos)
- [Contributing](#contributing)


## 🔥 Introduction

The **HomeAutomation AppStore** is a custom appstore built to work for [ZimaOS](https://github.com/IceWhaleTech/ZimaOS) and [CasaOS](https://github.com/IceWhaleTech/CasaOS).

This custom appstore contains some additional configurations of docker images.

> **NOTE: CasaOS is superseded by ZimaOS.** Both are supported by this appstore, but for a new setup use ZimaOS.


### 💎 HomeAutomation Appstore URL

For **ZimaOS** (v2 store format):

```bash
https://cdn.jsdelivr.net/gh/mr-manuel/CasaOS-HomeAutomation-AppStore@gh-pages/store.json
```

For **CasaOS**:

```bash
https://github.com/mr-manuel/CasaOS-HomeAutomation-AppStore/archive/refs/tags/latest.zip
```


## ✅ Installation

### ZimaOS

- Open the `App Store` on your ZimaOS dashboard.

  ![Step 1](./tip-zimaos-1.png)

- Click the gear next to `Community store` in the sidebar, then the `+` button on the right.

  ![Step 2](./tip-zimaos-2.png)

- Paste the appstore link
  ```
  https://cdn.jsdelivr.net/gh/mr-manuel/CasaOS-HomeAutomation-AppStore@gh-pages/store.json
  ```
  and then click `Add` to submit.

  ![Step 3](./tip-zimaos-3.png)

- The apps show up under `HomeAutomation AppStore` in the sidebar. Done!

### CasaOS

> CasaOS is superseded by ZimaOS. The steps below are for existing CasaOS installations.

- Open the `App Store` on your CasaOS dashboard.

  ![Step 1](./tip-casaos-1.jpg)

- Click the apps count button (e.g. `238 APPS`) located on the right just above the apps list, then `Add Source`.

  ![Step 2](./tip-casaos-2.jpg)

- Paste the appstore link
  ```
  https://github.com/mr-manuel/CasaOS-HomeAutomation-AppStore/archive/refs/tags/latest.zip
  ```
  and then click `Add` to submit.

  ![Step 3](./tip-casaos-3.jpg)

- Wait for the installation to finish. Done!

> **NOTE: Custom Appstore is only supported on CasaOS version [0.4.4](https://blog.casaos.io/blog/32.html) and above. How to upgrade? [Click here](#-how-to-upgrade-casaos)**


## 🛠 List of Applications

| # | Application  | Version | Description |
| :---: | :---: | --- | --- |
| 1 | <img src="https://raw.githubusercontent.com/mr-manuel/CasaOS-HomeAutomation-AppStore/latest/Apps/Frigate/icon.png" width="32"/><br>[Frigate NVR](https://frigate.video) | 0.18.4 | A complete and local NVR designed for Home Assistant with AI object detection. Uses OpenCV and Tensorflow to perform realtime object detection locally for IP cameras. |
| 2 | <img src="https://raw.githubusercontent.com/mr-manuel/CasaOS-HomeAutomation-AppStore/latest/Apps/InfluxDB/icon.png" width="32"/><br>[InfluxDB](https://www.influxdata.com/influxdb/) | 2.10.3 | Manage all types of time series data in a single, purpose-built database. |
| 3 | <img src="https://raw.githubusercontent.com/mr-manuel/CasaOS-HomeAutomation-AppStore/latest/Apps/InfluxDB-v1/icon.png" width="32"/><br>[InfluxDB v1](https://www.influxdata.com/influxdb/) | 1.8.10 | Manage all types of time series data in a single, purpose-built database. |
| 4 | <img src="https://raw.githubusercontent.com/mr-manuel/CasaOS-HomeAutomation-AppStore/latest/Apps/InfluxDB-v2/icon.png" width="32"/><br>[InfluxDB v2](https://www.influxdata.com/influxdb/) | 2.7.12 | Manage all types of time series data in a single, purpose-built database. |
| 5 | <img src="https://raw.githubusercontent.com/mr-manuel/CasaOS-HomeAutomation-AppStore/latest/Apps/InfluxDB-v3/icon.png" width="32"/><br>[InfluxDB v3](https://www.influxdata.com/products/influxdb/) | 3.12.3 | InfluxDB 3 Core with the InfluxDB 3 Explorer web interface. Manage all types of time series data in a single, purpose-built database. |
| 6 | <img src="https://raw.githubusercontent.com/mr-manuel/CasaOS-HomeAutomation-AppStore/latest/Apps/Mosquitto/icon.png" width="32"/><br>[Mosquitto](https://mosquitto.org) | 2.1.4 | Eclipse Mosquitto is an open source (EPL/EDL licensed) message broker that implements the MQTT protocol versions 5.0, 3.1.1 and 3.1. Mosquitto is lightweight and is suitable for use on all devices from low power single board computers to full servers. |
| 7 | <img src="https://raw.githubusercontent.com/mr-manuel/CasaOS-HomeAutomation-AppStore/latest/Apps/Portainer-Agent/icon.png" width="32"/><br>[Portainer Agent](https://docs.portainer.io/admin/environments/add/docker/agent) | 2.45.5 | The Portainer Agent container is used by Portainer to communicate with the Portainer Server instance and provide access to the node's resources. |
| 8 | <img src="https://raw.githubusercontent.com/mr-manuel/CasaOS-HomeAutomation-AppStore/latest/Apps/Traefik/icon.png" width="32"/><br>[Traefik](https://traefik.io) | 3.8.2 | Traefik is the leading open-source reverse proxy and load balancer for HTTP and TCP-based applications that is easy, dynamic and full-featured. |
| 9 | <img src="https://raw.githubusercontent.com/mr-manuel/CasaOS-HomeAutomation-AppStore/latest/Apps/Traefik-v1/icon.png" width="32"/><br>[Traefik v1](https://traefik.io) | 1.7.34 | Traefik is the leading open-source reverse proxy and load balancer for HTTP and TCP-based applications that is easy, dynamic and full-featured. |
| 10 | <img src="https://raw.githubusercontent.com/mr-manuel/CasaOS-HomeAutomation-AppStore/latest/Apps/Traefik-v2/icon.png" width="32"/><br>[Traefik v2](https://traefik.io) | 2.11.66 | Traefik is the leading open-source reverse proxy and load balancer for HTTP and TCP-based applications that is easy, dynamic and full-featured. |
| 11 | <img src="https://raw.githubusercontent.com/mr-manuel/CasaOS-HomeAutomation-AppStore/latest/Apps/Traefik-v3/icon.png" width="32"/><br>[Traefik v3](https://traefik.io) | 3.1.7 | Traefik is the leading open-source reverse proxy and load balancer for HTTP and TCP-based applications that is easy, dynamic and full-featured. |
| 12 | <img src="https://raw.githubusercontent.com/mr-manuel/CasaOS-HomeAutomation-AppStore/latest/Apps/MagicMirror/icon.png" width="32"/><br>[MagicMirror²](https://magicmirror.builders) | 2.38.0 | An open source modular smart mirror platform. With a growing list of installable modules, it turns your hallway or bathroom mirror into your personal assistant. |
| 13 | <img src="https://raw.githubusercontent.com/mr-manuel/CasaOS-HomeAutomation-AppStore/latest/Apps/Termix/icon.png" width="32"/><br>[Termix](https://github.com/Termix-SSH/Termix) | 26.12.1 | A self-hosted server management platform with SSH terminal, SFTP, tunnels, RDP/VNC/Telnet, server statistics and Docker management in one web interface. |
| 14 | <img src="https://raw.githubusercontent.com/mr-manuel/CasaOS-HomeAutomation-AppStore/latest/Apps/HermesAgent/icon.png" width="32"/><br>[Hermes Agent](https://github.com/NousResearch/hermes-agent) | 1.0.4 | A self-hosted AI agent by Nous Research with persistent memory, skills, scheduled tasks and messaging gateways. |
| 15 | <img src="https://raw.githubusercontent.com/mr-manuel/CasaOS-HomeAutomation-AppStore/latest/Apps/ClipboardBridge/icon.png" width="32"/><br>[Clipboard Bridge](https://mattboxx.github.io/Clipboard-Bridge/) | 1.0.11 | Share text, photos and files between Windows, Android and Apple Shortcuts, with a browser interface and persistent history. |
| 16 | <img src="https://raw.githubusercontent.com/mr-manuel/CasaOS-HomeAutomation-AppStore/latest/Apps/Zigbee2MQTT/icon.png" width="32"/><br>[Zigbee2MQTT](https://www.zigbee2mqtt.io) | 2.14.4 | Zigbee2MQTT allows you to use your Zigbee devices without the vendor's bridge or gateway. It bridges events and allows you to control your Zigbee devices via MQTT. |
| 17 | <img src="https://raw.githubusercontent.com/mr-manuel/CasaOS-HomeAutomation-AppStore/latest/Apps/KinetiRx/icon.png" width="32"/><br>[KinetiRx](https://kinetirx.nodedr.com) | 1.6.14 | Pharmacy and clinic management: POS, inventory, patients and daily accounts in one app. |
| 18 | <img src="https://raw.githubusercontent.com/mr-manuel/CasaOS-HomeAutomation-AppStore/latest/Apps/Mavri/icon.png" width="32"/><br>[Mavri](https://github.com/Raktim94/mavri) | 2.5.0 | Self-hosted invoicing, quotes and payments with an API and MCP server. |
| 19 | <img src="https://raw.githubusercontent.com/mr-manuel/CasaOS-HomeAutomation-AppStore/latest/Apps/Nodedr-OrderRestro/icon.png" width="32"/><br>[Nodedr OrderRestro](https://orderrestro.nodedr.com/) | 1.45.0 | Offline-first restaurant management: POS, kitchen display, tables and reservations. |
| 20 | <img src="https://raw.githubusercontent.com/mr-manuel/CasaOS-HomeAutomation-AppStore/latest/Apps/NodeDR-POS/icon.png" width="32"/><br>[NodeDR POS](https://www.nodedr.com) | 1.7.0 | Offline-first point of sale and inventory for small retail shops. |
| 21 | <img src="https://raw.githubusercontent.com/mr-manuel/CasaOS-HomeAutomation-AppStore/latest/Apps/Rechvix/icon.png" width="32"/><br>[Rechvix](https://github.com/Raktim94/rechvix) | 0.23.2 | Self-hosted invoicing, CRM, stock and accounts with tax workpapers for India, Spain, the UK and the US. |
| 22 | <img src="https://raw.githubusercontent.com/mr-manuel/CasaOS-HomeAutomation-AppStore/latest/Apps/Submify/icon.png" width="32"/><br>[Submify](https://submify.nodedr.com/) | 0.5.1 | Self-hosted, API-first form-submission and file-upload backend. |
| 23 | <img src="https://raw.githubusercontent.com/mr-manuel/CasaOS-HomeAutomation-AppStore/latest/Apps/Zulivio/icon.png" width="32"/><br>[Zulivio](https://zulivio.nodedr.com/) | 1.12.1 | Open-source CRM and workforce operations: employees, assignments, attendance and reporting. |
| 24 | <img src="https://raw.githubusercontent.com/mr-manuel/CasaOS-HomeAutomation-AppStore/latest/Apps/Dockhand/icon.png" width="32"/><br>[Dockhand](https://dockhand.pro) | 1.0.61 | A modern Docker management UI with Compose stacks, Git deployments and multi-host support through the Hawser agent. |
| 25 | <img src="https://raw.githubusercontent.com/mr-manuel/CasaOS-HomeAutomation-AppStore/latest/Apps/Hawser/icon.png" width="32"/><br>[Hawser](https://github.com/Finsys/hawser) | 0.2.54 | The remote Docker agent for Dockhand: manage this Docker host from your Dockhand server, in Standard or Edge mode. |


## 💡 Frequently Asked Questions

### 👉 How to Upgrade CasaOS

Run the following command:

```bash
curl -fsSL https://get.casaos.io/update | sudo bash
```
