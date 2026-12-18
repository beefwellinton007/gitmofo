# AI Mission Control

A local dashboard for monitoring AI coding agents. It answers five questions within seconds of opening it: what is running, what needs you, what failed or may be stuck, how much usage and cost is accumulating, and what completed (with the evidence behind it).

It runs on your Mac, listens on `127.0.0.1` only, reads Claude Code's own files without changing them, and never collects prompt text, responses, tool arguments, source code or secrets.

## What it monitors today

| Source | What it gives you | Status |
|---|---|---|
| Claude Code transcripts (`~/.claude/projects`) | Every API request's tokens by type, model, speed and region; sessions, subagents and workflow agents; tool names; API errors | Working, reconciled with ccusage to 0.000% on your data |
| Claude Code hooks (16 lifecycle events) | Waiting for permission or input, turn finished or failed, tool failures with exit code, subagents, tasks, session start and end | Installed in `~/.claude/settings.json` (backup kept) |
| Claude Code live registry (`~/.claude/sessions`, `~/.claude/tasks`) | Which Claude Code processes are running, busy or idle, and their task lists | Working; undocumented format, labelled as such |
| `amc run -- <command>` | Local build and test results from exit codes, with JUnit totals | Working |
| Git in session folders | Recent commits, linked to sessions (labelled inferred unless the message names the session) | Working |
| ccusage 20.1.2 | Independent daily totals for reconciliation; never added to totals | Working |
| GitHub Actions (through your `gh` login) | CI run results, failed step, attempt, link | Ready; no repository configured (yours have no workflow runs yet) |
| Claude Code OpenTelemetry | API errors with HTTP status and attempt, plan label | Optional; receiver built and tested with recorded payloads, not switched on |
| Codex | Nothing | Not implemented; shown as "not supported yet" |

Billed charges, subscription limits and reset times have no verified source, so they are shown as unavailable rather than estimated.

## On the home page

| Part | What it shows |
|---|---|
| Status strip | Active agents, sessions waiting for you, failed builds, cost today, spending now (last 15 minutes as an hourly rate, against your typical hour), data freshness |
| Since you last looked | After 10 minutes or more away: sessions started and finished, builds, new alerts, commits and spend since then, with links |
| Your projects | One card per project with agent work in the last 7 days: what is running or waiting, latest build, open alerts, spend in the range and a 7-day trend. ★ pins a project to the front. Clicking a card focuses the whole dashboard on that project |
| Needs attention | Alerts by severity, each with evidence and the next step. Two rules are new: the same tool failing several times in a row (a session going in circles) and a running session whose latest turn costs more than $1 |
| Today | One lane per session across the day, with builds, permission prompts and tool failures marked |
| Live work | Every session in the range, with what its latest turn cost, the context it re-read, effort level, and a Resume button that copies `cd '<folder>' && claude --resume <id>` |

The Usage page adds a model and effort comparison: what each model and effort level cost, what the same requests would cost at Sonnet 5.5 and Haiku 5.5 list prices, and short sessions that ran on a pricier model. It is a price comparison only; a cheaper model may need more or fewer tokens and may not do the work as well.

Changes appear within about a second: the collector watches the hook spool, transcripts and session registry, and polls every 5 seconds as well. The tab title and icon show how many alerts are open, and **Notify me** turns on browser notifications for new high-severity alerts and permission prompts while the tab is in the background.

### Keyboard

| Keys | Action |
|---|---|
| ⌘K or / | Search projects (name or folder), sessions (title, folder, branch, id, last action), builds and alerts |
| j / k, Enter | Move through Needs attention, open the selected session |
| a / s / r | Acknowledge, snooze 1 hour, resolve the selected alert |
| g then h, u, b, t | Home, Usage, Builds, Tasks |
| ? | List these shortcuts |

## Quick start

Requires Node.js 22.13 or later (your Mac has 26.8.1).

```bash
cd ~/Documents/Claude/Projects/ai-mission-control
npm install
npm run build
node packages/collector/dist/cli/main.js scan      # one pass; prints what each source did
node packages/collector/dist/cli/main.js serve     # dashboard at http://127.0.0.1:47800
```

To use the short name `amc` everywhere, add this to `~/.zshrc`:

```bash
alias amc="node ~/Documents/Claude/Projects/ai-mission-control/packages/collector/dist/cli/main.js"
```

To start the dashboard automatically at login, see `deploy/launchd/README.md`.

### Synthetic demo

`amc demo` serves made-up data on port 47801 through the real pipeline, with a yellow "SYNTHETIC DEMO DATA" banner on every page. Nothing in it describes real work.

## Commands

| Command | What it does |
|---|---|
| `amc serve` | Collector and dashboard on `127.0.0.1:47800` |
| `amc scan` | One collection pass. Every source states its work count, and at zero says whether there was nothing to do, a guard refused, or it found nothing |
| `amc run [--name N] [--junit FILE] -- <command>` | Runs a build or test command unchanged and records its result. Inside a hooked Claude Code session the result is linked to that session explicitly |
| `amc hooks install [--dry-run]` | Shows and applies the settings.json change, with a timestamped backup |
| `amc hooks uninstall` / `amc hooks status` | Removes only these hooks / lists installed events |
| `amc reconcile` | Runs ccusage now and prints the day-by-day comparison |
| `amc doctor` | Tests every connection |
| `amc telemetry env` | Prints the OpenTelemetry variables for this collector |
| `amc export --out FILE` | Writes everything stored as JSON |
| `amc delete --before YYYY-MM-DD` / `--all` | Deletes stored data. Source files are never touched |
| `amc rescan` | Forgets read positions so every source is read again. Totals do not inflate |

## Configuration

All settings have documented defaults in `packages/contract/src/settings.ts`. Override any of them in `~/.ai-mission-control/config.json`, for example:

```json
{
  "budgets": { "dailyUsd": 100, "monthlyUsd": 1500 },
  "subscription": { "planLabel": "Team", "monthlyFeeUsd": null },
  "currency": { "showCad": true, "usdToCadRate": 1.40, "rateDate": "2026-11-25", "rateSource": "Bank of Canada" },
  "github": { "repositories": ["beefwellinton007/trades-learning-app"] },
  "capture": { "taskSubjects": false },
  "alerts": { "costPerTurnUsd": 1, "repeatedFailureCount": 4, "repeatedFailureWindowMinutes": 10 },
  "scan": { "watchFiles": true }
}
```

`alerts.costPerTurnUsd: null` turns the large-context notice off.

Restart `amc serve` after editing. The rate above is an example only; CAD is shown only when you supply a rate, its date and its source.

## Undo everything

```bash
amc hooks uninstall                       # removes only these hooks; other settings and hooks stay
# or restore the backup written at install time:
cp ~/.claude/settings.json.amc-backup-<timestamp> ~/.claude/settings.json
pkill -f "collector/dist/cli/main.js serve"
rm -rf ~/.ai-mission-control              # this application's database, spool and logs only
```

## Documentation

- `docs/ARCHITECTURE.md`: layers, data flow, status rules, alert rules, security.
- `docs/CAPABILITIES.md`: capability matrix and the versions, commits and licences inspected.
- `docs/DATA_DICTIONARY.md`: every table and every external field used, with what it means.
- `docs/RECONCILIATION.md`: canonical source per metric and the rules that prevent double counting.
- `docs/VERIFICATION.md`: tests, the real-data demonstration, and what is not verified.
- `docs/LIMITATIONS.md`: known limits and prioritized next steps.
- `docs/adr/`: architecture decision records.
- `NOTICE.md`: attribution.
