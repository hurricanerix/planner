## Technical Architecture

Static binary using [Go](https://golang.org/), [HTMX](https://htmx.org/), and [SQLite](https://www.sqlite.org/).

### Data Model Notes

* A task has a stable ID, a description, a created date, and (if applicable) a done date (set when marked Complete or Cancelled).
* Each day a task remains open, it gets its own per-day status record. This is what powers History's daily detail view and the day-to-day carryover mechanic.
* **Wishlist** tasks never get a per-day status record — they simply always appear on the Planner until their status is changed to something else.
* **Complete** and **Cancelled** are terminal: no further status records are created, and the task no longer appears on the Planner (only in History).
* Any other non-terminal status (currently just **Worked On**) carries over to the next day, but resets to **TODO** on the new day. The user must re-mark it as Worked On if that's still accurate.
* Two tasks may share the same description with different IDs. This is allowed by design — completing a task, then later creating a new one with the same text, does not "resurrect" the old one. Duplicate descriptions are not validated or prevented.
