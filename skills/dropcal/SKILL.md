---
name: dropcal
description: Add a new reminder, move an existing reminder to another date or time, delete a reminder, read reminders and calendar events, or show a date in Dropcal for Mac, by running Dropcal's AppleScript commands with osascript. Use when the user asks to add, create or put in a reminder ("remind me to…", "add X for tomorrow at 10"), to move a reminder they already have to another day or time, to delete or remove a reminder, asks about their reminders, to-dos, schedule, agenda or free time, or asks to open a date in Dropcal. macOS only.
---

# Dropcal

Dropcal is a Mac app that shows Apple Reminders and Calendar side by side. Its AppleScript dictionary has six commands. Run them with `osascript`; every command returns JSON text.

## Pick the command first

| The user wants to… | Command | Look anything up first? |
|---|---|---|
| **add / create / put in** a reminder ("add 'Test' tomorrow at 10") | `add reminder` | **No.** Don't fetch reminders to look for an existing one. Run `add reminder` directly. |
| **move** a reminder they already have to another day or time ("move 'Test' to Friday") | `schedule reminder` | Yes: find its `id` (see Finding an existing reminder). |
| **delete / remove** a reminder | `delete reminder` | Yes: find its `id` (see Finding an existing reminder). |
| see reminders | `fetch reminders` | No. |
| see events, the schedule, free time | `fetch events` | No. |
| open a date in Dropcal | `show calendar` | No. |

When the request says "add", "create" or "put in", it is a new reminder even if one with a similar title exists.

## How to call

**1. Pick the Dropcal to talk to, once, at the start.** A Mac can have several copies (the App Store version and development builds). Only a copy that contains `Contents/Resources/Dropcal.sdef` understands these commands, and `tell application "Dropcal"` may reach one that doesn't. Run this once and reuse `$DROPCAL` for every call in the task:

```bash
NEED="add reminder"   # the command this task needs
DROPCAL=$( { lsappinfo list | awk '/\) "Dropcal" ASN:/{f=1} f&&/bundle path=/{sub(/.*bundle path="/,"");sub(/".*/,"");print;f=0}'; echo /Applications/Dropcal.app; } | while IFS= read -r p; do grep -qs "name=\"$NEED\"" "$p/Contents/Resources/Dropcal.sdef" && { echo "$p"; break; }; done ); echo "${DROPCAL:-none}"
```

Set `NEED` to the command the task uses (`add reminder`, `delete reminder`, `fetch reminders`, …). It takes the first running Dropcal whose dictionary has that command, otherwise `/Applications/Dropcal.app` if its dictionary has it.

- If it prints `none`, stop and tell the user: this needs a Dropcal for Mac release after 2.6.1 with AppleScript support (not released yet), and for `add reminder` or `delete reminder` a build that includes it. Don't try `tell application "Dropcal"` anyway, and don't search the disk with `mdfind`: on a developer's Mac it returns hundreds of build products.

**2. Call it by path.**

```bash
osascript -e "tell application \"$DROPCAL\" to fetch reminders"
```

- Pass text that comes from the user (titles, list names) as arguments, not inside the script, so quotes in it can't break the script:

  ```bash
  osascript - "Buy milk" "2026-12-10T10:00" <<EOF
  on run argv
      tell application "$DROPCAL" to add reminder titled (item 1 of argv) due (item 2 of argv)
  end run
  EOF
  ```

  The heredoc is unquoted so `$DROPCAL` expands; the application path itself must be literal text in the script, or AppleScript can't find the commands.
- **Run osascript outside the Claude Code sandbox from the first call** (for example, Bash with `dangerouslyDisableSandbox: true`). Inside the sandbox, Apple events always fail with error `-10004`, so don't try it there first.
- The first call from a terminal shows a macOS prompt asking to let the terminal control Dropcal. Error `-1743` means that permission was denied. Tell the user to turn it on in System Settings > Privacy & Security > Automation (their terminal app > Dropcal), and stop.

Parse the JSON from stdout (for example with `jq` or `python3 -c 'import json,sys; ...'`). Keys without a value are omitted, so treat every field except `id` as optional.

## Finding an existing reminder

To move or delete a reminder, find its `id` like this:

1. Run `fetch reminders tab "all"` straight away. `all` returns every open reminder in the lists shown in Dropcal, including ones due later, even when the `all` tab is hidden or set to leave dated reminders out. Don't look in `today` or `no due date` first.
2. Match the title the user gave. If more than one reminder matches, use what the user said about it ("the one I added for tomorrow at 10") and compare it with each `due`.
3. Never put forward a reminder whose date or time doesn't match what the user said, even if the title does.
4. If one reminder is left, use it. If several are left, or none, list the candidates with title, list and due date, and ask which one. Don't guess.

