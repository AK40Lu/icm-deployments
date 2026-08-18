# Setup

## 1. Pick one place entries live

A single running log file per program (dated entries, oldest or newest first, your call) is
enough to start. No database, no special tool — see `reference/capture-template.md` for the
literal template.

## 2. Get raw material to the assistant same day

Whatever you already do — meeting notes, a recording, a quick voice memo after the call —
get it to the assistant the same day. The value of this pattern depends entirely on same-day
capture; a week-later reconstruction is a different, weaker thing.

## 3. Start the assistant

Open a Claude Project (or Claude Code / Cowork session) and add:

- `identity.md`
- `rules.md`
- `examples.md`
- `reference/capture-template.md`
- your real running log, once it exists

## 4. Draft, then approve

Give it your raw meeting notes; it drafts the entry in the required format from `rules.md`.
Read it — a real read, since this is the one gate in the whole pattern — and approve or
correct.

## What "done" looks like

A year from now, someone asks why a call was made. The answer, and the reasoning behind it,
is already sitting in the log — nobody has to track down whoever was in the room.

## 5. At project scale — one folder per discipline

If this is running across a whole capital project rather than one running log, give each
discipline (environmental, structures, scheduling, and however many more the project needs)
its own folder following `reference/discipline-folder-schema.md` — `captures/`,
`decisions.md`, `submittals/`. Nothing here requires a database; plain folders per
discipline are enough, same as everywhere else in this arc.

Once several disciplines are keeping their folders current, copy `skill/project-rollup/`
into `.claude/skills/` to query across all of them, and `skill/stakeholder-call-prep/` to
brief a recurring stakeholder call. See `examples/` for what a full month of this looks like
end to end, sanitized.
