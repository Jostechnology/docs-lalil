# ADR-015 — Cost Is Derived From the Ledger; Only Purchase Cost Is Stored, Cache When Proven

#decision #module/production #module/cost #status/unverified

## Status

Proposed (2026-07-02) — design-first. Supersedes the two de-facto, unratified cost systems in code (`ProductionRunCost`/`_input` and `ProductionCost`/`_row`/`_material`) and the never-called `production_rollup`. No prior cost ADR exists; the `[[Production Run & Cost]]` note referenced by [[Production Stage Model]] was never written. This ADR is that decision.

> **Revised after scrutiny (2026-07-02).** The first draft proposed a stored `ProductionCostLeg` table and a birth-time `unit_cost` stamp. Tracing the code refuted the premise: conversion cost is *already derived* on read from run-lot attributes (`production_run_cost_service._labor_cost`/`_machine_cost`), and an overhead absorption rate stamped at completion is impossible — `OperationCostMonthly` has no capacity column and the period total is unknowable until period close. The user chose **compute-on-read, cache-when-proven** (aligning cost with `run.produced`, [[ADR-001 — Production Run Is the Production Ledger]]), which dissolves both problems: at read time the period's actual hours are known, and no cost table is needed. This ADR reflects the revision.

> **Trace finding (2026-07-01):** cost is currently stored twice and never reconciled. A per-run system snapshots at run completion off the unified `StockLot` ledger; a per-production system recomputes at Production-DONE off the **legacy** `InventoryLot`. `production_rollup()` — the intended bridge — has zero callers. `overhead_cost` is a declared column always written `0.0`. Produced FG output lots are stamped `unit_cost = 0`, so cost does not round-trip onto output.

## Context

Cost accreted into two parallel books because the stock ledger ([[Model — Production Ledger]]) carried **quantity but no value**, and the two side-tables drifted. This is the exact failure [[ADR-001 — Production Run Is the Production Ledger]] fixed for *quantity*: two engines wrote produced qty in two places until truth moved onto the one ledger and everything else derived from it. Cost is the same problem one layer down, and takes the same cure.

The vault philosophy is **derive from the ledger, cache only when proven; never stamp a running total**. Cost obeys it once you see that everything cost needs is *already recorded*:

- **Material** — each CONSUME leg records the lot drawn (`StockMovement.lot_id`/`serial_id`, [[ADR-010 — Dispatch and Produce-Form Are Orthogonal; the Worker Surface Is Run-Centric and Data-Driven]]); each lot carries `unit_cost`. Material cost is a join — nothing to store.
- **Conversion** (labor / machine / overhead) — derivable from run-lot attributes already captured: `started_at`/`produced_at` (duration), `machine_id`, worked seconds, `employee_id` on postings. `production_run_cost_service` already computes labor and machine this way. No stock counterpart is needed because none is stored — it is *computed*, not *derived-from-movements*, but still on read.
- **A produced lot's own cost** — a function of the above: `(material_in + conversion) / output_qty`. Because a WIP lot is consumed by the next stage as an ordinary valued input, cost **recurses down the lot genealogy** on read, terminating at purchased lots.

The one thing the ledger cannot compute is the **cost of a purchased lot** — that is a receipt fact (allocated PO cost ÷ qty), and it is already stored on `StockLot.unit_cost` at GR. So: **store the purchase, derive everything else.**

**Policy locked with the user (2026-07-02):** compute-on-read with cache-when-proven (no cost tables); overhead built now (no v2); valuation follows the drawn lot (FIFO selection for BULK/LOT, specific for SERIAL); order cost follows the lot via ADR-005 contributions; machine rate = depreciation + maintenance per hour used; overhead absorption basis = labor-hours.

## Decision

**Cost is derived from the ledger on read, never stored — the same rule as `run.produced`. The only stored cost is a purchased lot's `unit_cost` (a receipt fact). Produced-lot cost, material, labor, machine, overhead, and every run/production/order aggregate are computed on read by summing ledger facts and run-lot attributes, and materialized into a cache only when profiling proves it. There are no cost tables; the two side-table systems and `production_rollup` are retired.**

### 1. Material cost is derived; valuation follows the drawn lot

`material_cost(scope) = Σ (CONSUME_leg.qty × drawn_lot.unit_cost)` over the movements in scope. The ledger already records which lot each leg drew, so this is a join with nothing written at consume time. **Valuation always follows the lot actually drawn.** Lot *selection* is **FIFO for BULK/LOT** (`stock_service.consume` → `_draw_down`) and **specific for SERIAL** (or when an operator sets `PickingRequestLine.lot_id`) — so the effective method is FIFO for bulk materials, specific for serials. Because cost reads the same facts as stock, material cost and on-hand can never disagree — the ADR-001 guarantee extended to value.

