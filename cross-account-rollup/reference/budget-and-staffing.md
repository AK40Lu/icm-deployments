# Budget and staffing (optional)

Everything else in this pattern assumes accounts are read-only for the rollup — it surfaces
what's already written, it doesn't add data entry. Budget and staffing follow the same
rule: if you're already tracking a number somewhere, put it in this format so the rollup
can read it; if you're not already tracking it, this isn't asking you to start.

## The file

One `budget.md` per account, or per sub-unit if the account has sub-units (see "Mirroring
nested structure" below):

```
# Budget — <Account or discipline name>

FORECAST: <amount, or hours/FTE — whatever unit you actually track>
ACTUAL TO DATE: <amount>
STAFFING: <headcount or FTE allocation right now>
LAST UPDATED: <date>

## Notes
<optional — why there's variance, what's driving a staffing change, anything a number alone
doesn't explain>
```

## Mirroring nested structure

A flat account (a single client, a single product) gets one `budget.md` at its root. An
account that's itself composed of sub-units — an [AEC](../../aec/)-style capital program
with discipline folders, say — gets one `budget.md` per sub-unit, mirroring exactly the
folder structure that already exists for decisions and captures. The portfolio rollup then
aggregates: it doesn't need a separate top-level number for a nested account, it sums the
sub-units the same way it would read any other section.

This is the same conformance rule as everywhere else in this pattern: the shape has to
match for the rollup to trust it. A discipline with decisions and submittals but no
`budget.md` just gets excluded from the financial rollup specifically — everything else
about it still rolls up normally.

## What this answers once it's in place

- Total forecast exposure across active accounts, and how much of it is already spent
- Which accounts or disciplines are furthest off their forecast, not just which have the
  biggest numbers
- How many people are currently allocated across the portfolio, and where headcount is
  concentrated

See `skill/portfolio-forecast/` for the skill that reads this, and
`examples/portfolio-forecast-example.md` for a worked query.
