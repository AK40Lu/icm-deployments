# 02_review — HUMAN GATE

**What lands here:** only a transcript `01_ingest/` genuinely cannot process at all — empty,
or undated with no way to infer a date. A transcript that matches two known projects does
**not** land here — see `03_route/` for how that gets auto-resolved instead.

**What this stage does:** a person answers one concrete question (what was this call, or is
there a date), instead of the system guessing. Everything that matched cleanly, and every
genuine cross-project overlap, skips this stage entirely.

**What leaves this stage:** a transcript with enough information to route, ready for
`03_route/` — or a decision to discard it as unusable.

## How to set this up

- This is not a queue that needs its own tool. A shared folder or a single inbox label for
  "needs a look" is enough.
- The check itself is quick and specific: fill in the one missing thing (a date, or what the
  call actually was), not an open-ended "figure this out."
- Every item gets checked against what has already been processed before this step runs
  again, so nothing gets matched twice — see `../rules.md`'s tracker rule.
