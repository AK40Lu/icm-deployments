# 01_ingest

**What lands here:** a call transcript, pulled from email automatically.

**What this stage does:** matches the transcript against a fixed list of known projects and
clients, checking the subject line first, then the text of the call itself. No manual
tagging step — the match runs off what is already in the email.

**What leaves this stage:** a transcript with a project match attached, or a flag that it
needs a person (see `02_review/`).

## How to set this up

- Keep one plain text or markdown file listing known projects, clients, and any separate
  accounts that need their own routing (e.g. personal side projects) — this is the list the
  match runs against. Update it when a new project starts, nothing else changes.
- Point whatever records the call (a phone voice memo app, a meeting notetaker, anything that
  produces a transcript) at a single inbox or folder, so there is one place ingestion always
  checks.
- The matching step itself is a simple two-pass check: subject line against the known list
  first, full transcript text second if the subject line does not resolve it. It does not
  need to be more complex than that to work.
