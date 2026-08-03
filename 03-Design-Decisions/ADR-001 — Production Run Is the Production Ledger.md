# ADR-001 — Production Run Is the Production Ledger

#decision #module/production #status/active

## Status

Accepted

## Context

Production accreted two execution worlds that recorded "what was made" differently:

1. **Run-centric** (LAB/PREPARING WIP + generic runs) — worked via the runs UI → `complete_run`, produces output to the stock ledger.
2. **Worker-centric** (order & extra **FG**) — worked via scan + mywork, which historically computed produced quantity from `ProductionProgressEvent.payload_json` and produced FG inline.

The result was a split source of truth: produced qty lived partly in event JSON, partly in stock movements, and the two could disagree (double-produce risk, runs stuck `DRAFT` while FG existed). The earlier run-unification work already established the right anchor — every consume movement is tagged `ref = (PRODUCTION_RUN, run_id)`, and a run's output is **derived, never stamped** — but it derived output from progress events rather than from the stock ledger itself.

Meanwhile [[Spawn Flow]] and stock already prove the clean shape: a **document layer** (receipts, withdrawals, scans) *triggers* a **ledger layer** (`StockMovement`), and documents never store balances.

## Decision

**`ProductionRun` is the production ledger's account line, and BOTH of its sides are stock-ledger facts.**

- **One run = one unit of producible work** — a per-order FG run, a per-extra FG run, or a per-stage WIP run. The run already carries *what* (`output_item_id`), *who/stage* (`stage_id`), *how much* (`planned_qty`), *source* (`production_order_id` | `extra_item_id` | neither = WIP), and inputs (BoM).
- **INPUT = ledger fact.** Consume `StockMovement`s tagged `ref = (PRODUCTION_RUN, run_id)` (already in place).
- **OUTPUT = ledger fact (the change).** Produced FG is a `PRODUCE` `StockMovement` tagged `ref = (PRODUCTION_RUN, run_id)`, into a lot keyed **`FG-RUN{run_id}`**.
- **Produced is derived:** `run.produced = Σ PRODUCE movements for the run` — computed on read, never stamped. (Strengthens the earlier run-unification work, which derived from progress events.)
- **Completion is single-math:** a run is DONE when `produced ≥ planned_qty`. Because MRP already nets `planned_qty` against stock + in-flight runs, there is **nothing to re-net** at scan time.
- **`ProductionProgressEvent` is demoted** from "truth of produced qty" to a worker activity / timeline **document** (who scanned, stage transitions). It no longer holds the authoritative quantity.

This makes output symmetric with input — both are movements `ref=run` — so the run is the single, queryable account for everything produced and consumed.

### Why not denormalize `run.actual_qty`

Storing produced qty on the run would contradict the locked invariant *output is derived, never stamped* ([[Production Status (derived)]]) and reintroduce drift when work moves between workers/floors. Derive on read; cache only if a read-perf problem is proven (cf. TMS `ADR-002 Compute on Read, Cache When Needed`).

### Why not keep deriving from progress events

Event `payload_json` as truth is the fragility that caused the split. Deriving produced from the **stock ledger** means produced and on-hand can never disagree, and uses the same facts as inputs.

## Consequences

- **Good:** one source of truth; produced and stock cannot diverge; no double-produce.
- **Good:** work is freely movable between workers/floors without corrupting the run.
- **Good:** input and output are symmetric (`ref=run`), one trace query for both.
- **Good:** completion is a single rule (`produced ≥ planned_qty`); the two old "done" maths collapse.
- **Tradeoff:** produced is a `Σ` on read — add a cache only if profiling demands it.
- **Tradeoff:** FG lots re-key to `FG-RUN{run_id}` (migration; dev-stage, acceptable).
- **Tradeoff:** `ProductionProgressEvent` is repurposed — its quantity is no longer authoritative.

## Related

- [[Model — Production Ledger]]
- [[Production — Overview]]
- [[Production — Architecture]]
- [[Production Status (derived)]]
- [[Spawn Flow]]
- [[ADR-002 — Worker Work Posts via One Interface; Status Is a Projection]]
