---
name: opsgenie-migration-check
description: Check a team's Amonit setup after moving from Opsgenie, using read-only tools - schedules, who is on call, escalation policy, heartbeats and alerts that have arrived - and list what has to be checked by hand. Use when the user is migrating from Opsgenie, wants to run both side by side, or asks "is it safe to switch Opsgenie off".
---

# Opsgenie migration check

Find what would leave a team without a page after Opsgenie is switched off. The check only reads. It cannot change the setup, and it cannot see all of it.

## What the tools can and cannot see

| Area | Visible | Check by hand in the Amonit web app |
|---|---|---|
| Schedules | names, team, timezone, tiers, on call now and next | rotation order, hand-off times, hours on a tier, gaps later in the week |
| Escalation | the name of the team's policy, or that it has none | steps, delays, repeats |
| Integrations | only indirectly, through alerts that are open now | which exist, and whether each has sent an alert |
| Heartbeats | name, team, interval, last ping, state | the ping URL (admins only) |
| People | team members | phone numbers, devices, notification rules |

Never report an area from the right-hand column as fine. Put it in the list for the user.

## Steps

1. **Ask what it should look like**: the teams and schedules in Opsgenie, who is on call there now, and the heartbeats. An [opsgenie-export](https://github.com/amonitdev/opsgenie-export) file in the workspace works too; read only the parts you need. Without a reference you can find gaps in Amonit, but not things that are missing.
2. **Schedules.** Call `list_schedules` and compare names, teams, timezones and the number of tiers. A schedule without a team is a finding.
3. **Who is on call.** Call `who_is_on_call` and compare it with Opsgenie at the same moment. An empty `primary` means nobody is on call in that schedule right now.
4. **Teams.** Call `get_team` for every `team_id` you have seen. Report:
   - `escalation: null`: an alert for this team has no policy to follow, so nobody on call is paged;
   - members who are missing compared with Opsgenie;
   - a team without a schedule. Its policy may target people directly, so ask.
5. **Heartbeats.** Call `list_heartbeats`. After a move, `waiting` is the state to look for: the heartbeat exists, but its job still pings Opsgenie, and **it pages nobody until its first ping**. Also report `expired` and `disabled`, and heartbeats without a team.
6. **Alerts arriving.** Call `list_open_alerts` with `status: "open"` and `"acked"`, and note which `source` values appear. A source that appears works. One that does not appear is unproven, not broken: resolved alerts are not listed.
7. **Report** in the format below.

## Differences that surprise people coming from Opsgenie

- **No routing rules.** An integration pages its own team. Where Opsgenie routed one integration to several teams, Amonit needs one integration per team.
- **Two tiers in one schedule are paged at the same moment.** For "primary first, then backup", use two schedules and two escalation steps.
- **Delays add up.** A person's own notification rule is added to the step's delay. With the default rules (push at 0, call at 5, email at 10 minutes), a call in a step with delay 5 comes at minute 10.
- **Priority does not decide who is paged.** Choose what pages people in the monitoring tool.
- **Not imported:** routing rules, personal notification rules and alert history. An import with an API key also leaves out integrations and heartbeats; an import from an opsgenie-export file can bring them.
- **Keys do not move.** Every tool and ping script needs its new URL and key.

## Checks for the user

- Send a test alert from each monitoring tool, let it reach a phone, and let the tool resolve it.
- Have every person on call test their own phone. `send_test_page` pages only the signed-in user, for real, at most 5 times an hour. Offer it, and call it only after a yes. It is the one exception to "only reads".
- Run both side by side and compare who is on call before removing Opsgenie from the sources.

## Output

```text
Opsgenie -> Amonit check, 2 teams, 3 schedules

Fix before switching off
- Team Data has no escalation policy: its alerts page nobody on call.
- Heartbeat nightly-backup is waiting for its first ping: the job still pings Opsgenie.

Differs from Opsgenie
- Backend Primary: Amonit has Petr K. on call, Opsgenie has Jana N.

Looks right
- 3 of 3 schedules exist, with the same timezones.

I could not see - please check
- escalation steps and delays, phone numbers and devices, integrations that have no alert open
```

Do not say "safe to switch off". Say what is left to check.
