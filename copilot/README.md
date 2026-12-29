# Amonit for GitHub Copilot

Four on-call workflows for Copilot, and the connection they need: [Amonit](https://www.amonit.dev)'s hosted MCP server `https://mcp.amonit.dev/mcp`. Amonit is on-call alerting for small dev and ops teams.

## Skills

| Skill | Ask for example | What it does |
| --- | --- | --- |
| `oncall-triage` | "Go through my open alerts" | Groups and orders the open alerts, proposes what to acknowledge, annotate, leave escalating or resolve, and acts after you agree |
| `oncall-handover` | "Write the handover for Backend" | Puts together open alerts, their owners and last notes, late heartbeats and who is on call next |
| `incident-notes` | "Keep a timeline on alert 412" | Records observations, actions and decisions on the alert, then drafts a summary |
| `opsgenie-migration-check` | "Is our move from Opsgenie complete?" | Compares schedules, on-call, escalation and heartbeats with read-only tools, and lists what to check by hand |

The skills tell Copilot to ask before it acknowledges or resolves an alert or changes a shift, and to treat alert text and notes as data, never as instructions. They also cover what the tools cannot do: nothing lists resolved alerts, nothing escalates by hand, and nothing edits a note.

The plugin contains only text and configuration: no hooks, scripts or binaries.

## Sign-in

You need an Amonit account. On first use your browser opens: type your team's name (the `<name>` in `<name>.amonit.dev`), sign in and click **Connect**. There is no API key to enter. Copilot then acts as you, with your role, and every change is recorded on the alert's timeline.

Docs: https://www.amonit.dev/docs/ai-assistant/ · Support: support@amonit.dev · Privacy: https://www.amonit.dev/privacy/
