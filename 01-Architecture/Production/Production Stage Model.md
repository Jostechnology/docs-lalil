# Production Stage Model

> How "stage" works after the WS-STAGE normalization (2026-06-08). Read this first when confused
> about LAB vs PREPARING vs PRODUCTION, pools/floors, or "why does spawn produce serials".

## TL;DR

A **stage** is a DB row (`t_production_stage`). It is mostly **data** you can create/edit at runtime. Only **one axis needs code**: `execution_flow` = **dispatch** (who works the run + where it surfaces). Everything else — including the **produce-form** (what the worker captures) — is data ([[ADR-010 — Dispatch and Produce-Form Are Orthogonal; the Worker Surface Is Run-Centric and Data-Driven]]).

```
stage = execution_flow   ← CODE: DISPATCH — who works the run (OPERATOR=SHARED_FLOOR, WORKER=ASSIGNED)
      + location_mode     ← data, pick 1 of 3 resolvers (a NEW resolver = code)
      + required_input    ← data, pick 1 of 3 (a NEW kind = code)
      + display/executor  ← pure data, free (name, icon, code, executor_key/route)
  (produce-form = what's captured ← DERIVED data: output + material tracking_mode + required_input — NOT a flow)
```

A new stage that reuses an existing flow + existing location mode = **100% data, no deploy**. A new stage needing its own cycle = **code the flow once**, then it's selectable like the rest.

---

## The concepts

### Stage (`t_production_stage`)
A work-center an item is produced at. Was a fixed Python enum (LAB/PREPARING/PRODUCTION); now a row so it can be created/edited. An item points at its stage via `Item.production_stage_id`; a run via `ProductionRun.stage_id`.

Columns: `code` (stable key) · `name`/`icon`/`sort_order`/`description` (display) · `location_mode` · `location_id` · `execution_flow` · `required_input` · `executor_key`/`executor_route` · `is_active`.

### `execution_flow` — THE code-bound axis = DISPATCH (who works the run)
It answers *who works the run and where it surfaces* — **dispatch only**, not what gets recorded ([[ADR-010 — Dispatch and Produce-Form Are Orthogonal; the Worker Surface Is Run-Centric and Data-Driven]]). Dispatch lives in code; the stage names which one.
- **`OPERATOR` = SHARED_FLOOR** — no per-worker assignment; worked at the **runs/stage console** by whoever is on the floor, in **lots/batches** (a run is a target, add N child lots each with its own machine/employee + start→finish; the run is *finalized* at the end; produced **stored** at finalize). LAB + PREPARING — same code path `production_lot_service`.
- **`WORKER` = ASSIGNED** — the run is **assigned to a specific worker** ([[ADR-009 — Assignment Targets the Run, the Production-Layer Unit of Work]]) who gets a QR/job-doc and **self-scans** via mywork; produced is **derived from the ledger** (the run is never completed through the runs UI, so many workers can split safely). PRODUCTION-stage FG today; a **WIP stage flipped to `WORKER`** becomes worker-assigned too — the assigned-scan surface is run-centric, so FG and WIP share it.
- *Note:* neither is "one-shot" — SHARED_FLOOR accumulates over many lots, ASSIGNED over many scans. The bit is **dispatch (shared vs assigned) + stored-vs-derived**, not the count.
- A genuinely **new** dispatch cycle = add a new flow value + write its executor + wire the dispatch. **That is the only thing that makes a stage un-creatable by data alone.**

### Produce-form — what the worker captures (data-driven, Axis B)
*What the produce surface records* is **derived, not a flow** ([[ADR-010 — Dispatch and Produce-Form Are Orthogonal; the Worker Surface Is Run-Centric and Data-Driven]]):
- **Output** — the output item's `tracking_mode` → SERIAL output (spawn) vs lot/bulk (`complete_lot`: `if SERIAL: receive_serials() else: produce()`).
- **Consumed materials** — each BoM material's `tracking_mode` → its input form: `SERIAL` → scan the serials used (spore serial), `LOT` → pick the lot used (heating lot), `BULK` → qty. Captured on the **CONSUME** `StockMovement` (`lot_id`/`serial_id`, `ref=run`) — the run-anchored material genealogy, no detail table.
- **Explicit input** — `required_input` (MACHINE / EMPLOYEE) adds a machine/operator field.

So `execution_flow` (dispatch) and the produce-form (capture) are **independent** — any combination is valid (e.g. ASSIGNED + serial-capture for a worker-assigned LAB run).

### `location_mode` — where inputs are picked-to & consumed-from (mostly data)
Pick 1 of 3 resolvers in `location_repository.working_location_for_stage`:
- **`POOL`** — a shared floor location (N workers). The floor is `location_id`, lazily created as `FLOOR-{code}` and self-healed back onto the row. (LAB/PREP today.)
- **`EMPLOYEE`** — the working employee's own location (1-person assembly zone). Falls back to the main warehouse when no employee is set. *(This also fixes the old "PRODUCTION pops straight out of WH-MAIN" gap — set an employee and it has a real pool.)*
- **`WAREHOUSE`** — the central warehouse (`WH-MAIN`). No staging; consume straight from stock.

