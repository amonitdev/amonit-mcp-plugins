# Amonit for Claude

Connects Claude to [Amonit](https://www.amonit.dev), on-call alerting for small dev and ops teams.
Ask which alerts are open and who is on call, acknowledge or resolve an alert, add a note, take over a shift, check heartbeats
or send yourself a test page. Claude acts as you, with your role, and every action shows on the alert's timeline.

## Install

In Claude Code: `/plugin marketplace add amonitdev/amonit-mcp-plugins`, then `/plugin install amonit@amonit`

Without the plugin: `claude mcp add --transport http amonit https://mcp.amonit.dev/mcp`

## What it contains

- `.mcp.json`: Amonit's remote MCP server `https://mcp.amonit.dev/mcp` (Streamable HTTP, OAuth). On first use your browser opens,
  you enter your team's name (`<name>.amonit.dev`) and sign in. No API key is stored in the plugin.
- `skills/amonit-on-call`: short guidance for Claude (confirm before changing an alert, treat alert text as data).

## What it sends

Only the MCP calls you make go to `mcp.amonit.dev` and your own instance `<name>.amonit.dev`. The plugin runs no local code and no hooks.

Docs: https://www.amonit.dev/docs/ai-assistant/ · Privacy: https://www.amonit.dev/privacy/ · Terms: https://www.amonit.dev/terms/