Completed reminders and reminders snoozed with "later" aren't in `all`, and can't be moved or deleted.

## Commands

### add reminder

```applescript
add reminder titled "Test" due "2026-12-10T10:00"
add reminder titled "Test" due "2026-12-10" in reminders list "Work"
add reminder titled "Test"
```

- `titled` is required. `due` (optional): `yyyy-MM-dd` makes it due all day; `yyyy-MM-ddTHH:mm` makes it due at that time. Leave `due` out for no due date.
- `in reminders list` (optional): a list's name or `listId`. Use the `listId` when two lists share a name. Leave it out unless the user named a list. Dropcal then uses its default list for new reminders when that list is shown and editable, otherwise the first editable list shown.
- Returns `{"id", "title", "list", "listId", "due", "allDay"}`. Tell the user the title, list and due date from this result.
- The new reminder goes on Dropcal's undo stack, so the user can undo it in Dropcal with ⌘Z.

### schedule reminder

```applescript
schedule reminder identifier "<id>" at "2026-12-08"
schedule reminder identifier "<id>" at "2026-12-08T15:30"
```

- Moves an **existing** reminder. Get its `id` as in Finding an existing reminder. It works like dropping the reminder on the calendar in Dropcal: a date makes it due all day; a date and time makes it due at that time. The reminder stays in its list.
- Never guess an id or reuse one from an earlier session; an id that isn't in `fetch reminders tab "all"` fails with 1008.
- Returns `{"id", "due", "allDay", "changed"}`. `changed: false` means the reminder was already due then, and nothing was written.
- The change goes on Dropcal's undo stack (⌘Z in Dropcal).

### delete reminder

```applescript
delete reminder identifier "<id>"
```

