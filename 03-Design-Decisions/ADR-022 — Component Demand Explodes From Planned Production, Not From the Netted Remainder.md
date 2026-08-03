# ADR-022 — Component Demand Explodes From Planned Production, Not From the Netted Remainder

#decision #module/production #status/active

## Status

Accepted. Amends [[ADR-003 — MRP Uses Low-Level-Code Aggregation; Planner Is a Flat Per-Item Worksheet]] (the LLC algorithm block). Relates to [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]] and [[ADR-012 — A Demand Cannot Be Over-Committed; Excess Is the Extra Path]].

## Context

ADR-003 explodes a parent's BoM from its **netted** produce qty:

```
if has_bom and tp>0:
    batches = tp / output_qty
    for edge(node → comp): gross[comp] += qty_per * batches * (1+scrap_pct)
```

`tp` is netted against `on_hand` **and** `committed`. `mrp_service._committed_pools` builds `committed` from two sources that behave **oppositely** with respect to the cascade:

1. **fulfilment** — `Σ fulfilled_qty` per demand (produced + picked), ADR-005.
2. **in-flight** — open DRAFT runs' `max(0, planned − produced)`, ADR-012.

Source (1) legitimately kills the cascade: FG that is already produced or picked from stock consumes no further components. Source (2) does **not** — an open DRAFT run of 85 FG has produced nothing yet and still must consume 85 units of every component.

Observed on `PROD-25690722-00036` (production 37):

| node | demand | on_hand | committed | resulting gross |
|---|---|---|---|---|
| `MR-LG-001` เห็ดหลินจือ (order FG) | 100 | 15 | 85 (DRAFT run `PR-000078`) | 100 |
| `HEATING-LOT` (PREPARING, qty_per 1.0) | 0 | 166 | 0 | **0** |
| `SPAWN_ANGEL` (LAB, qty_per 0.016) | 0 | 1 | 0 | **0** |

`suggest = 100 − 15 − 85 = 0` → `tp = 0` → the `tp>0` branch never fires → the components receive **no gross at all**. The planner reports "ต้องการ 0" for items that are unambiguously required by an open run. This is not "requirement netted to zero" — the requirement is never created, so the netting is invisible and unauditable.

The defect is symmetric in the FE mirror (`computeLLC.ts`), which reproduces the same algorithm for live editing.

Second-order problem: once the cascade *is* restored, MRP would over-ask, because components already picked into a parent run's working-location pool are not netted anywhere. ADR-012 states component-into-pool picks (`ref_type = PRODUCTION_RUN`) are **not** demand contributions and are unguarded. That is correct at the *demand-account* layer, but it leaves the MRP *read* layer with no way to know a run's inputs are already staged.

## Decision

**The LLC explosion basis is planned production, not the netted remainder. A parent explodes from `to_produce + in-flight open-run remaining`. Component gross is netted by what the parent's runs already hold in their pool.**

### 1. `committed` splits into two pools

`mrp_service._committed_pools` returns four maps instead of two:

| field | contents | nets `suggested` | drives cascade |
|---|---|---|---|
| `committed_*` (fulfilment) | `Σ fulfilled_qty` per demand — produced + approved picks | yes | **no** |
| `inflight_*` | open DRAFT runs' `max(0, planned − produced)` | yes | **yes** |

`committed` as published on the node stays the **sum** of both, so netting math and the FE "หักแล้ว" column are unchanged. `inflight` is published alongside it as a new node field.

Only the *unproduced* portion of a run cascades. The produced portion has already consumed its inputs; re-asking for them would double-count.

### 2. Cascade basis

```
node.to_produce    = tp
node.planned_total = tp + node.inflight          # ADR-022
if has_bom and node.planned_total > 0:
    batches = node.planned_total / output_qty
    for edge(node → comp): gross[comp] += qty_per * batches * (1+scrap_pct)
```

`on_hand` netting still kills the cascade, and that stays correct: FG satisfiable from stock needs no components. (It remains open per ADR-005 until a PICK closes it — stock coverage suppresses *component* demand, never the demand itself.)

### 3. Supply is counted once — one account per physical unit

MRP reads supply from two accounts that did not reconcile: `on_hand`, and the demand-fulfilment pool in `_committed_pools`. The same physical units could land in both, or in neither.

**Both → silent under-ask.** A WIP whose own run produced 50 of a gross 100, with those 50 transferred into the warehouse, netted 50 as on-hand *and* 50 as fulfilment and reported `suggested = 0` while 50 units still needed making. **The fulfilment account wins** (ADR-005 makes it authoritative), so `on_hand_for_mrp` excludes stock that came out of *this* production's own non-cancelled runs, identified by the provenance tag the produce path already writes (`source_type IN ('PRODUCTION_RUN','PRODUCTION_RUN_LOT')`, `source_id` → run). Scope is this production only: another production's output sitting in the warehouse is genuine free supply and still counts.

