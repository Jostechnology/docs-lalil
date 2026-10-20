# ADR-026 — Stock Is Recorded in the Item's Stock Unit; Goods Receipt Captures Per-PO-Line Purchase Provenance

#decision #module/stock #module/purchasing #status/proposed

## Status

**PROPOSED — not built.** Arose from a live bug report ("กดสร้างใบรับวัตถุดิบแล้วขึ้น Error : 'unit_code' ทุกหน่วย") and the code trace that followed. The crash itself is already fixed (`02d1f77`); this ADR is the structural finding underneath it.

Decisions locked with the product owner:

| Question | Decision |
|---|---|
| Can received qty differ from ordered (partial / over-receipt)? | **Yes** — editable per PO line; a line may be received across multiple GRs |
| Keep a quick bulk-receive path alongside per-line provenance? | **Both** — provenance flow is default; a "quick" toggle sums to stock unit without provenance |
| Build the per-vendor report now? | **No** — capture the provenance data now, build the report later |

## Terminology

Two "base" concepts exist in the code and must not be conflated:

- **Item stock unit** (`Item.stock_unit_code`) — the item's *own* canonical unit. Every lot, balance, and ledger movement for that item is in this unit. `unit_conversion_service.to_base(item, unit, qty)` converts **to this**.
- **Unit-group base** (`UnitGroup.base_unit_code`) — the unit where `factor_to_base = 1`, the pivot the conversion factors are expressed against. An item's stock unit need **not** equal its group's base unit (stock unit "bottle" can sit in a group whose base is "ml").

This ADR normalizes everything a receipt stores to the **item stock unit**. "Base unit" is reserved for the unit-group mechanism and is never the receipt's target.

## Context

A goods receipt has two front doors that were quietly conflated into one broken shape.

- **User-created GR (manual / no-PO).** Works. Each manual line carries its own `quantity`, `cost_per_unit`, and unit; the repo writes one `InventoryLot` per line in that item's own unit. This path is per-line and correct.
- **GR created from a PO.** Different, and broken.

### The invariant the PO path forgot

Every item has exactly **one** stock unit — `Item.stock_unit_code`. The item ledger (`InventoryLot`, `StockMovement`) is always in that unit. A vendor may *sell* the item in another unit (10 box), but once received it is stock in the item's stock unit (20 bottle). **Stock is never multi-unit.** The purchase unit is provenance, not a second stock dimension.

The current model contradicts this in two ways:

1. **Quantity + unit live on the GR *header*** (`GoodsReceipt.stock_qty`, `stock_unit_code`, both `NOT NULL`). One receipt = one unit. A receipt of flour (KG) *and* bags (PCS) cannot be expressed; the FE is forced to pick a single arbitrary unit for the whole document.
2. **The PO path invents the per-item quantity by a ratio re-split.** `goods_receipt_service._resolve_po_stock` converts each PO line's `purchase_qty` to the item stock unit and **sums them into one header total**. Then `goods_receipt_repository.create_goods_receipt` **re-splits** that header total back across items by `ratio = po_qty / total_po_qty` (`repo:152`) — *not* by each line's actual converted stock qty.

### Evidence — the re-split corrupts the number

One item, stock unit KG, two PO lines:

| PO line | purchased | stock qty (to_base) | po_qty |
|---|---|---|---|
| A | 10 box × 5 kg/box | **50 KG** | 10 |
| B | 20 box × 1 kg/box | **20 KG** | 20 |

Service sums → header `stock_qty = 70 KG`. Repo re-splits by `po_qty` ratio (`total_po_qty = 30`):

- A → 70 × 10/30 = **23.3 KG** (should be 50)
- B → 70 × 20/30 = **46.7 KG** (should be 20)

The two agree only when every line's purchase unit equals the stock unit (conversion factor 1). Across **different items** it is worse — it sums quantities in incompatible units into one header number before splitting. The header/ratio model is a single-item artifact that produces wrong stock for any real multi-line PO.

### What is thrown away

The data for the vendor-behaviour report the owner wants already exists at the source, but the receipt never records it:

- `PurchaseOrderLine.purchase_unit_code` + `purchase_qty` — what the vendor sold (10 box).
- `PurchaseOrder.supplier_name` — who (John).
- `GoodsReceiptPurchaseOrderLine` stores only `cost_allocated` — **no received qty, no frozen purchase-unit snapshot.**

The receipt is the moment that "John sold item X as 10 box → we received 20 bottle" becomes a fact. Today it is discarded.

### Note — the Extra path already got it right

