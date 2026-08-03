# ADR-002 — Worker Work Posts via One Interface; Status Is a Projection

#decision #module/production #status/active

## Status

Accepted

## Context

A flow trace of assign → scan → fulfil found **two parallel completion engines** that each record produced qty, produce FG, and flip statuses independently:

- **Engine A — `progress_service`**: `append_event()` + `_auto_complete_order_if_done` / `_auto_complete_extra_if_done`, reached via `/production/orders|extras/.../progress`. On done it produces FG once, sets scan → `WAITING_PACK`/`WAITING_STORE`, sets `m_order.status = รอแพ็ค` / `ei.extra_stage`.
- **Engine B — `mywork_controller`** (the live worker path): `PUT /api/mywork/<assignment_id>` computes done **inline**, produces FG per session via `_consume_produce_fg`, and sets only the scan stage.

They diverge in three damaging ways:

1. **Different done-math** — Engine A nets produced against order qty minus proportional stock; Engine B compares against the raw per-item target. An order can be "done" in one engine and not the other.
2. **Scattered status writers** — `m_order.status`, `ei.extra_stage`, and `scan.current_stage` are written in different places; the live worker path skips some (e.g. it never sets `m_order.status`).
3. **A real bug** — the worker's `confirm-storage` sets only `scan.current_stage = STORED`; it never sets `ei.extra_stage = STORED`. Derived status reads `ei.extra_stage`, so a worker-stored extra never registers as stored → the production can never roll to DONE, and no Extra GR document is created. The correct path (`/production-extra/<ei>/finish-store`) exists but a second UI bypasses it.

[[ADR-001 — Production Run Is the Production Ledger]] makes the run the single account; this ADR fixes *how documents write into it* and *how status is read out*.

## Decision

**Every produce document posts through one interface; status is a projection of run state.**

- **One posting interface** — `post_production(run_id, produced_qty, consumed_inputs?, employee_id, machine_id?, source_doc)`. It (1) appends the worker/timeline document, (2) posts the `PRODUCE` / `CONSUME` `StockMovement`s once (idempotent), (3) recomputes the run's derived produced/status, and (4) on run→DONE fires **one** downstream handler. Worker scan / mywork, manual progress, and lot completion all become thin adapters that call this — no inline FG or done-math anywhere else.
- **Status is a projection.** Order, extra, and production status are **derived from run state**, not written independently. The downstream handler is the single writer of any cached projection (`m_order.status`, `ei.extra_stage`, scan stage) — extending *derive, don't store* ([[Production Status (derived)]]).
- **Logistics stay separate, triggered by run-DONE.** Order packing → delivery and extra storage (Extra GR) are downstream documents keyed off run completion. The run ledger owns *produce/consume/DONE*; it does not own pack/deliver/store stages.
- **Retire the duplicates** — delete Engine B's inline completion in `mywork`, and the duplicate extra storage UI; both route through the interface / shared storage service.

### Why not keep two engines

They have already drifted (different done-math) and produced a silent data bug (extra never marked stored). Two implementations of one flow is the defect, not the fix.

### Why not fold logistics into the run state machine

Packing/delivery/storage are a different lifecycle with different actors and documents. Folding them into run status makes a mega-enum and re-mixes production truth with fulfilment logistics. Keep them downstream.

## Consequences

- **Good:** one done-math; the extra-stored bug disappears (storage is a downstream doc off run-DONE).
- **Good:** the separate worker flow still exists — it just posts as a document, not a second truth.
- **Good:** status is read from runs; no more scattered, partial status writers.
- **Tradeoff:** refactor — `mywork` PUT, `confirm-storage`, the `/progress` endpoints, and lot completion all reroute through `post_production`; one downstream handler becomes a single point to get right.
- **Tradeoff:** a migration window where both paths coexist until callers are moved.

## Related

- [[ADR-001 — Production Run Is the Production Ledger]]
- [[Model — Production Ledger]]
- [[Production — Overview]]
- [[Production Status (derived)]]
- [[Production — Architecture]]