**Neither → over-ask.** Stock parked off-warehouse was invisible; see §5.

An earlier draft of this ADR netted component pool picks (`t_production_pick`) into `committed` instead. That is wrong and was removed: a pick is a *relocation* of supply, not new supply, so for a demand-backed item it double-counted (`committed 200` against `gross 100`) and, partially, reported `suggested = 0` against a real 40-unit shortfall. With §5 the netting is unnecessary anyway — stock picked into a run's working pool is simply still on-hand at that location.

The one remaining use of `t_production_pick` is defensive, not additive: qty staged into **another** production's open run pool (and not yet `consumed`) is subtracted, because stage floors are shared and it is not ours to plan against.

None of this makes a component pick a demand contribution — ADR-012's rule stands untouched.

### 4. Planner may open a run against covered stock; the cap is unchanged

`suggested == 0` is a *default*, never a prohibition (ADR-003 soft netting). The planner UI must expose the produce input for a stock-covered line rather than replacing it with a terminal "ครบแล้ว" badge. Two locks remain hard:

- `stage_gated` — ADR-018, the stage's module owns run creation.
- `has_open_run` — idempotency; edit the existing run instead.

The ADR-012 cap is **not** relaxed: `create_run` still rejects `planned_qty > demand.remaining`. For a fully covered **order FG** that means the manual run is refused and the documented channel is the **Extra** path. The UI must say so in those words instead of surfacing a raw validation error. For **WIP / intermediate** lines the unlock is materially useful — produce-to-stock within the demand's target.

### 5. MRP sees the warehouse and the production floors, not employee custody

`on_hand_for_mrp` counts `LocationType.WAREHOUSE` **and** `LocationType.PRODUCTION`. Floor-parked output (ADR-006) is real, usable supply; hiding it made MRP demand items the floor was already holding — production 37 asked for more `SPAWN_ANGEL` with 100 serials sitting on `FLOOR-LAB`, and understated `HEATING-LOT` by the 10 on `FLOOR-PREPARING`.

`LocationType.EMPLOYEE` is **excluded**: a bottle in a worker's custody is committed to that person, not to the shared pool.

This amends ADR-006's practical consequence. Produced output still parks on the stage floor and transfer is still manual — but the manual transfer is now a *stock movement*, no longer a precondition for MRP to admit the stock exists.

Because floors are shared, the scope widening requires the other-production staging subtraction in §3. It also requires `unfulfilled_fg_order_qty` to use the *same* location scope as the on-hand it is subtracted from — a wider on-hand than committed-scope would count floor-parked FG as free while its order claim stayed invisible.

Serial spawn needs no run-linked staging record under this rule: a staged serial is still `IN_STOCK` at a counted location and correctly leaves on-hand when it flips to `CONSUMED`. (The `/api/spawn/pick` seam that a run linkage would have hung on is in any case dead — it has no FE callers; the live path is withdrawal → `SpawnEmployeeBottle` custody → consume.)

## Consequences

- `HEATING-LOT` and `SPAWN_ANGEL` in production 37 report gross 85 and 1.36 (both were 0), against on-hand 176 and 101 (both were understated at 166 and 1). Both net to `to_produce = 0` — the plan now shows a real requirement met by real stock instead of a phantom zero, and no longer asks for LAB spawn that is sitting on `FLOOR-LAB`.
- `plan-formula` node contract gains `inflight: float` and `planned_total: float`. Additive; existing consumers unaffected.
- FE `computeLLC` must mirror §2 exactly or preview diverges from create (the ADR-003 preview==create invariant).
- MRP read cost grows by one grouped query per plan (`staged_by_other_productions`) plus one provenance query per item node, both `production_id`-scoped — consistent with [[ADR-013 — One Production Projection; Qty and Status Read Through a Single Batched Service]]. The per-item query is the batching candidate if plans get large.
- `on_hand_for_mrp` gains `exclude_run_ids` and `staged_elsewhere`; `stock_repository` on-hand helpers gain a `location_types` scope alongside `warehouse_only`. Non-MRP callers are unaffected (they pass an explicit `location_id`).
- ADR-003's algorithm block is superseded on the `if has_bom and tp>0` line only. Its LLC/one-node-per-item core is unchanged.

## Not decided here

- Whether an order FG demand may be over-committed. It may not — ADR-012 stands; surplus is Extra.
- Whether component pool picks should become demand contributions. They should not — ADR-012 stands.
- Whether `EMPLOYEE`-location stock should ever count as MRP supply. It does not (§5); revisit only if custody becomes run-scoped rather than person-scoped.
- Whether a run-linked serial staging record should exist. Not needed for MRP under §5; it would only be worth building for custody/traceability reasons.
