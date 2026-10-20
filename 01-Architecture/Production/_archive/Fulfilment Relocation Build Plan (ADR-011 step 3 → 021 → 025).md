# Fulfilment Relocation Build Plan (ADR-011 step 3 → ADR-021 → ADR-025)

#module/production #module/stock #status/active

The arc that ends with a reservation releasing at the right moment. Three stages, strictly ordered — each is the previous one's hard prerequisite.

## ✅ COMPLETE — 2026-07-27

| Stage | Commit | Tests |
|---|---|---|
| 1 — ADR-011 step 3, the fulfilment transition machine | `365df7e` | +85 |
| 2 — ADR-021, relocate the stock (migration `adr021tp01`) | `e66fa1a` | +32 |
| 3 — ADR-025 attribution, release and reversal | `cea881a` | +22 |
| — ADR-025 step 3, confirm creates the picks | `e34daba` | +17 |
| — provenance + netting re-key (see below) | `2f0d52f` | +26 |

Suite went **517 → 560** across the arc; `240` at the start of the day.

**The ordering justified itself twice.** Stage 2 put the stock move on stage 1's `advance_fulfilment`, making "once per order regardless of delivery path" true by construction. Stage 3 then found that stage 2's staging walk — an anonymous FIFO over the issuable scope — could raid *another* demand's reserved stock; `COMMITTED` was removed from that scope in response. Each stage caught a defect the previous one had introduced.

**Two things the arc did not close:**

- **ADR-025 step 4 is BLOCKED.** `unfulfilled_fg_order_qty` could not be retired: it and `COMMITTED` cover **disjoint** categories, not overlapping ones. It was re-keyed to the ledger and made correct instead (`2f0d52f`) — ownership via lot → PRODUCE leg → run → demand → production_order, never the colliding `source_id`. Live item 4 went from netting 26 (1 genuinely owed) to netting 10; availability 0 → 16. A mutation reproducing step 4 as written fails five tests.
- **The produce → PACKED window** remains netted but unreserved. Closing it means extending the reservation to production **output** — the endpoint ADR-025 §2 is really reaching for, and the fix for the observed theft where one order's FIFO ate 9 units out of another's lot.

---

**Why this order.** [[ADR-025 — Stock Coverage Is a Promise; It Must Be Reserved by a Pick, Not Merely Netted]] needs to attribute a fulfilment OUT leg to the reservation it satisfies. Where that OUT happens is exactly what [[ADR-021 — Fulfilment Relocates Stock by Transfer; FG Issues Out at Delivery, Extras Land in the Warehouse]] changes (packing → delivery). And ADR-021 hangs irreversible stock moves on fulfilment transitions that [[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]] step 3 never built. Building attribution first would wire it to the packing path and then have to move it — with a window where reservations release at the wrong moment.

---

## Stage 1 — ADR-011 step 3: the fulfilment transition machine

The seam ADR-011 cut but never finished. Today the pre-ADR-011 **fused** `ALLOWED_TRANSITIONS` survives in `progress_service` with no authority (`_is_valid_transition` has **zero callers**), while the real guards live as scattered string comparisons across four files. So the fulfilment chain has *no* transition table at all, and the old one lies about what the states are.

**Build**
- A **fulfilment-only** transition table, replacing the fused one. Order chain: `PACKING → PACKED → WAITING_DELIVERY → DELIVERED`. Extra chain: `STORING → STORED` — its **own** vocabulary, never transport (ADR-011 §3: "don't force the extra through the order's enum").
- One `advance_fulfilment(entity, to_stage)` that every writer goes through.
- Route the scattered guards through it — `production_service` (start/finish packing), `transport_service` (delivery), `mywork_controller` (pack), `extra_item_service` (store). Verify the anchors; they have drifted.
- Retire `_is_valid_transition`, `_PACKING_OR_LATER`, `_PACKED_OR_LATER` (whose name already lies — it is `{DELIVERED}`).
- **`WAITING_PACK` / `WAITING_STORE` stay DERIVED**, never stored: `demand.done AND fulfilment_stage IS NULL` (ADR-011 §4). Do not add them to the stored chain.
- Fold in A14's `EXTRA_STAGE_ORDER` / `normalize_extra_stage` helper rather than adding a second extra vocabulary beside it.

**Must not change:** produce status derivation, `demand.done`, the `CustomerOrder.status = รอแพ็ค` cross-module stamp (read outside production, filtered in SQL — it must stay materialized).

---

## Stage 2 — ADR-021: relocate the stock

**Build**
- **Seed `TRANSPORT`** as a system `Location`, `counts_for_planning = False`. ADR-021 §4 argues staged goods "must not count as sellable warehouse stock" but had no way to express it — [[Extensibility Fix Plan]] B3 shipped that property on 2026-07-27, so TRANSPORT uses the flag rather than another location-type inference. *This is the piece ADR-021 was written without.*
- **PACKED** → FG **transfers** floor → `TRANSPORT`. Cost-neutral, lot identity preserved (ADR-017). **No ISSUE leg at packing** — `fulfill_order` moves out of `finish_packing`.
- **DELIVERED** → FG **issues OUT**, scoped to `location_id = TRANSPORT` alone, replacing the global FIFO. An order can only ship what was staged for it.
- **Extra STORED** → the `FG-EX{id}` lot **transfers** floor → `WH-MAIN`. Extras never enter TRANSPORT — they are kept, not sold. The existing anti-double-count guard keys on the lot and is unchanged.
- Carry over A8's quantity-based idempotency and the on-hand clamp.

**Watch:** ADR-021 defers the cancel/return reversal after PACKED ("its own path, not in scope"). Stage 3 needs it — see below.

---

## Stage 3 — ADR-025 attribution: release the reservation

Only now does the OUT leg sit at the delivery scan, where it belongs.

- Every movement touching `COMMITTED` carries the reservation's ref (the pick, which names the demand).
- **Held = `Σ IN − Σ OUT` per demand**, derived from the ledger — no status field to drift, consistent with ADR-001/ADR-015. Partial shipment falls out for free.
- **Ship** → the delivery OUT carries the ref and nets it down, automatically. The reservation exists precisely to serve that order; a manual release step is one someone forgets, leaving phantom reservations that starve MRP.
- **Cancel / reduce / re-plan** → an explicit reversal transfer `COMMITTED → WH-MAIN` with the same ref. Not an edge case: it is the ordinary administrative path, and `remove_order_from_production` already deletes un-exercised runs — it must also reverse picks.

Then, and only then, ADR-025 steps 3–4: `confirm_plan` creates the picks, and `unfulfilled_fg_order_qty` is retired. **Step 4 must never precede step 3** — retiring the derived netting while nothing creates reservations makes every committed unit look free at once.

---

## Related

[[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]] · [[ADR-021 — Fulfilment Relocates Stock by Transfer; FG Issues Out at Delivery, Extras Land in the Warehouse]] · [[ADR-025 — Stock Coverage Is a Promise; It Must Be Reserved by a Pick, Not Merely Netted]] · [[ADR-017 — Transfer Is Cost-Neutral; Adjustments Are Derived Gain-Loss Lines Valued at Lot Cost]] · [[Extensibility Fix Plan]]
