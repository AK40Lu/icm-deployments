# Folder shape

The real shape this pattern grows into once it's actually running day to day. `rules.md`
describes this as three loose categories to start (`calls/`, `shipped/`, `feedback/`) — that
still works fine for getting started. This is what it looks like once it matures.

```
your-product/
├── captures/
│   ├── internal/        — team calls, standups, backlog grooming, planning sessions
│   ├── users/            — user research calls, one-on-one feedback sessions
│   ├── feedback/         — written feedback, survey responses, usage summaries
│   └── prep/             — generated pre-call briefs (see skill/weekly-call-prep/)
├── sprint/
│   ├── active/           — in-flight sprint stories, planning docs
│   └── backlog/          — proposed stories not yet scheduled
├── comms/
│   ├── drafts/           — anything drafted but not yet sent
│   └── sent/             — a record of what actually went out
├── leadership-updates/
│   ├── decks/            — the actual slides/docs presented
│   └── inputs/           — raw material a deck or update gets built from
├── outreach/             — a running record of outreach activity and its own light context file
├── ACTIONS.md            — the action item tracker (see rules.md's ID convention)
├── ACTIONS-INBOX.md      — staging area for candidates awaiting approval (see skill/action-sync/)
└── PROJECT-CONTEXT.md / KNOWLEDGE.md   — the same two memory files every project in this
                                            arc uses (see Cross Account Rollup's five-section
                                            schema for the shape these should take)
```

## Why five destinations, not three

`captures/` is where everything lands first — this is `01_gather/`. From there, three
different things can happen to what got captured, and they're different enough to deserve
separate homes rather than one undifferentiated `shipped/` folder:

- Something becomes **sprint work** (a story, a backlog item) — goes to `sprint/`
- Something becomes **outbound communication** (a stakeholder update, an outreach email) —
  goes to `comms/`
- Something is specifically for a **recurring leadership/steering audience** — goes to
  `leadership-updates/`, kept separate from general `comms/` because that audience gets a
  different format (decks, not emails) and a different cadence

`outreach/` stays its own thing because it tracks ongoing relationship activity, not
one-off drafts — it's a log, not a folder of documents.

## What doesn't need this much structure yet

If you're just starting, don't build all five folders on day one. Start with the three
categories in `rules.md` and let this shape emerge once you notice you're already
mentally sorting things into "this is dev work" vs. "this is a stakeholder ask" vs. "this
needs a deck." That's the signal you're ready for the fuller shape.
