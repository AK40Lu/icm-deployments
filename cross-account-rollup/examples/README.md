# Examples — a sanitized portfolio

Four accounts, deliberately not all the same shape:

- **[`accounts/client-a/`](accounts/client-a/)** — a flat five-section account, on track,
  has a `budget.md`
- **[`accounts/client-b/`](accounts/client-b/)** — a flat five-section account with no
  `budget.md` at all, to show what "excluded from financial answers" actually looks like
- **[`accounts/client-c/`](accounts/client-c/)** — a flat account that's small in dollar
  terms but running hot relative to its own forecast
- **[`accounts/project-d-capital-program/`](accounts/project-d-capital-program/)** — not
  flat at all: a full nested [AEC](../../aec/) deployment, with its own discipline folders
  and a `budget.md` per discipline instead of one at the account root

Then:

- **[`portfolio-forecast-example.md`](portfolio-forecast-example.md)** — one query across
  all four, ranking by variance rather than size, correctly excluding Client B, and
  aggregating Project D's three discipline budgets into one account-level number without
  losing the breakdown.

This is the card that combines the other three: an "account" here can be as simple as a
client folder fed by [Meeting Intake & Routing](../../meeting-intake/), or as complex as an
entire [AEC](../../aec/) capital program with its own internal rollup. The mechanism doesn't
change — only how deep it has to walk to find a conforming unit.
