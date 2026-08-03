# ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions

#decision #module/production #status/active

## Status

Accepted (supersedes [[ADR-004 — Demand May Be Satisfied From Stock Via Picking, Not Only Production]])

## Context

MRP explodes order/extra demand through BoMs and produces a **flat per-item worksheet** — one requirement line per producible item, netted against on-hand and in-flight runs ([[ADR-003 — MRP Uses Low-Level-Code Aggregation; Planner Is a Flat Per-Item Worksheet]]). That line — *"we owe N of item X toward order Y"* — is the real unit of production accounting, but today it is **ephemeral**: it is computed in the planner and thrown away, materializing only as `ProductionRun`s.

[[ADR-004 — Demand May Be Satisfied From Stock Via Picking, Not Only Production]] then made picking a second fulfilment path, but — to avoid a new entity — left fulfilment as a **derived union of two movement sources**: `Σ PRODUCE(ref=run) + Σ ISSUE(ref=PRODUCTION_ORDER)`. That works, but it scatters the one concept ("how much of this demand is satisfied?") across two ref types and leaves four gaps:

1. **No row owns the requirement.** The produce target is invisible arithmetic; nothing records *why* it dropped or *that this stock/run was committed to it*.
2. **WIP demand has no home.** A demand for a sub-assembly (produce WIP-bottle so FG can consume it) is only implicit in the BoM explosion — it can't be tracked, fulfilled, or closed on its own.
3. **Re-running MRP is hard to make idempotent** without a stable id to reconcile against — the planner re-derives from live on-hand and can double-create.
4. **Fulfilment is a two-source union** that every reader (status, planner, reports) must re-implement.

## Decision

**`ProductionDemand` is the persisted requirement line and the fulfilment account. Producing (a run) and picking (a pick) are both *contributions* that point up to it. Fulfilment is the sum of contributions, derived — never stamped.**

```
ProductionDemand  (the fulfilment account — one persisted requirement line)
  production_id · item_id · target_qty (= GROSS requirement)
  ref: production_order_id | extra_item_id | parent_demand_id   (AT MOST ONE; aggregate WIP carries none, just production_id)

  fulfilled = Σ PRODUCE movements (ref = the demand's runs)
            + Σ ISSUE   movements (ref = the demand's picks)     ← DERIVED on read
  done      = fulfilled ≥ target_qty                              ← DERIVED on read
```

- **Run = a produce contribution.** `ProductionRun.demand_id` points at the demand. The run is still the stock-ledger account for *produced* qty exactly as in [[ADR-001 — Production Run Is the Production Ledger]] — ADR-001 is untouched. Demand is a **higher account** for *fulfilled* qty (produce + pick); the two nest.
- **Pick = a stock-satisfy contribution.** `PickingRequest.demand_id` points at the demand; its ISSUE counts toward `fulfilled`. (Replaces ADR-004's `ref_type = PRODUCTION_ORDER` — the demand now carries the order ref, so the pick refs the demand.)
- **`fulfill(demand, …)` creates a contribution** (a run or a pick) — it never writes a status. `done` is computed on read, preserving the locked *derive-never-stamp* invariant ([[Production Status (derived)]]).
- **The run's direct source link is replaced.** Drop `ProductionRun.production_order_id` / `extra_item_id`; the demand owns the ref, and `run → demand → order/extra`. The per-order produce-stage split ([[Production assignment rule]] — one run per order) is preserved via `run → demand → order`: MRP still emits one demand (and its run) per order for the PRODUCTION stage.
- **Demand-first — the account exists before contributions.** Order and extra demands are created **eagerly**: at Production creation (one per order-line product) and at extra-add. WIP / sub-assembly demands are created at **MRP time** (they need the BoM explosion) — aggregate (the shared LLC node has no single parent). So a demand precedes the run/pick that satisfies it, never the reverse.
- **`target_qty = GROSS` (the true requirement), not the netted produce qty.** The run is sized to the *netted* qty (`gross − on-hand − committed`), so the **stock-covered portion only closes when a PICK satisfies it** — making "satisfy from stock" a first-class, explicit contribution (the ADR-004 intent) rather than invisible netting. An order fully coverable by stock has demands that stay open until picked — it is *not* silently auto-done.
- **MRP reconciles, then satisfies.** Explosion finds the eager order/extra demands (and creates WIP demands), then proposes runs (produce, netted) and picks (the stock-covered gap) against each. The "วางแผนแล้ว N / เบิกแล้ว N" split is `Σ run contributions` vs `Σ pick contributions` on the one demand.
- **Order/extra fulfilment is the roll-up.** `order.done = all its demands done` (produced + picked ≥ gross).

### Why an entity, not ADR-004's derived union

The union *works* but has no owner: re-run idempotency, WIP demand, and "why did the target drop" all want a stable row. Promoting the MRP worksheet line to an entity makes contributions uniform (a run and a pick are the same kind of thing to a demand), gives the WIP case a first-class home (`parent_demand_id`), and gives MRP a stable id to reconcile against. It does **not** reintroduce stamped state — `fulfilled` and `done` are still `Σ` on read.

### Why replace the run's order/extra link rather than keep both

Two links to the same fact (run→order *and* run→demand→order) is exactly the drift the ledger philosophy fights. The demand owns the ref; the run owns its produce. One edge, one truth.

### Why the demand carries no `stage_id`

An item has exactly one stage (`Item.production_stage_id`, 1:1), so a `stage_id` on the demand would be a denormalized copy of the item's. Stage is an *execution* concern: it lives on the **run**, where it drives the working location + `execution_flow` and can be overridden per run (`create_run(stage? | item's stage)`). The demand is *what + how much + for whom*; *how it's made* is the run's. Demand keys on `(item, ref)`; stage is read from the item when needed.

### Relationship to the locked invariants

- **ADR-001 intact** — a run still only ever *produces*, output is a `ref=run` movement, run.produced is derived. Demand sits above it; it does not change what a run is.
- **ADR-002 intact** — contributions are still posted via documents; demand fulfilment is a projection.
- **ADR-003 intact** — LLC explosion is unchanged; its worksheet line is now persisted as a demand.

## Consequences

- **Good:** the requirement is a real, referenced row — committed stock/runs are visible, not arithmetic.
- **Good:** runs and picks are uniform contributions; every reader sums one account, not a two-source union.
- **Good:** WIP demand is first-class (`parent_demand_id`) — trackable and closeable on its own.
- **Good:** MRP re-run reconciles against stable demand ids → idempotent top-up instead of double-create.
- **Good:** an order satisfied from stock closes via pick contributions; no token production run.
- **Tradeoff:** migration drops `run.production_order_id` / `extra_item_id` and back-fills `demand_id` (dev-stage, acceptable).
- **Tradeoff:** MRP must persist + reconcile demand rows, not just emit runs.
- **Tradeoff:** `derive_production_status` and the planner re-point to demands as the fulfilment source.

## Related

- [[ADR-001 — Production Run Is the Production Ledger]]
- [[ADR-003 — MRP Uses Low-Level-Code Aggregation; Planner Is a Flat Per-Item Worksheet]]
- [[ADR-004 — Demand May Be Satisfied From Stock Via Picking, Not Only Production]] (superseded)
- [[ADR-006 — Produced Output Parks at the Stage Floor; Transfer Is Manual]]
- [[Model — Production Ledger]]
- [[Production Status (derived)]]
- [[Production — Overview]]
