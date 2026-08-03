# Model — Cost

#model #module/production #module/cost #status/proposed

> Cost is **derived from the quantity ledger** ([[Model — Production Ledger]]) on read — never stored,
> the same rule as `run.produced`. The **only stored cost is a purchased lot's `unit_cost`** (a receipt
> fact). Produced-lot cost, material, labor, machine, overhead, and every run/production/order aggregate
> are computed on read and cached only when profiling proves it. **No cost tables.** See
> [[ADR-015 — Cost Is Derived From the Ledger; Only Purchase Cost Is Stored, Cache When Proven]].

## Why This Shape Exists

The stock ledger carries quantity but no value, so cost accreted into two side-tables that drifted (see ADR-015 trace finding). The fix mirrors [[ADR-001 — Production Run Is the Production Ledger]]: put the one input fact where it belongs (purchase cost on the lot at GR) and **derive everything else on read**. Cost splits by one test — *is it a stored input, or a computation over facts the ledger already has?*

| Cost | Already recorded as… | Treatment |
|------|----------------------|-----------|
| Purchased-lot cost | GR allocates PO cost → `StockLot.unit_cost` | **Stored** (the one input fact) |
| Material | CONSUME leg's `lot_id`/`serial_id` × lot `unit_cost` | **Derived** on read (join) |
| Labor / Machine / Overhead | run-lot `started_at`/`produced_at`, `machine_id`, `employee_id`, worked seconds | **Derived** on read (compute) |
| Produced-lot cost | function of its consumed lots + conversion | **Derived** on read (recurses genealogy); cache when proven |

## Diagram — cost is a read over the quantity ledger

```mermaid
flowchart TD
    GR["<b>Goods Receipt</b><br/>allocated PO cost / qty"] -- "STORED (one input fact)" --> PLOT["<b>purchased lot.unit_cost</b>"]

    subgraph READ["COST = COMPUTED ON READ (nothing stored below)"]
        direction TB
        MAT["<b>material_in</b> = Σ CONSUME.qty × drawn_lot.unit_cost<br/>(ledger already records the drawn lot)"]
        CONV["<b>conversion</b> = labor + machine + overhead<br/>from run-lot attrs: duration, machine_id,<br/>employee_id/worked_sec, period pool"]
        PROD["<b>produced lot.unit_cost</b><br/>= (material_in + conversion) / good_qty<br/>recurses: a consumed WIP lot's cost is itself derived"]
        MAT --> PROD
        CONV --> PROD
    end

    PLOT -. "consumed → valued at its stored cost (recursion base)" .-> MAT
    PROD -. "a WIP lot consumed by the next stage" .-> MAT

    subgraph AGG["AGGREGATES · all derived (Σ at a scope)"]
        direction TB
        RUNC["run cost = material(ref=run) + conversion(run)"]
        PRODC["production cost = Σ its runs"]
        ORDC["order cost = Σ (contribution_qty × contribution_lot.unit_cost)  · ADR-005"]
        EXTRAC["extras account = extra-demand's produced lots"]
    end
    MAT --> RUNC
    CONV --> RUNC
    PROD --> ORDC
    RUNC --> PRODC
    PROD --> EXTRAC
```

## Key Derivations

```
# THE ONE STORED FACT — purchased lot cost at GR (existing)
purchased_lot.unit_cost = allocated_PO_cost / qty

# MATERIAL — derived; valuation follows the drawn lot (FIFO select for BULK/LOT, specific for SERIAL)
material_cost(scope) = Σ (mv.qty × drawn_lot.unit_cost)
                       WHERE mv.reason = CONSUME AND mv IN scope        # lot via mv.lot_id/serial_id

# CONVERSION — derived on read from run-lot attributes (no stored legs); rates resolved as-of prod date
labor  = per stage.location_mode:
   EMPLOYEE/per-person: Σ (progress_event.(ended_at−started_at) × worker_rate)   # actual person-time
   POOL:                run.work_count × rate   (operator input)                  # else standard fallback:
                        standard_work_per_unit × good_qty × rate                  # per-stage settings keys
   WAREHOUSE:           0
machine  = machine_hours × (dep_per_hour + maint_per_hour)     # dep_per_hour = price/(life·365·hrs/day)
                                                                #   maint_per_hour = maint pool / working hours
overhead = labor_hours × (month_pool / month_total_labor_hours)  # period known at read time — no circular timing

# PRODUCED LOT COST — derived on read, recurses genealogy, cache only when proven (replaces unit_cost = 0)
produced_lot.unit_cost = (material_in + conversion) / good_output_qty
                         # one run = one output_item_id → no joint-cost split; per-product cost is direct
                         # good_output_qty = output minus SCRAP (scrap is a derived loss, not absorbed — v1)
                         # all rates resolved as-of the production's date (effective-dated) — point-in-time

# AGGREGATES — all Σ on read
run.cost        = material_cost(ref=run) + conversion(run)
production.cost  = Σ run.cost over the production's runs           # replaces save_production_cost + rollup
order_line.cost = Σ (contribution_qty × contribution_lot.unit_cost)  over the demand's runs+picks   # ADR-005
order.cost      = Σ its lines
extras.cost     = Σ produced_lot.unit_cost × qty  for extra-demand lots with no order claim
scrap_loss(scope)= Σ (SCRAP_leg.qty × drawn_lot.unit_cost)
adjustment_loss(scope) = Σ (ADJUST OUT leg.qty × lot_unit_cost)   # stock-count shrink — ADR-017
adjustment_gain(scope) = Σ (ADJUST IN  leg.qty × lot_unit_cost)   # found stock; balances adjusted-up draws — ADR-017

# WIP recursion — no special case: a WIP lot is consumed as an ordinary valued input whose cost is
#   itself derived, terminating at purchased lots. End-to-end category = walk genealogy, GROUP BY category.
```

