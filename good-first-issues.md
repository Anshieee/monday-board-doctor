# Good first issues

Seeded issues for new contributors. File each one on GitHub with
the `good first issue` and `help wanted` labels.

## 1. Read re-saved exports in other encodings

Title: Add an --encoding flag for latin-1 and windows-1252 exports

Description: The export is opened as UTF-8 only, so a
board file re-saved by a spreadsheet in latin-1 or
windows-1252, which is how accented owner names and
item names often arrive from a European Excel, fails
with a decode error and cannot be audited at all. Add
an `--encoding NAME` flag that opens the CSV with the
named encoding instead, so those exports audit with
the names intact. UTF-8 with an optional byte order
mark stays the default.

Difficulty: Easy

Acceptance criteria: a latin-1 fixture with an
accented owner name audits cleanly with
`--encoding latin-1` and the name prints intact; the
same fixture without the flag exits 2 with a clean
decode error instead of a traceback; an unknown
encoding name is a usage error with exit 2; running
without the flag on the three bundled examples is
byte-identical to today; tests cover the latin-1,
default and unknown cases.

## 2. Add a second-file diff mode

Title: Add a diff mode comparing two board exports

Description: Add a `--diff OLD.csv` flag that
compares two exports by item id and reports items
added, items removed, and items whose owner,
status, priority, due date, group, or done state
changed since the old export. A weekly board clean
then answers "what got done, what went stale, and
what did the cleanup actually close" without a
spreadsheet VLOOKUP session. The normal audit of
the new file still runs.

Difficulty: Medium

Acceptance criteria: diffing the sample against the
clean file lists the added and removed item ids; an
owner or status change on a shared id is reported
with old and new values; JSON gains a `diff` block;
running without `--diff` is byte-identical to today;
tests cover added, removed, changed and unchanged.

## 3. Report hygiene by group and by owner

Title: Break stale, overdue, stuck and unassigned counts down by group and owner

Description: The summary counts items by status,
group, and priority, and counts stale, overdue,
stuck, and unassigned items overall, but not where
they live, so one neglected group or one overloaded
owner hides inside the total. Report per group and
per owner: open items, stale, overdue, stuck, and
unassigned, in the text and JSON reports. That is
the table that decides which group to clean first.

Difficulty: Easy

Acceptance criteria: a fixture with two groups
reports the exact per-group counts; files without
the columns report exactly as before; JSON gains
`by_group_hygiene` and `by_owner_hygiene` blocks
only when the data exists; tests cover the
two-group fixture and the absent columns.

## 4. Check subitem and dependency columns

Title: Flag orphaned subitems from a Subitems or Parent column

Description: Boards that use subitems or item
dependencies export them as a Subitems, Parent, or
Dependencies column holding item ids or names, comma
joined when there are several, and the audit
currently ignores those columns like every other
extra column. When such a column is present, flag a
reference that matches no item in the export as an
`orphaned-subitem` error, and flag an item that
references itself as a `self-reference` error. A
reference to an item that is in the export is
normal planning and stays unflagged, open or done.

Difficulty: Easy

Acceptance criteria: a fixture with a Parent column
flags the orphaned and self references as errors
and leaves a valid reference alone; files without
the column report exactly as before; the three
bundled examples report exactly as before; tests
cover the orphaned, self, valid, comma joined, and
absent-column cases.
