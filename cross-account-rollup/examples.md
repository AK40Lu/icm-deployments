# Examples

Sanitized, structurally real.

## Query

> "Which clients are waiting on something right now?"

## Folders read (excerpt)

**Client A — open questions:** "Waiting on the contractor's revised quote, sent 2026-08-04."

**Client B — open questions:** none listed.

**Client C — active work:** "On hold pending client's internal budget approval."

**Client D** — folder found, but missing the **open questions** section entirely.

## Answer

```
Waiting on something:
- Client A: contractor's revised quote (requested 2026-08-04, 9 days ago)
- Client C: client's own internal budget approval (no date given)

Excluded from this answer: Client D — folder is missing the "open questions" section, so it
can't be reliably checked. Worth fixing that folder's structure before the next query.

Not waiting on anything: Client B — no open items listed.
```

Note what this answer does: attributes each finding to its source, flags the
non-conforming folder by name instead of silently dropping it, and doesn't blend Client A's
and Client C's very different kinds of "waiting" into one vague statement.

## Full trace — budget and staffing across a real portfolio

This card is where the other three combine: an account can be a simple client folder, or an
entire nested [AEC](../aec/) capital program with its own discipline structure. See
**[`examples/`](examples/)** for a sanitized 4-account portfolio — 3 flat, 1 nested — plus a
worked `skill/portfolio-forecast/` query that ranks accounts by budget variance (not size),
correctly excludes an account with no budget data, and aggregates a nested account's
per-discipline budgets into one number without losing the breakdown.
