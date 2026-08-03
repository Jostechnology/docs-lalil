# ADR-004 — Demand May Be Satisfied From Stock Via Picking, Not Only Production

#decision #module/production #status/superseded

## Status

**Superseded by [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]].**

This ADR established the right *principle* — demand can be satisfied by picking stock, not only by producing — but chose to avoid a new entity and instead derive fulfilment as a **union of two movement sources** (`Σ PRODUCE(ref=run) + Σ ISSUE(ref=PRODUCTION_ORDER)`). ADR-005 keeps the principle and promotes the MRP requirement line to a first-class **`ProductionDemand`** account; runs and picks become uniform *contributions* to it, and a pick refs the demand rather than `PRODUCTION_ORDER` directly. Read ADR-005 for the current design; the rest of this file is retained for history.

## Status (original)

Proposed

## Context

MRP nets on-hand stock when sizing a run: `suggest = max(0, gross − min(on_hand, gross) − committed)` ([[ADR-003 — MRP Uses Low-Level-Code Aggregation; Planner Is a Flat Per-Item Worksheet]]). But that netting is **display-time arithmetic only** — the on-hand it subtracts is never reserved, moved, or referenced by any document. Two gaps follow:

1. **No reducing document.** When stock covers part of the demand, the produce target silently drops, but nothing records *why* or *that this stock was committed*. Re-opening the planner re-derives from live on-hand, and another order can grab the same stock in between.
2. **No way to "use stock instead of producing" on purpose.** A planner who wants to ship 100 FG that already exist has no action for it. The only ledger-writing path that produces an order's FG is a `ProductionRun` — and [[ADR-001 — Production Run Is the Production Ledger]] defines a run as *"one unit of **producible** work"* whose OUTPUT is always a `PRODUCE` movement and which closes only when `produced ≥ planned_qty`. A run that consumes stock without producing cannot exist under ADR-001.

A run is therefore the wrong instrument. The **`StockMovement` ledger is the real source of truth**, and a `PickingRequest` already posts to it directly (ISSUE / TRANSFER) via its generic `ref_type` / `ref_id` — with no run required. The missing piece is a ref target that points a pick at the *production demand* it satisfies.

## Decision

**Demand can be satisfied either by producing (a run) or by picking existing stock (a pick). Picking is a first-class fulfilment path, ref'd to the demand, and it reduces the produce target the same way an in-flight run does.**

- **FG from stock → `PickingRequest` ref'd to the order.** A new `ref_type = PRODUCTION_ORDER` (`ref_id = production_order_id`) issues on-hand FG from the warehouse toward that order. **This pick is the reducing document** — it records that N units of the order are satisfied from stock. No run is created for the picked portion (ADR-001 stays intact: runs still only ever produce).

- **WIP / component from stock → the existing pool-pick.** "Use existing WIP instead of producing it" is already expressible: pick that WIP into the parent run's working location (`ref_type = PRODUCTION_RUN`) to be consumed. No new ref type; the WIP node's produce qty simply drops.

- **Produce target nets picks symmetrically with runs.** The LLC math gains a second committed pool:
  ```
  produce = max(0, gross − committed_runs − committed_picks)
  ```
  where `committed_picks` = Σ non-cancelled picks ref'd to this order (FG) / parent run (WIP). On re-open, existing picks are summed back in, so the produce stays reduced and the planner shows "เบิกแล้ว N" beside the existing "วางแผนแล้ว N" (committed runs).

- **Order fulfilment counts produced + picked.** A production order is fulfilled by `Σ PRODUCE movements (ref run) + Σ ISSUE movements (ref PRODUCTION_ORDER)`. This is the one change to the fulfilment derivation in [[Production Status (derived)]]: FG issued from stock now counts toward the order being DONE, so an order satisfied entirely from stock can actually close.

- **Planner gains a Picking-qty column.** The MRP worksheet shows, per producible node, an editable **pick** input alongside the **produce** input. Confirming the plan creates runs (produce qty) **and** picking requests (pick qty) in the same action.

### Why not a phantom DRAFT run consumed by a pick

It contradicts ADR-001 on every axis: a run is producible work, its OUTPUT is a `PRODUCE` movement, and it closes only on `produced ≥ planned_qty` — a consume-only run never closes and has no posting path in the single `post_production` interface (ADR-002). Picking already posts to the ledger; reusing it keeps one rule for "what a run is" and one rule for "what a pick is".

### Why ref the order, not the whole production

Runs split per order (`order_sources`); fulfilment is tracked per order. A pick that satisfies demand from stock must carry the same granularity or the order-level done/total can't reflect it.

## Consequences

- **Good:** the produce reduction is now a real, referenced document — not invisible arithmetic.
- **Good:** stock genuinely moves on the ledger when committed to an order; no double-allocation window.
- **Good:** ADR-001 is untouched — runs still only produce; picking carries the consume-from-stock case.
- **Good:** an order satisfiable from stock can close without a token production run.
- **Tradeoff:** fulfilment derivation must union two movement sources (produce + issue); the "single math" of ADR-001 completion now reads from picks too for order-level fulfilment.
- **Tradeoff:** a new `ref_type` and a second committed pool (`committed_picks`) in the LLC math — BE and FE must stay in lock-step on it, same as ADR-003's contract.
- **Tradeoff:** picks ref'd to an order need their own idempotency/cancel handling so re-running the planner doesn't double-issue.

## Related

- [[ADR-001 — Production Run Is the Production Ledger]]
- [[ADR-003 — MRP Uses Low-Level-Code Aggregation; Planner Is a Flat Per-Item Worksheet]]
- [[Model — Production Ledger]]
- [[Production Status (derived)]]
- [[Production — Overview]]
