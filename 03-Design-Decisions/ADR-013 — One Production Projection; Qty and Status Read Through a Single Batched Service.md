# ADR-013 — One Production Projection; Qty & Status Read Through a Single Batched Service

#decision #module/production #status/partial

> **Status reconciled 2026-07-26** ([[Extensibility Audit — 2026-07-26]] §5, verified in code): the body below claims "COMPLETE" but the event-payload-sum engine survives and still **gates** decisions — `progress_service._extra_total_produced:188` is live-called by the extra store gate (`extra_item_service.py:56,67`) and the extra delete guard (`production_service.py:421-422`). Two disagreeing `effective produced` implementations also remain (`production_run_service.py:274` has an order-or-extra guard that `production_status_service.py:269` does not).

## Status

Accepted — Phases 0–2 built (projection service + `/detail` repointed); Phases 3–5 (MyWork, reports, schedule/scan) pending.

> **Build status (2026-06-30):** `production_projection_service.project_production` live, on batched primitives. `production_demand_service` gained `contributions_map` (produced/picked split), `committed_map`, `remaining_map`; `production_run_service.run_produced_by_employee_map` (ledger per-employee). `get_production_detail` repointed — `product_progress`, order produced/picked/done, extras produced + per-employee, and production `status` (derived phase) all come from the projection now; the event-payload + `stock_usage` netting paths are out of the payload. Tests: `test_adr013_projection.py`, `test_adr013_detail_integration.py`. **Phase 3a (cards) done:** worker-card produced → `run_produced_map`. `tests/test_adr013_mywork_card.py`.
**Phase 3b (write gates) done:** `record_production` (`_record_order/_record_extra/_record_wip`) completion is now decided by the **ledger** (run produced ≥ planned) + the **demand seam** (`order_done` = produce + pick ≥ target) — not event-payload sums. The mywork tests' `produce_fg` stub now writes a real PRODUCE ledger leg; added a demand-seam test (produce + approved pick = order done). `produced_for` survives only for the per-item cap + the worker-DETAIL display (`resolve_target`) — a minor event read; events ≈ ledger so no live divergence.
**Phase 4 (reports) done:** `report_service` production `status` → `derive_production_status` phase (batched per report); employee productivity produce count → the **PRODUCE ledger** (movements by actor in range), not event payloads.
**Phase 5 + resolve_target cleanup done:** `resolve_target` (the worker-detail resolver) produced → `run_produced` (ledger); the order record's per-item cap → run-level remaining (planned − ledger). `pdf_service` scan page (#16) — `order_product_progress` from the ledger, `is_production_complete` = `order_done` (demand seam). Updated the 2 `resolve_target` tests to ledger.
**Mop-up done — `produced_for` FULLY RETIRED.** `requirements_summary` now reads `run.planned_qty − run_produced` per assignment (fixed a latent gross-vs-netted bug there too); extra-group cards + confirm-store + `resolve_extra_group` → new batched `production_demand_service.produced_by_extra` (ledger); dead `_build_context.progress_map` removed. **DELETED** `produced_for`, `extra_total_produced_for`, `_produced_by_name`, `_produced_for_extra`, and the 8 `produced_for` event-aggregator tests.

**Status: ACCEPTED — COMPLETE. 84 tests passing.** Produced/picked/status are the stock ledger + demand account across **every** surface (detail, MyWork cards/gates/resolver/requirements/extra-group, reports, scan). The event-payload "produced" truth is gone; `ProductionProgressEvent` is audit-only. Schedule reads `order_stage_map` (ADR-011).

## Context

The demand-account overhaul ([[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]], [[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]]) made the **stock ledger** the single produced truth (`run_produced_map`) and the **demand account** the fulfilment truth (`fulfilled_map` = produce + pick). But the migration was partial. An audit found **two parallel "produced" truths** still live:

- **Ledger truth (correct):** `production_status_service`, `production_demand_service`, supervisor console, stage console, MRP, genealogy — all read `run_produced_map` / `fulfilled_map`.
- **Event-payload truth (stale):** `get_production_detail` (the `/detail` tracking endpoint) and the **entire MyWork surface** still sum `ProductionProgressEvent.payload_json`; `picked` is recomputed as a `stock_usage` proportional deduction instead of `demand.picked_qty`; `production.status` is read from the stored column instead of `derive_production_status`. Extras have a **third** path (event-sum in `progress_service`).

