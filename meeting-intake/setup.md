# Setup

Two ways to run this, depending on what you have access to. Both use the same
`identity.md` / `rules.md` / `examples.md` — only how a transcript gets in and where it
lands differs.

## 1. Pick something that gets you a transcript

Any voice memo app on your phone that can export or email a transcription works — this does
not need to be a dedicated or paid tool. If your app only produces audio, look for one with
built-in transcription, or a transcription step you're already comfortable doing.

## 2. Create your project folders and your known-projects list

Before either path below works, you need two things that already exist on your own
computer or Drive, not inside this repo:

- **One real folder per project or client** — wherever you already keep project files.
  These are the destinations a matched transcript actually gets copied into.
- **A `projects.md` file** listing every project/client name, and which folder each one maps
  to. This is both the matching list from `rules.md` and the routing table the skill (path B)
  reads. Keep it private — it's your real business data, not something to commit to a public
  repo.

## 3a. Path A — Manual (any Claude Project)

Simplest to start, no email integration required.

1. Open a Claude Project (claude.ai → Projects) — or a Claude Code / Cowork session.
2. Add `identity.md`, `rules.md`, `examples.md`, and your real `projects.md`.
3. Optionally set the project instructions to: *"You are the assistant defined in
   identity.md. Follow rules.md exactly."*
4. Email yourself the transcript, then paste it into the conversation. You'll get back the
   structured record from `rules.md`, or a question if it hits the real human gate.
5. File the result into the matched project's folder yourself — this path has no automatic
   filing step.

## 3b. Path B — Automated (Claude Code, Gmail connected)

Closer to a real "connect it once and forget it" setup. Requires Gmail access from Claude
Code (an MCP connector, or equivalent).

1. Copy `skill/SKILL.md` into your own `.claude/skills/process-email-transcripts/` folder.
2. Pick a subject tag (e.g. `#TX:`) and use it every time you email yourself a transcript —
   see `reference/email-forwarding-setup.md` if you also want it filtered out of your main
   inbox.
3. Say "process transcripts" (or however you phrased the trigger in the skill's
   description). It searches Gmail, structures anything new, files it into the matching
   project folder automatically, and reports what it did — see `skill/SKILL.md` Step 7 for
   the report format.
4. Genuine human-gate cases (empty transcript, no date anywhere) get flagged for you to
   answer. Cross-project overlaps get filed to both and noted — not stopped on.

## What "done" looks like

You should be able to email yourself a transcript, and within a couple of minutes have a
structured record sitting in the right project folder — without ever having to remember
which folder something belongs in.