`ExtraGoodsReceiptLine` carries per-line `stock_unit_code` + `quantity`. The main `GoodsReceiptItemLine` is the laggard (`stock_qty` + `unit_cost`, no unit — the unit only reaches `InventoryLot`).

## Decision

**A goods receipt records what was received per line in the item's stock unit, and — for a PO receipt — freezes the purchase-unit provenance on the receipt line. The header quantity/unit and the ratio re-split are deleted.**

### 1. The stock-unit invariant is explicit

Each received item line's quantity is in `Item.stock_unit_code`. There is no per-receipt stock unit and no per-item unit *choice* — the unit is a property of the item. `GoodsReceipt.stock_qty` / `stock_unit_code` become derived/optional (a display sum at most), not the source of per-item quantity. A multi-item receipt is now natural: each line lands in its own stock unit.

### 2. PO receive is per line, with provenance (Mode A — default)

For each selected PO line the receipt captures two **independent observed facts**, plus a snapshot:

- `received_qty` — how much the vendor delivered, in the **purchase** unit (defaults to the ordered `purchase_qty`, editable — see §3).
- `received_stock_qty` — how much stock that actually **counted out to**, in the item stock unit. This is an *observed count*, not a conversion result. `to_base(item, purchase_unit_code, received_qty)` may **prefill** a suggestion, but the number the user confirms is the truth and overrides it.
- a **snapshot** of `purchase_unit_code` and `supplier_name` at receipt time (never back-filled from the mutable PO).

The pair "10 box → 15 bottle" is a **fact about this delivery**, not a unit-group factor. The same vendor's next PO may count out to "10 box → 9 bottle"; that drift is the vendor-behaviour signal, so the receipt must store the observed count, never a factor-derived expectation. (Unit-group `factor_to_base` stays what it is — a nominal conversion used to *prefill* — but it is not authoritative here and no factor is frozen on the receipt.)

Per-item lot quantity = **Σ of that item's lines' `received_stock_qty`** — the honest number the ledger already wanted. The header-sum in `_resolve_po_stock` and the `po_qty` ratio re-split in the repo are removed. The cross-dimension case (KG→Bottle, no conversion path) stops being special: `to_base` simply offers no prefill and the user enters the counted stock qty, exactly as for any other line.

### 3. Partial and over-receipt — two independent axes

A receipt line moves along **two axes that never touch each other**:

1. **Delivery completeness** — measured only in the **purchase unit**. `remaining = ordered purchase_qty − Σ received_qty`. This is the *only* axis that drives PO-line status.
2. **Yield** — `received_stock_qty` (the counted stock, §2). Pure provenance. Drives nothing; it is recorded, reported, and summed into the lot, but it never decides whether a PO line is done.

`PoLineStatus` gains **`PARTIAL`**. Transitions are a function of axis 1 alone:

- `PENDING` — `Σ received_qty = 0`
- `PARTIAL` — `0 < Σ received_qty < ordered`; the line is receivable again on a later GR
- `RECEIVED` — `Σ received_qty ≥ ordered`; **over-receipt** (`> ordered`, e.g. 102 of 100 box) is allowed, flagged, and still terminal

The current all-or-nothing `PENDING → RECEIVED` flip is retired. A high or low bottle count is **yield**, never over/under-receipt — the two must not be conflated in code or UI.

**Status is always derived, never blind-set.** Today status is stamped by a blind `PurchaseOrderLine.update({status: RECEIVED})` (`repo:224`, `:260`). That must become a **recompute from `Σ received_qty` over the line's surviving provenance rows**, run on every receipt *and* every future reversal. This makes multiple partial receipts and any later undo correct-by-construction — a second partial or a deletion re-derives the right status instead of corrupting a stamped one.

### 4. Quick bulk receive (Mode B — opt-in, receive-in-full only)

A "quick" toggle bulk-receives many selected PO lines for high-volume receipts where the per-vendor yield breakdown is not wanted. It is **receive-in-full only — no partials.** Precise contract:

- Each selected line gets a provenance row with `received_qty = ordered purchase_qty`, so the **delivery-completeness axis (§3) is satisfied** and the line closes to `RECEIVED`. Quick mode cannot leave a line `PARTIAL` — partials require Mode A.
- The **yield axis is the gap**: per-line `received_stock_qty` is left **null**. Instead the user enters **one lump counted stock qty per item**, which becomes that item's lot quantity directly.
- Cost: the lot's `unit_cost` is the **weighted average** of the contributing lines' PO prices (`Σ line cost / Σ line qty`) — no per-line stock split.
- The report shows these lines as "received in full, yield not recorded."

This is the one place the stock ledger is fed without the per-line story behind it — a conscious trade the user opts into, not a silent default.

