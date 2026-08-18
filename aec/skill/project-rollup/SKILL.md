---
name: project-rollup
description: >
  Reads every discipline folder on the project at once and answers a PM's question across
  all of them — last decision on a topic, submittal status, what's stalled. Triggers when
  the PM asks something like "when was the last update on <topic>" or "what's the status of
  submittal <X>". Requires every discipline folder to follow the schema in
  reference/discipline-folder-schema.md.
---

# Project Rollup

You are answering one PM question by reading across every discipline folder at once —
the same mechanism as [Cross Account Rollup](../../../cross-account-rollup/), applied to
disciplines within a single project instead of separate clients.

---

## Configuration

```
PROJECT_ROOT:      <path to the project folder>
DISCIPLINES_DIR:   disciplines/
SCHEMA:            see ../../reference/discipline-folder-schema.md
```

---

## Step 1 — Confirm every discipline folder conforms

Before answering anything, check that each folder under `DISCIPLINES_DIR` has `captures/`,
`decisions.md`, and `submittals/` in the expected shape. Any folder that doesn't gets
excluded from the answer, named explicitly — never silently skipped.

## Step 2 — Read what the question actually needs

Not everything, every time. A question about a decision reads `decisions.md` across
disciplines. A question about a submittal reads `submittals/`. A general status question
reads both, plus recent `captures/`.

## Step 3 — Answer, attributed

Pull direct quotes or close paraphrases, each attributed to the discipline they came from.
Never blend two disciplines' answers into one unattributed statement — "structures says X,
environmental says Y" stays visible as two separate facts, even if they're related.

Examples of what this answers:

- *"When was the last decision on the culvert design?"* — reads `structures/decisions.md`
  (or wherever that decision actually lives) and quotes the entry directly.
- *"What's the status of the wetlands permit submittal?"* — reads
  `environmental/submittals/` for the matching file and reports its current status plus the
  most recent correspondence entry.
- *"What's stalled right now?"* — scans every discipline's `decisions.md` and `submittals/`
  for anything open with no activity in the last 14 days (same stalled-detection idea as
  [Product Management Intelligence](../../../product-management/)'s action tracking).

## Step 4 — Human gate

Before acting on a surfaced answer — especially early on — check it against at least one
underlying discipline folder directly. The same reasoning as Cross Account Rollup: a wrong
summary is worse than no summary, and this is a program with real budget and schedule
consequences riding on the answer being right.

---

## What this does not require

No new data entry beyond disciplines actually keeping `decisions.md` and `submittals/`
current — which is the same habit `01_capture/` and `02_review/` already ask for. This skill
adds nothing to anyone's workload; it only reads what should already exist.