## Entity Field Notes (target state)

**No new tables.** Cost adds no schema; it is a read layer over existing entities.

### StockLot / StockSerial (existing — cost semantics change)
| Field | Status | Notes |
|-------|--------|-------|
| `unit_cost` | existing | **Purchased lots:** stored at GR = **this item's** PO cost / this item's qty (per-item, not a cross-item blend — current GR code blends; hard prerequisite fix, see ADR-015). Freight/duty not capitalized (v1). The one input fact. **Produced lots:** stop stamping `0`; value is **derived on read** = (material_in + conversion)/good_qty. Optional: materialize as a cache column, invalidated when an ancestor lot's cost or a rate changes — only if profiling proves the recursion hot |

### StockMovement (existing — no change)
| Field | Status | Notes |
|-------|--------|-------|
| `qty`, `lot_id`/`serial_id`, `ref`, `reason` | existing | material cost derives from `qty × drawn_lot.unit_cost`; scrap loss from `reason = SCRAP`. **No `value` column** — the ledger stays quantity-only; value is a read-time join |

### ProductionRun / ProductionRunLot (existing + one new input)
| Field | Status | Notes |
|-------|--------|-------|
| `started_at`/`produced_at`, `machine_id` | existing | machine hours + duration the machine/overhead cost derive from |
| `ProductionProgressEvent.(employee_id, started_at, ended_at)` | existing | per-person labor: actual person-time × per-worker rate (ADR-011 demoted these to a timeline document — the right source for labor) |
| `ProductionRunLabor` (pool stages) | **new side table** | `run_id` + overrideable `work_count` (operator labor input for `location_mode = POOL` runs) — a *stored input* (like a meter reading), not stored cost. No row → fall back to the stage's `standard_work_per_unit`. Side table (not a column on `ProductionRun`) keeps the run model clean and the input sparse |

### Employee / Machine / OperationCostMonthly (existing — the rates)
| Field | Status | Notes |
|-------|--------|-------|
| `Employee.salary_base` (+ `t_employee_salary_history`) | existing | per-worker labor rate; history table enables point-in-time fidelity (Open Question 2) |
| `Machine.purchase_price`/`useful_life_years`/`working_hours_per_day`, `remaining_maintenance_cost` | existing | `machine_rate = dep_per_hour + maint_per_hour` (Decision 6); maint pool = `remaining_maintenance_cost` (no `Machine.fix_cost` column — see ADR-015 Open Q3) |
| `OperationCostMonthly` pool columns | existing | the OVERHEAD pool; `overhead_rate = pool / month_total_labor_hours`, computed on read. Today feeds only a report |

### SystemSetting / SystemSettingValue (NEW — [[ADR-016 — System Settings Are a Single-Tenant Key-Value Catalog; Values Are Effective-Dated]])
| Field | Status | Notes |
|-------|--------|-------|
| `SystemSetting` `{key, value_type, description}` | **new** | catalog of cost + config keys: `GLOBAL_LABOR_RATE`, `OVERHEAD_BASIS`, per-pool-stage rate + `standard_work_per_unit`, machine maintenance basis |
| `SystemSettingValue` `{system_setting_id, value, valid_from}` | **new** | effective-dated value history; cost reads resolve `as_of = production_date` (Decision 7), all else `as_of = now` |

## Retired by ADR-015

| Retired | Replaced by |
|---------|-------------|
| `ProductionRunCost` / `ProductionRunCostInput` | run.cost = derived `Σ` on read |
| `ProductionCost` / `ProductionCostRow` / `ProductionCostMaterial` | production.cost = `Σ` its runs |
| `production_rollup()` (never called) | production.cost derivation |
| `save_production_cost` / `snapshot` (dual writers) | one read-time cost service |
| `overhead_cost = 0.0` hardcode | overhead absorbed on read (Decision 4) |
| produced `unit_cost = 0` stamp | derived produced-lot cost (Decision 3) |
| `InventoryLot`-based valuation | drawn-lot `unit_cost` on `StockLot`/`StockSerial` |

## Related

- [[ADR-015 — Cost Is Derived From the Ledger; Only Purchase Cost Is Stored, Cache When Proven]] — the decision
- [[ADR-017 — Transfer Is Cost-Neutral; Adjustments Are Derived Gain-Loss Lines Valued at Lot Cost]] — transfer/adjust cost semantics extending it
- [[Model — Production Ledger]] — the quantity ledger this values
- [[ADR-001 — Production Run Is the Production Ledger]] · [[ADR-010 — Dispatch and Produce-Form Are Orthogonal; the Worker Surface Is Run-Centric and Data-Driven]] — genealogy the material cost derives from
- [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]] — the contributions order cost follows
- [[ADR-012 — A Demand Cannot Be Over-Committed; Excess Is the Extra Path]] — the extras whose cost forms the extras account
- [[ADR-016 — System Settings Are a Single-Tenant Key-Value Catalog; Values Are Effective-Dated]] — where cost rates + config live
- [[Production — Overview]] · [[Production Stage Model]]
