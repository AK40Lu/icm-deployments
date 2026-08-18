# 02_index — HUMAN GATE

**What lands here:** the full set of client folders from `01_intake/`, all sharing the same
five section shape.

**What this stage does:** reads all of them at once and pulls out an answer, without any new
data entry — because every folder already uses the same structure, this is reading what
already exists, not building something new. A person still checks what it actually surfaces
before acting on it, the same way you would not trust a summary of a book you have not
skimmed yourself, at least the first time.

**What leaves this stage:** a checked answer, ready to hand off to `03_query/`.

## How to set this up

- This is the one stage that is genuinely buildable, not yet live, for this pattern: it
  needs something that can read multiple structured text files at once and answer a question
  against all of them, the shape `01_intake/` already produces.
- Start small — even a manual pass through 4 or 5 folders to answer one recurring question
  proves the pattern before anything gets automated.
