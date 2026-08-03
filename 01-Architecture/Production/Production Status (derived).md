# Production Status (derived)

> Why a Production no longer has a meaningful single stored status, and how the real
> status is computed. Companion to [[Production Stage Model]] and [[Production Stage Flow]].
> Locked 2026-06-10.

## The problem (anomaly)

`Production.status` (`ProductionStatus`: CREATED / IN_PROGRESS / DONE / CANCELLED) is a **flat linear relic** from before the multi-stage overhaul. After the overhaul a Production fans out into:
- N `ProductionRun` rows across stages **LAB / PREPARING / PRODUCTION**, each `DRAFT`/`DONE`/`CANCELLED` (a run is *in-progress* when `status==DRAFT` **and** `started_at` is set — no extra enum value),
- customer orders each with their own **fulfilment stage** (`fulfilment_stage`: pack → transport → deliver),
- extra items each with their own `extra_stage` (store / inventory-flow → `STORED`).

> [!note] ADR-011 supersedes the scan-stage half of this
> The old order **scan stage** (`GENERATED…DELIVERED` on `ProductionScan.current_stage`) is **dropped**. Produce progress is **derived from the run** (started_at + ledger vs planned); only the **fulfilment** half is stored, and it moves onto the entity — `ProductionOrder.fulfilment_stage` / `ProductionExtraItem.extra_stage`. `WAITING_PACK`/`WAITING_STORE` are derived (`demand.done AND fulfilment_stage IS NULL`). See [[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]].

### One order's stage, end to end (ADR-011)

The displayed stage is computed by `production_status_service.order_stage_map(po_ids)` (and `extra_stage_map` for extras) — **derived left of the seam, read off the stored column right of it**. No `scan.current_stage` anywhere.

```mermaid
flowchart LR
    G["GENERATED<br/>(derived: no produce yet)"]
    IP["IN_PROGRESS<br/>(derived: Σ produce > 0, demand not done)"]
    WP["WAITING_PACK<br/>(DERIVED: demand.done AND fulfilment_stage IS NULL)"]
    PK["PACKING"]
    PD["PACKED"]
    WD["WAITING_DELIVERY"]
    DV["DELIVERED"]

    G --> IP
    IP -- "demand.done" --> WP
    WP -- "first pack-scan writes" --> PK
    PK --> PD
    PD --> WD
    WD --> DV

    G:::derived
    IP:::derived
    WP:::derived
    PK:::stored
    PD:::stored
    WD:::stored
    DV:::stored
    classDef derived fill:#eef,stroke:#66c
    classDef stored fill:#efe,stroke:#393
```

Blue = **derived** (produce, from the run ledger + `demand.done`). Green = **stored** on `ProductionOrder.fulfilment_stage`. Extras follow the same shape with their own chain on `ei.extra_stage`: `… → WAITING_STORE* → STORING → STORED` (`*` derived).

One scalar can't summarise that. Concretely the stored status lies:
- It flips `CREATED → IN_PROGRESS` at **assignment** and only moves again at **full delivery** — so for ~the whole job it says `IN_PROGRESS` and tells you nothing.
- It **ignores `ProductionRun.status` entirely** — a Production can read `DONE` while runs are `DRAFT`, or all runs `DONE` while it still says `IN_PROGRESS`. Status is driven only by order scans + extras, a different axis from the runs.
- `CANCELLED` is in the enum but **no code ever sets it** (dead state).
- `production_step` (0–5) is maintained server-side but the **FE ignores it** (recomputes from stage counts) — two parallel progress notions that can disagree.
- DONE rollup is brittle: `_maybe_rollup_production` requires every order scan `== DELIVERED` (`_PACKED_OR_LATER = {STAGE_DELIVERED}` despite its name), and any one extra not `STORED` blocks DONE forever.

## Decision: derive, don't store

The stored `Production.status` is **kept only as a coarse filter + the trigger for cost rollup** (`save_production_cost` fires when the stored rollup reaches DONE). It is **NOT the display truth.** The real status is computed on read by one function — one truth for detail / list / reports.

`app/services/production_status_service.py::derive_production_status(production_id)` →
```
{
  phase, phase_label,            # derived phase (below)
  stored_status,                 # the old scalar, for reference/filter only
  has_runs, has_assignments,
  runs: {done, total},
  stages: [{code,label,done,in_progress,total,planned_qty,actual_qty}],  # per LAB/PREP/PROD
  orders: {total, delivered, by_stage},
  extras: {total, stored, by_stage},
}
```

### Derived phases (precedence)
1. `CANCELLED` — stored status is CANCELLED.
2. `DRAFT` ("แบบร่าง (วางแผน)") — stored status is DRAFT: the editable planning sandbox before "ยืนยันแผน" ([[ADR-008 — Iterative Planning Runs on a Draft-Phase Production]]).
3. `PLANNING` ("รอวางแผน (MRP)") — no non-cancelled runs yet (MRP not run).
4. `PLANNED` ("พร้อมจัดสรรงาน") — runs exist, not yet assigned.
5. `DONE` ("เสร็จสิ้น") — all runs DONE **and** all orders delivered **and** all extras stored.
6. `IN_PROGRESS` ("กำลังผลิต") — otherwise.

Endpoint: `GET /api/production/<id>/status`. FE `ProductionDetailV2` calls it in `load()` and renders the phase badge + a per-stage chip strip (`ห้องแล็บ 1/2 · นึ่ง/เตรียม 0/1 · ผลิต 0/3`) instead of the raw `prod.status`.

## Related decision: MRP gates assignment (locks the produce plan)

`assign_production_bulk` **refuses** to assign workers unless the plan is confirmed (not DRAFT, [[ADR-008 — Iterative Planning Runs on a Draft-Phase Production]]) and the assigned order/extra has its **one live run** (tight gate, [[ADR-009 — Assignment Targets the Run, the Production-Layer Unit of Work]]). Assignment **keys on that run** (`run_id`); the runs' `planned_qty` is the produced-qty plan it locks onto. The lock is *soft*: producing beyond it stays possible via the **Extra** path — see [[extra-fg-double-stockin]] / Extra module. A run frozen once **exercised** (work begun) can't be reassigned ([[ADR-007 — Planning Is Iterative Until a Line Is Exercised; the Exercised Lock]]). FE disables "จัดสรรงาน" while DRAFT / until runs exist.

## Not done / future
- Stored-status cleanups still open: wire or drop `CANCELLED`, decide `production_step`'s fate, collapse the extra dual-status (`status` vs `extra_stage`). Deferred — derived view supersedes them for display, so these are now cosmetic, not blocking.
- **ADR-011 build — ✅ DONE.** `scan.current_stage`/`packing_stage` dropped; `ProductionOrder.fulfilment_stage` added; produce-progress reads repointed to the run derivation (`order_stage_map`/`extra_stage_map`); the event-summing engines (`_auto_complete_*`, `append_event`, `_sum_produced`) deleted and the manual `/progress` path routed through `post_production`; `project_*_done` slimmed to the thin `CustomerOrder.status`/`ei.extra_stage` writers; the ADR-007 "exercised" signal now reads progress-event existence, not scan stage. See [[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]].
- List page + reports still show their own derivations; point them at the same endpoint/function when convenient (one truth).
