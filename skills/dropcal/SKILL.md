---
name: dropcal
description: Read the user's reminders and calendar events from Dropcal for Mac, schedule a reminder on a date or time, or show a date in Dropcal, by running Dropcal's AppleScript commands with osascript. Use when the user asks about their reminders, to-dos, schedule, agenda or free time, asks to put a reminder on a day or time, or asks to open a date in Dropcal. macOS only.
---

# Dropcal

Dropcal is a Mac app that shows Apple Reminders and Calendar side by side. It has an AppleScript dictionary with four commands. Run them with `osascript`; every command returns JSON text.

## How to call

```bash
osascript -e 'tell application "Dropcal" to fetch reminders'
```

- Use single quotes around the script and double quotes for AppleScript strings inside it.
- Pass a multi-line script with several `-e` arguments or a quoted heredoc (`osascript <<'EOF' ... EOF`).
- **Run osascript outside the Claude Code sandbox from the first call** (for example, Bash with `dangerouslyDisableSandbox: true`). Inside the sandbox, Apple events always fail with error `-10004` (privilege violation), so don't try it there first.
- If more than one copy of Dropcal is installed (for example a development build and the App Store version), `tell application "Dropcal"` may reach a copy without these commands and fail with `-1728` or "doesn't understand". Then address one copy by path, `tell application "/Applications/Dropcal.app" to fetch reminders`, choosing it in this order:
  1. **The running Dropcal.** Get its path with
     `lsappinfo list | awk '/\) "Dropcal" ASN:/{f=1} f&&/bundle path=/{sub(/.*bundle path="/,"");sub(/".*/,"");print;f=0}'`
     (prints nothing when Dropcal isn't running).
  2. **`/Applications/Dropcal.app`**, if it exists.
  3. Otherwise ask the user for the path. Don't search the disk with `mdfind` and pick one: on a developer's Mac it returns hundreds of build products. Never use a path containing `iphoneos`, `iphonesimulator` or `.appex` (iOS and widget builds), or an app named `TimeDrop.app` (the old name).
- To see which copy a `tell application "Dropcal"` actually reached, run the `lsappinfo` line above right after the call; the command launches Dropcal if it wasn't running.
- The first call from a terminal shows a macOS prompt asking to let the terminal control Dropcal. Error `-1743` means that permission was denied; tell the user to turn it on in System Settings > Privacy & Security > Automation (their terminal app > Dropcal) and stop.
- Error `-600` means Dropcal is not running and could not be launched; `-1728` / "doesn't understand" means the copy of Dropcal that answered is too old to have these commands, or is the wrong copy (see above). Tell the user instead of retrying the same call.

Parse the JSON from stdout (for example with `jq` or `python3 -c 'import json,sys; ...'`). Keys without a value are omitted, so treat every field except `id` as optional.

## Commands

### fetch reminders

```applescript
tell application "Dropcal" to fetch reminders
tell application "Dropcal" to fetch reminders tab "today"
```

- `tab` (optional): `"today"`, `"no due date"`, `"all"`, or the name of a saved filter shown in Dropcal. Without it, the tab currently selected in Dropcal is used, so pass `tab` whenever the answer depends on which tab it is.
  Any tab, `all` included, can be hidden in Dropcal's settings, and a hidden tab cannot be read (error 1005). Don't assume `all` exists.
- Returns `{"tab", "reminders": [{"id", "title", "list", "listId", "due", "allDay", "priority", "notes", "url"}]}`.
- `priority` is the EventKit value: 0 none, 1–4 high, 5 medium, 6–9 low.
- An empty result is a normal answer: if the user asked "what's due today?" and `reminders` is empty, just say there are none. Only when the user is looking for a specific reminder or event and it isn't in the result, add that it may be in a list, tab or calendar hidden in Dropcal, which Dropcal cannot read.

### fetch events

```applescript
tell application "Dropcal" to fetch events from "2026-12-07" to "2026-12-13"
```

- `from` and `to` are required. A `to` with no time includes that whole day, so `from "2026-12-07" to "2026-12-07"` is one day.
- At most 366 days per call; split longer ranges.
- Returns `[{"id", "title", "start", "end", "allDay", "calendar", "calendarId", "location", "notes", "url", "recurring"}]`. An all-day event's `end` is its last day (inclusive).

### schedule reminder

```applescript
tell application "Dropcal" to schedule reminder identifier "<id>" at "2026-12-08"
tell application "Dropcal" to schedule reminder identifier "<id>" at "2026-12-08T15:30"
```

- Works like dropping the reminder on the calendar in Dropcal: a date makes it due all day; a date and time makes it due at that time. The reminder stays in its list.
- **Always get the `id` from `fetch reminders` first.** Never guess an id or reuse one from an earlier session; ids from anywhere else fail with 1008.
- Returns `{"id", "due", "allDay", "changed"}`. `changed: false` means the reminder was already due then, and nothing was written.
- The change goes on Dropcal's undo stack, so the user can undo it in Dropcal with ⌘Z.

### show calendar

```applescript
tell application "Dropcal"
    activate
    show calendar on "2026-12-24" view "week"
end tell
```

- `on` (optional): the date to show; defaults to today. `view` (optional): `"year"`, `"month"`, `"week"` or `"day"`; defaults to the current view. Week, day and year need Dropcal Pro.
- macOS does not let Dropcal bring itself to the front. **Send `activate` first** when the user should see the window.
- Returns `{"date", "view"}`.

## Dates

- Gregorian calendar, local time zone. `yyyy-MM-dd` means a whole day; `yyyy-MM-ddTHH:mm` (24-hour) means a time.
- A UTC offset may follow a time: `2026-12-08T15:30+09:00` or `2026-12-08T06:30Z`. Without one, the Mac's time zone is used.
- Resolve words like "tomorrow" or "next Monday" yourself with `date` before calling, and say which date you used.
- In results, an all-day `due` / `start` / `end` is `yyyy-MM-dd`; a timed one is ISO 8601 with seconds and offset, such as `2026-12-07T18:00:00+09:00`.

## What Dropcal can see

Results contain only the lists, tabs and calendars that are visible in Dropcal. If the user expects something that is missing, it may be in a list or calendar hidden in Dropcal's settings; say so rather than concluding it does not exist.

## Before writing

`schedule reminder` changes the user's Reminders data, which syncs to their other devices. Before running it, tell the user which reminder (title and list) will be due when, and wait for a clear yes. Scheduling several reminders needs one confirmation that lists all of them. Reading (`fetch reminders`, `fetch events`) and `show calendar` need no confirmation.

## Errors

A failed command exits non-zero and prints `execution error: <message> (<number>)` on stderr.

| Number | Meaning | What to do |
|---|---|---|
| 1000 | Dropcal is not ready (just launched, or the welcome walkthrough is open) | Wait a few seconds and retry once. If it persists, ask the user to open Dropcal's main window and finish the walkthrough. |
| 1001 | Invalid or nonexistent date (including a time skipped by a daylight saving change) | If the format was wrong, fix it to `yyyy-MM-dd` or `yyyy-MM-ddTHH:mm` and retry. If the format was right but the date doesn't exist (for example `2026-02-30`, or a time skipped by daylight saving), don't pick another date yourself: ask the user which date they meant. You may offer one close candidate, e.g. "There is no February 30. Did you mean February 28?", but run nothing until they answer. |
| 1002 | Range end is not after its start | Swap or fix `from` / `to`. |
| 1003 | Range is longer than 366 days | Split into several calls and merge the results. |
| 1004 | Unknown view name | Use `year`, `month`, `week` or `day`. |
| 1005 | No visible tab with that name | Pick a tab name from the list in the error message (for example `Tabs shown in Dropcal: "today", "no due date", "Work".`) and use it exactly as written. If the message lists no tab names (older Dropcal), try `today` and `no due date`, and ask the user for the names of their saved filters. |
| 1006 | The view needs Dropcal Pro | Tell the user; offer `month` instead. Do not retry. |
| 1007 | The view is not available on this Mac | Use another view. |
| 1008 | No reminder with that id is shown in Dropcal | Fetch again and use an id from the new result: first `fetch reminders tab "all"`. If that returns 1005 (the `all` tab is hidden), fetch each tab listed in the 1005 message in turn until you find the reminder. If it is in none of them, tell the user it isn't shown in Dropcal. |
| 1009 | The reminder is in a read-only list | Tell the user it cannot be changed from Dropcal. |
| 1010 | Dropcal could not save the change | Tell the user to check Dropcal; do not retry in a loop. |
| 1011 | Dropcal has no access to Reminders or Calendars (named in the message) | Tell the user to allow Dropcal in System Settings > Privacy & Security > Reminders / Calendars. |
