# Flow — BoM & MRP

#architecture #module/production #status/active

> How a requirement becomes a sized plan: the BoM says *what consumes what*, MRP explodes and
> nets it into runs + picks, and the planner iterates on a draft until confirm. See
> [[Essential Flows]] for the glossary.

## 1. The BoM — what consumes what

- A **BoM** maps a producible item to its component lines. A component may itself be a WIP with its
  own BoM, so the structure **recurses to any depth**: FG → WIP sub-assemblies → raw. [ADR-003]
- Each BoM has an `output_qty` (batch size; 1 if none). Each line carries `qty_per` (in base unit),
  `scrap_pct`, and the input unit. [ADR-003]
- An item has **exactly one** production stage (`Item.production_stage_id`). Items group by stage:
  PRODUCTION → PREPARING → LAB → raw. [ADR-003]
- Item `tracking_mode` ∈ {SERIAL, LOT, BULK}; `item_category` includes WIP and FG. The tracking mode
  — **not** the stage — decides whether output is serialised. [ADR-014, ADR-041]

## 2. MRP — low-level-code (LLC) explosion

MRP builds a BoM DAG from demand and processes each item **exactly once**, in dependency order
(FG → WIP → raw). Gross is summed across *every* parent that needs the item, netted once, and the
children exploded once. This killed an older per-FG tree explosion that double-counted shared
components. The planner is a **flat per-item worksheet grouped by stage**, not a nested tree.
[ADR-003]

The **same LLC algorithm runs in the backend (run creation) and the frontend (live preview)** —
the invariant is *preview == create*. [ADR-003, ADR-008]

Per item node:

```
gross       = Σ demand from all parents (external order/extra/WIP qty at the roots)
avail       = nets_on_hand ? min(on_hand, gross) : 0
suggest     = max(0, gross − avail − committed)
to_produce  = override ?? suggest          # order-FG capped at gross (surplus → Extra)
planned_tot = to_produce + inflight
if has_bom and planned_tot > 0:  explode children from planned_tot   # ADR-022
```

- **Netting (`committed`)** has two halves: *fulfilment* (Σ produced + approved picks per demand —
  nets the suggestion, does **not** cascade to components, since already-made FG consumes no more)
  and *inflight* (open DRAFT runs' remaining — nets **and** cascades, since an open run must still
  consume its inputs). [ADR-022]
- **Explode from planned production, not the netted remainder.** Components explode from
  `to_produce + inflight`, not `to_produce` alone — otherwise a parent fully covered by an open run
  had `to_produce = 0` and its genuinely-needed components got *no* demand ("ต้องการ 0"). [ADR-022]
- **Each physical unit counts once.** MRP's on-hand excludes stock this production's own runs made
  (provenance tag `PRODUCTION_RUN`/`PRODUCTION_RUN_LOT`); the demand account is authoritative. [ADR-022]
- **On-hand scope** = WAREHOUSE + FLOOR (floor-parked output is real supply); EMPLOYEE-custody stock
  is excluded; stock staged into *another* production's open run pool is subtracted. Plannability is
  read from the **location role registry** (`counts_for_planning`), not a location-type tuple.
  [ADR-022, ADR-028]

## 3. Demand-first, and run sizing (ADR-005)

- The requirement is persisted **before** planning as a `ProductionDemand` (the account). Order
  demands are created eagerly at Production creation, extra demands at extra-add, WIP demands at MRP
  (they need the explosion). A demand **always precedes** the run/pick that satisfies it.
- **`target_qty` is GROSS** (the true requirement); the **run** is sized to the *netted* qty. The
  stock-covered portion only closes when a **pick** satisfies it — satisfy-from-stock is an explicit
  first-class contribution, not invisible netting. An order fully coverable by stock stays **open**
  until picked.
- Re-running MRP reconciles against stable demand ids → idempotent top-up, never double-create.

## 4. Draft planning → confirm (ADR-007, ADR-008)

Iterative planning runs on the **real Production while it is in DRAFT/PLANNING** — there is no
separate scenario entity. [ADR-008]

- **In DRAFT:** add/remove orders (re-syncing demand lines), MRP is **preview-only** (dry-run,
  nothing persisted — the same preview==create path), no assignment yet. Adding an order **claims**
  it (one order belongs to exactly one production). [ADR-008]
- **Confirm = the commit point.** `confirm_plan` persists the MRP runs, mints each order's Order
  Sheet (see [[Flow — Order & Fulfilment]]), holds stock coverage as a reservation, and opens
  assignment. The order set at confirm is the baseline plan. A plan with **no order but a WipOrder**
  is confirmable (ADR-043). [ADR-008]
