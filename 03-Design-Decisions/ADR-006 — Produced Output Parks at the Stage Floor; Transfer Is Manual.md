# ADR-006 — Produced Output Parks at the Stage Floor; Transfer Is Manual

#decision #module/production #module/stock #status/active

## Status

Accepted

## Context

When a run produces, the output has to land *somewhere* on the stock ledger. Historically FG produced straight into the central warehouse (`WH-MAIN`), and components reached a run by being **picked into its working location** ([[Production Stage Model]] — `location_mode`). Two pressures pushed back on "everything lands in WH-MAIN":

1. **Goods physically sit on the floor they were made on.** A bottle steamed on the PREPARING floor, FG grown in a production zone — they don't teleport into the central warehouse the instant they exist.
2. **An earlier design instinct was an auto-routing engine** — ordered stage sequences with eligibility gates and automatic floor→floor WIP transfer (push or pull). That is a large, rigid machine for a shop whose real handoffs are decided by people walking goods between floors.

## Decision

**A run's produced output parks at its stage's floor (the stage `location`). Moving it onward — floor→floor or floor→`WH-MAIN` — is a manual transfer document. There is no auto-routing engine.**

- **Produce destination = stage floor.** A run produces into its stage's resolved working location (`working_location_for_stage`), not `WH-MAIN`. The output *parks* there.
- **Enforced at complete time (2026-07-08 — "produce is never BORN in the warehouse").** The run's frozen `location_id` had a hole: an EMPLOYEE-mode run created before a worker was known froze the WH fallback, so a generic complete minted output straight into `WH-MAIN` — which MRP then counted twice (warehouse on-hand AND demand fulfilment are netted as disjoint pools, so WH-born produce double-nets → under-suggestion). `location_repository.produce_location_for_run(run)` now resolves the birth location at COMPLETE time: parked off-WH location → working location with the employee as known *now* → the stage's shared floor (`FLOOR-<code>`, lazily ensured). Both produce paths (`complete_run` generic + `complete_lot`) use it and re-stamp `run.location_id`. Exceptions: stage-less quick runs keep the WH fallback (manual stock-in tools); an explicit WH choice at run create is deliberately overridden — WH arrival is a transfer, full stop.
- **Transfer is manual.** A person moves parked stock onward by creating a `PickingRequest` TRANSFER (the WS-PICKING machinery already moves lots/serials between locations). No automatic push on finish, no pull-gating on start, no sequence engine.
- **Sequencing ("WHEN") is a human decision,** surfaced as visibility (what is parked where), not enforced by code. The BoM still defines *what consumes what*; the floor a thing parks on is its stage's `location`; when it moves is up to the operator.

### Why manual, not an engine

The auto-routing alternative (sequence + eligibility gate + push/pull transfer) was explicitly rejected: it is more code, more rigid, and creates in-transit WIP nobody asked to move. Parking + manual transfer reuses machinery that already exists (stage `location`, PickingRequest TRANSFER) and matches how the floor actually works. "Cleaner this way." (User decision, 2026-06-15.)

## Consequences

- **Good:** produced goods reflect physical reality — they sit where they were made until someone moves them.
- **Good:** near-zero new machinery — produce destination changes from `WH-MAIN` to the stage floor; the transfer is the existing PickingRequest.
- **Good:** no rigid routing engine to maintain or fight.
- **Tradeoff:** stock can accumulate on a floor if no one transfers it — visibility (a "parked stock" view) matters, since nothing chases the move.
- **Tradeoff:** the produce destination changes from `WH-MAIN` to the stage floor — downstream readers that assumed FG appears in `WH-MAIN` (pack/deliver) must follow the transfer, or transfer-to-WH becomes a step before packing.

## Related

- [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]]
- [[Production Stage Model]] · [[Production Stage Flow]]
- [[Model — Production Ledger]]
- [[Production — Overview]]
