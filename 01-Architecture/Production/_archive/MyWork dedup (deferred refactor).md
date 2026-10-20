# MyWork dedup (deferred refactor)

#module/production #status/proposed #techdebt

A deferred readability cleanup of the MyWork worker flow, surfaced while doing the [[ADR-009 — Assignment Targets the Run, the Production-Layer Unit of Work]] re-key. **Decoupled from that migration** — see "Why it's now separate" below.

## What it is

`app/controllers/mywork_controller.py` (~1379 lines) and `app/services/mywork_inventory_service.py` answer the same few questions over and over, by hand, with copy-paste drift. The same `if a.production_order_id: … elif a.extra_item_id: …` dispatch appears **~10 times**, plus:

| Repeated pattern | copies | what each does |
|---|---|---|
| **Aggregate produced qty** from `ProductionProgressEvent.payload_json` (stages IN_PROGRESS/DONE/WAITING_PACK, sum `produced_quantity or quantity`) | **6** | `_build_context` progress_map (key `(name,target)`), `_load_extra_group` (by extra), pack Query-3 (by extra), `api_update_my_work` existing_progress (key `(name,target)`), service `_produced_by_name`, `_produced_for_extra` |
| **Resolve an assignment's target** (order vs extra) + load its product(s) + required qty | **5** | `_build_context`, `api_get_assignment_requirements`, `api_update_my_work` (normal), `requirements_summary`, `_load_extra_group` |
| **Resolve the scan** for an assignment (per-po → per-extra → per-employee fallback) | **3** | `_find_scan_for_assignment`, `_serialize_assignment`, pack pass-1 |
| **Extra-group loader** (single vs inline batch) | **2** | `_load_extra_group`, pack `740-813` |
| **assignment-fetch guard** (`filter_by(assignment_id, employee_id)` → 404) | **8** | every `<int:assignment_id>` route |

## What they're for

The worker app needs, per assignment: its **work target** (which order or extra), the live **scan**, the **items + required qty**, the **produced-so-far**, and on submit, to **record production** (consume BoM + produce FG + write a progress event + advance the scan + project done). All of that is currently inlined per endpoint instead of shared.

## Latent bugs found (worth fixing during the dedup)

- **Composite-key mismatch.** The produced aggregator uses a `(product_name, target_qty)` key on the *write* path (`api_update_my_work`) but a name-only key in the *service* read path (`_produced_by_name`) — same-name items can mis-sum between read and write.
- **Missing extra-level ownership branch** in `verify_and_record_scan` (covered today only by the per-employee `scan.employee_id` match). Partially mitigated in Step 1 via `assignment_for`.

## Proposed fix

A new `app/services/mywork_target_service.py` with three reusable pieces:

1. **`produced_for(*, production_order_id(s)|extra_item_id(s), key="name"|"name_target"|"sum")`** — the one progress aggregator. Collapses the 6 copies; pick ONE key convention to kill the composite-key bug.
2. **`resolve_target(a) -> AssignmentTarget{kind, run, order, extra, scan, items[], produced…}`** — the one "resolve assignment target" abstraction; collapses the ~10 dispatches + 5 item-loaders + 3 scan-resolvers. A batch `resolve_targets(assignments)` replaces `_build_context` and folds `_load_extra_group`/pack.
3. **`record_production(a, submitted_items, employee_id, body)`** — fuses the two ~100-line `api_update_my_work` write branches; order-vs-extra becomes data (`target.kind`), not two code paths. Anchors produce directly to `a.run_id`.

## Step 2 — BUILT (run-centric consolidation, 2026-06-27)

New `app/services/mywork_target_service.py` (test-first, `tests/test_mywork_target_service.py`):
- **`produced_for(...)`** — the one progress aggregator; **all 6 copies removed** (the 5 read sites swapped + the write one folded into record_production). Fixes the composite-key bug (name_target).
- **`resolve_target(a) → AssignmentTarget`** — run-centric (order/extra optional); `kind="WIP"` resolves cleanly (no crash). `resolve_scan(a)` is the one scan-fallback home; `_find_scan_for_assignment` routes through it.
- **`record_production(a, submitted, employee_id, scan=)`** — the two `api_update_my_work` write branches FUSED; produce anchored to `a.run_id` (drops `_resolve_fg_run` on the write path). The dead `_consume_produce_fg` was removed.

**Wired into the live controller:** write path (`api_update_my_work`) → `record_production`; read aggregators + scan resolver → the new helpers. JSON contract unchanged (output-identical swaps). Suite: 37 green. **Manual worker-flow verification pending** (no legacy coverage).

**Still inline (deferred, JSON-contract-risky):** the order/extra item-load *dispatch* in `_serialize_assignment` / `api_get_assignment_requirements` / `requirements_summary` could route through `resolve_target` too — lower value, higher risk; left as-is.

## What's been done (Step 1, shipped)

- **Ownership consolidated** → `production_service.assignment_for(...)`; api_auth + active-assignment + scan-ownership route through it.
- **Repository consolidated** → `production_repository.get_assignments(...)` (one builder; the 6 helpers are thin wrappers; supervisor + report inline joins routed through it).
- **Dead code removed**: `assert_production_order_ownership`, `_UNUSED_generate_extra_section_pdf`.

## Elevated by ADR-010 — now load-bearing, not just cosmetic

[[ADR-010 — Dispatch and Produce-Form Are Orthogonal; the Worker Surface Is Run-Centric and Data-Driven]] makes this refactor **the** mechanism, not a nicety: `resolve_target` must resolve a **run** (order optional), and `record_production` must be **driven by the produce-form (Axis B)** so one run-centric surface serves FG and WIP. Do it test-first.

## Why it was separate from ADR-009 (the re-key)

The 6 progress aggregators filter `ProductionProgressEvent.production_order_id`/`extra_item_id` — the **event's** columns, which the ADR-009 column-drop does **not** touch (it only removes the columns from `ProductionAssignment`). And the ~40 MyWork *instance* reads of `a.production_order_id` were made safe at B-drop by a **derived property** on the model (`a.production_order_id → a.run.demand.production_order_id`). So the re-key finished without this rewrite. This dedup is therefore **pure readability**, to be done **test-first** (MyWork has no automated coverage today) and on its own schedule.

## Related
- [[ADR-009 — Assignment Targets the Run, the Production-Layer Unit of Work]]
- [[Production assignment rule]]