- **The exercised lock (ADR-007).** The unit of locking is the demand **line**, never the whole
  production. A line is freely re-plannable until *exercised* — the first of: its run's `started_at`
  set, a scan/progress event, or any ledger movement referencing its run. Before: re-MRP, reassign,
  requantify, remove all allowed. After: worker, `planned_qty`, and existence are **frozen** —
  change or surplus goes through the **Extra** path, never by mutating an in-flight line. One
  production can hold a mix of frozen and soft lines; confirm seals only the exercised ones.

## 5. Run creation from the plan

Same LLC, run by `generate_runs`:

- **order-FG, `to_produce > 0`** → one PRODUCTION run **per order** (split by order sources) — so
  each order has exactly one FG run, and **assignment keys on that run** (ADR-009).
- **intermediate** (has BoM, LAB/PREP), `tp > 0` → one aggregate run per item.
- **extra-FG**, `tp > 0` → one run per extra item.
- **raw** (no BoM) → a procurement shortage line, not a run.

`suggested == 0` is a soft default, not a prohibition — the planner may still open a run against a
stock-covered line (produce-to-stock). Hard locks stay: a **gated stage** owns its own run creation
(LAB, see [[Flow — Worker & Console]]), `has_open_run` is idempotency, and the **ADR-012 cap**
refuses order-FG over-cover (`planned_qty ≤ demand.remaining`); surplus is the Extra path. [ADR-022,
ADR-012]

## 6. Standalone WIP orders (ADR-043)

Build a WIP/semi-finished item to stock on its own, not surfaced by an order's BoM. A **WipOrder**
is a first-class demand source (`source_type = WIP_ORDER`) living on an **order-less Production** (a
container of N WipOrders, one MRP plan over all of them). Its demand is commissioned via a typed
`wip_order_id` FK; `on_source_done` flips `WipOrder.status → DONE` (a thin LAB-style flip, not the
EXTRA store apparatus). Output parks on the floor and moves onward by ordinary transfer. MRP roots
are generalised to `(source_type, source_id)` so a WIP root explodes and nets. [ADR-043]

## 7. Spawn cultivation — a BoM dependency chain (ADR-014, ADR-035, ADR-036)

Spawn (หัวเชื้อ) is an Item (`SERIAL` + WIP); one physical bottle = one `StockSerial`. There is no
spawn-stock table — "balance" is the count of in-stock serials at a location. Documents/custody
(`t_spawn_*`) store no quantity; the ledger is truth, bridged by `spawn_ledger_bridge`. [Spawn Flow,
ADR-014]

- **Cultivation *is* a LAB-stage `ProductionRun`** whose output item is the spawn item; the old
  parallel `SpawnLot` produce path is retired. It finalises via the operator/LOT path, minting one
  `StockSerial` per bottle (PRODUCE leg, ref run or run-lot), parked at the LAB floor. LAB runs open
  only via a LabOrder (ADR-018), never auto-MRP. [ADR-014]
- **A spawn recipe is an N-phase chain** of independent SERIAL WIP items: `BoM(Pₖ) = [Pₖ₋₁ × ratio]
  + ingredients`. This is a **BoM dependency, not a workflow lock** — no phase column, no state
  machine. MRP cascades an earlier phase only when a later phase needs it; "stop at any phase" is
  simply not creating the next run. Each phase is independently usable/sellable. *(A one-screen setup
  wizard that mints the phase items + chained BoMs is **proposed, not built** — ADR-035; the chain
  works today by hand-creating the items and BoMs.)*
- **The operator produce path consumes a run's SERIAL inputs** FIFO (whole-bottle) at finalize —
  so a Phase-2 run actually decrements Phase-1 bottles, with per-bottle genealogy. Before this a
  phase minted output without consuming its input → phantom stock. *(An FE serial picker for
  exact-bottle genealogy is proposed, not built — ADR-036 Increment 2.)* [ADR-036]

## 8. Serial quantities are whole (ADR-041 — partial)

An indivisible SERIAL output should be integer-quantized along the whole chain (demand, run, produced
qty all whole). **What ships today is a stopgap only:** both SERIAL produce doors raise a clear Thai
error on a fractional qty below one unit instead of a baffling empty-serial error. The round-*up*
at demand creation (so a `0.16` explosion becomes a plan for 1) is **proposed, not built**. ADR-036's
whole-bottle round-up on the *consume* side is live. [ADR-041]

## Decisions

[[ADR-003 — MRP Uses Low-Level-Code Aggregation; Planner Is a Flat Per-Item Worksheet]] ·
[[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]] ·
[[ADR-007 — Planning Is Iterative Until a Line Is Exercised; the Exercised Lock]] ·
[[ADR-008 — Iterative Planning Runs on a Draft-Phase Production]] ·
[[ADR-012 — A Demand Cannot Be Over-Committed; Excess Is the Extra Path]] ·
[[ADR-022 — Component Demand Explodes From Planned Production, Not From the Netted Remainder]] ·
ADR-014 · ADR-034 · ADR-035 · ADR-036 · ADR-041 · ADR-043
