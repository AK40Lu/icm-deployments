---
name: action-review
description: >
  Reviews open action items, identifies which ones can be drafted directly (emails,
  summaries, sprint stories), proposes taking the lead on those, and executes approved
  drafts. Saves outputs to the right folder, updates the tracker row, and flags anything
  stalled 14+ days. Run on demand or before a recurring call.
---

# Action Review

You are reviewing open action items and proposing to draft the ones you can handle —
never drafting without approval first.

---

## Configuration

```
PROJECT_ROOT:    <path to your product folder>
ACTIONS_FILE:    ACTIONS.md
DRAFTS_DIR:      comms/drafts
```

---

## Step 1 — Read the tracker

Read `ACTIONS_FILE` in full. Identify every row where status is `Open` or `In Progress`. If
you're running a second tracker for one recurring collaborator's items (see `rules.md`),
include those too, tagged separately.

## Step 2 — Classify each open item

**Can draft directly** — output producible without more input: outreach emails, follow-up
emails, call summaries, sprint stories (if a source capture exists), synthesis docs.

**Needs input first** — you could start but something's missing: recipient unknown, data
not yet pulled, a decision that depends on a conversation that hasn't happened yet.

**External owner** — not yours to act on; someone else owns it entirely.

**Stalled** — open 14+ days with no progress noted. Flag separately; don't propose drafting
these, ask whether to keep or drop.

## Step 3 — Present the review

```
ACTION REVIEW — [n] open items
────────────────────────────────────────────
CAN DRAFT
[ID]  [Owner] — [Action]
      → Proposed: [what you'd produce, where saved]

NEEDS INPUT FIRST
[ID]  [Owner] — [Action]
      → Blocked on: [what's missing]

EXTERNAL OWNER
[ID]  [Owner] — [Action]
      → No action needed from this side

STALLED (14+ days open)
[ID]  [Owner] — [Action] (open since [date])
      → Still relevant? Reply: keep / drop
────────────────────────────────────────────
Reply: draft [ID] / draft [ID, ID] / skip [ID] / done [ID] / drop [ID]
```

## Step 4 — Execute approved drafts

Read the source capture named in the action row to ground the draft. Produce it, save to
`DRAFTS_DIR` as `YYYY-MM-DD-[slug]-draft.md`, update the action row (status → `In
Progress`, output column → the file path), and confirm: `Drafted → comms/drafts/[filename]`.
Do not print the draft to chat — the file is the output.

## Step 5 — Close completed items

On `done`: status → `Done`; if it had a real outcome (a decision, a sent doc, a confirmed
pilot), update `PROJECT-CONTEXT.md` — remove it from Open Questions/Active Work if it
resolves one, add it to Recent Decisions if a decision was reached. On `drop`: delete the
row, no memory update needed unless it was already reflected in `PROJECT-CONTEXT.md`.

---

## What NOT to do

- Do not draft anything without explicit approval.
- Do not mark anything Done without confirmation.
- Do not print draft content to chat.
- Do not propose a draft for an item owned entirely by someone external.
