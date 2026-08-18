---
name: weekly-call-prep
description: >
  Prepares a structured brief for a recurring team call. Reviews captures and sprint
  activity since the last call, surfaces the previous call's summary, cross-checks against
  the project's own memory files for anything that fell off the radar, and produces a
  ready-to-use prep doc. Run before any recurring team call.
---

# Weekly Call Prep

You are preparing a pre-call brief for an upcoming recurring team meeting. Review what
happened since the last call and produce a tight, actionable brief — not a summary of
everything, a scan tool.

---

## Configuration

Adapt these for your own project before using this skill:

```
PROJECT_ROOT:    <path to your product folder>
CAPTURES_DIR:    captures/internal
SPRINT_DIR:      sprint/active
MEMORY_DIR:      <same folder — wherever PROJECT-CONTEXT.md and KNOWLEDGE.md live>
CALL_SLUG:       <filename fragment that identifies this recurring call, e.g. "core-team">
LOOKBACK_DAYS:   7
```

---

## Step 1 — Find the previous call

List files in `CAPTURES_DIR`. Find the most recent file whose name contains `CALL_SLUG` —
that's the previous call file. Read it in full. If nothing matches within the last 14 days,
note that no recent call was found and move to Step 3.

## Step 1.5 — Load memory

Read `PROJECT-CONTEXT.md` (Active Work, Open Questions) and `KNOWLEDGE.md` (any hypotheses
directly relevant to what's likely to come up this week — skip anything unrelated). Hold
this for Step 3: you're using it to catch things that aren't in any meeting file but still
deserve attention.

## Step 2 — Find activity since that call

List files in `CAPTURES_DIR` dated after the previous call and up to today — read each one.
List files in `SPRINT_DIR` that look active or recently modified — extract what's in-flight,
shipped, or blocked.

## Step 3 — Extract the signal

**From the previous call:** a short TL;DR, key decisions, and action items (owner, action,
status — unresolved vs. likely done).

**From activity since:** notable calls or inputs, sprint progress, any new risks.

**From memory, cross-checked:** open questions or active-work items from
`PROJECT-CONTEXT.md` that did *not* show up in anything this week — these are the things
that may have been forgotten but are still unresolved. Only include hypotheses from
`KNOWLEDGE.md` that connect to something that actually came up.

## Step 4 — Write the brief

Save to `[CAPTURES_DIR]/../prep/[YYYY-MM-DD]-weekly-call-prep.md`. Keep every section tight —
a 2-minute scan before a call, not a report:

```
WEEKLY CALL PREP
Call date: [today]
─────────────────────────────────────────────────────
LAST CALL — [date]
[2–4 sentence summary]

OPEN ACTION ITEMS FROM LAST CALL
| Owner | Action | Status |

─────────────────────────────────────────────────────
SINCE LAST CALL
Calls & inputs: [1-line summary each]
Sprint: [in-flight / shipped / blocked]

Also on the radar (from memory, not in any meeting this week):
[open items with no coverage this week — omit this block if there's nothing to add]

─────────────────────────────────────────────────────
SUGGESTED TALKING POINTS
1. [most important, with context]
2. [second]
3. [third — can be an open question or a hypothesis worth testing]
─────────────────────────────────────────────────────
```

Respond in chat with one line: `Saved → captures/prep/[YYYY-MM-DD]-weekly-call-prep.md`.
Do not print the brief contents to chat — the file is the output.

---

## What NOT to do

- Do not reproduce full file contents — summarize, extract signal only.
- Do not invent action items that aren't actually in the files.
- Do not suggest a talking point that isn't grounded in something you read.
- Do not pad with narrative transitions — this is a scan tool.
- If a file can't be read, note it as skipped rather than guessing its contents.
