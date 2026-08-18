---
name: stakeholder-call-prep
description: >
  Prepares a structured brief for a recurring stakeholder call by pulling activity across
  every discipline folder since the last call. Same mechanism as Product Management
  Intelligence's weekly-call-prep, scoped to a capital project's disciplines instead of one
  product's captures. Run before any recurring stakeholder or steering call.
---

# Stakeholder Call Prep

You are preparing a pre-call brief across an entire project's disciplines — not one
discipline's update, the rolled-up picture.

---

## Configuration

```
PROJECT_ROOT:      <path to the project folder>
DISCIPLINES_DIR:   disciplines/
CALL_SLUG:         <filename fragment identifying this recurring call, e.g. "stakeholder">
LOOKBACK_DAYS:     7 (or whatever the call cadence actually is)
```

---

## Step 1 — Find the previous call

Search every discipline's `captures/` for the most recent file matching `CALL_SLUG`. Read
it. If none exists in the lookback window, note that and continue.

## Step 2 — Pull activity since that call, across every discipline

For each discipline folder: new captures since the previous call, any new or updated
`decisions.md` entries, and any `submittals/` with new correspondence.

## Step 3 — Extract the signal, by discipline

For each discipline with activity: what happened, what got decided, what submittal status
changed. For disciplines with *no* activity since the last call, say so explicitly — silence
from a discipline that usually has weekly activity is itself a signal worth flagging.

## Step 4 — Write the brief

```
STAKEHOLDER CALL PREP
Call date: [today]
─────────────────────────────────────────────────────
LAST CALL — [date]
[summary]

SINCE LAST CALL, BY DISCIPLINE
Environmental: [activity, or "no activity logged — worth checking"]
Structures: [activity]
Scheduling: [activity]
...

SUBMITTALS NEEDING ATTENTION
[any submittal with status Rejected, Resubmit Requested, or no correspondence in 14+ days]

STALLED ITEMS (14+ days, no progress)
[pulled from project-rollup's stalled check]

SUGGESTED TALKING POINTS
1. [most important, with context]
2. [second]
3. [third]
─────────────────────────────────────────────────────
```

Save it, don't print it to chat — confirm with the file path only.

---

## What NOT to do

- Do not skip a discipline just because it has nothing new — report the silence.
- Do not blend two disciplines' updates into one paragraph — keep them attributed.
- Do not invent a talking point that isn't grounded in something actually read.
