# GR Provenance Build Plan (ADR-026)

#module/stock #module/purchasing #status/active

Turns [[ADR-026 — Stock Is Recorded in the Item's Stock Unit; Goods Receipt Captures Per-PO-Line Purchase Provenance]] into staged work. Five stages, strictly ordered — each is the next one's hard prerequisite. The triggering crash was fixed separately (`02d1f77`).

## ✅ ALL FIVE STAGES BUILT — 2026-08-06

| Stage | Commit(s) | Notes |
|---|---|---|
| 0 — schema migration `adr026gr01` | api `b165330` | drop `uq_gr_po_line`; provenance cols; `PoLineStatus.PARTIAL`; header nullable |
| 1 — BE per-line receive + derived status | api `b165330` | `po_receipts` input; kills header-sum + ratio split; `recompute_po_line_status` |
| 2 — BE quick receive-in-full | api `2ad304a` | `quick` + `quick_item_stock`; null yield; weighted-avg cost |
| 3 — FE per-line table + quick toggle | web `187b0a8` | `GoodsReceiptModal` step 2; posts `po_receipts` |
| 4 — FE detail per-unit + provenance | web `6e2d111`, api `e662b5a` | per-lot own unit; PO provenance table |

582 BE tests green; FE tsc clean on touched files. **Not visually run in a browser.** Migration `adr026gr01` still needs running on RDS. Follow-ups deferred: the vendor-behaviour **report** (ADR §5) and **reversal/undo** (ADR §6). The **manual** multi-unit path deliberately still uses one header unit (out of scope).

## Scope at a glance

- **Fix:** the PO receive path stores correct per-item stock and freezes per-line purchase provenance.
- **Untouched:** manual (no-PO) receive, Extra receive, and the entire cost path (ADR-015). These are already per-line and correct.
- **Non-goals:** reversal/undo (ADR-026 §6), the vendor report itself (§5). This plan only *captures the data* and *fixes the stock math*.

**Why this order.** Schema (0) is a prerequisite for any code. The core BE per-line receive + derived status (1) is the load-bearing change; quick mode (2) reuses its provenance-write and status-recompute, so it cannot come first. FE (3, 4) follows a stable BE contract; the detail-modal fix (4) is display-only and depends on the nullable header + per-line data existing.

---

## Stage 0 — Schema migrations (prerequisite)

Per [[never-amend-applied-migrations]] each is a **new** revision. The owner deploys mid-session — never amend an applied one. MySQL `ALTER` on an enum + nullability, so mind the deploy.

- **Migration A — drop `uq_gr_po_line`.** The `UNIQUE(purchase_order_line_id)` on `GoodsReceiptPurchaseOrderLine` caps a PO line at one GR and *directly forbids partial receipts*. Must go first; everything downstream assumes many rows per PO line.
- **Migration B — provenance columns on `GoodsReceiptPurchaseOrderLine`:** `received_qty` (Numeric, purchase unit), `received_stock_qty` (Numeric, item stock unit, **nullable** — quick mode leaves it null), `purchase_unit_code` (String FK `m_unit`, snapshot), `supplier_name` (String, snapshot). All nullable so historical rows and quick-mode rows are legal.
- **Migration C — `PoLineStatus` gains `PARTIAL`.** Enum ALTER.
- **Migration D — `GoodsReceipt.stock_qty` / `stock_unit_code` → nullable.** Existing rows keep their values (historical); new PO receipts stop treating them as the source of truth.

**Backfill:** none. Pre-existing `GoodsReceiptPurchaseOrderLine` rows keep null provenance — the report treats them as pre-provenance history.

---

## Stage 1 — BE: per-line PO receive + derived status (the core)

Delete the two-step corruption and replace it with per-line truth.

**Remove**
- `goods_receipt_service._resolve_po_stock` — the header-sum. Gone entirely.
- `goods_receipt_repository.create_goods_receipt` `po_qty` ratio re-split (`repo:152-153`). Gone.
- The blind `PurchaseOrderLine.update({status: RECEIVED})` (`repo:224`, `:260`).

**Build**
- **Input shape** (PO path): `po_receipts: [{purchase_order_line_id, received_qty, received_stock_qty}]`. The FE supplies both quantities (with a `to_base` prefill — see Stage 3); the BE stores what it is given, it does not convert authoritatively.
- **One provenance row per received line** on `GoodsReceiptPurchaseOrderLine`: `received_qty`, `received_stock_qty`, `purchase_unit_code` (snapshot of the PO line's unit), `supplier_name` (snapshot of `PurchaseOrder.supplier_name`), plus the existing `cost_allocated`.
- **Per-item `GoodsReceiptItemLine`:** `stock_qty = Σ received_stock_qty` over that item's provenance rows. `unit_cost` = that item's weighted PO price (`Σ line cost / Σ line qty`) — the existing per-item cost intent, now fed by the honest qty instead of the ratio split. One `InventoryLot` per item line, as today.
- **Derived status:** a `recompute_po_line_status(line)` — `PENDING` when `Σ received_qty = 0`, `PARTIAL` when `0 < Σ < ordered`, `RECEIVED` when `Σ ≥ ordered` (over-receipt allowed freely, still `RECEIVED`). Run it for every PO line the receipt touched. **Never blind-set.**
- **Header:** stop populating `GoodsReceipt.stock_qty` / `stock_unit_code` as truth (leave null or set to a display-only per-unit sum — decide when wiring the detail modal, Stage 4).

**Tests (services commit — [[lalil-api-test-hygiene]]):**
- Multi-line, one item: the ADR evidence case (50 KG + 20 KG) now stores **50 and 20**, lot = 70. The old ratio split (23.3 / 46.7) is the red test.
- Multi-item, different stock units: each item's lot lands in its own unit, no cross-item sum.
- Partial: receive 40 of 100 box → line `PARTIAL`, `remaining = 60`; a second GR of 60 → `RECEIVED`.
- Over-receipt: receive 102 of 100 → `RECEIVED`, `Σ received_qty = 102`.
- Yield independence: `received_stock_qty` high or low never changes PO-line status.
- Provenance snapshot frozen: editing the PO's `supplier_name` / unit afterward does not change the stored snapshot.

---

## Stage 2 — BE: quick bulk receive (receive-in-full)

Reuses Stage 1's provenance write and status recompute; that is why it comes second.

**Build**
- A `quick=true` create path. For each selected line: provenance row with `received_qty = ordered purchase_qty`, `received_stock_qty = NULL`, snapshots as Stage 1.
- **One lump counted stock qty per item** → the item's `InventoryLot.balance_qty` directly (not a sum of `received_stock_qty`, which is null here).
- `unit_cost` = weighted average of the contributing lines' PO prices.
- Status recompute closes every line to `RECEIVED` (`Σ received_qty = ordered`). No partials possible in quick mode.

**Tests:**
- Lines close `RECEIVED`; lot qty = the lump; every contributing `received_stock_qty` is null; `unit_cost` = weighted avg.
- The §2 identity `lot qty = Σ received_stock_qty` is asserted **only** for Mode A; quick mode is the documented exception.

---

## Stage 3 — FE: per-line receive table + quick toggle

`GoodsReceiptModal` step 2, PO path only. Manual + Extra step-2 UI unchanged.

**Build**
- Replace the single global qty + unit input with a **per-line table**: item · vendor · ordered (qty + purchase unit) · `received_qty` [edit, default = ordered] · → `received_stock_qty` [edit] · cost.
- **`received_stock_qty` prefill:** compute a suggestion from the item's unit group (`getItemUnits` already returns members + factors; convert `received_qty` purchase-unit → item stock unit client-side, or call a convert endpoint). Prefill only — the field is freely editable, and when there is no conversion path it starts blank for manual entry.
- **Quick toggle:** collapses the table to receive-in-full — hides `received_qty` editing (locked to ordered), shows one lump `received_stock_qty` input per item.
- **Payload:** send `po_receipts: [{purchase_order_line_id, received_qty, received_stock_qty}]` (+ `quick` flag + per-item lump for quick). Stop sending header `stock_qty` / `stock_unit_code` as authority.
- Keep the today's-crash-fixed manual-items payload as-is.

---

## Stage 4 — FE: detail modal per-unit fix (display-only)

`GoodsReceiptDetailModal`. Depends on the nullable header + per-line provenance existing.

**Build**
- Each lot row shows **its own** unit (`il.stock_unit`), not the header unit — today `:121` labels every lot with `gr.stock_unit`, already wrong for a mixed-item receipt and broken once the header is null.
- Header total (`:81`) becomes a per-unit breakdown, or is dropped.
- Surface provenance per PO line: vendor · purchased (`received_qty` + `purchase_unit_code`) · → counted (`received_stock_qty`). This is the human-readable form of the data the future report aggregates.

---

## Watch / must-not-change

- **Cost path untouched** ([[ADR-015 — Cost Is Derived From the Ledger; Only Purchase Cost Is Stored, Cache When Proven]]): `unit_cost` is still per-line from the PO price; the ledger mirror (`_mirror_gr_lots_to_stock_ledger`) is unchanged. No cost table, no derived-cost change.
- **Reversal stays unbuilt** (ADR-026 §6). `create_goods_receipt` still auto-confirms (creates lots in-txn); `delete_goods_receipt` still refuses once lots exist. Do not quietly add an undo here — it is its own effort, and derived status (Stage 1) is what will make it correct-by-construction later.
- **Manual + Extra receive** must keep working byte-for-byte — they are already per-line correct; regressions there are the easiest way to break a working path while fixing the PO one.
- **`normalize_to_base` vs `to_base`:** the receive path uses the strict `to_base` only for the FE prefill; the authoritative stored `received_stock_qty` is the user's counted number. Do not let a conversion silently overwrite it.
