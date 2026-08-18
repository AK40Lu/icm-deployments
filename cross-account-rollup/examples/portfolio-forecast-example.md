# Portfolio forecast — worked query

**Question:** "What's our total forecast exposure right now, which accounts are furthest
off, and how many people are allocated across the portfolio?"

## What the skill reads

- `accounts/client-a/budget.md`
- `accounts/client-b/` — no `budget.md` found, excluded from financial answer
- `accounts/client-c/budget.md`
- `accounts/project-d-capital-program/budget/{environmental,structures,scheduling}.md` —
  summed into one account-level total

## Answer

```
TOTAL FORECAST: $1,005,000 across 3 accounts (Client B excluded — no budget.md on file)
TOTAL ACTUAL TO DATE: $632,300
TOTAL STAFFING: 10.5 FTE

FURTHEST OFF FORECAST (by variance, not by size):
1. Client C — 90% of forecast spent, phase 2 not started. Small account ($22K) but the
   ratio is the real signal.
2. Project D / Scheduling — 93% of forecast spent, program only partway through. Smallest
   line item in the program ($85K of $935K program total) but proportionally the tightest.
3. Client A, Project D / Environmental, Project D / Structures — all tracking close to
   expected pace for where each is in its timeline.

STAFFING BY ACCOUNT:
Client A: 1.5 FTE
Client C: 0.5 FTE
Project D (capital program): 9 FTE total — Environmental 3, Structures 5, Scheduling 1
Client B: excluded, no budget.md

EXCLUDED: Client B (no budget.md on file — everything else about this account still rolls
up normally, just not into the financial or staffing totals).
```

Notice the ranking is by variance, not dollar size — Client C's $22K account and Project
D's $85K scheduling line both rank above Project D's much larger environmental and
structures lines, because the question was "furthest off," not "biggest." This is also the
first place a nested account's internal breakdown (Project D's per-discipline numbers)
surfaces at the portfolio level without anyone having had to manually add three numbers
together.
