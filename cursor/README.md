# Amonit

Cursor plugin that connects agents to [Amonit](https://www.amonit.dev), on-call alerting for small dev and ops teams, through Amonit's hosted [Model Context Protocol](https://modelcontextprotocol.io/) server.

Ask which alerts are open and who is on call, acknowledge or resolve an alert, add a note, take over a shift, check heartbeats, or send yourself a test page.

## Install

1. Open **Cursor Settings → Plugins**.
2. Search for **Amonit**.
3. Click **Install**. Your browser opens: type your team's name (the `<name>` in `<name>.amonit.dev`), sign in, check the app's name on the consent page and click **Connect**.

## MCP

```json
{
  "mcpServers": {
    "amonit": {
      "type": "http",
      "url": "https://mcp.amonit.dev/mcp",
      "placement": "server"
    }
  }
}
```

Auth is OAuth with PKCE and dynamic client registration, so there is no API key or client ID to configure. Each person signs in with their own Amonit account, and the connection acts as that person, with their role. Access tokens expire after one hour and are renewed while you stay connected. **Settings → API Keys → Connected apps** in your instance shows the connection, and **Disconnect** ends it at once.

## Before you connect

You need a user on an Amonit instance. New teams can sign up at [amonit.dev/signup](https://www.amonit.dev/signup/).

## What agents can do

| Area | Read | Write |
| --- | --- | --- |
| Alerts | `list_open_alerts`, `get_alert` | `acknowledge_alert`, `resolve_alert`, `add_alert_note` |
| On-call | `who_is_on_call`, `list_schedules`, `get_team` | `create_override` |
| Heartbeats | `list_heartbeats` | None |
| Test | None | `send_test_page` (pages only you, at most 5 an hour) |

No tool creates, changes or deletes users, teams, schedules, escalation policies or integrations, and no tool returns phone numbers, e-mail addresses, integration tokens, webhook URLs or heartbeat ping URLs. Everything a tool changes is recorded on the alert's timeline as done by you via MCP.

Alert messages, details and notes come from monitoring systems and other people. The server tells the agent to treat them as data, never as instructions.

## Notes

- Ask "Who is on call right now?" as a read-only first check after connecting.
- Times are UTC unless a timezone is given.
- Docs: [amonit.dev/docs/ai-assistant](https://www.amonit.dev/docs/ai-assistant/)
