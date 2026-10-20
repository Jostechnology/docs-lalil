# Cost Build Plan (ADR-015 / ADR-016)

#module/production #module/cost #status/proposed

> Implementation plan for [[ADR-015 — Cost Is Derived From the Ledger; Only Purchase Cost Is Stored, Cache When Proven]] + [[ADR-016 — System Settings Are a Single-Tenant Key-Value Catalog; Values Are Effective-Dated]]. Strategy: **fix the foundation → build the read layer in parallel → contract (delete the two old systems)**. Test-first. The old cost systems stay live until the new read layer is verified, then are deleted wholesale — there is **no dual-write** (cost is derived, nothing to keep in sync) and **no data migration for cost** (only table drops).

## The shape of this build (why it differs from ADR-011)

Cost is **derived on read**, so most of this is new *read* code + deleting old *write* code. There is nothing to backfill (no cost is stored except purchased-lot `unit_cost`, which already exists). The two risks are: (1) the **foundation fact** (`purchased_lot.unit_cost`) is currently wrong (Phase 1), and (2) the new numbers will **legitimately differ** from the old systems (they fix bugs), so parity tests assert **hand-computed correct values**, not "matches the old snapshot."

## Confirmed scope (from grilling, 2026-07-02)
- Valuation = FIFO/drawn-lot, structural (not a setting). Material derived, no new storage.
- Labor by `ProductionStage.location_mode`: per-person = actual progress-event person-time; POOL = `ProductionRunLabor.work_count` override else stage standard; WAREHOUSE = 0.
- Rates effective-dated, resolved as-of production date, via the ADR-016 settings catalog.
- Order cost follows the lot via ADR-005 contributions; co-product split does not exist (single-output runs).
- Machine rate = depreciation/hr + maintenance/hr. Overhead absorbed on read by labor-hours. Scrap = derived loss.

## Known-wrong behaviors this build replaces (pin in Phase 0)
- `goods_receipt_repository.py:135-149` — cross-item **blended** `unit_cost` on every GR item line (per-item cost grouped at `:119` then discarded). **Wrong for multi-item GRs.**
- `stock_service` produce path — output lots stamped `unit_cost = 0` (e.g. `production_bom_service` produce calls). **FG/WIP carry no cost.**
- `production_run_cost_service._labor_cost` — run wall-clock duration × **global** rate (over/under-counts; ignores per-worker).
- `production_run_cost_service.compute` — `overhead_cost = 0.0` hardcoded.
- Two parallel systems: `ProductionRunCost`/`_input` (StockLot basis) and `ProductionCost`/`_row`/`_material` (legacy `InventoryLot` basis, via `production_repository.get_stock_usage_lot_costs:599`); `production_rollup()` never called; `save_production_cost` (`production_service.py:1740`) is the live production-level writer, triggered from `progress_service.py:339-341`.

## Phases

### Phase 0 — Characterization + correctness tests (test-first)
Pin what exists and **name what's wrong**. Two test kinds: (a) *characterization* of paths that are correct today (a single-item GR's `unit_cost`; a run's material cost off StockLot); (b) *red* tests asserting the **correct** value for the known bugs (multi-item GR per-item cost; produced-lot cost ≠ 0; per-worker labor), expected to fail until their phase lands. Honor [[lalil-api-test-hygiene]] (services commit; clean up in FK order). → `tests/test_cost_*`.

### Phase 1 — Foundation fix: GR per-item allocation (HARD PREREQUISITE)
`goods_receipt_repository.py:135-149`: replace `blended_unit_cost = total_cost / stock_qty` (stamped on every item line) with per-item `group["po_cost"] / group["po_qty"]` — the grouping already computed at `:119`. No schema change. Decide on **historical re-value**: existing mixed-GR lots hold wrong `unit_cost`; either a one-off correction script or accept pre-cutover error (flag to user). Freight/duty capitalization **out of scope**. Tests: multi-item GR → each lot its own cost; single-item GR unchanged.

### Phase 2 — Settings catalog (ADR-016) — infra prerequisite for labor/overhead/rates
New models `SystemSetting` (`key`, `value_type`, `description`) + `SystemSettingValue` (`system_setting_id`, `value`, `valid_from`) in `con_sqlalchemy.py`; migration off current head. `settings_service.get(key, as_of=None)` (latest `valid_from ≤ as_of`, default now; cast + per-key bounds) + repository (`db.session.query`, index `(system_setting_id, valid_from)`). Admin CRUD controller (append-a-value) + Marshmallow schemas. **Seed** cost keys via migration: `GLOBAL_LABOR_RATE`, `OVERHEAD_BASIS`, per-pool-stage `POOL_LABOR_RATE_{stage}` / `POOL_STD_WORK_PER_UNIT_{stage}`, machine maintenance basis. Batched resolver for hot paths (mirror [[ADR-013 — One Production Projection; Qty and Status Read Through a Single Batched Service]]). Tests: as-of resolution, type cast, bounds, unseeded-key raises.

