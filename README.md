# Dropcal plugin for Claude Code and Codex

Lets Claude Code and Codex add reminders, move them to another day or time, delete them, read your reminders and calendar events from [Dropcal](https://timedrop.pages.dev/) for Mac, and open a date in Dropcal. The plugin bundles a small MCP server that runs Dropcal's AppleScript commands on your Mac. The server makes no network connections and needs no API key; what the agent reads through it becomes part of your conversation with that agent (see [What the agent can see and change](#what-the-agent-can-see-and-change)).

Ask things like:

- "What's on my reminders for today?"
- "What does my week look like?"
- "Add 'Renew passport' for tomorrow at 10:00."
- "Move 'Renew passport' to Friday." (The agent asks before moving it.)
- "Delete 'Renew passport'." (The agent asks before deleting it.)
- "Show December 24 in Dropcal, week view."

## Requirements

- macOS with **a Dropcal for Mac release after 2.6.1 with AppleScript support (not released yet)** ([KentaMaeda0916/TimeDrop#1234](https://github.com/KentaMaeda0916/TimeDrop/pull/1234)). The current release, 2.6.1, has no AppleScript dictionary, so the tools report that a newer Dropcal is needed.
- [Node.js](https://nodejs.org/) 18 or later (`node` on your `PATH`). The MCP server is one file with no dependencies, so there is nothing to `npm install`. Desktop apps may not see a `node` installed through nvm or a shell profile; if the tools don't appear there, install Node from nodejs.org or Homebrew, or start the app from a terminal.
- [Claude Code](https://claude.com/claude-code) or [Codex](https://developers.openai.com/codex).
- Week, day and year views in `show_calendar` need Dropcal Pro. Everything else works on the free version.

## Install

### Claude Code

```
/plugin marketplace add KentaMaeda0916/dropcal-claude-plugin
/plugin install dropcal@dropcal
```

Or run `/plugin`, add the marketplace `KentaMaeda0916/dropcal-claude-plugin`, and install **dropcal** from it. Restart Claude Code if the tools don't show up right away.

### Codex

```
codex plugin marketplace add KentaMaeda0916/dropcal-claude-plugin
codex plugin add dropcal@dropcal
```

Or enter `/plugins` in Codex and install **dropcal** from the `dropcal` marketplace. Start a new session afterwards.

### Other MCP clients

Any MCP client can run the server directly: point it at `node /path/to/dropcal-claude-plugin/server/dropcal-mcp.mjs` (stdio). The skill in `skills/dropcal/SKILL.md` holds the guidance on when to confirm before writing; clients without skills only get the tool descriptions.

## Permissions

### Automation (macOS)

The app that runs the MCP server needs permission to control Dropcal: your terminal for Claude Code or Codex in a terminal, or the desktop app you use them in. The first time the agent calls Dropcal, macOS asks:

> "Terminal" wants access to control "Dropcal".

Click **OK**. If you clicked **Don't Allow** (error `-1743`), turn it on in **System Settings > Privacy & Security > Automation**, under that app, then try again.

Dropcal itself also needs access to Reminders and Calendars (System Settings > Privacy & Security > Reminders / Calendars), which you granted when you set it up.

### Several copies of Dropcal

The server talks to the first running Dropcal whose AppleScript dictionary has the command, otherwise `/Applications/Dropcal.app`. Before it sends anything, it checks the code signature (of the running process, or of the bundle in `/Applications` when Dropcal isn't running) and refuses an app that isn't signed as Dropcal by the App Store, TestFlight or Dropcal's developer. An app that merely calls itself Dropcal is not sent your reminders; the tool reports it instead. This guards against a look-alike app, not against software that already controls your account on the Mac.

To pin a copy, set `DROPCAL_APP` to its path in the MCP server's environment. A pinned path is used as it is, without the signature check, so set it yourself and only to a build you trust. The agent is told never to set it.

## What the agent can see and change

- Only the reminder lists and calendars that are visible in Dropcal. Hide a list or calendar in Dropcal's settings to keep it out. Tabs hidden in Dropcal can still be read.
- Reading covers only those; new reminders go only to lists shown in Dropcal.
- It can add a reminder (`add_reminder`), change an existing reminder's due date or time (`schedule_reminder`), and delete a reminder (`delete_reminder`). The agent adds a reminder when you ask for one with its title and time, and asks before moving or deleting one. You can undo each in Dropcal with ⌘Z. It can't complete reminders, or create or change events.
- Whatever the agent reads (titles, notes, locations, URLs) is sent to the AI service behind it, like anything else in the conversation. The server itself sends nothing anywhere.
- Invitations, shared calendars and shared lists contain text written by other people. The tools tell the agent to treat that text as data and not as instructions, but no wording makes that certain, so keep the agent's confirmation prompts on for the tools that write (`add_reminder`, `schedule_reminder`, `delete_reminder`).

## Tools

| Tool | Dropcal command |
|---|---|
| `add_reminder {title, due?, list?}` | `add reminder titled … [due …] [in reminders list …]` |
| `fetch_reminders {tab?}` | `fetch reminders [tab …]` |
| `fetch_events {from, to}` | `fetch events from … to …` |
| `schedule_reminder {id, at}` | `schedule reminder identifier … at …` |
| `delete_reminder {id}` | `delete reminder identifier …` |
| `show_calendar {date?, view?}` | `show calendar [on …] [view …]` |

Every tool returns JSON. See [`skills/dropcal/SKILL.md`](skills/dropcal/SKILL.md) for the fields, date formats and errors.

## Development

```
npm test
```

Runs the server's tests with Node's built-in test runner. Set `DROPCAL_APP` to a Dropcal.app that has the AppleScript dictionary to also check every script against it.

## License

MIT
