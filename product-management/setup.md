# Setup

## 1. Start the folder, even without Meeting Intake running

You don't need [Meeting Intake & Routing](../meeting-intake/) working first. Create one
folder per product or team with three plain files or sub-folders: `calls/`, `shipped/`,
`feedback/`. Log into each as things happen — a dated note is enough, no special format
required.

## 2. If Meeting Intake is already running

Point its routed output at the same folder's `calls/` area instead of keeping a separate
log — that's the entire integration, no extra configuration.

## 3. Start the assistant

Open a Claude Project (or Claude Code / Cowork session) and add:

- `identity.md`
- `rules.md`
- `examples.md`
- your real folder contents (`calls/`, `shipped/`, `feedback/`)

## 4. Ask for an output

Name the output and the window: *"a stakeholder update based on the last call and whatever
shipped this sprint."* Read the draft before it goes anywhere — that's the human gate, not
optional.

## 5. Once this is running for a while — automate the recurring parts

You don't need this on day one. Once you're capturing things regularly, three skills in
`skill/` handle what otherwise becomes manual upkeep:

- **`skill/action-sync/`** — extracts action items from new captures, stages them for your
  approval, routes dev-shaped items to the sprint backlog automatically
- **`skill/action-review/`** — reviews what's open, proposes drafting what it can, flags
  anything stalled 14+ days
- **`skill/weekly-call-prep/`** — writes a pre-call brief, cross-checked against your own
  `PROJECT-CONTEXT.md` so nothing quietly falls off the radar

Copy whichever you want into your own `.claude/skills/`. See `examples/` for a full
sanitized trace of all three working together over one real week, and
`reference/folder-shape.md` for the fuller folder structure they assume once you're past the
3-category starting point.

## What "done" looks like

You stop opening a blank document to write a recurring update, and you stop having to
remember what's still open from last week — the folder and the skills remember for you.
