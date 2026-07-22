# Planner

A simple, stand-alone app for planning personal work day-to-day, inspired by johnc's daily plan files.

## Goals

These goals describe the full product vision. Not all are addressed in Phase 1 — see [Future Work](#future-work).

* Maintaining your plan is frictionless
* Viewing historical progress is easy
* Publishing your plan is automatic and optional (Future Work)

## Roadmap

* Phase 1: This document, minus future work
* Phase 2: TBD, but likely will be some subset of future work

## User Entered Data

A user can enter task and journal entries independently of each other.

### Task Entries

Tasks are entered as text with optional symbol prefixes.

* Treated as freeform text.
* Does not support tagging.

| Symbol | Description |
| ------ | ----------- |
| `~` | Wishlist |
| `-` | TODO |
| `+` | Worked On |
| `*` | Complete |
| `x` | Cancelled |

### Journal Entries

Journal entries are freeform markdown entries that can be tagged.

* Entries can have zero to many tags.
* Entries are freeform markdown when editing, rendered markdown when viewing.

## Pages

The app has two pages: **Planner** and **History**.

### Planner

* The Planner is the only place where edits happen. You cannot view or edit any previous day from the Planner — only today.
* Enter new tasks by typing them, optionally prefixed with a symbol indicating status. If no symbol is given, the default symbol from settings is used (see [Settings](#settings)).
* Displays all incomplete tasks.
* Each task status group can be collapsed via an icon next to its header. Collapsed state is UI-only (not persisted) — every group starts expanded when the app is opened, and is force-expanded again at the next day's rollover.
* Status can be changed on any visible task by changing its symbol.

### History

* Read-only. Browse plans and journal entries over a date range. The current unlocked plan is never reflected in history.
* A grouping control sets the granularity: **Daily**, **Weekly**, **Monthly**, or **Yearly**.
  * **Daily** grouping shows full detail: every task status change that occurred that day, followed by that day's journal entries.
  * **Weekly / Monthly / Yearly** grouping shows a summary per period:
    * Each period's tasks in their most recent state *as of the end of that period*. If the period ends in the future, only locked days are reflected.
    * Followed by that period's journal entries in posting order.
    * Each period is its own independent snapshot, so a task's progression across periods is visible (e.g., TODO in week 1 & 2, Complete in week 3).
* A filter bar hides entries that don't match: filter by status, and by a text substring match against task/journal content. For journal entries, the text match is also compared against journal tags.
* There is no dedicated tagging or full-text search for tasks in Phase 1 — use a convention like `[project-x]` in a task's text and filter on that string.

## Locking & Rollover

* At local midnight, the current day's data locks. Locked data cannot be modified.
* Rollover is computed lazily: on each request, the app compares the last-locked day to today and locks any gap days, carrying forward incomplete tasks. There is no background scheduler — this works the same whether the app was just reopened after days of being closed, or has been running continuously.
* Known limitation: rollover uses local system time. Traveling across timezones can produce edge cases (e.g., skipped or doubled boundaries). Not addressed in Phase 1.

## Settings

* No settings UI in Phase 1. Configuration lives in a `settings.json` (or `.yml`) file, edited by hand.
* Settings include:
  * default status symbol, used when a new task is entered without an explicit symbol prefix. Initial/default value: `-` (TODO).
* Changes to the file require a restart of the app to take effect.

## Future Work

Ordered by priority, highest to lowest.

* **Recent work summary.** A rolling summary of the last N days (N configurable) shown on the Planner page — effectively the History page with a preset filter, surfaced for convenience.
* **Per-task journal entries.** Allow attaching a journal entry to a specific task (e.g., details about that day's work, or roadblocks discovered). Since the entry is linked to the task rather than just the day, this enables richer history and task-specific views beyond just when a task started/stopped and whether it was worked on.
* **Calendar view.** A view showing task progression/history visually over time, enabled by the per-day status record model.
* **Server mode.** Run the app as a server so multiple clients (e.g., laptop and desktop) share one plan. Single-user, multi-client — not multi-user.
* **Publishing.** Push the plan automatically:
  * Public/private status on tasks/journal entries with a user-configurable default. Private entries are not published.
  * A delay between a day locking and its publishing, giving the user a window to redact anything they don't want public (see Redaction below).
  * Configurable publishing mechanisms.
* **Publishing Mechanism: Internal Server.** Plans are not published externally, but are served by the app's internal server. This exposes the plan content via HTTP(S), allowing external tools to consume it. Potentially with a richer interface than static files, but what this looks like will be designed at the time of implementation.
* **Publishing Mechanism: Write to File System.** Write the plan to the local file system on publish. Settings contain a list of path templates to write the plan to. Examples:
  * `~/Documents/planner/plan.md`
  * `~/Documents/planner/{{ .Date.Format "2006_01_02" }}_plan.md`
* **Multiple Plans.** Allow multiple plans to be managed simultaneously, with separate settings for each.
* **Tagging for tasks.** Allow adding tags to tasks.
* **Desktop app.** Wrap the app to run like a typical desktop app instead of a browser tab, so a user doesn't have to launch and navigate to a web browser separately. Options, in order of preference, include [Wails](https://wails.io/), [Webview](https://github.com/webview/webview_go) and [Electron](https://www.electronjs.org/).
* **Redaction.** Allow marking locked data as excluded from the public release. Needs to account for the fact that a timestamped history file, once published, can't be unpublished — redaction likely only works within the pre-publish delay window, not retroactively.
* **Configurable day boundary.** Allow setting the day-rollover time (and/or handling timezone travel more gracefully) instead of a fixed local midnight.
* **Settings UI.** Replace the hand-edited config file with an in-app settings page.
* **Publishing Mechanism: Push to Object Storage.** Push the plan to an object storage service (e.g., AWS S3, Google Cloud Storage) on publish. Similar path configuration as the file system method.
* **Publishing Mechanism: Push to Git.** Push the plan to a Git repository on publish. Similar path configuration as the file system method.

## Technical Details

Static binary using [Go](https://golang.org/), [HTMX](https://htmx.org/), and [SQLite](https://www.sqlite.org/).

### Data Model Notes

* A task has a stable ID, a description, a created date, and (if applicable) a done date (set when marked Complete or Cancelled).
* Each day a task remains open, it gets its own per-day status record. This is what powers History's daily detail view and the day-to-day carryover mechanic.
* **Wishlist** tasks never get a per-day status record — they simply always appear on the Planner until their status is changed to something else.
* **Complete** and **Cancelled** are terminal: no further status records are created, and the task no longer appears on the Planner (only in History).
* Any other non-terminal status (currently just **Worked On**) carries over to the next day, but resets to **TODO** on the new day. The user must re-mark it as Worked On if that's still accurate.
* Two tasks may share the same description with different IDs. This is allowed by design — completing a task, then later creating a new one with the same text, does not "resurrect" the old one. Duplicate descriptions are not validated or prevented.
