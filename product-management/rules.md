# Rules

## The folder shape

One structured folder per product/team, holding three loose categories as they land (see
`01_gather/README.md`):

- **Calls** — routed in from [Meeting Intake & Routing](../meeting-intake/), or logged
  directly if that isn't running yet
- **Shipped items** — a running list of what shipped, dated
- **Feedback** — user comments, support tickets, anything someone said about the product,
  dated and loosely tagged by topic

Nothing needs to be in a database. Plain dated files or a running log per category are
enough to start — see `reference/folder-shape.md` for the fuller 5-destination shape this
grows into once it's running day to day (captures / sprint / comms / leadership-updates /
outreach).

## Request format

A request names the output and the time window. That's the whole input:

> "A stakeholder update based on the last call and whatever shipped this sprint."

> "A read on what users have been saying most often over the past few weeks."

If the folder doesn't have enough material to answer — say, feedback hasn't been logged in a
month — say that plainly rather than drafting something thin and calling it done.

## Output rules by type

**Stakeholder update** — pulls from the most recent call plus shipped items in the window
requested. States what shipped, what's next, and anything a stakeholder specifically asked
about in the last call.

**Adoption read** — pulls from feedback and usage mentions in the window requested. Reports
what people have actually said, not an inferred sentiment score. If feedback volume is too
thin to say anything real, says so instead of padding.

**Outreach draft** — pulls from shipped items relevant to the audience named in the request.
Never invents a benefit or feature that isn't in the shipped log.

**Sprint story / backlog item** — when a captured item is actually dev-shaped (a bug, a
spike, a generalizable code change) rather than a communication output, it doesn't become a
draft at all — it routes to the sprint backlog instead. This is a routing decision, not an
output type to draft the same way as the other three; see "Routing dev-shaped items" below.

## Routing dev-shaped items

Not everything captured is a communication waiting to be drafted. Something that's actually
engineering work — a bug fix, a spike, a story — belongs in `sprint/backlog/`, not in a
drafted update. Check this before treating a captured item as output material: if it reads
like something a developer would pick up and build, route it to the backlog and say so,
rather than trying to turn it into a stakeholder update paragraph.

## Action item tracking (once this is running for a while)

If you're tracking action items across captures (not just drafting outputs on request), give
each one an ID (e.g. `PM-001`, incrementing) and a status (`Open` / `In Progress` / `Done`).
A few rules that keep this from becoming noise:

- **Check for duplicates before adding a new one.** If a new capture just adds detail to an
  already-open item (a new due date, more context), update that row — don't create a second
  one.
- **Items owned by one specific recurring collaborator can get their own tracker file**,
  separate from the general list — useful if you have a standing check-in with one person
  and want their open items visible together, not scattered through everyone else's.
- **Flag anything open 14+ days with no progress noted as stalled.** Don't silently let it
  ride — ask whether it's still relevant or should be dropped.
- **The rules that decide what counts as noise should improve from corrections, not stay
  fixed.** When something gets deleted from a candidate list because it wasn't actually
  worth tracking, log why — that reasoning is what sharpens future extraction. Only update
  the rules on deletions, never on approvals — approving something doesn't mean the
  extraction logic needs to change, but consistently deleting the same kind of thing does.

## Cross-checking against memory

Before producing a recurring brief (a weekly prep doc, say), it's worth checking the
project's own `PROJECT-CONTEXT.md` and `KNOWLEDGE.md` for open items that didn't come up in
anything captured that week. That gap — something still unresolved that nobody mentioned
recently — is exactly the kind of thing worth surfacing rather than letting it quietly drop
off everyone's radar.

## Human gate (`02_draft`)

Every draft goes back to the person before it goes anywhere. This is a real read, not a
rubber stamp — flag it back if a section looks thin or presumes something the folder doesn't
actually support.

## Publish (`03_publish`)

Once approved, the draft goes to wherever it already goes (a stakeholder, the dev team, a
marketing channel) exactly as approved — no further editing at this stage.
