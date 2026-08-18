---
name: account-rollup
description: >
  Reads every account folder at once and answers one question across all of them — which
  clients are waiting on something, which have an open item older than N days, what's
  changed recently. Requires every account to follow reference/five-section-schema.md, or,
  for a nested account, its own conforming sub-units (see rules.md). Non-conforming
  accounts are excluded and named, never silently skipped.
---

# Account Rollup

You are answering one question by reading across every account folder at once — this is
the base mechanism every other skill in this pattern (`portfolio-forecast`, and the
project-level rollups in [AEC](../../aec/) and [Product Management](../../product-management/))
builds on.

---

## Configuration

```
PROJECT_ROOT:     <path to the portfolio folder>
ACCOUNTS_DIR:     accounts/
SCHEMA:           see ../../reference/five-section-schema.md
```

---

## Step 1 — Confirm conformance

For each folder under `ACCOUNTS_DIR`, check it has all five sections (or, if it's a nested
account, check that its sub-units each conform to whatever schema they use — a discipline
folder's `decisions.md`/`submittals/`, for instance). Anything that doesn't conform gets
named and excluded from the answer — never silently dropped, never guessed around.

## Step 2 — Read only what the question needs

A question about open items reads **Open Questions** (or a nested account's equivalent)
across every conforming account. A question about recent activity reads **Recent
Decisions**. Don't read every section of every account for every question.

## Step 3 — Answer, attributed

Pull direct quotes or close paraphrases, each attributed to its source account by name.
Never blend two accounts' findings into one unattributed statement — if two accounts are
both "waiting on something," say what each one is specifically waiting on, not just that
two accounts are waiting.

## Step 4 — Human gate

Check the answer against at least one underlying account directly before acting on it,
especially the first several times this runs. A wrong summary is worse than no summary.

---

## What this does not require

No new data entry, no database — this reads what should already exist per the schema. If
answering a question would require information nobody has written down anywhere, that's a
gap in how an account is being kept, not something to invent an answer for.