### Phase 3 — Produced-lot cost derivation (D3) — prerequisite for all aggregates
The core read primitive. New `cost_service.lot_unit_cost(lot, as_of)`:
- Purchased lot → stored `unit_cost` (recursion base).
- Produced lot → `(material_in + conversion) / good_qty`, where `material_in = Σ CONSUME legs(ref=producing run) qty × lot_unit_cost(drawn_lot)` — **recurses** through WIP genealogy; `conversion` = Phase 4.
Stop stamping `unit_cost = 0` in `stock_service` produce calls (leave the column; produced value is read-derived, cache deferred per D3). Guard recursion (cycle-safe, memoize within a request). Tests: raw→WIP→FG cost recursion; scrap divisor = good qty (`SCRAP` reason excluded from output).

### Phase 4 — Conversion derivation (labor / machine / overhead)
New `ProductionRunLabor` side table (`run_id`, `work_count`, note) + migration. In `cost_service`:
- **Labor** — branch on `stage.location_mode`. EMPLOYEE: `Σ ProductionProgressEvent(ended_at−started_at) × Employee.salary_base(as_of)` (per worker, via `t_employee_salary_history`). POOL: `ProductionRunLabor.work_count × POOL_LABOR_RATE(as_of)` else `POOL_STD_WORK_PER_UNIT × good_qty × rate`. WAREHOUSE: 0.
- **Machine** — `machine_hours × (dep_per_hour + maint_per_hour)`; `maint_per_hour` from `Machine.remaining_maintenance_cost`+`fix_cost` over working hours (folds in the old separate maintenance allocation).
- **Overhead** — `scope_labor_hours × (OperationCostMonthly month_pool / month_total_labor_hours)`, month of the production date. All rates via `settings_service.get(..., as_of=production_date)`. Tests: each stage type; rate change → point-in-time (old production keeps old cost).

### Phase 5 — Aggregate read layer + repoint endpoints
`cost_service` batched aggregates: `run_cost`, `production_cost` (Σ its runs), `order_cost` (Σ ADR-005 demand contributions: run PRODUCE legs + pick ISSUE legs × lot cost), `extras_cost`, `scrap_loss`, category breakdown (`GROUP BY` material/labor/machine/overhead, end-to-end via genealogy walk). Repoint the existing read endpoints (`GET /production-run/<id>/cost`, `GET /production/<id>/cost`, `/production/<id>/material-cost`, `/order/<id>/cost-summary`) to `cost_service`, **preserving response field names** so FE needs no change. Tests: order fulfilled from 2 lots pays both lots' cost; extras land in extras account; multi-run production sums.

### Phase 6 — Contract: delete the two old systems (pure removal)
Delete `production_run_cost_service` (snapshot/compute/rollup), `save_production_cost` + its call in `progress_service.py:339-341`, `production_repository.get_stock_usage_lot_costs`, and the `InventoryLot`-based cost path. Drop tables `t_production_run_cost`, `t_production_run_cost_input`, `t_production_cost`, `t_production_cost_row`, `t_production_cost_material` (migration off head; no data migration — cost was derivable, snapshots are disposable). Remove now-dead schemas. Verify no caller remains (`grep`).

### Phase 7 — Regression
Re-run Phase 0 (red tests now green). End-to-end: GR (multi-item) → consume → produce WIP → consume WIP → produce FG → order fulfilled from specific lots → `order_cost` correct; extra FG → extras account; a `SCRAP` leg → loss line, good-qty divisor; edit a salary/setting value → **old** production re-reads unchanged (point-in-time), new production picks up the new rate.

## Dependency order
```
Phase 1 (GR fix) ─┐
                  ├─→ Phase 3 (lot cost) ─→ Phase 5 (aggregates) ─→ Phase 6 (delete) ─→ Phase 7
Phase 2 (settings)┴─→ Phase 4 (conversion) ┘
```
Phase 1 and Phase 2 are independent and can land in parallel. Phase 3 needs Phase 1; Phase 4 needs Phase 2; Phase 5 needs 3+4; Phase 6 only after 5 is verified against hand-computed values.

## Blast radius
- **New:** `cost_service.py`, `settings_service.py` + repository/controller/schemas, models `SystemSetting`/`SystemSettingValue`/`ProductionRunLabor`, ~4 migrations (settings tables + seed, ProductionRunLabor, drop-old-cost-tables).
- **Changed:** `goods_receipt_repository.py` (Phase 1), `stock_service.py` (drop `unit_cost=0` stamps), the 4 cost read endpoints/controllers (repoint), `con_sqlalchemy.py` (add/drop models), `ma_sqlalchemy.py`.
- **Deleted:** `production_run_cost_service.py`, `save_production_cost` + trigger, `production_repository.get_stock_usage_lot_costs`, old cost schemas.
- **FE:** none expected — cost read endpoints keep their response field names.

## Open (non-blocking)
- Pool `work_count` unit: person-hours (× rate directly) vs abstract work-units (needs a conversion). Recommend person-hours.
- Phase 1 historical re-value of mixed-GR lots: correction script vs accept pre-cutover error.
