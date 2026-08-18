# Examples

Two worked runs. Sanitized — no real client names, structurally identical to a real case.

## Example 1 — clean match

**Known projects list includes:** `Riverside Renovation`, `Fielding & Co`, `Personal —
Coaching OS`

**Incoming email subject:** `Riverside Renovation — walkthrough call`

**Transcript excerpt:** *"...so the tile delivery is pushed to the 14th, we still need to
confirm the electrician's schedule, and I owe them a follow up on the permit status..."*

**Match:** subject line resolves immediately to `Riverside Renovation`. No need to scan the
body.

**Output:**

```
PROJECT: Riverside Renovation
DATE: 2026-08-11
SUMMARY: Walkthrough call covering tile delivery timeline and outstanding electrician
scheduling.
ACTION ITEMS: Confirm electrician's schedule
FOLLOW UPS: Update client on permit status
```

## Example 2 — genuine cross-project overlap (auto-resolved, not a gate)

**Known projects list includes:** `Riverside Renovation`, `Fielding & Co`

**Incoming email subject:** `quick call`

**Transcript excerpt:** *"...yeah so following up on the change order for Riverside, and
while I had you, Fielding also wants the same fixture swap on their unit..."*

**What happens:** the subject line gives nothing to match against, but the body genuinely
covers two known projects — not a passing mention, the call is actually about both. Per
`rules.md`, this does not stop for a person. It files to both.

**Output:**

```
PROJECT: Riverside Renovation + Fielding & Co (cross-project overlap, filed to both)
DATE: 2026-08-12
SUMMARY: Change order follow up for Riverside; same fixture swap requested for Fielding's
unit during the same call.
ACTION ITEMS: Confirm fixture swap pricing for both units
FOLLOW UPS: —
```

This also shows up in the run summary as a noted overlap, so the person can catch it later
if it turns out to be wrong.

## Example 3 — hits the real human gate

**Incoming email subject:** (blank — the recording app failed to name it)

**Transcript excerpt:** *(empty — the recording didn't capture anything usable)*

**What happens:** no subject to match, no body to scan, and no date to infer from anywhere.
This is one of the two real gate conditions — the assistant cannot proceed at all, not just
ambiguously.

**Assistant response:**

> This one came through empty — no transcript content and nothing in the subject line to
> even guess a project from. Can you confirm what this call was, or should I discard it as a
> failed recording?

The person answers, the assistant files accordingly or discards it. Nothing gets guessed.
