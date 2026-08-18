# Setup

## 1. Get every folder onto the same schema first

Before anything else, every client/account folder needs the same five sections — see
`reference/five-section-schema.md`. This is the one prerequisite that actually matters; skip
it and nothing downstream works.

## 2. Keep each folder updated as you already do

No new habit required beyond what `01_intake/README.md` already describes — update the
relevant section after each real session, in minutes, the way you'd already want to for your
own reference.

## 3. Start small, manually, before automating

With 4 or 5 folders, a genuine test of this pattern is opening all of them and answering one
real recurring question by hand, using the rules in `rules.md` as if you were the assistant.
This proves the pattern works before any tooling gets built.

## 4. When ready to automate

Copy `skill/account-rollup/` into your own `.claude/skills/`, or open a Claude Project
(claude.ai → Projects) and add `identity.md`, `rules.md`, `examples.md`,
`reference/five-section-schema.md`, and read access to your actual account folders.

Ask it the question you were answering by hand. Check the answer against the source folders
the first several times — this is the human gate, not a one-time step.

## 5. Optional — add budget and staffing once the basics are trusted

Once the text rollup is working and you trust it, add a `budget.md` per account (or per
sub-unit, for a nested account like a capital program — see
`reference/budget-and-staffing.md`) and copy `skill/portfolio-forecast/` into
`.claude/skills/`. This answers total forecast exposure, which accounts are furthest off
(by variance, not size), and how many people are allocated across the portfolio. See
`examples/` for a full worked portfolio, including one nested account.

## What "done" looks like

A question that used to mean opening every folder by hand takes one query, and you still
trust the answer because you've checked it against the source enough times to know it's
reading correctly.