**Valuation method is structural, not a setting.** The sibling TMS (tms-2) exposes a rolling weighted-average-cost knob as a tenant setting; lalil deliberately does **not**. WAC blends distinct lots into one number, erasing the per-lot / per-serial traceability the whole ledger is built on ([[ADR-010 — Dispatch and Produce-Form Are Orthogonal; the Worker Surface Is Run-Centric and Data-Driven]]) — wrong for a LOT/SERIAL-heavy domain (heating batches, spawners). Switching method is a full recompute + migration, not a runtime toggle, so it is hardcoded. (Cost **rates and config** — global labor rate, overhead basis, working hours — *do* live in the new settings catalog; see Decision 8.)

### 2. Conversion cost is derived on read from run-lot attributes

No stored legs. Computed from what the run and its lots already record. **Every rate is resolved as-of the production's completion date** (Decision 7) so re-reading history stays point-in-time correct:

- **LABOR** depends on the stage's `location_mode`, because that decides whether actual worker time exists:
  - **Per-person stages** (`location_mode = EMPLOYEE`, `WORKER` execution_flow) — **actual**: `Σ over the run's ProductionProgressEvents of (ended_at − started_at) × worker_rate`, `worker_rate` from `Employee.salary_base` resolved as-of the production date (`t_employee_salary_history`, Decision 7). Person-time, not wall-clock — multi-worker falls out naturally; MyWork is the one-worker case. (Fixes today's `_labor_cost`, which uses run wall-clock duration × a global rate and so over/under-counts.)
  - **Pool stages** (`location_mode = POOL`) — the system has **no roster, headcount, or per-worker time** for a shared floor, so actuals are structurally unrecoverable. The operator may enter an **overrideable `work_count`** (a labor input — e.g. person-hours; a *stored input*, like a meter reading, not stored cost) held in a **side table keyed to the run** (`ProductionRunLabor` — `run_id`, `work_count`, optional note; not a column on `ProductionRun`, keeping the run model clean and the input sparse). Cost derives on read: `labor = work_count × rate_as_of_date`. When no `work_count` row exists, fall back to the stage **standard** (`standard_work_per_unit × good_qty`). Both `rate` and `standard_work_per_unit` are per-stage keys in the settings catalog (Decision 8 / ADR-016), effective-dated (Decision 7).
- **MACHINE** = `machine_hours × machine_rate`, `machine_rate = depreciation_per_hour + maintenance_per_hour` (Decision 6).
- **OVERHEAD** = `labor_hours × overhead_rate` (Decision 4).

### 3. A produced lot's cost is derived on read (recursing genealogy); only purchase cost is stored

```
purchased_lot.unit_cost = this_item's_PO_cost / this_item's_qty   # STORED at GR — the one input fact
                          # per-item, NOT a cross-item blend (see Prerequisite below)
produced_lot.unit_cost  = ( material_in + conversion ) / output_qty     # DERIVED on read
                          # material_in recurses: a consumed WIP lot's cost is itself derived this way,
                          # terminating at purchased lots
```

This replaces the current `unit_cost = 0` stamp on produced lots. WIP, sub-assembly, and FG are all "a lot born from an event," valued by the same recursive rule. **No birth-time stamp** — the number is computed on read, so a later correction to an input lot's cost or a rate flows through without re-stamping. **Cache when proven:** if genealogy recursion is a measured hot path, materialize `unit_cost` on the produced lot as a cache, invalidated when an ancestor lot's cost or a rate changes — exactly ADR-001's "cache only if profiling demands it."

### 4. Overhead is absorbed on read; the period is known at read time

`OperationCostMonthly` is the monthly cost pool. Computed on read:

```
overhead_rate(month)  = month_pool / month_total_labor_hours     # both known at read time
overhead(scope)       = scope_labor_hours × overhead_rate(month of scope)
```

Because cost is computed on read, the period's **actual** total labor-hours are already known — the circular timing that made a completion-time stamp impossible does not arise, and no budgeted/predetermined rate + variance machinery is needed. Basis = **labor-hours** (every event logs labor; not every event runs a machine). This retires the hardcoded `overhead_cost = 0.0` and finally wires `OperationCostMonthly`, which today feeds only a report.

### 5. Order cost follows the lot, via ADR-005 demand contributions

There is no order↔lot table and none is added. The handle already exists: a demand's **contributions** ([[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]]) each carry a lot through their ledger leg — runs via their PRODUCE leg's FG lot, picks via their ISSUE leg's drawn lot.

```
order_line.cost = Σ over the line's demand contributions ( contribution_qty × contribution_lot.unit_cost )
                  # produce contributions → the run's produced FG lot; pick contributions → the drawn lot
order.cost      = Σ its lines
```

The order pays for the exact lots it was fulfilled from, at those lots' derived cost. **Extras** (FG produced under no order — [[ADR-012 — A Demand Cannot Be Over-Committed; Excess Is the Extra Path]]) are the extra-demand's produced lots; their cost is a **production-extras** account and moves with the lot if later sold or claimed.

**Per-product cost is direct — there is no joint-cost split.** A `ProductionRun` has exactly one `output_item_id` (NOT NULL). When a Production serves several products, each is made by its **own** run(s), so they never share a production event and there is nothing to allocate: product P's cost = its own runs' material + conversion. (An earlier draft proposed splitting a shared event's conversion across co-products by workload — removed 2026-07-02, confirmed unreachable: runs are single-output, and `workload` is an [[ADR-009 — Assignment Targets the Run, the Production-Layer Unit of Work|assignment]] concept, not a cost basis.) The only *shared* pools are period **overhead** (allocated by labor-hours, Decision 4) and **maintenance** (by machine-hours, Decision 6) — never by workload.

### 6. Machine rate = depreciation + maintenance, per hour used

`machine_rate = depreciation_per_hour + maintenance_per_hour`:

- `depreciation_per_hour` = `purchase_price / (useful_life_years × 365 × working_hours_per_day)` (today's `_machine_cost` basis).
- `maintenance_per_hour` = the machine's accrued maintenance pool `Machine.remaining_maintenance_cost` spread over the same lifetime working-hours denominator as depreciation — cost per hour used. (NB: there is no `Machine.fix_cost` column — `fix_cost` lives on `MachineMaintenance`; whether to sum `MachineMaintenance` rows / `PmRepairRequest.repair_cost` into the pool instead of using the `remaining_maintenance_cost` balance is an open refinement, see Open Questions.)

Today's machine cost is depreciation-only and the maintenance pool lives in a separate Production-level allocation; this folds both into one hourly rate, derived on read.

### 7. Rates are effective-dated; cost-on-read resolves them as-of the production date

Because cost is computed on read, editing a rate would otherwise re-cost all history at today's value (a July salary rise silently changing June's cost). To keep history point-in-time correct, **every rate is resolved as-of the production's completion date**, not at its current value:

- **Salary** — `t_employee_salary_history` (already effective-dated).
- **Overhead pool** — `OperationCostMonthly` is already stamped by month (`operation_cost_date`); read the row for the production's month.
- **Machine** — `purchase_price` is fixed at purchase; depreciation is a function of elapsed time, already point-in-time.
- **Settings-catalog cost rates** (Decision 8) — the catalog stores an **effective-dated value history** for any cost-relevant key, so a global-labor fallback rate or a co-product basis resolves as-of date like every other rate.

This resolves the draft's open "rate history" question: point-in-time fidelity, achieved mostly through sources that are *already* dated, with the settings catalog carrying its own value history for the rest.

### 8. Cost rates and config live in a Settings catalog (new)

Cost's rates and config live in the **System Settings catalog** — its own decision, [[ADR-016 — System Settings Are a Single-Tenant Key-Value Catalog; Values Are Effective-Dated]] (cost is its first consumer). Cost contributes these keys: `GLOBAL_LABOR_RATE` (per-person fallback), `OVERHEAD_BASIS`, per-pool-stage labor rate + `standard_work_per_unit`, machine maintenance basis. All are `INT`/`STR`/`BOOL`/`ENUM` typed and **effective-dated** (ADR-016 makes every setting value effective-dated, so as-of resolution per Decision 7 is automatic). This is the home for cost knobs that are *config*; the valuation method (Decision 1) is *structure* and is deliberately **not** a setting (ADR-016 Decision 5).

### 9. Scrap is a derived loss, not absorbed (v1)

`SCRAP` is already a distinct movement reason (`stock_service.py`). Yield loss is therefore separable for free: the produced-lot divisor is **good output qty**, and scrapped material's value is a **derived loss line** (`Σ SCRAP_leg.qty × drawn_lot.unit_cost`), not absorbed into the good units' cost. If normal-loss absorption is later wanted, it is a divisor change, not new storage.

## Consequences

- **Good:** one cost book, and it is the ledger. Every total is a computation over facts already recorded — run, production, order, category, extras. No second table, no `rollup`, nothing to reconcile or drift because nothing is stored to drift *from*.
- **Good:** material cost and stock read the same facts — they cannot disagree (ADR-001 guarantee, extended to value). `unit_cost = 0` on produced output is fixed; extra-FG's recursive cost hack disappears — it falls out of Decision 3.
- **Good:** no migration to write cost tables or backfill legs — deleting the two systems is pure removal. Historical productions re-cost correctly on read from their existing ledger + run-lot attributes (subject to rate history availability).
- **Good:** a later correction (a fixed purchase cost, a changed rate) flows through every dependent cost on next read — no stale stamped snapshot.
- **Good:** end-to-end category breakdown (labor share of a finished bottle across all stages) is derivable by walking the genealogy and summing by category on read — no stored cost vector needed.
- **Tradeoff:** cost is a `Σ`-on-read with a genealogy recursion for produced lots. Deep genealogies (many stacked WIP stages) make the recursion non-trivial; mitigate with the Decision 3 cache **only if** profiling shows it — do not pre-optimize.
- **Tradeoff:** point-in-time fidelity requires rates to be **effective-dated** (Decision 7). Mostly free — salary (`t_employee_salary_history`), overhead (`OperationCostMonthly` monthly rows) and machine (fixed purchase) are already dated — but the new settings catalog must carry a value-history for its cost-relevant keys, and cost-on-read must resolve each rate as-of the production date rather than reading the current value.
- **Tradeoff:** labor splits by stage type (Decision 2). Per-person stages get exact person-time (new work — today's path ignores per-worker events); pool stages can only be **standard-costed** (no actuals exist) unless the operator enters a run `work_count`. Cost accuracy at pool stages is therefore only as good as the standard or the operator's input.
- **Sequencing:** fixing produced-lot cost (Decision 3) is the prerequisite — until produce yields a real derived `unit_cost`, every downstream derivation reads zeros. It ships and tests before the aggregates.
- **Hard prerequisite (upstream bug):** the *purchased* lot `unit_cost` — the one stored fact the whole model derives from — is today a **cross-item blend** (`goods_receipt_repository.py:135-149`: `total_PO_cost / total_qty` stamped on every item line, discarding the per-item grouping already computed at line 119). Multi-item GRs happen, so this mis-values every mixed receipt (a cheap and an expensive item both get the qty-weighted average). Must be fixed to per-item (`group["po_cost"] / group["po_qty"]`) **before** ADR-015, or the model is built on a wrong number. Inbound freight/duty capitalization is **out of scope** (v1) — `unit_cost` = PO line price only.

## Open Questions

1. **Pool-stage `work_count` unit.** Locked to person-hours during build; confirm the per-stage `standard_work_per_unit` fallback default. (Storage resolved: side table `ProductionRunLabor`.)
2. **Machine maintenance pool source.** v1 (built) uses the `Machine.remaining_maintenance_cost` balance spread over lifetime working-hours. Alternative: sum `MachineMaintenance.fix_cost` / `PmRepairRequest.repair_cost` events into the per-hour pool. Confirm v1 is acceptable or switch to the event sum.

*Resolved during grilling (2026-07-02):* valuation is structural, not a setting (D1); rate history via effective-dated resolution as-of production date (D7); cache — stay fully on-read, materialize only when profiling proves a hot path (D3); labor split by `location_mode` — per-person actual from progress-event person-time, pool via overrideable run `work_count` (side table) else stage standard (D2); co-product split removed — runs are single-output, per-product cost is direct (D5); settings catalog gets its own ADR — [[ADR-016 — System Settings Are a Single-Tenant Key-Value Catalog; Values Are Effective-Dated]] (D8).

## Related

- [[ADR-001 — Production Run Is the Production Ledger]] — derive-from-ledger / cache-when-proven; this applies the same rule to value
- [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]] — the contributions order cost (Decision 5) follows
- [[ADR-006 — Produced Output Parks at the Stage Floor; Transfer Is Manual]] — where produced (now-valued) lots land
- [[ADR-010 — Dispatch and Produce-Form Are Orthogonal; the Worker Surface Is Run-Centric and Data-Driven]] — CONSUME legs carry `lot_id`/`serial_id`; the genealogy material cost derives from
- [[ADR-012 — A Demand Cannot Be Over-Committed; Excess Is the Extra Path]] — the extras whose cost forms the extras account
- [[ADR-013 — One Production Projection; Qty and Status Read Through a Single Batched Service]] — the batched read pattern cost aggregation should mirror
- [[ADR-016 — System Settings Are a Single-Tenant Key-Value Catalog; Values Are Effective-Dated]] — where cost rates + config live, effective-dated (Decision 8)
- [[Model — Cost]] — the derivations and diagram for this ADR
- [[Cost Build Plan (ADR-015 016)]] — the phased implementation plan
- [[Model — Production Ledger]] — the quantity ledger this values
