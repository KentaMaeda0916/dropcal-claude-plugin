# Dropcal plugin for Claude Code

Lets Claude Code read your reminders and calendar events from [Dropcal](https://timedrop.pages.dev/) for Mac, put a reminder on a day or time, and open a date in Dropcal. It runs Dropcal's AppleScript commands with `osascript`; no server or API key is involved.

Ask things like:

- "What's on my reminders for today?"
- "What does my week look like?"
- "Put 'Renew passport' on Friday at 10:00." (Claude asks before changing anything.)
- "Show December 24 in Dropcal, week view."

## Requirements

- macOS with **Dropcal for Mac that includes AppleScript support** — the first release after 2.6.1 ([KentaMaeda0916/TimeDrop#1234](https://github.com/KentaMaeda0916/TimeDrop/pull/1234)) or later. Older versions don't have the commands, and `osascript` reports that Dropcal doesn't understand them.
- [Claude Code](https://claude.com/claude-code).
- Week, day and year views in `show calendar` need Dropcal Pro. Everything else works on the free version.

## Install

In Claude Code:

```
/plugin marketplace add KentaMaeda0916/dropcal-claude-plugin
/plugin install dropcal@dropcal
```

Or run `/plugin`, add the marketplace `KentaMaeda0916/dropcal-claude-plugin`, and install **dropcal** from it. Restart Claude Code if the skill doesn't show up right away.

## Permissions

### Automation (macOS)

The app that runs `osascript` — your terminal, or the Claude desktop app — needs permission to control Dropcal. The first time Claude calls Dropcal, macOS asks:

> "Terminal" wants access to control "Dropcal".

Click **OK**. If you clicked **Don't Allow** (error `-1743`), turn it on in **System Settings > Privacy & Security > Automation**, under your terminal app, then try again.

Dropcal itself also needs access to Reminders and Calendars (System Settings > Privacy & Security > Reminders / Calendars), which you granted when you set it up.

### Claude Code sandbox

Apple events don't get through Claude Code's sandbox: `osascript` inside it fails with error `-10004`. The skill tells Claude to run `osascript` outside the sandbox, so Claude Code will ask you to approve those commands. Allow them, or add a permission rule for `Bash(osascript:*)`.

## What Claude can see and change

- Only the reminder lists, tabs and calendars that are visible in Dropcal. Hide a list or calendar in Dropcal's settings to keep it out.
- The only change it can make is setting a reminder's due date or time (`schedule reminder`). Claude confirms with you first, and you can undo it in Dropcal with ⌘Z. It can't create, complete, or delete reminders or events.

## Commands

| Command | Example |
|---|---|
| `fetch reminders [tab …]` | `tell application "Dropcal" to fetch reminders tab "today"` |
| `fetch events from … to …` | `tell application "Dropcal" to fetch events from "2026-12-07" to "2026-12-13"` |
| `schedule reminder identifier … at …` | `tell application "Dropcal" to schedule reminder identifier "<id>" at "2026-12-08T15:30"` |
| `show calendar [on …] [view …]` | `tell application "Dropcal" to show calendar on "2026-12-24" view "week"` |

Every command returns JSON. See [`skills/dropcal/SKILL.md`](skills/dropcal/SKILL.md) for the fields, date formats and error numbers.

## License

MIT
