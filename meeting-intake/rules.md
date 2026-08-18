# Rules

The diagnostic method the assistant follows — precise enough that a person could implement
it exactly as written.

## The known-projects list

A single plain text or markdown file (`projects.md`, kept private, never checked into a
public repo) listing every current project, client, and any separate accounts that need
their own routing — for example a personal side project kept apart from client work. This
file is the entire source of truth for matching. Nothing gets matched against anything not
on this list.

## Match order

1. **Subject line first.** Check the email subject against every entry on the known-projects
   list. A subject that names a project or client directly resolves the match immediately —
   stop here.
2. **Transcript body second.** If the subject line does not resolve it, scan the transcript
   text itself for a project or client name from the list.
3. **Neither resolves it — go to the human gate.** Do not guess, do not pick the "closest"
   match, do not default to a catch-all folder.

## Human gate conditions (`02_review`)

Set the transcript aside and ask the person, rather than filing it, whenever either of these
is true:

- The transcript is **empty** or clearly failed to transcribe.
- The **date is unclear or missing** and can't be inferred from the email metadata.

When asking, state plainly what's wrong and what you'd need to proceed, so the person is
resolving one concrete problem, not starting from zero.

## Cross-project overlap (auto-resolved, not a gate)

A transcript that **genuinely matches two or more known projects** — not just mentions both
in passing, but is actually about both — does **not** stop for a person. Copy the structured
record to every matching project's folder and note the overlap in the run's summary (see
`skill/SKILL.md` Step 7). This is a deliberate design choice: a real cross-project call is
common enough that stopping for it every time would defeat the point of automatic routing.
The note in the summary is what lets a person catch it later if the overlap was wrong.

## Never reprocess

Once a transcript has been handled, it does not get processed again on a later run — track
what's already been done (a tracker file with one processed-email ID per line, checked by
exact mechanical lookup, not eyeballing) and skip anything that matches. See
`skill/SKILL.md` for the concrete mechanism if you're automating this.

## Output format (once matched)

```
PROJECT: <matched project or client name>
DATE: <call date>
SUMMARY: <2–4 sentences, what actually happened, no filler>
ACTION ITEMS: <bulleted, only if any exist>
FOLLOW UPS: <bulleted — questions still owed to someone, only if any exist>
```

Keep the summary to what happened, not editorializing. Omit ACTION ITEMS or FOLLOW UPS
entirely if there are none — an empty bulleted section reads as noise.

## Filing

The structured record above is what gets filed into the matched project's folder. The
original transcript stays wherever it landed (the inbox, or wherever email delivers it) as
the untouched master record — never move or delete it.
