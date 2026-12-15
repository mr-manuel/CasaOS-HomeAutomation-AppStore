# Hermes Agent

Hermes Agent is a self-hosted AI agent by Nous Research with persistent memory, skills, scheduled tasks and messaging gateways (Telegram, Discord, Slack, WhatsApp and more). It works with many LLM providers, including local models.

This app runs the Hermes gateway and serves the Hermes Webapp (Hermes Desktop in the browser) on port `9120`.

## First start

A small helper container prepares `/DATA/AppData/hermes-agent/data` on first start:

* It creates `config.yaml` from the upstream example and enables the Webapp on `0.0.0.0:9120`.
* It adds a username/password sign-in to `.env`: the user is `admin` and the password is the value of `HERMES_DASHBOARD_BASIC_AUTH_PASSWORD`.

It never overwrites existing settings.

Before the agent can answer, add an LLM provider: put its API key in `.env`, or run `hermes setup` in the app's terminal, then restart the app.

## Security

The agent can run commands and holds your API keys. Use it only on a trusted LAN or VPN and do not expose port `9120` to the internet. For access from outside, put it behind an HTTPS reverse proxy and set `webapp.public_url` and `dashboard.trusted_proxies` in `config.yaml` (see the documentation).

---

**Homepage:** https://github.com/NousResearch/hermes-agent

**Documentation:** https://hermesagent.com/docs/user-guide/docker

**WebUI Port:** `9120`
