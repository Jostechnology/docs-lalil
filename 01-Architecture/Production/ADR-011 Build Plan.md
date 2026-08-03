# ADR-011 Build Plan

#module/production #status/active

> Implementation plan for [[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]]. Strategy: **expand → migrate → contract** with **dual-write**, test-first. The system stays green throughout; FE cuts over independently of BE.

## Confirmed scope decisions
- `ProductionScan.packing_stage` + `packing_start_time`/`packing_end_time` **fold into** `ProductionOrder.fulfilment_stage`; pack timestamps move to progress events.
- Transport/delivery (`WAITING_DELIVERY → DELIVERED`, `transport_service`) rides the **same** `fulfilment_stage` chain on the order.

## The clean seam (already ledger-driven — no change)
- `production_demand_service`: `is_done(demand)`, `fulfilled_map(demands)`, `demands_for_production(pid)` — batched, ledger-derived.
- `production_run_service.run_produced_map(run_ids)` — `Σ PRODUCE(ref=run)`.
- `production_status_service.derive_production_status` — already demand-driven for phase; only reads `scan.current_stage` at one spot (order classification).

## Build status (as of 2026-06-29)

- **Phase 0 ✅ DONE** — `tests/test_adr011_seam.py` (9) pins the `demand.done` seam; `produce_movement` factory added to conftest.
- **Phase 1 ✅ DONE** — `ProductionOrder.fulfilment_stage` added (model + migration `a1b2c3d4e5f8`, backfill); dual-write at start/finish packing + transport. `tests/test_adr011_phase1_dualwrite.py`.
- **Phase 2 ✅ DONE** — `production_status_service` ledger-only `_eff` + order bucketing reads `fulfilment_stage`/derived WAITING_PACK. `tests/test_adr011_phase2_derive.py`. (Deferred: `get_production_detail` payload + 2 queue repos → Phase 5, FE-aligned.)
- **Phase 3 ✅ DONE** — `production_demand_service.order_done()`; `start_packing`/`finish_packing` gate on the demand account + `fulfilment_stage`, not `current_stage`. Fulfilment spine self-contained.
- **Phase 4 ✅ DONE** — `production_run_service` ledger-only; `sum_produced_for_orders` deleted.
- **Phase 4b ✅ DONE** — the 3 manual `/progress` endpoints now route through `production_posting_service.post_manual_progress` → `post_production` (resolve name→item→demand→run, post per line). **Deleted** `append_event`, `_auto_complete_order_if_done`, `_auto_complete_extra_if_done`, `_sum_produced`. Fixed a latent missing-commit in `post_production` after `on_run_done`. `tests/test_adr011_phase4b_manual_progress.py`.
- **Phase 5 ⏳ IN PROGRESS** — strategy: keep the API field name `current_stage` but compute its VALUE from the new sources, so the FE keeps consuming the same field (minimal churn). **Display-read cluster DONE**: new canonical `production_status_service.order_stage_map(po_ids)` (fulfilment_stage → WAITING_PACK if demand.done → IN_PROGRESS/GENERATED), routed through `get_production_detail` order payload, supervisor console, schedule list, and `derive_production_status` (DRY); deleted repo `get_latest_stage_by_order`. `tests/test_adr011_phase5_order_stage.py`. **69 tests passing.**
  **Clusters DONE this pass (all via `order_stage_map`/events, tests green at 69):**
  - ✅ display: get_production_detail, supervisor console, schedule list, derive
  - ✅ transport: `transport_service.py` deliver gate (→ `fulfilment_stage`), `transport_repository.py` preview (select `fulfilment_stage` aliased `current_stage`), controller unchanged
  - ✅ rollup: `progress_service` `_maybe_advance_to_packing_step` + `_maybe_rollup_production` → `order_stage_map`
  - ✅ report: `report_service` pack/store counts now from PACKED/STORED progress events (dropped `packing_stage`/`packing_end_time`/`current_stage=='STORED'` reads)
  - ✅ extra console: new `production_status_service.extra_stage_map(ei_ids)` (store-chain on `ei.extra_stage` else derived); routed through `get_production_detail` extras payload
  - ✅ active-assignment: `get_employee_active_assignment` reworked — started run not produce-done (ledger), deleted `_ACTIVE_JOB_STAGES`. `tests/test_adr011_phase5b_extra_active.py`. **75 tests passing.**
  - ✅ planning lock (ADR-007): `production_lock_service` "worker began" signal → progress-event existence (`_worker_started_lines`), not `scan.current_stage != GENERATED`. `is_run_exercised` (ledger) unchanged. Updated `test_planning_lock.py`/`test_planning_draft.py` to the event signal. **75 tests passing.**
  - ✅ pdf_service: `already_started` reads `scan.status`; QR-doc response stage + next-actions DERIVED (order/extra_stage_map); dropped the `current_stage` write at scan-start.
  - ✅ mywork_controller: card `stage` DERIVED (order/extra_stage_map / WIP-from-run) wired via `_build_context`; started-checks read `scan.status`; pack-queue gate via `extra_stage_map`; delivery-confirm gate → `fulfilment_stage`.
  - ✅ progress_service timeline: `current_stage` DERIVED.
  - ✅ FE: **no changes needed** — response field names (`current_stage`, `packing_stage`, `delivery_stage`, `status`) preserved with derived values.
