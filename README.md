# ICM Deployments

Four real operating patterns, each shown as the actual folder structure that runs it. Not
a demo of made up data — the shape of the folders, the order of the stages, and where a
person checks the work before it moves on are all real. Sanitized example content only,
never real client names or numbers.

Each pattern follows the same underlying habit, at increasing scale: new information comes
in, gets matched or drafted automatically, a person checks the parts that need a person, and
the result becomes something reusable next time instead of getting rebuilt from scratch.
The fourth pattern is where the other three combine — an "account" it rolls up can be a
simple client folder, or an entire nested AEC-style capital program with its own internal
rollup one level down. Each folder also ships with `skill/`, one or more real, runnable
Claude Code skills, and `examples/`, a fuller sanitized trace beyond the single worked case
in `examples.md`.

| Pattern | What it does | Read the card |
|---|---|---|
| [Meeting Intake & Routing](meeting-intake/) | A call becomes a structured, routed record instead of a transcript nobody uses | [v3ops.com/icm/meeting-intake](https://v3ops.com/icm/meeting-intake) |
| [Product Management Intelligence](product-management/) | Stakeholder updates, adoption reads, and outreach drafts pulled from one structured folder instead of a blank page | [v3ops.com/icm/product-management](https://v3ops.com/icm/product-management) |
| [AEC Project/Pursuit Intelligence](aec/) | Every meeting, decision, and its reasoning captured the same day so it survives past whoever was in the room | [v3ops.com/icm/aec](https://v3ops.com/icm/aec) |
| [Cross Account Rollup](cross-account-rollup/) | One question answered across every client account at once, instead of opening files one at a time | [v3ops.com/icm/cross-account-rollup](https://v3ops.com/icm/cross-account-rollup) |

## How to use a pattern, not just read about it

Each folder is a real, usable Claude Project starter, not a diagram. Open any folder above
and you'll find:

- **`identity.md`** — what the assistant does once you set this up, and what it refuses to
  do. This is what you'd paste into a Claude Project's instructions.
- **`setup.md`** — walks you through configuring your own copy, one plain step at a time. No
  technical background assumed.
- **`rules.md`** — the actual matching/gate logic, written precisely enough to implement
  literally, not just gestured at.
- **`examples.md`** — a worked, sanitized run through the pattern, including at least one
  case that hits the human gate, so you can see what "ambiguous" actually looks like before
  you hit it yourself.
- **`reference/`** — concrete platform click-paths or templates where the real friction
  lives (email filters, a capture template, a folder schema).
- **`skill/`** — one or more real, runnable Claude Code skills. Copy the folder into your
  own `.claude/skills/` and it works as written, not just as description.
- **`examples/`** — a fuller sanitized trace than the single worked case in `examples.md`,
  for the patterns where showing the mechanism connect end to end matters more than one
  isolated example.
- **Numbered subfolders (`01_`, `02_`, `03_`)** — the actual pipeline stages in order, each
  with its own short `README.md`. `02_` is always marked `HUMAN GATE`.

To actually run one: open a Claude Project (or Claude Code / Cowork session), add
`identity.md`, `rules.md`, `examples.md`, and your own real data per `setup.md`, then follow
`setup.md` end to end. None of this requires the other 3 patterns to be running — each one
works standalone, though Product Management Intelligence is written assuming Meeting Intake
& Routing's output as its most natural input.

Built and documented by [V3 Operations](https://v3ops.com).
