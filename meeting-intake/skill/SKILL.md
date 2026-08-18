---
name: process-email-transcripts
description: >
  Pull transcript emails from Gmail and process them into structured, routed call files.
  Triggers when the user says "process transcripts", "pull my transcripts", "check for new
  transcripts", or similar. Searches Gmail for emails tagged in the subject line, extracts
  the transcript from the body, structures it into a dated call file, saves a master copy,
  routes a copy to the matching project folder automatically, and marks each email as done.
  Skips anything already processed.
---

# Process Email Transcripts

Pull unprocessed tagged emails from Gmail, structure each one, save a master copy, copy it
to the matching project folder, and mark it done. The master copy is what stays as the
cross-project log — see [Cross Account Rollup](../../cross-account-rollup/) for what that
unlocks once several projects are logged this way.

This is a Claude Code skill — it needs Gmail connected (an MCP connector, or equivalent
email access) and a place to write files. If you don't have that set up, use the manual
path in `../setup.md` instead: paste transcripts in one at a time.

---

## Before you begin

Load these — required every run:

- your `projects.md` (the known-projects list from `../rules.md`) — this doubles as the
  routing table: each entry names a project and the folder it routes to
- the tracker file, e.g. `.email-tracker` — one processed email ID per line
- the last-processed-date marker, e.g. `.last-processed-date` — narrows the search window

If either tracker file doesn't exist yet, create it empty. Treat a missing
`.last-processed-date` as "search unbounded" for this first run only.

---

## Step 1 — Search for tagged emails

Pick a subject tag once and use it consistently — e.g. `#TX:`. Search:

```
subject:#TX: after:<last-processed-date minus a few days buffer>
```

The buffer covers late-arriving or out-of-order emails. Omit the `after:` filter entirely on
the first run. Collect every matching thread. If none are found, say so and stop.

---

## Step 2 — Filter out anything already processed

Never eyeball the tracker file, even if it looks short enough to scan. For each thread
found in Step 1, do an explicit, mechanical lookup — e.g. `grep -Fxq "<thread_id>"
.email-tracker` — and skip anything that matches. If everything found is already processed,
say so and stop.

---

## Step 3 — Extract the transcript and its metadata

For each remaining email:

- **From the subject line** (format: `#TX: <description> <date>`): pull the description and
  the date, converting to `YYYY-MM-DD`.
- **From the body:** the transcript text, treated exactly as if it had been pasted in
  directly — no edits.

If the date is missing from the subject, check the body next. If it's still unclear, this
is a real human-gate case (see `../rules.md`) — flag it and ask before doing anything else
with that email.

---

## Step 4 — Structure the call file

Build the record in the output format from `../rules.md` (`PROJECT / DATE / SUMMARY /
ACTION ITEMS / FOLLOW UPS`). Save it to your master log location — one file per call, named
something like `YYYY-MM-DD-<short-slug>.md` — before doing any routing. This master copy is
what stays put permanently, regardless of where the routed copy ends up.

---

## Step 5 — Route a copy to the matching project folder

Check the **subject line first**, then the **transcript body**, against your `projects.md`
routing table — stop at the first match:

- **Clean match** → copy the structured file into that project's folder.
- **Genuinely matches two known projects** → copy to *both* folders and note the overlap in
  the run summary (Step 7). This is not a stop-and-ask case — see `../rules.md`.
- **No match at all** → file to an unrouted/inbox location and flag it in the summary so a
  person can place it manually.
- **Empty, clearly not a transcript, or undated with no way to infer a date** → this is the
  real human-gate case. Flag it and ask, rather than guessing or filing anywhere.

**Copy, never move** the master file. Only the routed copy travels; the master log entry
from Step 4 stays exactly where it was saved.

---

## Step 6 — Update the trackers

Append each successfully processed email's thread ID to the tracker file, one per line.
Overwrite the last-processed-date marker with the most recent email date seen this run —
this is what narrows next run's search in Step 1.

---

## Step 7 — Report results

```
Transcripts processed: <N>
  ✓ <slug>.md  →  <project folder>
  ✓ <slug>.md  →  <project A folder> + <project B folder>  (cross-project overlap, noted)
  ✓ <slug>.md  →  <unrouted inbox>  ⚠ no project match found

Already processed (skipped): <N>

Flagged for review: <N>
  ⚠ "<subject line>" — <reason, e.g. no date and none inferable>
```

---

## Rules

- Never reprocess an email already in the tracker.
- Never modify raw email content — extract as-is, then structure.
- If a transcript body is empty or obviously not a transcript, flag it rather than guessing.
- Cross-project overlap copies to both and gets noted — it does not stop the run.
- Copy, don't move, the master file.
