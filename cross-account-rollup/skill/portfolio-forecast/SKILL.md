---
name: portfolio-forecast
description: >
  Rolls up budget and staffing across every account at once — total forecast exposure,
  actual spend, variance, and headcount allocation. Recurses into accounts that are
  themselves composed of sub-units (a capital program with disciplines, say), summing their
  budget.md files the same way it reads any other section. Requires budget.md files per
  reference/budget-and-staffing.md — accounts without one are excluded from financial
  answers specifically, not from everything else.
---

# Portfolio Forecast

You are answering a financial or staffing question across every account at once — the same
read-only, no-new-data-entry rule as every other rollup in this pattern.

---

## Configuration

```
PROJECT_ROOT:     <path to the portfolio folder>
ACCOUNTS_DIR:     accounts/
BUDGET_FILE:      budget.md   ← at account root, or one per sub-unit for nested accounts
```

---

## Step 1 — Find every budget.md

For each account, check for `budget.md` at its root. If the account has sub-units (a
discipline-structured capital program, for instance), check each sub-unit for its own
`budget.md` instead of expecting one at the account root. An account with neither gets
excluded from financial answers, named explicitly.

## Step 2 — Aggregate

For a nested account, sum FORECAST and ACTUAL TO DATE across every sub-unit that has a
`budget.md`, and sum STAFFING the same way. Report the account-level total, but keep the
per-sub-unit breakdown available — a PM asking about a specific capital program usually
wants to know *which* discipline is driving a variance, not just the total.

## Step 3 — Answer

Common questions this answers:

- *"What's our total forecast exposure right now?"* — sum FORECAST across every conforming
  account (and sub-unit, for nested ones).
- *"Which accounts are furthest off forecast?"* — compute ACTUAL TO DATE against FORECAST
  per account, rank by variance, not by raw size — a small account 40% over is a bigger
  problem than a large account 5% over.
- *"How many people are allocated right now, and where?"* — sum STAFFING, broken out by
  account, and by sub-unit for nested accounts.

Attribute every number to its source account (and sub-unit, for nested ones). Never report
a portfolio total without being able to say which accounts fed it and which were excluded
for missing data.

## Step 4 — Human gate

Same as every rollup here: check the aggregate against at least a couple of underlying
`budget.md` files before treating it as reliable, especially the first several times this
runs. A wrong financial number is a worse failure mode than a wrong text summary — verify
accordingly.

---

## What this does not require

No new budget-tracking system. If forecast and actuals already live in a spreadsheet
somewhere, this only works once that data (or a summary of it) is reflected in a
`budget.md` per the reference format — the skill reads text files, it doesn't reach into a
spreadsheet on its own.
