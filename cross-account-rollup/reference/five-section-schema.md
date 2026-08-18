# The five-section schema

The precondition every client/account folder needs before a rollup can read it. Doesn't
require any particular tool — a single markdown file per client is enough.

```
# <Client Name> — Context

## Current State
Where things stand right now, in a few sentences. Overwritten each update, not appended to.

## Active Work
What's actively in motion — tasks, deliverables, anything with a next step attached.

## Recent Decisions
What's been decided recently and why (see the AEC pattern's entry format for a stricter
version of this if the decisions are complex enough to warrant it).

## Open Questions
Anything unresolved that someone is waiting on — internally or from the client/account
itself. This is usually the section a rollup query cares about most.

## Rules Active
Anything specific to how this client/account should be handled — and these rules can and
should be changed as things change; flexibility here is expected, not a deviation from the
schema.
```

## Why exactly five, and why these

Fewer sections and you lose the distinction between "what's happening" (Active Work) and
"what's blocked" (Open Questions) — the two things a rollup query usually needs to tell
apart. More sections and updating a folder after a session stops taking minutes, which is
the entire reason this stays maintainable across four or five real engagements.

## Keeping folders conforming

Section names must match exactly — a rollup checking for "Open Questions" won't find
"Outstanding Items" even though a person would recognize them as the same thing. If a
section doesn't apply to a given client, leave it present but empty or marked "none," rather
than omitting it — an absent section reads as non-conforming, not as "nothing to report."