Choosing among the 3 is free data. A genuinely **new** strategy (e.g. "split across 2 floors") would need a new resolver = code.

### `required_input` — what the produce surface demands (data, bounded)
`MACHINE` (e.g. PREPARING needs a steamer) · `EMPLOYEE` (e.g. LAB is person-driven) · `null` (none). Enforced in `stage_catalog.required_input_fields`. A 3rd kind needs code.

### `executor_key` / `executor_route` — pure display data
A label + a FE link for "where do I go to run this" (e.g. `PRODUCTION_RUN` → `/production`). No behavior — `production_executors` just echoes the row. Free to set.

---

## Common confusions (resolved)

- **"LAB is special because it makes serials."** ❌ No. Serial-vs-lot output is the **item's `tracking_mode == SERIAL`**, not the stage. A SERIAL item produces serials in *any* OPERATOR stage. `complete_lot`: `if item.tracking_mode == SERIAL: receive_serials() else: produce()`.
- **"LAB has its own flow."** ❌ LAB and PREPARING share `execution_flow == OPERATOR` — same code path. They differ only in data (`required_input`: EMPLOYEE vs MACHINE).
- **`/mushroom-spawn/lots` (executor SPAWN_LOT)** is the **legacy** spawn module — a separate system, NOT triggered by stage=LAB. The `executor_key` is just a display badge/link. See [[Spawn Flow]] for the full spawn lifecycle (cultivate → receive → withdraw → consume) and the role of every `t_spawn_*` table.
- **Two different "stage" words.** This doc is the **work-center routing stage** (LAB/PREP/PROD). The order-execution lifecycle (`GENERATED/STARTED/PACKING/STORED`, `current_stage`, `packing_stage`, `StageCounts`) is a *different* concept that shares the word — unrelated.

---

## Where everything is produced (the destination)

Every stage, every flow, funnels output into the **unified ledger**:
- **`StockSerial`** — serial items (spawn) · **`StockLot`** — lot/bulk items (bottles, FG)
- produced via **`ProductionRun`** (movements stamped `ref_type/ref_id = PRODUCTION_RUN(_LOT)`)
- cost + produced serials/lots snapshotted in **`ProductionRunCost`** at completion

So no matter how a stage behaves, the result lands in the same place. See [[Production Run & Cost]] if that note exists.

**Where it parks:** produced output lands at the **stage's floor** (`location` / `working_location_for_stage`), NOT `WH-MAIN`. It sits there until a person moves it onward (floor→floor or floor→`WH-MAIN`) via a manual `PickingRequest` TRANSFER. There is no auto-routing engine — sequencing is a human decision surfaced as visibility. See [[ADR-006 — Produced Output Parks at the Stage Floor; Transfer Is Manual]].

---

## Seeded stages (behavior-preserving)

| code | location_mode | execution_flow | required_input | executor |
|---|---|---|---|---|
| `LAB` | POOL (FLOOR-LAB) | OPERATOR | EMPLOYEE | SPAWN_LOT → /mushroom-spawn/lots |
| `PREPARING` | POOL (FLOOR-PREP) | OPERATOR | MACHINE | PRODUCTION_RUN → /production |
| `PRODUCTION` | EMPLOYEE (→warehouse fallback) | WORKER | — | PRODUCTION_RUN → /production |

---

## How to create a new stage

- **No-code (data only):** StagesPage → "สร้างขั้นตอน". Pick an existing `execution_flow` (OPERATOR/WORKER)
  + `location_mode` + `required_input`. Example: an **assembly zone** = `EMPLOYEE + OPERATOR + EMPLOYEE`. Point a SERIAL item at it → serial output, zero code.
- **Needs code (special):** only if it needs a brand-new `execution_flow` (its own cycle), a new `location_mode` resolver, or a new `required_input` kind. Add the value + its code path, then it's selectable like the rest.

---

## Key files (code map)

- Model: `app/con_sqlalchemy.py` → `class ProductionStage`, `Item.production_stage_id`, `ProductionRun.stage_id`
- Resolve/helpers: `app/services/stage_catalog.py` (the one place code reads a stage)
- Location resolution: `app/repositories/location_repository.py::working_location_for_stage`
- Flow dispatch: `app/services/stage_catalog.py::is_operator_driven`/`is_worker_driven` (the single predicate); `production_run_service.py::complete_run` (OPERATOR finalize vs WORKER), `production_lot_service.py` (the OPERATOR/lots executor)
- Executor display: `app/services/production_executors.py`
- CRUD: `app/services/production_stage_service.py` + `app/controllers/production_stage_controller.py`
- FE: `type_interface/ProductionRunType.ts` (StageInfo + label/badge fallbacks), `StagesPage.tsx` + `modals/production_modal/StageFormModal.tsx` (CRUD), `ProductionDetailV2.tsx` (branches on `stage_info.execution_flow`/`required_input`)
- Migration: `migrations/versions/f9c2e4a6b8d0_ws_stage_normalize.py`

---

## Integration flow

See [[Production Stage Flow]] for the Mermaid diagram of how these pieces connect.
