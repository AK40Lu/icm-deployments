# Rules

## Precondition

Every client folder must use the same five sections (see
`reference/five-section-schema.md`). This is not optional or approximate — the rollup only
works because reading is uniform across every folder. A folder that varies gets flagged
before it's included in any answer.

## Query format

A question names what's being asked, across "all accounts" or "all clients" implicitly —
you don't need to name each one:

> "Which clients are waiting on a broker, a contractor, or a slow reply right now?"

> "Which accounts have an open question older than two weeks?"

## Answering

1. Read every conforming folder's relevant section(s) — usually **active work** and **open
   questions**, sometimes **current state**.
2. Pull direct quotes or close paraphrases, attributed to the specific client/account they
   came from. Never blend findings from two folders into one unattributed statement.
3. If a folder is missing or doesn't conform to the schema, name it explicitly as excluded
   from the answer, rather than silently leaving it out.

## Human gate (`02_index`)

Before acting on a surfaced answer, a person checks it against at least one underlying
folder, especially the first few times the rollup runs — the same way you wouldn't trust a
summary of a book you haven't skimmed yourself, at least the first time.

## What this does not require

No new data entry, no separate database, no changes to how folders are already maintained
beyond conforming to the five sections. If it starts requiring extra steps to keep folders
rollup-ready, that is a sign the schema isn't being followed consistently, not that the
rollup needs to get smarter about parsing inconsistency.

## Accounts can themselves be nested

Not every account is a flat five-section folder. An account can be an entire
[AEC](../aec/)-style capital program with its own discipline folders, each keeping its own
decisions and submittals. The rollup treats this the same way — it just walks one level
deeper to find the conforming unit (a discipline, in that case) instead of finding it at the
account root. Budget and staffing follow the same rule — see
`reference/budget-and-staffing.md` and `skill/portfolio-forecast/`.
