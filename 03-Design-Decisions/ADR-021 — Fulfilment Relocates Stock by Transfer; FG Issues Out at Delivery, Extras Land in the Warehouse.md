# ADR-021 — Fulfilment Relocates Stock by Transfer; FG Issues Out at Delivery, Extras Land in the Warehouse

#decision #module/production #module/stock #status/built

## Status

**BUILT 2026-07-27** (`e66fa1a`, 32 tests; migration `adr021tp01`). As built, with four things the ADR could not have specified:

1. **`TRANSPORT` uses `Location.counts_for_planning = False`, not a location-type inference.** §4 argues staged goods "must not count as sellable warehouse stock" but predates any way to express it; that property shipped the same day (`locplan01`, [[ADR-025 — Stock Coverage Is a Promise; It Must Be Reserved by a Pick, Not Merely Netted]] step 1). It is typed `WAREHOUSE` — a dock is storage, not WIP — and a test asserts TRANSPORT is *inside* `MRP_LOCATION_TYPES` yet still invisible to `on_hand_for_mrp`, pinning that the **flag** does the work. Deliberate: a type inference is exactly what silently broke `COMMITTED` when ADR-022 §5 widened that tuple.
2. **The stock move hangs off `progress_service.advance_fulfilment`, not off the delivery call sites.** [[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]] step 3 (`365df7e`) had just made that the single validated writer every pack/deliver/store path routes through, so "once per order regardless of path" is true by construction — and there are **two** delivery doors (`transport_service` and mywork's confirm-delivery), with a third inheriting it for free.
3. **Staging legs use `ref_type="ORDER_TRANSPORT"`, not `"ORDER"`.** `unfulfilled_fg_order_qty` infers "this order shipped" from the bare existence of an `(ORDER, id)` OUT movement, so a transfer-OUT on that ref would have read as a delivery and silently dropped the order's MRP claim.
4. **`COMMITTED` was later removed from the staging source scope** ([[ADR-025 — Stock Coverage Is a Promise; It Must Be Reserved by a Pick, Not Merely Netted]] stage 3): the staging walk is an anonymous FIFO, so it could draw *another* demand's reserved stock under its own ref. Reserved stock still ships — pack releases it to `WH-MAIN` first, then the walk finds it.

**Still open — Open Question 3 (lot choice at pack).** Staging picks FIFO within the issuable scope, so the mis-sourcing risk §2 kills *at delivery* now exists *at pack*. Own-lot-only would be wrong: an order covered from stock via a pick has no `FG-PO{id}` lot and would stage nothing.

**Also not built, by decision:** the cancel/return reversal after PACKED, which §Consequences defers. ADR-025 stage 3 needs it and `_staged_net`'s sign convention already accommodates a reversal leg.

Originally proposed 2026-07-13 — closes the fulfilment-side gap left open by [[ADR-006 — Produced Output Parks at the Stage Floor; Transfer Is Manual]]. ADR-006 defined where produced FG is *born* (the stage floor) and stated that moving it onward is a manual transfer. It did **not** pin where, on the fulfilment spine ([[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]]), FG finally leaves stock — nor did it give the extra-item chain a real destination. This ADR pins both.

## Context

FG and extras are born on the stage floor (ADR-006) and never correctly relocate to their true home. Two concrete holes exist in the shipped code:

- **Order FG issues OUT too early, and from nowhere in particular.** `finish_packing` calls `production_fg_service.fulfill_order` at the **PACKED** transition (`production_service.py:733`). That writes the ISSUE/OUT leg the instant packing finishes — but the goods physically sit on the dock through `PACKED → WAITING_DELIVERY → DELIVERED` and only leave the building at delivery. Between PACKED and DELIVERED the ledger says the stock is gone while it is still on-site: a **phantom transit window**. Worse, `fulfill_order` draws **location-agnostic FIFO across every location and every lot** (`fulfill_order`, oldest-first over `get_balances_for_item_fifo(item, None)`) — so an order can be "shipped" against another order's older floor lot that is still mid-production. The OUT is both mistimed and mis-sourced.

- **Extras never leave the floor.** An extra's stock-truth is written at produce into `FG-EX{id}` on the stage floor. The **Extra GR is audit paper only** — `_mirror_extra_gr_lot_to_stock_ledger` (`extra_gr_repository.py:128`) deliberately skips a second stock-in when the worker already produced the lot (correct anti-double-count). But nothing ever moves that lot to the warehouse. An extra reaches `STORED` semantically while its stock still sits on a production floor. "Stored" is a lie at the ledger.

Both holes are the same disease: **produce parks on the floor, and fulfilment teleports (issues out) or does nothing, instead of relocating the stock to where it physically goes.** ADR-006 already gave us the cure — a transfer — but only for the production side. The fulfilment side must use the same tool.

A tempting wrong fix is to make packing/transport into `t_production_stage` rows so a "TRANSPORT floor" falls out of the stage machinery. That is rejected outright (see Decision 4): transport transforms nothing, and a stage would wrongly pull it into routing, assignment, qualification, and MRP.

## Decision

**Fulfilment relocates stock by transfer, never by teleport. A packed order's FG transfers off the floor into a dedicated `TRANSPORT` staging pool; it issues OUT of stock only at the delivery scan, drawn from `TRANSPORT` alone. A stored extra transfers off the floor into `WH-MAIN`. `TRANSPORT` is a seeded system location, not a production stage.**

### 1. Pack transfers FG floor → `TRANSPORT`; it does not issue out

At `finish_packing` (PACKED), the order's FG **transfers** from wherever it is parked into the `TRANSPORT` staging pool — a `PickingRequest`/`transfer_lot`-class move, cost-neutral per [[ADR-017 — Transfer Is Cost-Neutral; Adjustments Are Derived Gain/Loss Lines Valued at Lot Cost]] (lot identity preserved, no re-receive). No ISSUE leg is written at PACKED. The `fulfill_order` call moves **out of** `finish_packing` (`production_service.py:733`).

`TRANSPORT` on-hand is therefore a real, queryable quantity: *what is staged on the dock, packed but not yet gone.* The phantom window closes — ledger location tracks physical location at every step.

### 2. Delivery issues FG OUT of stock, from `TRANSPORT` only

The physical exit is the delivery scan (`transport_service.py`, the `WAITING_DELIVERY → DELIVERED` flip). Right after that flip, the order's FG **issues OUT** of stock — the single true stock exit for a sold order.

The issue is **scoped to `location_id = TRANSPORT`**, not the old global FIFO. An order can only ship the stock that was staged for it; it can never draw down floor stock belonging to an order still in production. The existing safety rails carry over: idempotent per `(order, item)`, and the qty is clamped to on-hand so a mirror gap never blocks a real delivery.

### 3. A stored extra transfers floor → `WH-MAIN`

At the extra's `STORED` transition (Extra GR — [[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]]), the `FG-EX{id}` lot **transfers** from its production floor into `WH-MAIN`. The GR stops being paper-only and does the real relocation; the anti-double-count guard (`extra_gr_repository.py:151`) is unchanged — it still keys on the lot so it never *creates* a second stock-in, but the store event now *moves* the existing lot. After STORED, an extra's stock physically and ledger-wise lives in the warehouse, which is exactly what "stored inventory we keep" means. Extras never enter `TRANSPORT` — they are not delivered.

### 4. Transport is not a production stage; `TRANSPORT` is a seeded system location

`TRANSPORT` is a `Location` seeded like `WH-MAIN` and the `FLOOR-<code>` pools — a plain stock location, created by migration. It is **not** a `t_production_stage` row. Packing and transport transform nothing (reaffirming [[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]]: "packing isn't a `ProductionStage` and transforms nothing"); making them stages would wrongly enroll them in routing, assignment, per-stage qualification ([[ADR-020 — Stage Work Is Gated by a Per-Stage Qualification List; Empty Means Open]]), and MRP netting. The fulfilment spine stays a **stored status chain on the entity** (`fulfilment_stage` / `extra_stage`); this ADR only gives each of its terminal transitions the stock move it was missing.

### Why `TRANSPORT` and not `WH-MAIN` for order FG

Staged-for-delivery goods must **not** count as sellable warehouse stock — if they did, MRP and availability would offer already-sold goods to new demand (the same disjoint-pool double-net ADR-006 fought). A dedicated `TRANSPORT` pool keeps in-transit FG visible but out of the sellable balance. `WH-MAIN` is the right home only for **extras**, which are inventory kept, not sold.

## Consequences

- **Good:** ledger location matches physical location at every fulfilment step. `on_hand(TRANSPORT)` = on the dock; `on_hand(WH-MAIN)` = sellable + stored extras. The phantom transit window is gone.
- **Good:** the stock exit coincides with the real departure (delivery scan), the same "commit at the physical moment" instinct as [[ADR-012 — A Demand Cannot Be Over-Committed; Excess Is the Extra Path]] and the delivered-commit rule.
- **Good:** delivery can no longer mis-source from an unrelated order's floor lot — the OUT is scoped to that order's `TRANSPORT`-staged stock.
- **Good:** extras finally land where "stored" says they are; the Extra GR does real work instead of paper.
- **Good:** near-zero new machinery — reuses the ADR-006 transfer (PickingRequest / `transfer_lot`) and the existing `fulfill_order` issue, just re-timed and location-scoped. One new seeded location.
- **Tradeoff:** delivery now does stock work (was a pure status flip). The delivery scan path must be transactional and idempotent over the OUT.
- **Tradeoff:** stock can accumulate in `TRANSPORT` if a packed order is never delivered — the same "nothing chases the move" visibility need ADR-006 named, now on the dock. A "staged in transport" view matters.
- **Tradeoff:** cancel/return **after** PACKED must reverse a TRANSPORT transfer (and, if past DELIVERED, a real issue) — a return leg back to a floor or WH, not a silent delete. Handled as its own path, not in scope here.

## Open Questions

1. On partial delivery (an order split across transport sheets), is the OUT issued per-line-delivered against `TRANSPORT`, or only when the whole order is delivered? Leaning per-delivered-qty, since `TRANSPORT` on-hand already models the remainder.
2. Cancel-after-pack: does the reversal transfer FG back to the original stage floor or straight to `WH-MAIN`? Original floor preserves genealogy but may no longer be staffed.
3. Should the pack→`TRANSPORT` transfer choose the order's own `FG-PO{id}` lot when present (own-lot), or FIFO whatever is on the floor? Own-lot is cleaner provenance; FIFO is less code and matches today.

## Related

- [[ADR-006 — Produced Output Parks at the Stage Floor; Transfer Is Manual]] — where FG is born; this ADR pins where it dies on the fulfilment side, using the same manual-transfer tool
- [[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]] — the fulfilment spine (`fulfilment_stage` / `extra_stage`); packing/transport are not stages
- [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]] — you pack the order, not a run; why fulfilment is order-level
- [[ADR-017 — Transfer Is Cost-Neutral; Adjustments Are Derived Gain/Loss Lines Valued at Lot Cost]] — the invariant every transfer in this ADR obeys
- [[Production Stage Model]] · [[Model — Production Ledger]] — the two-spine model this operationalizes
