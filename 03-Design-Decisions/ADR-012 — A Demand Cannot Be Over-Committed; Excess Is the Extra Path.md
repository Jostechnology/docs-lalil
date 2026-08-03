# ADR-012 — A Demand Cannot Be Over-Committed; Excess Is the Extra Path

#decision #module/production #status/active

## Status

Accepted

## Context

[[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]] makes a `ProductionDemand` the account: `target_qty = GROSS`, and runs (produce) + picks (satisfy-from-stock) are contributions; `fulfilled`/`done` are derived. MRP nets correctly — `mrp_service._committed_pools` already counts *approved picks + in-flight DRAFT-run remaining* — so **re-running MRP never double-creates**.

But there is **no per-demand capacity guard at contribution-*creation* time**. The demand service exposes `fulfilled`/`done` (actual contributions) but no `committed`/`remaining` (incl. in-flight). So a planner *manually* creating a second run, or a satisfy-from-stock pick, for a demand is not checked against "how much is left to commit." A demand of 20 already covered by a DRAFT run (planned 10) + a pending pick (10) can be pushed to 30 by one more contribution — silent over-production: the excess completes (`fulfilled ≥ target` → done), leaving unplanned FG.

The design already designates an **explicit** channel for producing beyond demand — the **Extra** path. Over-commit should go there, not by over-stuffing a demand's own contributions.

## Decision

**A demand's committed quantity may not exceed its `target_qty`. New runs and satisfy-from-stock picks are hard-capped at the demand's remaining capacity; the excess must go through the Extra path.**

### The cap basis — `committed`, including in-flight

> **Revised 2026-07-08 — a DONE run commits what it DELIVERED, not what it promised.** The original basis (`Σ run.planned_qty` over all non-cancelled runs, DONE included) deadlocked every under-produced demand: a run planned 10 that finished with 8 (yield loss — routine in cultivation and real on any floor, since complete only checks `qty > 0`) held `committed = 10` forever. `remaining = 0` while `fulfilled = 8 < target`; the run cap, the pick cap, and MRP's `_exists` all refused the top-up; DONE runs can't be cancelled or edited; the Extra path is a separate account. `order_done` never fired → packing/shipment blocked permanently. It also contradicted MRP itself (H2): `_committed_pools` nets **fulfilled** (actual), so the worksheet suggested "produce 2 more" that the cap then rejected.

```
run.committed    = planned_qty   (DRAFT / in-flight — the PROMISE reserves capacity)
                 = delivered     (DONE — ledger produce; the shortfall is RELEASED)
demand.committed = Σ run.committed  (non-cancelled runs of the demand)
                 + Σ pick.requested_qty  (PENDING + APPROVED picks for the demand, item = demand.item_id)
demand.remaining = max(0, target_qty − committed)
```

In-flight counts: a **not-yet-produced** DRAFT run and a **not-yet-approved** pending pick both consume capacity — so you cannot stack a second contribution before the first settles. A **finished** run keeps only what it minted: under-produce reopens exactly the shortfall for the next run/pick, and the demand converges on `fulfilled ≥ target` across as many runs as it takes. This now genuinely mirrors MRP's netting basis (both actual-based for settled work, promise-based for in-flight).

MRP's idempotency guard moved with it: `_exists` (and the worksheet's `has_open_run` index) count **OPEN runs only** — an in-flight run still blocks a duplicate on regenerate, but an under-produced DONE run no longer reads as "covered", so regenerate opens the top-up run sized to the shortfall. (Same fix applied to the LAB console queue, ADR-018.)

Known accepted asymmetry: over-produce is allowed (complete has no upper bound — documented operator behavior); `fulfilled` may exceed `target`, the excess lands in stock, and a DONE run's committed then exceeds its planned. Deliberate: the ledger is truth; the cap governs *opening* work, not finishing it.

Companion fix, same day: produce is never *born* in `WH-MAIN` (see [[ADR-006 — Produced Output Parks at the Stage Floor; Transfer Is Manual|ADR-006]] enforcement note) — required for the netting to stay coherent, since MRP treats warehouse on-hand and fulfilment as disjoint pools.

### The guard (hard cap)

- **`production_run_service.create_run`** — a run with `demand_id` is rejected if `planned_qty > demand.remaining` (evaluated *before* the new run exists, so it doesn't count itself).
- **`picking_request_service.create`** — a `PRODUCTION_DEMAND` pick is rejected if its line qty for `demand.item_id` exceeds `demand.remaining`.
- Component-into-pool picks (`ref_type = PRODUCTION_RUN`) are **not** demand contributions — unguarded.

The remainder beyond a demand is produced via **Extra** (its own demand), which is the documented over-production channel — not by exceeding the order's demand.

### Why hard cap (not soft warn)

The demand is the order's fulfilment account; its `target` is the customer's gross requirement, not a planner-tunable number. Keeping `committed ≤ target` makes the account a **clean closed book** — `done` is unambiguous, and there is no silent unplanned FG. Intentional over-production (yield loss, scrap) is a real need, but it has an explicit home (Extra), so it should be deliberate, not a side effect of a mis-sized run or a duplicate pick.

## Consequences

- **Good:** no silent over-production against a demand; `committed ≤ target` is an invariant; the demand account stays clean.
- **Good:** the guard's `committed` matches MRP's netting basis — one notion of "committed," no drift.
- **Good:** consistent with the existing guards ([[ADR-007 — Planning Is Iterative Until a Line Is Exercised; the Exercised Lock]], [[ADR-009 — Assignment Targets the Run, the Production-Layer Unit of Work]]).
- **Tradeoff:** a planner cannot over-plan a demand for scrap/yield on the demand itself — the margin goes through Extra. Accepted: Extra is the explicit over-production channel.
- **Tradeoff:** two new derivations (`committed_qty`/`remaining_qty`) read runs + pending-pick lines per check; cheap, but a hot path (bulk run creation) should batch if it ever matters.
- **Open:** surface `remaining` in the planner UI (demands view) so the cap is visible before it's hit.

## Related

- [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]]
- [[ADR-003 — MRP Uses Low-Level-Code Aggregation; Planner Is a Flat Per-Item Worksheet]] — MRP's `_committed_pools` is the same basis
- [[Model — Production Ledger]] · [[Production — Architecture]]
