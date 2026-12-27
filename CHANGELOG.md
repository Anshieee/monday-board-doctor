# Changelog

## 1.0.0 - 2026-12-26

Initial release.

* Offline audit of one monday.com board CSV export,
  one item per row. Board columns are user labelled,
  so header aliases detect what is present: Name or
  Item, Person, Owner, or Assignee, Status,
  Priority, Date, Due Date, or Deadline (a plain
  Date column reads as the due date), Timeline,
  Creation Log or Created, Last Updated, Completion
  Date, Group, and Numbers or Budget. A file with
  no name column next to another board column, and
  no Item ID column next to a Status or Person
  column, is rejected with exit 2 and the aliases
  tried are listed. Header matching is
  case-insensitive and folds underscores, hyphens,
  slashes, and parentheses to spaces, so item_id
  and ITEM-ID match. Absent optional columns switch
  their checks off and the report names the skipped
  checks. Extra columns are ignored.
* Group header rows are handled gracefully: a row
  with a single filled cell naming the group,
  repeated header rows under it, and board title
  rows above the first header row are export
  furniture, not items. The group name is carried
  onto the items below it when they have no Group
  value of their own, and the report counts the
  group header rows skipped.
* An item is done when its Status reads as done, or,
  with no Status column, when a Completion Date is
  set. Statuses are classified by the words they
  carry (Done, Completed, Finished read as done;
  Working on it, Stuck, Blocked, Not started read
  as open; Not done reads as open), because status
  labels are custom. An unrecognised custom label
  is treated as open. Owners may be comma joined
  in one cell.
* Priorities read as Critical, High, Medium, and
  Low, with Urgent, Normal, P0 to P3, and the
  numeric 1 to 4 forms mapped onto them. Timeline
  cells accept 2026-12-01 - 2026-12-20, Dec 1 -
  Dec 20, 2026, and a single date. Numbers and
  Budget cells accept thousands separators, currency
  symbols and codes, a trailing percent sign, and
  accounting negatives. The date an item is promised
  by is the earlier of its Date and its timeline
  end.
* Errors: overdue open items with days overdue,
  duplicate and empty item ids, empty or placeholder
  names, invalid dates, future created, updated, or
  completed dates (a future due date is a plan,
  never flagged), invalid timelines, invalid
  numbers, updated or completed before created,
  timeline end before start, completed before
  timeline start, an open status carrying a
  Completion Date, malformed rows.
* Warnings: stale open items (not updated for at
  least `--stale-days`, default 30, exactly 30
  counts), very old open items (created at least 90
  days ago), long overdue open items (at least 30
  days past due), unassigned open items, missing
  statuses, stuck or blocked items sitting open,
  open items with no due date, priority, or group,
  unknown priority values, critical and high
  priority items not updated for at least 7 days,
  duplicate open names, status case variants such
  as Done next to done, near-duplicate status
  labels such as Working on it next to Working
  on-it, priority case variants, open items in a
  done-like group and done items in an open-like
  group, WIP-heavy owners (at least 8 open items)
  and groups (at least 10), one owner holding more
  than half of the overdue work, negative numbers,
  Date and timeline end disagreements, done items
  with a future due date or no Completion Date,
  missing created dates, due dates before created
  dates.
* Dates accept ISO 8601 with or without a timezone
  and the forms board date formats produce, such as
  Dec 26, 2026 and 26/12/2026.
* Report: items, open and done counts, health score
  (100 minus (100 times errors plus 20 times
  warnings) divided by items, floored at 0), audit
  date and stale limit, overdue, unassigned, stuck,
  stale, and critical and high priority counts,
  median cycle time, busiest owner, group header
  rows skipped, by-status, by-group, and by-priority
  breakdowns, overdue aging buckets, open items per
  owner with overdue counts, per-item health table
  ranked riskiest first, findings by code, findings
  grouped by code, and a note naming skipped checks.
* Flags: `--format text|json|csv`, `--json`,
  `--check`, `--strict`, `--fail-on error|warning|never`,
  `--stale-days`, `--as-of`, `--verbose`,
  `--max-examples`, `--out`. Exit codes 0 clean at
  the fail level, 1 findings at or above it, 2 file
  or usage error.
* Examples: `examples/clean.csv` (10 items, health
  100, exit 0), `examples/warnings-only.csv` (12
  items, 0 errors, 17 warnings, health 72, exit 0
  by default and 1 with `--strict`),
  `examples/sample.csv` (33 data rows: 31 items,
  one group header row, one malformed row, 20
  errors, 30 warnings, health 17, exit 1), all run
  with `--as-of 2026-12-26`.
* Judgment calls: absent columns switch checks off
  and are named in the report; statuses classified
  by their words, unknown custom labels read as
  open; a plain Date column reads as the due date;
  the promised date is the earlier of Date and
  timeline end; missing-field warnings judge open
  items only; duplicate names warn and only among
  open items; label variants flag the non-canonical
  spelling only; a group name reading as neither
  done nor open is never flagged.
* Browser demo at
  https://aamirtechs.github.io/monday-board-doctor/
  with the sample preloaded, running fully in the
  browser with a report matching the CLI.
* Zero dependencies, Python 3.9 or newer. 136 tests.
