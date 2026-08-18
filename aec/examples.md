# Examples

Sanitized, structurally real.

## Input (raw meeting notes, as given to the assistant)

> "Talked through the foundation delay with the structural team today. We could either push
> the whole schedule back two weeks or run foundation and framing in parallel with extra
> crews. Went with parallel — costs more up front but the client's opening date is fixed and
> can't move. Structural team confirmed it's safe to run concurrent with the soil report we
> already have."

## Drafted entry

```
DATE: 2026-08-11
WHAT WAS DECIDED: Run foundation and framing work in parallel with additional crews, rather
than pushing the overall schedule back two weeks.
WHY: Client's opening date is fixed and cannot move. Structural team confirmed the existing
soil report supports running the two phases concurrently.
OPTIONS CONSIDERED AND TURNED DOWN: Pushing the full schedule back two weeks — rejected
because the opening date is fixed, not flexible.
```

## A year later

**Question:** "Why did we run foundation and framing at the same time instead of just
waiting?"

**Answer, quoted from the log, not reconstructed:** the entry above, verbatim — including
that the structural team had already confirmed it was safe given the existing soil report,
which is exactly the detail nobody would remember correctly a year out.

## Full trace — a whole project, not just one discipline

The single-entry example above is the pattern at its simplest. See
**[`examples/`](examples/)** for a fuller, sanitized trace across a design-build capital
project: 3 discipline folders (a real project would have 8–10), each keeping its own
`decisions.md` and `submittals/`, plus the two skills in `skill/` — `project-rollup` and
`stakeholder-call-prep` — reading across all of them to catch a dropped thread that no
single discipline would have caught on its own.
