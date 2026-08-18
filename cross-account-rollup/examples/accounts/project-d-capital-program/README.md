# Project D — Capital Program

This account is not a flat five-section folder — it's a full
[AEC Project/Pursuit Intelligence](../../../../aec/) deployment in its own right, with its
own discipline folders, decision logs, and submittals. See
[`../../../../aec/examples/`](../../../../aec/examples/) for its internal structure
(environmental, structures, scheduling).

This is the point the whole arc has been building toward: Cross Account Rollup doesn't care
whether an "account" is a simple client folder or an entire nested program — it only cares
that each sub-unit conforms to *some* readable schema. For a flat account that's the
five-section schema. For a nested one like this, it's each discipline's own decisions and
submittals, one level down.

## Budget, mirrored to the discipline structure

Rather than one `budget.md` at this account's root, each discipline gets its own — matching
exactly how decisions and submittals are already split. See:

- [`budget/environmental.md`](budget/environmental.md)
- [`budget/structures.md`](budget/structures.md)
- [`budget/scheduling.md`](budget/scheduling.md)

`skill/portfolio-forecast/` sums these into one account-level total automatically, while
keeping the per-discipline breakdown available.
