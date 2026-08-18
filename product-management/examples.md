# Examples

Two layers here: a simple worked request (the original 3-stage pattern), and a fuller
end-to-end trace through real sanitized files in `examples/` showing what this looks like
once it's actually running with the 3 automation skills.

## Simple case — a single request

**Request:**

> "A stakeholder update based on the last call and whatever shipped this sprint."

**Folder contents pulled from:**
- `calls/2026-08-11.md` — walkthrough call, client asked about mobile export timing
- `shipped/2026-08-sprint.md` — CSV export, saved-filter presets

**Output:**

```
STAKEHOLDER UPDATE — Week of Aug 11

Shipped this sprint: CSV export, saved-filter presets.

From the last call: the mobile export timeline came up directly — flagging that as the
likely next ask, not yet scheduled.

Next: mobile export scoping.
```

## Thin-material case — declines to draft

**Request:** "A read on adoption over the past few weeks."

**Folder contents:** `feedback/` has one entry from three weeks ago, nothing since.

**Response:**

> There's only one feedback entry in the last three weeks, which isn't enough to say
> anything real about an adoption trend. Either feedback logging has lapsed, or usage
> genuinely hasn't generated comments — worth checking which before I draft something that
> would just be guessing.

## Full trace — the 3 skills working together

Walk `examples/` in this order to see one real week end to end:

1. **[`examples/captures/internal/2026-08-04-core-team-call.md`](examples/captures/internal/2026-08-04-core-team-call.md)**
   — a call gets captured with action items and a dev-shaped note about the filter UI.
2. **`action-sync`** reads this capture and splits it two ways:
   - The dev-shaped item (filter UI crowding, mobile export scoping) routes to
     **[`examples/sprint/backlog/pending-backlog.md`](examples/sprint/backlog/pending-backlog.md)**
     — never becomes a drafted communication.
   - The two real action items land in
     **[`examples/ACTIONS.md`](examples/ACTIONS.md)** as `PM-001` and `PM-002`.
3. **`action-review`** looks at `ACTIONS.md`, sees `PM-001` ("draft stakeholder update") is
   something it can draft directly, and produces
   **[`examples/comms/drafts/2026-08-04-stakeholder-update-draft.md`](examples/comms/drafts/2026-08-04-stakeholder-update-draft.md)**
   — then updates `PM-001`'s row to `In Progress` with the output path.
4. A week later, **`weekly-call-prep`** runs before the next call. It reads the capture,
   the backlog, and `ACTIONS.md` — then cross-checks
   **[`examples/PROJECT-CONTEXT.md`](examples/PROJECT-CONTEXT.md)** and finds an open
   question (the onboarding flow) that hasn't come up in any capture for a week. It surfaces
   that explicitly rather than letting it quietly drop, in
   **[`examples/captures/prep/2026-08-11-weekly-call-prep.md`](examples/captures/prep/2026-08-11-weekly-call-prep.md)**.

Notice what none of these steps did: nobody had to remember the onboarding question was
still open, nobody manually sorted the filter-UI note away from the real action items, and
the stakeholder update didn't require opening a blank document.
