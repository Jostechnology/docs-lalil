# ADR-010 Steps 3 & 4 — implementation plan

#module/production #status/proposed #techdebt

Detailed plan for the two remaining steps of [[ADR-010 — Dispatch and Produce-Form Are Orthogonal; the Worker Surface Is Run-Centric and Data-Driven]]. Step 2 (run-centric MyWork consolidation) is built — see [[MyWork dedup (deferred refactor)]]. These build on it.

> [!summary] In one line
> **Step 3** makes the produce form *capture which lot/serial of each material was used* (Axis B), writing it to the ledger CONSUME legs. **Step 4** lets a worker be *assigned a WIP run* and work it in the same run-centric surface. Step 3 is the smaller, self-contained one; Step 4 carries a real schema wrinkle (scan/progress are order/extra-keyed, WIP has neither).

---

## Step 3 — Axis-B produce-form: per-material lot/serial capture  ✅ BUILT (2026-06-27)

**Done:** `consume_bom_for_produced(..., selections={item_id: {lot_id}|{serial_ids}})` consumes the worker's chosen lot (`stock_service.draw_lot`) / scanned serials (`consume_serial`), run-anchored, with validation (serial count == needed; at the worker's location, IN_STOCK) and FIFO fallback when no pick. Threaded through `mywork_target_service.record_production` → `_produce_one`. `assignment_requirements` now returns `lots`/`serials` per LOT/SERIAL material at the worker's location. FE: `MyWorkOrderDetailPage` renders a lot-picker / serial-scanner per material (`MaterialPickers`), submits `consumed` per item. Tests: `tests/test_axis_b_consume.py` (4). **Backward-compatible** — no pick → FIFO (old behavior), so safe before the FE rolls out. OPERATOR-flow (`production_lot_service`) parity NOT yet done.

### What it is
When a worker produces an FG, for each **consumed BoM material** that is `LOT`- or `SERIAL`-tracked, the form must let them **pick the lot / scan the serials used**, and the consume must record that identity into the ledger. This is exactly the pushed-back "heating lot / spore serial" functions: *heating lot* = a LOT-tracked input the worker picks; *spore serial* = a SERIAL-tracked input the worker scans.

**Storage is already decided** — the `StockMovement` CONSUME leg (`lot_id`/`serial_id`, `ref=(PRODUCTION_RUN, run_id)`); no new table (ADR-010 Axis-B storage). The [[Production — Overview|Tracking page]] already reads it.

### The form is DERIVED, not configured
For the FG being produced, explode its **direct** BoM materials; each material's `Item.tracking_mode` decides its input control:
- `SERIAL` → scan/select the exact serials consumed (count must equal the consumed qty).
- `LOT` → pick the lot(s) consumed (the heating lot); may split across lots if one is short.
- `BULK` → quantity only (auto FIFO, as today).

No new stage field — it falls out of `tracking_mode` on the materials.

### BE changes
1. **A "produce requirements" read** — given a run (or FG item) + the worker's location, return each direct material with `{item, tracking_mode, required_qty, available_lots[], available_serials[]}` (available = what's pickable at the worker's location). New endpoint, e.g. `GET /api/mywork/<assignment_id>/produce-form` or fold into the assignment detail. Reuse `bom_service` (direct explosion) + `stock_repository` (lots/serials at a location).
2. **`mywork_inventory_service.consume_bom_for_produced`** — today consumes by qty (auto). Extend to accept a per-material **`lot_id` / `serial_ids`** map and write CONSUME movements with that identity, `ref=(PRODUCTION_RUN, run_id)`. For `SERIAL`: consume the specific serials (mark `CONSUMED`); for `LOT`: deduct from the chosen lot; for `BULK`: unchanged.
3. **`mywork_target_service.record_production`** — thread the worker's material choices from the submit payload into `_produce_one` → `consume_bom_for_produced`. (`record_production` already anchors to `a.run_id` — the genealogy ref is in place.)

### FE changes
The worker produce surface (MyWork / the produce modal) renders, per material, a **lot picker** (LOT) or **serial scanner/multiselect** (SERIAL), populated from the produce-requirements read. Submit the choices alongside the produced qty.