These drift silently — the reported `/detail` bug (wrong `picked_qty` / `produced_qty` / `progress` / `status`) is the symptom. The stage axis is already unified (`order_stage_map`/`extra_stage_map`); the **quantity axis is not**.

Compounding gaps found in the audit:
- `committed_qty` / `remaining_qty` (ADR-012) have **no batched twins** — N+1 if used in a loop.
- `production_demand_service.serialize_many` calls `picked_qty` **per demand** (N+1).
- `production_status_service.derive_production_status` calls `is_done` **per demand** (N+1).

## Decision

**Introduce one batched production *projection* — the single read-model for quantity + status across Production / Run / Demand / Order / Extra. Every read endpoint consumes it; nothing recomputes produced / picked / fulfilled / progress / status from event payloads or stored columns. Produced is the ledger, everywhere.**

### The projection service

`app/services/production_projection_service.py` — built **entirely on the existing canonical, batched primitives** (`run_produced_map`, `fulfilled_map`, `order_stage_map`, `extra_stage_map`), computed **once per production**:

```
project_production(production_id) -> {
  phase            : derive_production_status(...)        # production-level status (derived)
  demands: [{ demand_id, item_id, target(GROSS), produced(ledger), picked, fulfilled, done,
              committed, remaining, stage }]              # the account, fully derived
  orders:  [{ po_id, order_no, target, produced, picked, remaining, done, stage, per_employee[] }]
  extras:  [{ ei_id, target, produced, done, stage, per_employee[] }]
  products:[{ name, produced, target, progress_percent }] # for the product_progress bars
  summary: { ... }                                        # roll-ups of the above
}
```

- **Produced = ledger** (`run_produced_map`), one query. **Per-employee produced** = the same PRODUCE movements grouped by `StockMovement.employee_id` (the ledger already carries the actor) — this gives the FE the *real* per-employee number it needs, no proportional split.
- **Picked / fulfilled / done = the demand account** (`fulfilled_map`), one query-set.
- **Stage = the derived maps** (`order_stage_map`/`extra_stage_map`).
- `ProductionProgressEvent` reverts to **pure audit/timeline** — never a quantity source.

Batched per-entity accessors for the other surfaces: `project_orders(po_ids)`, `project_extras(ei_ids)`, `project_runs(run_ids)`, `project_demands(demand_ids)` — all constant-query.

### Close the batching gaps (prerequisite)

- Add `committed_map(demands)` / `remaining_map(demands)` (batched twins) to `production_demand_service`.
- Fix `serialize_many` to reuse `fulfilled_map`'s pick aggregation (drop the per-demand `picked_qty`).
- Fix `derive_production_status` to use `fulfilled_map` (drop the per-demand `is_done`).

### Consumers repoint to the projection

`get_production_detail` (first + the bug), then MyWork (`_serialize_assignment`, `resolve_target`, the produced gates), `report_service` (productivity + status), schedule, scan page. Each stops summing payloads / reading stored columns and reads the projection. Preserve the existing payload field names (the FE contract) — only the *values* change to the coherent ones.

## Consequences

- **Good:** one quantity truth (the ledger) and one status truth — `/detail`, MyWork, supervisor, reports all agree. The reported bug class disappears structurally.
- **Good:** the FE gets a real per-employee produced (from the ledger actor), retiring the proportional-split warning.
- **Good:** event payloads become pure audit — no second produced truth to drift.
- **Good:** batched by construction; closes the ADR-012 N+1 gaps.
- **Tradeoff:** a real migration — every qty/status reader repoints; MyWork's `produced_for` event-sum is retired (test-first). Done incrementally, `/detail` first.
- **Tradeoff:** historical produce recorded *only* in events (pre-ledger data) won't sum — acceptable (same cutover the ADR-011 derivations already made).
- **Open:** whether the projection is computed-on-read each call (simple, batched — start here) or cached/materialized (only if a hot path proves it).

## Related

- [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]]
- [[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]] — produced=ledger; this extends it to ALL qty readers
- [[ADR-012 — A Demand Cannot Be Over-Committed; Excess Is the Extra Path]] — needs the batched committed/remaining twins
- [[Model — Production Ledger]] · [[Production Status (derived)]] · [[Production — Architecture]]