- **Phase 6 ✅ DONE** — removed every `scan.current_stage`/`packing_stage` WRITE (mywork_target, production_service start/finish-pack + delivery, transport, mywork confirm-delivery, progress_service `project_*_done` slimmed to thin status writers with event-idempotency, extra_item_service, pdf scan-creation). Dropped columns `current_stage`, `packing_stage`, `packing_start_time`, `packing_end_time` (model + migration `b2c4d6e8f0a1`). **ProductionScan is now a pure QR handle.** Full suite **75 passing**; all modules import clean. ADR-011 build COMPLETE.

### Phase 4b — Repoint the manual `/progress` path through `post_production` (DONE — kept the feature)

The FE `ProgressUpdateModal` posts produce progress to 3 live endpoints that go through `append_event` →
`_auto_complete_*` (the event-summing engine) and write `scan.current_stage`. Decision (2026-06-29):
**repoint, don't delete** — route them through the inert-but-built `production_posting_service.post_production`
(the ADR-002 one posting interface), exactly as its docstring anticipates.

Endpoints (`production_controller.py`): `api_create_progress_event` (378, order), `api_create_extra_progress_event`
(427, extra), `api_create_extra_employee_progress` (477, multi-extra). Modal sends `stage:'IN_PROGRESS'` +
per-item **delta** `quantity` — matches `post_production`'s delta semantics.

Steps (test-first):
1. Per payload item resolve its run: `product_name → item_id → demand (demands_for_order/extra) → run`. Order lines are 1:1 with FG runs (ADR-009); multi-item orders post per line.
2. Call `post_production(run_id, qty, employee_id=…, post_key=…)` per line. `on_run_done` already drives the projection (`project_order_done` — the thin writer that stays, dual-writing scan + order.status).
3. Once all 3 endpoints route through `post_production`, **delete the dead engines**: `_auto_complete_order_if_done`, `_auto_complete_extra_if_done`, `_sum_produced`, and `append_event` if fully unused (verify; `extra_total_produced_for` + `_extra_total_produced` stay — still used by `mywork_controller`/`extra_item_service`).
4. Parity test: a `/progress` post lands a PRODUCE ledger movement; `demand.done` flips; order reaches รอแพ็ค via `on_run_done`.

## Phases

### Phase 0 — Lock current behavior (test-first)
Characterization tests (no current coverage): produce → `demand.done` → `WAITING_PACK` derive → pack → packed → transport → delivered; extra produce → store chain; `mywork` PUT done-detection; `/production/scan` token path; `_record_order/_record_extra/_record_wip` ledger writes. → `tests/`. Honor [[lalil-api-test-hygiene]] (services commit; clean up FK order).

### Phase 1 — Expand: add `ProductionOrder.fulfilment_stage`, dual-write
Nullable column; every fulfilment writer **also** writes it while keeping `current_stage`/`packing_stage` alive (`project_order_done`, `start_packing` `production_service.py:642`, `finish_packing` `:687`, `transport_service.py:~247`). Backfill: `current_stage ∈ {WAITING_PACK…DELIVERED}` → `fulfilment_stage`; produce rows → NULL.

### Phase 2 — Derive produce status (repoint reads)
`production_status_service.py:87-101` `_eff()` → ledger-only (drop event fallback); `:148` order classification → `order.fulfilment_stage`. `get_production_detail` (`~932`) produce progress → `effective_run_status`. Repoint `production_repository.py:179`, `transport_repository.py:118`. Delete `_sum_produced`, `sum_produced_for_orders`, `_extra_total_*`.

### Phase 3 — Fulfilment authoritative on the entity
`start_packing`: gate on `demand.done && fulfilment_stage IS NULL` → write `PACKING`. `finish_packing`/transport → `fulfilment_stage` only. Shrink `ALLOWED_TRANSITIONS` to fulfilment-only; drop produce arcs. Remove `scan.current_stage` writes in `mywork_target_service` `:326/:385/:449` (ledger stays) and `pdf_service.py:1407` (scan = QR handle).

### Phase 4 — Thin `demand.done` listener; delete engines
One writer stamps **only** `CustomerOrder.status = รอแพ็ค` (extra → `ei.extra_stage` gate) on the crossing. **Delete** `project_order_done`, `_auto_complete_order_if_done`, `_auto_complete_extra_if_done` + callers (`mywork_target_service:396/461`, `start_packing:632`).

### Phase 5 — FE cutover (dual-written → safe)
`productionStages.ts`/types split produce-progress (run status) vs `fulfilment_stage`/`extra_stage`. Repoint `ProductionScanPage`, `ProductionTrackDashboardPage`, `ProgressUpdateModal`, `OrderConsole`, `SupervisorConsolePage`, `ProductionProgressBar`, reports. Packing queue: `MyWorkPackPage` + `getMyPackAssignments` + `MyWork{Shared,OrderDetail,Scanner}` filter on `demand.done && fulfilment_stage IS NULL`; `packing_stage` → `fulfilment_stage`. Types: `myWorkService.ts`, `transportService.ts`, `ProductionType.ts`.

### Phase 6 — Contract: drop columns + dead code
Drop `ProductionScan.current_stage`, `packing_stage`, `packing_start_time`, `packing_end_time`; remove dead stage constants.

### Phase 7 — Regression
Re-run Phase 0 green; smoke produce→pack→deliver, extra→store, and **satisfy-from-stock** order (closes with no run — must still reach packable via `demand.done`).

## Blast radius (from code maps)
- **BE ~14 files:** `progress_service`, `production_service`, `production_status_service`, `mywork_target_service`, `mywork_inventory_service`, `mywork_controller`, `pdf_service`, `transport_service`, `production_repository`, `transport_repository`, `con_sqlalchemy`, migrations.
- **FE ~16 files:** see Phase 5.
