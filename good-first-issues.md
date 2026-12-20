# Good first issues

Seeded issues for new contributors. File each one on GitHub with
the `good first issue` and `help wanted` labels.

## 1. Add a browser demo with verified parity

Title: Add an index.html browser demo matching the CLI

Description: The sibling doctor tools ship a single-file
browser demo where the CSV never leaves the page. Add an
`index.html` that ports the audit to JavaScript, embeds the
bundled sample, and pins the as-of date so the demo numbers
match the README. Money must stay exact, so the port needs
integer-cent or decimal-string arithmetic rather than floats,
and parity against the Python CLI must be checked with a
headless harness across the samples, option sweeps and edge
cases before it ships.

Difficulty: Medium

Acceptance criteria: the demo reproduces the sample, clean
and warnings-only reports byte-for-byte in text, JSON and CSV
formats at the pinned as-of date; a parity harness covering
samples, statuses, date and money spellings, grouping
conflicts and fatal inputs passes with zero failures, or any
exclusion is named honestly in PUBLISH.md; fatal errors show
with an `ERROR:` prefix.

## 2. Break the summary down by tracking category

Title: Report open and overdue balance by TrackingName1

Description: The export can carry `TrackingName1` and
`TrackingOption1`, which Xero users rely on to split revenue
by region, department or job. The summary ignores them, so
one region carrying the overdue balance hides inside the
total. Report per tracking option: invoices, total invoiced,
open balance and overdue amount, in the text and JSON
reports, reusing the existing primary-currency and
AUTHORISED-only rules.

Difficulty: Easy

Acceptance criteria: a fixture with two tracking options
reports the exact per-option invoiced, open and overdue
figures; files without the columns report exactly as before;
JSON gains a `by_tracking` block only when a tracking column
exists; tests cover the two-option fixture, a blank tracking
value and the absent columns.

## 3. Add a second-file diff mode

Title: Add a diff mode comparing two invoice exports

Description: Add a `--diff OLD.csv` flag that compares two
exports by invoice number and reports invoices added,
invoices removed, and invoices whose total, AmountDue,
AmountPaid, status, contact or due date changed. Month-end
exports then answer "what got paid, what got authorised and
what went stale since last week" without a spreadsheet
lookup session. The normal audit of the new file still runs.

Difficulty: Medium

Acceptance criteria: diffing the sample against the clean
file lists the added and removed invoice numbers; a status
change from AUTHORISED to PAID on a shared number is
reported with old and new values; JSON gains a `diff` block;
running without `--diff` is byte-identical to today; tests
cover added, removed, changed and unchanged.

## 4. Warn when an invoice number breaks the sequence

Title: Flag gaps in the invoice number sequence

Description: Xero issues invoice numbers in order, so a gap
in a numeric sequence can mean a deleted invoice nobody
voided properly, or an export with a filter still on. Add a
warning when invoice numbers sharing one prefix skip a value
inside the range the file covers, naming the missing numbers
(capped at a few examples). Skip prefixes with fewer than
three invoices, since those sequences are not safe to guess.

Difficulty: Easy

Acceptance criteria: a fixture with INV-1001, INV-1002 and
INV-1004 warns once and names INV-1003; consecutive fixtures
stay clean; two different prefixes are judged separately;
the clean and warnings-only files report exactly as before
and the sample gains exactly the warnings its gaps imply,
with README and CHANGELOG updated to match; tests cover the
gap, the consecutive case and the two-prefix case.