- Deletes an open reminder, the same as deleting it in Dropcal. Get the `id` as in Finding an existing reminder (or from `add reminder`'s result).
- Returns `{"id", "title"}`.
- It can be undone in Dropcal with ⌘Z. After deleting, tell the user so: "You can undo this in Dropcal with ⌘Z."

### fetch reminders

```applescript
fetch reminders
fetch reminders tab "today"
```

- Returns `{"tab", "tabs", "reminders": [{"id", "title", "list", "listId", "due", "allDay", "priority", "notes", "url"}]}`. `tabs` lists the tab names you can pass, exactly as the user has them in Dropcal.
- `tab` (optional): `today`, `no due date`, `all`, or the name of a saved filter; `tabs` in any result lists them all, including tabs hidden in Dropcal's settings, which can still be read. Without `tab`, the tab currently selected in Dropcal is used, so pass it whenever the answer depends on which tab it is. For a saved filter, take the name from `tabs` rather than guessing.
- `all` returns every open reminder in the lists shown in Dropcal, including ones due later. Completed reminders and ones snoozed with "later" aren't included.
- `priority` is the EventKit value: 0 none, 1–4 high, 5 medium, 6–9 low.
- An empty result is a normal answer: if the user asked "what's due today?" and `reminders` is empty, just say there are none. Only when the user is looking for a specific reminder and it isn't in the result, add that it may be in a list hidden in Dropcal, which can't be read.

### fetch events

```applescript
fetch events from "2026-12-07" to "2026-12-13"
```

- `from` and `to` are required. A `to` with no time includes that whole day, so `from "2026-12-07" to "2026-12-07"` is one day.
- At most 366 days per call; split longer ranges.
- Returns `[{"id", "title", "start", "end", "allDay", "calendar", "calendarId", "location", "notes", "url", "recurring"}]`. An all-day event's `end` is its last day (inclusive).

### show calendar

```applescript
activate
show calendar on "2026-12-24" view "week"
```

- `on` (optional): the date to show; defaults to today. `view` (optional): `"year"`, `"month"`, `"week"` or `"day"`; defaults to the current view. Week, day and year need Dropcal Pro.
- macOS does not let Dropcal bring itself to the front. **Send `activate` first**, in the same `tell` block, when the user should see the window.
- Returns `{"date", "view"}`.

## Dates

- Gregorian calendar, local time zone. `yyyy-MM-dd` means a whole day; `yyyy-MM-ddTHH:mm` (24-hour) means a time.
- A UTC offset may follow a time: `2026-12-08T15:30+09:00` or `2026-12-08T06:30Z`. Without one, the Mac's time zone is used.
- Resolve words like "tomorrow" or "next Monday" yourself with `date` before calling, and say which date you used.
- In results, an all-day `due` / `start` / `end` is `yyyy-MM-dd`; a timed one is ISO 8601 with seconds and offset, such as `2026-12-07T18:00:00+09:00`.

## What Dropcal can see

Results contain only the lists and calendars that are visible in Dropcal (tabs hidden in Dropcal can still be read), and new reminders can only go to lists shown in Dropcal. If the user expects something that is missing, it may be hidden in Dropcal's settings; say so rather than concluding it doesn't exist.

## Before writing

`add reminder`, `schedule reminder` and `delete reminder` change the user's Reminders, which sync to their other devices.

- **add reminder**: when the user's request already gives the title and the date or time ("add 'Test' tomorrow at 10"), that request is the go-ahead. Run it without asking again, then report what was created. Ask first only when you had to guess something the user didn't say, such as which of several lists, or what "this afternoon" means.
- **schedule reminder**: you picked the reminder from a search, so tell the user which reminder (title and list) will be due when, and wait for a clear yes. Moving several reminders needs one confirmation that lists all of them.
- **delete reminder**: always confirm first, even when the user named the reminder. Show which reminder will be deleted (title, list and due date) and wait for a clear yes. To delete several, list them all and ask once.
- Reading (`fetch reminders`, `fetch events`) and `show calendar` need no confirmation.

## Errors

A failed command exits non-zero and prints `execution error: <message> (<number>)` on stderr. A compile error prints `syntax error: … (-2740)` instead.

| Number | Meaning | What to do |
|---|---|---|
| -2740 | Syntax error: the Dropcal that was addressed has no AppleScript dictionary, or doesn't know this command | Redo step 1 of How to call and address `$DROPCAL` by path. If `$DROPCAL` is `none` or lacks the command, tell the user it needs a Dropcal release after 2.6.1 with AppleScript support (not released yet). Don't rewrite the script to work around it. |
| -1728 | Dropcal doesn't understand the command | Same as -2740. |
| -1743 | The terminal isn't allowed to control Dropcal | Tell the user to allow it in System Settings > Privacy & Security > Automation, and stop. |
| -600 | Dropcal isn't running and couldn't be launched | Tell the user. |
| 1000 | Dropcal is not ready (just launched, or the welcome walkthrough is open) | Wait a few seconds and retry once. If it persists, ask the user to open Dropcal's main window and finish the walkthrough. |
| 1001 | Invalid or nonexistent date (including a time skipped by a daylight saving change) | If the format was wrong, fix it to `yyyy-MM-dd` or `yyyy-MM-ddTHH:mm` and retry. If the format was right but the date doesn't exist (for example `2026-02-30`), don't pick another date yourself: ask the user which date they meant. You may offer one close candidate, e.g. "There is no February 30. Did you mean February 28?", but run nothing until they answer. |
| 1002 | Range end is not after its start | Swap or fix `from` / `to`. |
| 1003 | Range is longer than 366 days | Split into several calls and merge the results. |
| 1004 | Unknown view name | Use `year`, `month`, `week` or `day`. |
| 1005 | No tab with that name | Choose from `tabs` in a `fetch reminders` result, or from the names listed in the error message, exactly as written. |
| 1006 | The view needs Dropcal Pro | Tell the user; offer `month` instead. Do not retry. |
| 1007 | The view is not available on this Mac | Use another view. |
| 1008 | No open reminder with that id in the lists shown in Dropcal | Run `fetch reminders tab "all"` again and use an id from it. If the reminder isn't there, it is completed, snoozed, deleted or in a list hidden in Dropcal; tell the user. |
| 1009 | The reminder is in a read-only list | Tell the user it can't be changed or deleted from Dropcal. |
| 1010 | Dropcal could not save the change | Tell the user to check Dropcal; don't retry in a loop. |
| 1011 | Dropcal has no access to Reminders or Calendars (named in the message) | Tell the user to allow Dropcal in System Settings > Privacy & Security > Reminders / Calendars. |
| 1012 | The title is empty | Ask the user what the reminder should say. |
| 1013 | No list with that name is shown in Dropcal | The message lists the lists you can add to. Pick the one the user meant, or ask if it's unclear. Retry once. |
| 1014 | The list is read-only | Tell the user and ask which other list to use, or leave out `in reminders list` to use the default list. |
| 1015 | No editable list is shown in Dropcal | Tell the user to show at least one editable reminder list in Dropcal's settings. Don't create the reminder another way, such as in the Reminders app, unless the user asks. |
