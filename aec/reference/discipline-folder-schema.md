# Discipline folder schema

On a large capital project, a design-builder's project team splits into disciplines —
environmental, roadway, structures, traffic, survey, geology, scheduling, utilities, and
however many more the project actually needs. Each one runs its own meetings, makes its own
decisions, and produces its own submittals. This is the schema every discipline folder needs
so a PM can roll all of them up at once — the same idea as
[Cross Account Rollup](../../cross-account-rollup/)'s five-section schema, one level down:
disciplines instead of clients.

```
disciplines/<discipline-name>/
├── captures/          — meetings routed in from Meeting Intake & Routing, tagged by
│                         sub-discipline if useful (e.g. environmental/captures might mix
│                         archaeology, ecology, history — the tag lives in the file, not a
│                         folder split)
├── decisions.md       — the running decision log, same format as 01_capture/README.md:
│                         DATE / WHAT WAS DECIDED / WHY / OPTIONS CONSIDERED AND TURNED DOWN
└── submittals/        — one file per submittal, correspondence logged inline as it happens
```

## Why not split sub-disciplines into their own folders

Sub-disciplines (archaeology, ecology, history under environmental) are real, but splitting
every one into its own folder at the PM-rollup level adds depth without adding rollup value
— a PM asking "what's the status on structures" doesn't usually need archaeology and ecology
to answer separately in the same breath. Tag sub-discipline in the capture or submittal
itself (a line in the file, not a folder). If a specific sub-discipline gets big enough to
need its own decision log and submittal tracking, that's a sign it's ready to become its own
discipline folder, not a sign the schema is missing a layer.

## The submittal file

```
# SUB-<number> — <short description>

STATUS: <Under Review / Approved / Rejected / Resubmit Requested>
SUBMITTED: <date>
DISCIPLINE: <discipline>, sub-discipline if relevant

## Correspondence
- <date> — <what happened: submitted, reviewer comment, response, resubmission, approval>
- <date> — ...
```

Correspondence stays inline, dated, in order — this is what lets a scheduler check a
submittal's real status without waiting on someone to give them an update, and what lets a
rollup answer "what's still open with the reviewing agency on X" without anyone having to go
dig through email.

## Conformance rules

Same as Cross Account Rollup: section names and file locations need to match exactly across
every discipline folder, or the rollup skill has to flag that discipline as excluded rather
than silently guessing at where its decisions or submittals live.
