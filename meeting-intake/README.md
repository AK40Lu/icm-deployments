# Meeting Intake & Routing

**A call shouldn't just get filed. It should become something you can actually use.**

A call gets recorded, emailed in as a transcription, and routed to the right project folder
on its own — matched against the subject line first, then the text of the call itself,
against a fixed list of known projects and clients. Nothing about this depends on manually
tagging the email. If it looks like a random meeting the system is not confident about, it
asks a person instead of guessing.

## Start here

- **[`identity.md`](identity.md)** — what the assistant does and refuses to do
- **[`setup.md`](setup.md)** — configure your own copy, step by step, manual or automated
- **[`rules.md`](rules.md)** — the exact matching, gate, and overlap logic
- **[`examples.md`](examples.md)** — three worked runs: a clean match, a cross-project overlap, and one that hits the real gate
- **[`skill/SKILL.md`](skill/SKILL.md)** — a real, runnable Claude Code skill: connect Gmail, tag your subject lines, and this does ingest + routing automatically
- **[`reference/email-forwarding-setup.md`](reference/email-forwarding-setup.md)** — click-paths for Gmail, Outlook, Apple Mail

## The stages

1. **[`01_ingest/`](01_ingest/)** — pulls the transcript from email and matches it automatically
2. **[`02_review/`](02_review/)** — `HUMAN GATE` — anything ambiguous gets set aside for a person to check, instead of guessed at
3. **[`03_route/`](03_route/)** — the matched record lands in the right project's folder, original kept as the master record

Full write up: [v3ops.com/icm/meeting-intake](https://v3ops.com/icm/meeting-intake)
