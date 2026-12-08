# Dropcal plugin for Claude Code

Lets Claude Code add reminders, move them to another day or time, delete them, read your reminders and calendar events from [Dropcal](https://timedrop.pages.dev/) for Mac, and open a date in Dropcal. It runs Dropcal's AppleScript commands with `osascript`; no server or API key is involved.

Ask things like:

- "What's on my reminders for today?"
- "What does my week look like?"
- "Add 'Renew passport' for tomorrow at 10:00."
- "Move 'Renew passport' to Friday." (Claude asks before moving it.)
- "Delete 'Renew passport'." (Claude asks before deleting it.)
- "Show December 24 in Dropcal, week view."

## Requirements

- macOS with **a Dropcal for Mac release after 2.6.1 with AppleScript support (not released yet)** ([KentaMaeda0916/TimeDrop#1234](https://github.com/KentaMaeda0916/TimeDrop/pull/1234)). The current release, 2.6.1, has no AppleScript dictionary, so the skill tells you it needs a newer Dropcal and stops.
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

- Only the reminder lists and calendars that are visible in Dropcal. Hide a list or calendar in Dropcal's settings to keep it out. Tabs hidden in Dropcal can still be read.
- Reading covers only those; new reminders go only to lists shown in Dropcal.
- It can add a reminder (`add reminder`), change an existing reminder's due date or time (`schedule reminder`), and delete a reminder (`delete reminder`). Claude adds a reminder when you ask for one with its title and time, and asks before moving or deleting one. You can undo each in Dropcal with ⌘Z. It can't complete reminders, or create or change events.

## Commands

| Command | Example |
|---|---|
| `add reminder titled … [due …] [in reminders list …]` | `tell application "Dropcal" to add reminder titled "Renew passport" due "2026-12-10T10:00"` |
| `fetch reminders [tab …]` | `tell application "Dropcal" to fetch reminders tab "today"` |
| `fetch events from … to …` | `tell application "Dropcal" to fetch events from "2026-12-07" to "2026-12-13"` |
| `schedule reminder identifier … at …` | `tell application "Dropcal" to schedule reminder identifier "<id>" at "2026-12-08T15:30"` |
| `delete reminder identifier …` | `tell application "Dropcal" to delete reminder identifier "<id>"` |
| `show calendar [on …] [view …]` | `tell application "Dropcal" to show calendar on "2026-12-24" view "week"` |

Every command returns JSON. See [`skills/dropcal/SKILL.md`](skills/dropcal/SKILL.md) for the fields, date formats and error numbers.

## License

MIT
