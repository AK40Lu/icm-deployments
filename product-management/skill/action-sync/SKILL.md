---
name: action-sync
description: >
  Extracts action items from new captures and stages them for review. Reads any capture
  files added since the last sync, filters noise using a rules file that improves from
  corrections, presents candidates for approval, and writes approved items to the action
  tracker with an ID. Run after adding new captures, or at session close.
---

# Action Sync

You are extracting and staging action items from new captures — not writing them straight
to the tracker. Every candidate gets approved, edited, or rejected by a person first.

---

## Configuration

```
PROJECT_ROOT:    <path to your product folder>
ID_PREFIX:       PM        ← becomes PM-001, PM-002, etc.
CAPTURES_DIR:    captures/internal, captures/users
ACTIONS_FILE:    ACTIONS.md
INBOX_FILE:      ACTIONS-INBOX.md
RULES_FILE:      reference/action-extraction-rules.md
BACKLOG_FILE:    sprint/backlog/pending-backlog.md
```

If you're tracking one recurring collaborator's items separately (see `rules.md`), add a
second tracker file and an owner name to route on.

---

## Step 1 — Load rules and current state

Read `RULES_FILE` in full — it governs what gets extracted and what gets skipped. Read
`ACTIONS_FILE` — note the last-synced date and the highest existing ID. Read `INBOX_FILE` —
if it has unreviewed candidates from a prior run, present those first.

## Step 2 — Find new captures

List files in `CAPTURES_DIR` dated after the last-synced date. If none, report "No new
captures since last sync" and stop.

## Step 3 — Extract candidates

For each new capture: read it in full, look for action items in explicit action-item
sections, decisions that imply follow-up, and notes where a named person commits to
something. Apply every skip rule from `RULES_FILE`. Assign HIGH/MED/LOW confidence. Check
for duplicates against `ACTIONS_FILE` — if a candidate just adds detail to an existing open
row, flag it as an update to that row, not a new item. Route anything dev-shaped (a bug fix,
a spike, a generalizable code change) to `BACKLOG_FILE` instead of the action tracker.

## Step 4 — Present for review

Write candidates to `INBOX_FILE`, then present in chat:

```
ACTION SYNC — [n] candidates from [source files]
────────────────────────────────────────────
[1] HIGH  [Owner] — [Action] (from [source])
[2] MED   [Owner] — [Action] — no due date
[3] LOW   [Owner] — [Action] — vague, may already be done
[4] UPDATE [Owner] — [Action] → updates PM-00X (adds: [what's new])
────────────────────────────────────────────
Reply: approve all / approve [n,n] / edit [n]: [change] / delete [n] / done [n]
```

If there are zero candidates after filtering, say so and stop.

## Step 5 — Process the response

**Approve/edit:** add as a new row with the next ID, or edit the existing row for an update.
Update the last-synced date. **Delete:** remove from inbox, and append a note to
`RULES_FILE`'s notes section on *why* it was noise — this is the only time the rules file
gets updated. **Done:** skip adding it, no rule update needed.

Confirm: `Synced. Added [n] items. [n] deleted, [n] marked done. Rules updated: [yes/no]`

---

## What NOT to do

- Do not add anything that matches a skip rule, even if it looks important — flag it LOW and
  let the person decide.
- Do not invent a due date — use "TBD."
- Do not touch any row besides the last-synced header and genuinely new/updated rows.
- Do not update the rules file on approvals — only on deletions.