**Invariant caveat:** the §2 identity *"item lot qty = Σ of the item's lines' `received_stock_qty`"* holds **only in Mode A**. In quick mode the lot qty is the entered lump and per-line `received_stock_qty` is unknown. Code must not assume the identity globally.

### 5. Provenance report is a follow-up

The report (group by `supplier_name` + item: purchase unit, purchase qty, stock qty received, over/under-receipt) is **not** in this change. This ADR only guarantees the data is captured correctly and durably from now on.

### 6. Reversal / undo is a non-goal (but enabled)

No reversal path exists **today**: `create_goods_receipt` auto-creates the lots in the same transaction, and `delete_goods_receipt` refuses once any lot exists (`repo:270`). ADR-026 does **not** build undo. It only makes undo *correct-by-construction when it is later built*, via the derived-status rule (§3): a reversal will delete the provenance row + lot, reverse the ledger mirror, and let status re-derive from the surviving rows. Partial receipts raise this follow-up's priority — more small receipts, more chances to fumble one — but it is out of scope here.

## Data model changes

Per [[never-amend-applied-migrations]] each is a **new** migration.

- **Drop `uq_gr_po_line`** — the `UNIQUE(purchase_order_line_id)` on `GoodsReceiptPurchaseOrderLine`. It caps a PO line at one receipt, which directly forbids partial receipts (§3). *This is a prerequisite, not an enhancement.*
- **`GoodsReceiptPurchaseOrderLine` becomes the per-receipt-event provenance row.** With the constraint gone, each row is naturally one `(GR, PO-line)` receipt event. It gains: `received_qty` (purchase unit), `received_stock_qty` (item stock unit), `purchase_unit_code` (snapshot), `supplier_name` (snapshot). No separate provenance table.
- **Cumulative `received_qty` is derived**, not stored — `Σ received_qty` over that PO line's provenance rows. `PoLineStatus` gains `PARTIAL`; status (§3) reads that sum. No stored counter to drift.
- `GoodsReceipt.stock_qty` / `stock_unit_code` → **nullable**. Existing rows keep their values (historical); new PO receipts stop populating them as the source of truth. The Marshmallow schema fields become `allow_none=True`.
- `GoodsReceiptItemLine` is unchanged structurally — its `stock_qty` is already per item in the item stock unit; §2 just fixes *how it is computed* (Σ of the item's provenance rows' `received_stock_qty`).

## Consequences

- Multi-line / multi-unit PO receipts store correct per-item stock for the first time.
- Manual and Extra paths are untouched (already per-line, already correct).
- Cost is unaffected: ADR-015 derives from `InventoryLot.unit_cost`/ledger per lot; §2 still stamps `unit_cost` per line from the PO line price. No cost table, no cost path change.
- The FE receive-from-PO step becomes a **per-line table** (item · vendor · purchased qty+unit · → counted stock qty · cost), replacing the single global qty+unit input, plus the "quick" toggle.
- `GoodsReceiptDetailModal` must show each lot in **its own** unit — today (`:121`) it labels every lot's qty with the single header unit (`gr.stock_unit`), which is already wrong for a mixed-item receipt and breaks outright once the header unit is nullable. The header line (`:81`) becomes a per-unit breakdown or is dropped.
- One surface to keep honest: the `purchase_unit_code` / `supplier_name` snapshots are frozen at receipt, never recomputed from a later-edited PO.

## Open questions

1. ~~Provenance row vs. extending the link table?~~ **Resolved** — drop `uq_gr_po_line`, extend `GoodsReceiptPurchaseOrderLine` into the per-receipt-event provenance row.
2. ~~Store vs. derive cumulative `received_qty`?~~ **Resolved — derive** by summing the PO line's provenance rows.
3. ~~Over-receipt policy — warn past a tolerance?~~ **Resolved — allow freely.** Over-receipt (`Σ received_qty > ordered`) is accepted and recorded with no tolerance gate; the line still closes `RECEIVED`. The vendor report surfaces it as a data point, not an error.
4. ~~Freeze the conversion `factor`?~~ **Resolved — no.** `received_qty` and `received_stock_qty` are independent observed facts, not a derived pair; the per-delivery yield is recoverable from the two and is a fact, not a factor.

## Related

- [[ADR-015 — Cost Is Derived From the Ledger; Only Purchase Cost Is Stored, Cache When Proven]] — why per-line `unit_cost` stays and no cost path is touched.
- [[ADR-019 — Lot and Serial Names Come From the One Number-Series Engine; Supplier Batches Are Kept, Not Renamed]] — `supplier_lot_no` is already kept per line; supplier *name* provenance is the same instinct, extended to the vendor-behaviour question.
