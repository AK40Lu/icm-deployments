# Rules

## Entry format (required fields)

Every entry needs all four, or it isn't done:

```
DATE: <the day of the meeting/decision, not the day it was written up>
WHAT WAS DECIDED: <one or two sentences, plain>
WHY: <the actual reasoning — this is the field people skip and the one that matters most>
OPTIONS CONSIDERED AND TURNED DOWN: <even one line each — "considered X, ruled out because Y">
```

An outcome without WHY and OPTIONS CONSIDERED is a symptom of the thing this pattern exists
to fix, not a complete entry.

## Timing

Draft the entry the same day if at all possible, within twenty four hours at the absolute
latest. If more than a day has passed since the meeting, say so when presenting the draft —
memory degrades fast, and a stale draft is a different (weaker) kind of evidence than a
same-day one.

## Human gate (`02_review`)

The approver's job is to confirm accuracy, not compose. If a draft requires meaningful
rewriting rather than a quick correction, the capture step needs more from whoever attended
the meeting — flag that pattern rather than absorbing it into a heavier review process.

## Precedent (`03_precedent`)

Entries accumulate as-is, in date order, one file or one running log per program. When
answering a "why did we decide X" question later, quote the entry directly — don't
paraphrase or reconstruct from memory even if you (the assistant) drafted the original.

## At project scale — multiple disciplines, one PM view

On a large capital project this pattern runs once per discipline, not once for the whole
program — see `reference/discipline-folder-schema.md` for the exact shape each discipline
folder needs (`captures/`, `decisions.md`, `submittals/`). A PM-level rollup (see
`skill/project-rollup/`) then reads across all of them, the same conformance rule as Cross
Account Rollup: a discipline folder that doesn't match the schema gets excluded from an
answer and named explicitly, never silently skipped.

A rollup answer should surface dropped threads across disciplines, not just within one —
see `examples/project-rollup-query-example.md` for a case where a scheduling discipline's
own follow-up commitment on another discipline's submittal went overdue, and neither
discipline's own log would have caught that on its own.
