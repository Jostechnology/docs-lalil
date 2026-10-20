# ADR-033 — Unit Conversions Are Snapshotted on the Document, Not Read From the Live Catalog

#adr #module/stock #module/purchasing #status/proposed

> **SKIM — intro only.** Problem framed and direction set; not dug, not built. The document surface
> (which docs, which columns) and the backfill story are for next session. Generalizes
> [[ADR-026 — Stock Is Recorded in the Item's Stock Unit; Goods Receipt Captures Per-PO-Line Purchase Provenance]]
> across all quantity-bearing documents; sits on the SAP-B1 unit-group rollout. Touches
> [[ADR-015 — Cost Is Derived From the Ledger]] (cost is per base unit — a drifted ratio corrupts it).

## The problem

A document that records a quantity in a **non-base unit** (a supplier's "box", a "pallet", a "case")
only means something once it is converted to the item's **base/stock unit** by a ratio. Today that
ratio lives in the **live unit-group catalog** (`m_unit` / the item's unit group) and the item's base
unit lives on `m_item` — both **mutable**. A document read or reported *after* the catalog changes is
silently re-interpreted against a conversion that was not true when it was written.

Goods Receipt already saw half of this (ADR-026): a `GoodsReceiptPurchaseOrderLine` snapshots the
**as-received quantity pair** — `received_qty` (purchase unit) + `received_stock_qty` (stock unit) —
and the `purchase_unit_code` + `supplier_name`. That is enough to *derive* the effective ratio
(`received_stock_qty / received_qty`) for that one line. But:

- **The ratio is not itself snapshotted**, and **the base unit is not snapshotted** — it is read live
  from `m_item.stock_unit_code`. If an item's base unit or unit-group ratio ever changes, every
  historical line's `received_stock_qty` is now interpreted against a different base. The document
  stops being self-describing.
- **This is not a GR problem — it is every document's problem.** Any doc that carries a quantity in a
  unit other than the item's base relies on the same live lookup: purchase orders, goods receipts,
  picking requests / transfers, adjustments, sales/customer orders, extra receipts. Each one silently
  re-interprets when the catalog drifts. GR just happened to be the one we looked at.

The cost of getting this wrong is not cosmetic: **cost is derived per base unit** (ADR-015), so a
drifted ratio retro-corrupts historical cost and every report built on it. And the reporting the
question started from — *"each supplier's unit transformation, over time"* — is impossible to trust
if the transformation is reconstructed from a catalog that has since moved.

## The direction

**Snapshot the effective conversion on the document line at write time; read the snapshot, never the
live catalog, for anything historical.** A document line that carries a non-base quantity should be
**self-describing**: it records the unit it was written in, the base unit it converts to, and the
ratio between them *as they were at that moment*. Reports, cost, and reconciliation read those
snapshots. The live catalog governs only *new* writes.

This makes ADR-026's GR provenance the first instance of a general rule rather than a GR-specific
patch, and it makes "supplier unit transformation over time" a straight read of immutable per-line
facts.

## Scope (to enumerate in the dig)

Every quantity-bearing document that can be written in a non-base unit. First-pass list, to confirm:
purchase order line, goods receipt line (already partial), extra goods receipt line, picking request
line, stock transfer/adjustment, customer/sales order line. The dig produces the exact table+column
delta per doc.

## Open questions for the dig (next session)

1. **What exactly to snapshot** — the effective ratio as a single number? a numerator/denominator
   pair (avoids float drift)? plus the **base unit code** at write time? (Leaning: store the pair
   *and* the base unit code, so the line is fully self-describing without any catalog read.)
2. **Derived vs stored ratio** — GR stores the qty pair and derives the ratio. Do we keep deriving
   (and just additionally snapshot the base unit), or promote the ratio to a stored column? The
   quick-mode GR rows (null `received_stock_qty`) argue for a stored ratio so a partial row still
   carries its conversion.
3. **The document surface** — which of the docs above already snapshot enough, which need columns.
   ADR-026 got GR partway; the others likely read fully live.
4. **Backfill / historical rows** — pre-provenance and quick-mode rows have no snapshot. Backfill from
   today's catalog (wrong but present), or leave null and have reports flag "no provenance"? (Leaning:
   never fabricate a historical ratio; flag the gap.)
5. **Relationship to cost (ADR-015)** — cost is per base unit; confirm the cost path reads the
   snapshot, not the live conversion, so historical cost cannot retro-move.
6. **Unit-group changes** — is changing an item's unit group / base unit even an allowed operation
   today? If it is, this ADR is load-bearing; if it is forbidden, this is defense-in-depth. Establish
   which.

## Related
[[ADR-026 — Stock Is Recorded in the Item's Stock Unit; Goods Receipt Captures Per-PO-Line Purchase Provenance]] ·
[[ADR-015 — Cost Is Derived From the Ledger]] · [[00-Systems/Refactor Ledger — Deferred & Remaining Work]]