### Edge cases / decisions
- **SERIAL material with no scan** → block the produce (can't consume a serial without its identity).
- **Serial count must equal consumed qty** (1 serial = 1 unit).
- **Lot short** → allow splitting across lots, or block — decide (suggest: allow multi-lot pick).
- **Auto vs manual** → `BULK` stays auto FIFO; `LOT`/`SERIAL` require the worker's choice.
- Applies to **OPERATOR (lot) flow too** — `production_lot_service` already consumes at `PRODUCTION_RUN_LOT`; the same per-material capture should render there for consistency (it's the same Axis-B form).

### Key files
`app/services/mywork_inventory_service.py` (consume), `app/services/bom_service.py` (direct materials), `app/repositories/stock_repository.py` (lots/serials at location), `app/services/mywork_target_service.py` (`record_production`/`_produce_one`), `app/services/production_lot_service.py` (OPERATOR parity), FE produce surface (`LotExecution` / MyWork produce form).

---

## Step 4 — WIP worker assignment  ⏳ BE CORE BUILT (2026-06-27)

**Decisions:** scan-and-produce (derived, like FG); **one QR per WIP run**.

**Done (BE):** migration `c3d5e7f9a1b2` adds `run_id` to `t_production_scan` + `t_production_progress_event` (**apply to RDS**). `produced_for` gains `run_id`/`run_ids` scope. `resolve_target` `kind="WIP"` now populates ONE item = the run's output (`output_item_id`, target=`planned_qty`, produced via `produced_for(run_id=)`). `record_production` → `_record_wip`: produces the run output anchored to the run, writes a **run-keyed** progress event (`source_type="WIP"`, no order/extra), advances the scan, **no projection** (WIP parks on floor). `resolve_scan` resolves a WIP scan by `run_id`. `assign_production_bulk` already accepts `run_id` directly (WIP assignment was free). Controller PUT skips the order-only "Start"/active-item gates for WIP (`is_wip = not order and not extra`). Tests: `tests/test_mywork_target_service.py` WIP cases (resolve + produce partial/done + derived), 43 green.

**Surfacing — BE DONE (2026-06-28):**
- `mywork_controller._serialize_assignment` now routes WIP (no order/extra) through `resolve_target` → card/detail show the run output as the one item; adds `run_id` + `kind` to the payload. `production_run_service.wip_runs(production_id)` = the shared helper (worker-driven, aggregate-demand runs).
- `pdf_service._get_or_create_wip_run_scan(production_id, run_id)` mints one GENERATED scan per WIP run; `generate_wip_run_pdf(run_id, base_url)` renders its page+QR; folded into `generate_production_pdf_combined` (guard relaxed to allow WIP-only productions).
- `get_production_assignments` returns `wip_runs: [{run_id, run_no, output_item_id, item_name, planned_qty, workers[], locked}]` — the planner's assignable WIP lane. `assign_production_bulk` already accepts `run_id`.

**Worker surface — DONE (2026-06-28):** `MyWorkOrderDetailPage` detects `isWip` (`kind==="WIP"`) → item always active (no per-item Start gate), submits the one item directly, hides packing (WIP→DONE never WAITING_PACK). `MyWorkAssignment` gains `kind`/`run_id`. Reuses the Step-3 MaterialPickers. tsc clean.

**Planner WIP picker — DONE (2026-06-28):** `AssignWipModal.tsx` — a simple per-run worker dropdown over `wip_runs[]` (one owner per run, started runs locked), POSTs `{production_id, employee_id, run_id, workload:1}`. Mounted in `ProductionDetailV2` behind a "จัดสรร WIP" button (shows only when `wip_runs.length>0`). `AssignmentPayload` gains `run_id`. tsc clean (the 2 pre-existing ProductionProgressBar/ProductionDetail import errors are unrelated). **Step 4 is now click-to-work end-to-end.**

**Remaining (deferred):**
- **Supervisor console** keys workers/scan by `po_id` — worker-driven WIP runs appear with empty workers/scan_stage; needs run-keyed lookup when `po_id is None`.
- **SERIAL WIP output** (spawn serials) — `produce_fg` rejects SERIAL; needs `receive_serials`. Out of this cut. → planned in [[ADR-014 — Spawn Cultivation Is a LAB Run; Serial WIP Output Is Lot-Finalized]] (WIP produce resolved as **lot-finalize**, OPERATOR flow).

### What it is
Assign a worker to a **WIP run** (LAB/PREPARING) and let them work it in the same run-centric worker surface. Today WIP runs are `OPERATOR` (shared-floor console, no assignment); this flips a WIP stage's *dispatch* to `ASSIGNED`.

### The schema wrinkle (the real cost)
A WIP run's demand is **aggregate** — `production_id` only, **no order/extra** (ADR-005). But the order-centric execution layer keys on order/extra:
- `ProductionAssignment` — ✅ **already run-keyed** (ADR-009), so assigning a WIP run is expressible *now*.
- `ProductionScan` — ❌ keys `production_order_id`/`extra_item_id` (both nullable), **no `run_id`**. A WIP scan has neither → needs a **run handle on the scan**.
- `ProductionProgressEvent` — ❌ same: keys order/extra, no `run_id`. WIP progress needs a run handle.

So Step 4 needs **`run_id` on `ProductionScan` and `ProductionProgressEvent`** (a migration), and the produced-qty derivation for WIP keyed by run. This is the bulk of the work; assignment itself is free.

### BE changes
1. **Dispatch config** — set the WIP stage's `execution_flow = WORKER` (data), or a per-run dispatch override. Its runs become assignable.
2. **Assignment** — `assign_production_bulk` accepts a **`run_id` directly** (WIP has no order/extra to resolve from). The exercised lock + tight gate already key on the run.
3. **Scan + progress gain `run_id`** — migration adds `run_id` to `t_production_scan` and `t_production_progress_event`; a WIP scan/event carries the run, no order/extra. `produced_for` gains a `run_id`/`run_ids` scope (or a sibling aggregator) so WIP produced is summed per run.
4. **`resolve_target` for `kind="WIP"`** — populate `items` from the **run itself**: `item = run.output_item`, `target = run.planned_qty`, `produced = produced_for(run_id=...)`. (Today it returns empty items — Step 2 made it *not crash*; Step 4 makes it *workable*.)
5. **`record_production` for WIP** — produce the WIP output into the run's floor, anchored to the run; write a run-keyed progress event. (WIP produce mechanics already exist on the OPERATOR path — reuse, but driven by the worker scan dispatch.)
6. **Job-doc / QR** — `pdf_service` generates a scan per order/extra; extend to generate a **per-WIP-run scan + QR**.

### FE changes
- **Assign surface** — the assign modal allocates orders + extras; add **WIP runs** to the allocation pool (assign a worker to a WIP run). 
- **Worker surface** — a WIP work item shows the run's output + qty + its Axis-B produce form (Step 3). Reuses the run-centric surface from Step 2.

### Open questions
- **WIP produce: scan-derived (worker flow) vs lot-finalize (operator flow)?** A WIP stage flipped to ASSIGNED — does the worker scan-and-produce (derived, like FG) or still log lots? Cleanest: scan-and-produce, so dispatch fully decides the surface. Decide before building.
- **One worker per WIP run, or split?** WIP is batch-ish; likely one owner per run (simpler) vs the per-order workload split FG uses.
- **Scan token granularity** — one QR per WIP run (vs per-employee). Per-run is cleanest given the run handle.

### Key files
`app/con_sqlalchemy.py` (`ProductionScan` + `ProductionProgressEvent` add `run_id`; migration), `app/services/production_service.py` (`assign_production_bulk` accept `run_id`), `app/services/mywork_target_service.py` (`resolve_target` WIP items, `produced_for` run scope, `record_production` WIP produce), `app/services/pdf_service.py` (WIP scan/QR), FE `AssignProductionModal` (WIP runs in the pool) + the worker surface.

---

## Sequencing
Step 3 first (self-contained, no schema change, immediately useful — closes the heating-lot/spore-serial gap). Step 4 after (needs the `run_id`-on-scan/progress migration + the dispatch decision). Both depend on Step 2's run-centric surface, which is built.

## Related
- [[ADR-010 — Dispatch and Produce-Form Are Orthogonal; the Worker Surface Is Run-Centric and Data-Driven]]
- [[ADR-009 — Assignment Targets the Run, the Production-Layer Unit of Work]]
- [[MyWork dedup (deferred refactor)]] — Step 2 (built)
- [[Model — Production Ledger]] — Axis-B storage (the CONSUME legs)
