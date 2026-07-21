# Planner

A simple stand alone app.  planner inspired by johnc and his daily plan files.

## Goals

* Maintaining your plan is frictionless
* Publishing your plan is automatic
* Searching for tasks and journal entries is easy

## Design

* App is made up of four pages: view page, edit page, search page, settings page.

* Page allows you to enter new tasks, prefixing them with a symbol to indicate their status.  Not providing a symbol uses a default symbol.

* Settings allows configuring the default symbol to use when no symbol is provided.  The initial symbol used is the symbol for "TODO" `-`.

* Page displays a list of tasks and allows you to change the status of each task using a symbol.

* Page allows toggle display of each status independently.

* Page allows filter of each status, oldest first, newest first, max displayed independently by status.

* At end of day, data for that day is locked.  The page seamlessly transitions to the next day with incomplete tasks transferred over.

* Settings allow enabling publishing plan, if enabled also allows setting adelay before publishing.

* Data can not be modifed after it is locked, but data can be redacted from the public release (if enabled).

* In addition to the TODO lists, users can add journal entries.  Journal entries can have zero to many tags.

* Journal entries are freeform markdown when editing. and rendered markdown when viewing.

* Viewing allows showing by a date range.  All created items, plus status changes are shown that ocurred during the selected date range.

* Viewing allows two modes summary and detail.

* Viewing summary shows the final state of all tasks.  Journal entries follow in order of posting,

* Viewing detail shows each individual day in the range, showing all task changes that occurred on that day followed by journal entries from that day.

* Search allows searching for tasks and journal entries by text, status, and tags.

* Two tasks could have the same description but different id and status.

* Settings allows defining how plan is published.  Default and initial method if configured, will push your plan to object storage.

* Settings allows setting the name of the file to push the plan to.  This method overrides the file in object storage every time it is published making that file your current plan.

* Settings allows pushing a second file with timestamp to object storage.  This method allows for publishing plan history.

* Settings allows setting the rendering method when publishing the plan txt, md, html. 

## Future work

* App can be run in server mode.  This allows multiple apps to connect as clients and share the same plan.  This is not meant to be used as multi-user, but rather as a single-user app with multiple clients (computers).

* Server mode also allows serving the public plan without the need to push to object storage.  This gives users a better interface, including search capabilities.

## Task Symbols

| Symbol | Description |
| ------ | ----------- |
| `~` | Wishlist | 
| `-` | TODO | 
| `+` | Worked On |
| `*` | Complete |
| `!` | Major Achievement |
| `x` | Cancelled |

## Technical Details

Static binary using [Go](https://golang.org/), [HTMX](https://htmx.org/), and [SQLite](https://www.sqlite.org/).
