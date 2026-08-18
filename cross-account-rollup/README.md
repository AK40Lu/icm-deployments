# Cross Account Rollup

**Every client file already has the answer. This reads them all at once.**

The same structured folder that turns a call into a routed record, or a sprint into a
stakeholder update, is exactly what makes a rollup like this possible. Every client folder
keeps the same five sections. A rollup is just a way of reading all of those files at once
and pulling out the answer, the same way a librarian who has actually read every book on the
shelf can tell you which ones mention a certain topic, instead of you pulling every book down
yourself.

**Status: buildable now, not yet live** — this pattern describes what a rollup requires, not
a running system.

## Start here

- **[`identity.md`](identity.md)** — what the assistant does and refuses to do
- **[`setup.md`](setup.md)** — get folders schema-conformant, then run it by hand before automating
- **[`rules.md`](rules.md)** — the query format, answering rules, and nested-account handling
- **[`examples.md`](examples.md)** — a worked query, plus a link to the full portfolio trace
- **[`reference/five-section-schema.md`](reference/five-section-schema.md)** — the exact schema every flat account needs
- **[`reference/budget-and-staffing.md`](reference/budget-and-staffing.md)** — the optional budget.md format for financial/staffing rollups
- **[`skill/`](skill/)** — `account-rollup` (the base mechanism) and `portfolio-forecast` (budget and staffing on top of it)
- **[`examples/`](examples/)** — a 4-account sanitized portfolio, 3 flat and 1 nested

## The stages

1. **[`01_intake/`](01_intake/)** — every client folder keeps its own current state, active work, and open questions, the same sections every time
2. **[`02_index/`](02_index/)** — `HUMAN GATE` — because every file follows the same structure, one rollup can read all of them at once without new data entry, a person still checks what it surfaces
3. **[`03_query/`](03_query/)** — a question like "which clients are waiting on something" runs across every account at once

Full write up: [v3ops.com/icm/cross-account-rollup](https://v3ops.com/icm/cross-account-rollup)
