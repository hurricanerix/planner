# Planner

A simple, stand-alone app for planning personal work day-to-day, inspired by johnc's daily plan files.

## Goals

These goals describe the full product vision. Not all are addressed in Phase 1 — see [Future Work](#future-work).

* Maintaining your plan is frictionless
* Viewing historical progress is easy
* Publishing your plan is automatic (Future Work)

## Pages

The app has two pages: **Planner** and **History**.

### Planner

* The Planner is the only place edits happen. You cannot view or edit any previous day from the Planner — only today.
* Enter new tasks by typing them, optionally prefixed with a symbol indicating status. If no symbol is given, the default symbol from settings is used (see [Settings](#settings)).
* Displays two kinds of items:
  * All Wishlist (`~`) tasks, regardless of day.
  * All tasks that have a status recorded for today (created today, or carried over from a prior day).
* Each status group can be collapsed via an icon next to its header. Collapsed state is UI-only (not persisted) — every group starts expanded when the app is opened, and is force-expanded again at the next day's rollover.
* Status can be changed on any visible task by changing its symbol.

### History

* Read-only. Browse plans and journal entries over a date range.
* A grouping control sets the granularity: **Daily**, **Weekly**, **Monthly**, or **Yearly**.
  * **Daily** grouping shows full detail: every task status change that occurred that day, followed by that day's journal entries.
  * **Weekly / Monthly / Yearly** grouping shows a summary per period: each period's tasks in their final state *as of the end of that period*, followed by that period's journal entries in posting order. Each period is its own independent snapshot, so a task's progression across periods is visible (e.g., TODO in week 1, Complete by week 3).
* A filter bar hides entries that don't match: filter by status, and by a text substring match against task/journal content.
* There is no dedicated tagging or full-text search for tasks in Phase 1 — use a convention like `[project-x]` in a task's text and filter on that string.

## Data Model Notes

* A task has a stable id, a description, a created date, and (if applicable) a done date (set when marked Complete or Cancelled).
* Each day a task remains open, it gets its own per-day status record. This is what powers History's daily detail view and the day-to-day carryover mechanic.
* **Wishlist** tasks never get a per-day status record — they simply always appear on the Planner until their status is changed to something else.
* **Complete** and **Cancelled** are terminal: no further status records are created, and the task no longer appears on the Planner (only in History).
* Any other non-terminal status (currently just **Worked On**) carries over to the next day, but resets to **TODO** on the new day. The user must re-mark it as Worked On if that's still accurate.
* Two tasks may share the same description with different ids. This is allowed by design — completing a task, then later creating a new one with the same text, does not "resurrect" the old one. Duplicate descriptions are not validated or prevented.

## Locking & Rollover

* At local midnight, the current day's data locks. Locked data cannot be modified.
* Rollover is computed lazily: on each request, the app compares the last-locked day to today and locks any gap days, carrying forward incomplete tasks as described above. There is no background scheduler — this works the same whether the app was just reopened after days of being closed, or has been running continuously.
* Known limitation: rollover uses local system time. Traveling across timezones can produce edge cases (e.g., skipped or doubled boundaries). Not addressed in Phase 1.

## Task Symbols

| Symbol | Description |
| ------ | ----------- |
| `~` | Wishlist |
| `-` | TODO |
| `+` | Worked On |
| `*` | Complete |
| `x` | Cancelled |

## Journal Entries

* Users can add journal entries independent of tasks. Entries can have zero to many tags.
* Entries are freeform markdown when editing, rendered markdown when viewing.
* Tags exist on journal entries only, not tasks (see History filtering above).
* There is no "Major Achievement" status — call out a significant moment with a journal entry and a tag instead.

## Settings

* No settings UI in Phase 1. Configuration lives in a `settings.json` (or `.yml`) file, edited by hand.
* Currently the only setting is the default status symbol, used when a new task is entered without an explicit symbol prefix. Initial/default value: `-` (TODO).
* The file is read live — changes take effect immediately, without restarting the app.
* Future settings (e.g., publishing config) will be added to this file as they're implemented; a settings UI may be built later (see Future Work).

## Future Work

* **Publishing.** Push the plan to object storage automatically:
  * A "current" file that's overwritten on every publish, always reflecting the latest plan.
  * An optional second, timestamped file per publish, building a public history of the plan over time.
  * Configurable render format (txt, md, html).
  * A delay between a day locking and it publishing, giving the user a window to redact anything they don't want public (see Redaction below).
* **Redaction.** Allow marking locked data as excluded from the public release. Needs to account for the fact that a timestamped history file, once published, can't be un-published — redaction likely only works within the pre-publish delay window, not retroactively.
* **Server mode.** Run the app as a server so multiple clients (e.g., laptop and phone) share one plan. Single-user, multi-client — not multi-user. Also enables serving the public plan directly, without publishing to object storage, with a richer interface than static files.
* **Desktop app via Electron.** Wrap the app to run like a typical desktop app instead of a browser tab, so a user doesn't have to launch and navigate to a web browser separately. Since the Go binary is already a server, this is mostly a matter of pointing the Electron client at a running server instance (local or remote) for its API calls, rather than building a separate desktop-native backend. This should be easier once server mode exists, since the client/server split is already done.
* **Settings UI.** Replace the hand-edited config file with an in-app settings page.
* **Recent work summary.** A rolling summary of the last N days (N configurable) shown on the Planner page — effectively the History page with a preset filter, surfaced for convenience.
* **Calendar view.** A view showing task progression/history visually over time, enabled by the per-day status record model.
* **Per-task journal entries.** Allow attaching a journal entry to a specific task (e.g., details about that day's work, or roadblocks discovered). Since the entry is linked to the task rather than just the day, this enables richer history and task-specific views beyond just when a task started/stopped and whether it was worked on.
* **Configurable day boundary.** Allow setting the day-rollover time (and/or handling timezone travel more gracefully) instead of a fixed local midnight.

## Technical Details

Static binary using [Go](https://golang.org/), [HTMX](https://htmx.org/), and [SQLite](https://www.sqlite.org/).
