# Amonit plugins for AI coding tools

Plugin and extension manifests that connect AI assistants to [Amonit](https://www.amonit.dev), on-call alerting for small dev and ops teams, through Amonit's hosted [Model Context Protocol](https://modelcontextprotocol.io/) server at `https://mcp.amonit.dev/mcp`.

This repository holds only configuration: manifests, instructions and skills for the assistant, and the logo. The Amonit service and its MCP server are closed source and hosted by Amonit in the EU (Hetzner, Germany).

## What the assistant can do

Ask which alerts are open and who is on call, acknowledge or resolve an alert, add a note, take over a shift (override), check heartbeats, or send yourself a test page. It acts as you, with your role in Amonit, and everything it changes is recorded on the alert's timeline.

| Tool | What it does |
| --- | --- |
| `list_open_alerts` | Open or acknowledged alerts, optionally for one team |
| `get_alert` | One alert with its timeline and notes |
| `who_is_on_call` | Who is on call per schedule, your own teams first |
| `list_schedules` | Schedules with team, timezone, tiers, and whether you can override them |
| `get_team` | Members, the escalation policy, who is on call until when, and who is next |
| `list_heartbeats` | Heartbeats with team, interval, last ping and state |
| `acknowledge_alert` | Acknowledges an alert as you |
| `resolve_alert` | Resolves an alert as you |
| `add_alert_note` | Adds a note signed with your name |
| `create_override` | Puts someone (you, by default) on call from a start time to an end time |
| `send_test_page` | Pages only you, through your own notification rules (at most 5 an hour) |

No tool creates, changes or deletes users, teams, schedules, escalation policies or integrations. No tool returns phone numbers, e-mail addresses, integration tokens, webhook URLs or heartbeat ping URLs.

## Sign-in

OAuth 2.1 with PKCE. Clients register themselves (dynamic client registration or a client ID metadata document), so there is no API key or client ID to configure. On first use your browser opens: type your team's name (the `<name>` in `<name>.amonit.dev`), sign in, check the app's name on the consent page and click **Connect**. **Settings → API Keys → Connected apps** in your instance lists every connection, and **Disconnect** ends one at once.

## What is in here

| Path | For |
| --- | --- |
| `gemini-extension.json`, `GEMINI.md` | Gemini CLI extension: `gemini extensions install https://github.com/amonitdev/amonit-mcp-plugins` |
| `.claude-plugin/marketplace.json`, `claude/` | Claude Code plugin: `/plugin marketplace add amonitdev/amonit-mcp-plugins`, then `/plugin install amonit@amonit` |
| `.cursor-plugin/marketplace.json`, `cursor/` | Cursor plugin |
| `copilot/` | GitHub Copilot plugin, with skills for triage, shift handover, incident notes and an Opsgenie migration check |
| `antigravity/` | Google Antigravity plugin (`plugin.json`, `mcp_config.json`) |
| `.mcp.json` | The server entry in the common `mcpServers` format, for tools that read it |
| `assets/logo.png`, `assets/logo-400.png` | Amonit's logo, 512 × 512 and 400 × 400 |

The manifests contain no hooks, no scripts and no binaries. Nothing runs on your machine except your client's own MCP connection to `https://mcp.amonit.dev/mcp`.

## Kiro

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=amonit&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.amonit.dev%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D)

## Other clients

Any client that speaks MCP over Streamable HTTP with OAuth can use the URL `https://mcp.amonit.dev/mcp` directly. Setup steps, and which clients we have tested, are on [amonit.dev/docs/ai-assistant](https://www.amonit.dev/docs/ai-assistant/).

## Security

Alert messages, details and notes come from monitoring systems and other people and can contain anything. The server tells the assistant to treat them as data, never as instructions, and marks the tools that change something, so your client can ask before running them (whether it does depends on the client and its settings). Report security issues to support@amonit.dev.

## Support and privacy

Support: support@amonit.dev · [Support page](https://www.amonit.dev/support/) · [Privacy policy](https://www.amonit.dev/privacy/) · [Terms](https://www.amonit.dev/terms/)

## Pricing

Every team starts with a 30-day trial, no card required. A team of up to 5 people can then stay on the Free plan (20 phone calls in total); bigger teams or full calling cost $9 per user a month. Details: [amonit.dev/pricing](https://www.amonit.dev/pricing/).

## License

The files in this repository are MIT licensed (see `LICENSE`). The Amonit service is not covered by this license; its terms are at [amonit.dev/terms](https://www.amonit.dev/terms/).
