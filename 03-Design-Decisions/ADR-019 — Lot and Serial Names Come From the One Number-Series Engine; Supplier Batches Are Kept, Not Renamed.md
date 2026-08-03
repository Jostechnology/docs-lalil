# ADR-019 — Lot and Serial Names Come From the One Number-Series Engine; Supplier Batches Are Kept, Not Renamed

#decision #module/stock #module/production #status/unverified

## Status

Accepted — phases 1–2 BUILT (2026-07-08, uncommitted on dev, suite 217 green): `generate_number` context tokens (token names masked before numeric passes — `RUN` contains an N, `PREFIX` an X), `stock_naming_service` with legacy fallback, mint sites wired (add_lot / complete_lot / generic complete), `PRODUCTION_LOT`+`PRODUCTION_SERIAL` seeded byte-identical to legacy, `supplier_lot_no` on GR line + StockLot (migration `d6f8b0c2e4a6`), GR-modal vendor-batch field (manual rows). Pending: PO-path supplier-lot FE input; phase 3–4 items per §4.

## Context

Lot and serial names are currently hardcoded f-strings at each mint site: a GR's internal lot = the GR document number, a production lot = `{run_no}-L{seq:02}`, a serial = `{lot_no}-{i:04}`, the quick-receive fallback = `{source_type}-{source_id}-{item_id}`. Two observations:

1. **The accidental structure is good.** Names embed the source chain (serial → lot → run; GR lot → GR doc) — exactly what traceability wants. The gap is *control* (a farm may want date-coded cultivation lots, e.g. `CULT-680708-01`), not structure.
2. **Documents already have a proper number-series registry** — `DocumentCodeList` + `GenNumberConfig` (`PREFIX/YYYY/MM/DD/XXXX`, Buddhist-year toggle, running counter, admin UI at หมายเลขเอกสาร). Industry systems (SAP B1 series, Dynamics number sequences, Odoo ir.sequence) put batch/serial numbering in the *same* central registry as documents.
3. **Inbound lots are someone else's identity.** The industry rule: you never rename a supplier's batch — their batch code is the recall key upstream. Today the GR stamps only the GR number; the vendor's batch number is lost at the door.

## Decision

**Lot and serial names are rendered by the existing number-series engine (`GenNumberConfig`), extended with mint-context tokens. Unconfigured series fall back to today's hardcoded formats (zero-migration rollout). Supplier batch numbers are captured at GR as an attribute of the internal lot — internal lot identity stays system-generated, so supplier collisions can't break `(item, lot_no)` uniqueness.**

### 1. Supplier batch capture (inbound)

`GoodsReceiptItemLine.supplier_lot_no` + `StockLot.supplier_lot_no` (nullable). The GR form captures the vendor's batch per line; the ledger mirror carries it onto the internal `StockLot`. The internal `lot_no` (= GR number today, already a configurable document series) remains the primary key of identity; the supplier batch is searchable/traceable metadata. Recall question "which stock came from vendor batch X" becomes one query.

### 2. Context tokens in the one engine

`generate_number` gains mint-context substitutions alongside the date/counter tokens:

| Token | Meaning | Source |
|---|---|---|
| `YYYY / YY / MM / DD / PREFIX / XXXX` | as today (dates, prefix, GLOBAL running counter) | existing |
| `NNNN` (any N-run) | PER-BATCH sequence, zero-padded to the token length (lot seq in run, serial index in lot) | new |
| `ITEM` | output item_code | new |
| `RUN` | run_no | new |
| `LOT` | parent/grouping lot_no | new |

Numeric tokens are substituted BEFORE context strings so an item code containing `X`/`N` letters can't be clobbered. A multi-serial render whose format has neither `X` nor `N` run is rejected (it would mint duplicates).

### 3. New series, seeded to reproduce today's names exactly

Two catalog entries: `PRODUCTION_LOT` (format `RUN-LNN`) and `PRODUCTION_SERIAL` (format `LOT-NNNN`) — rendering IDENTICAL strings to the current f-strings, so seeding changes nothing until an admin edits the template in the existing หมายเลขเอกสาร UI. When a series is missing entirely, mint sites fall back to the legacy f-string. GR internal lot naming needs no new series — it already IS the `GOODS_RECEIPT` series.

### 4. Explicitly deferred

- **Per-item template overrides** — until a real case (one global template per series first; SAP/Odoo start here too).
- **Counter reset scopes** (yearly/daily) — daily date-coded lots are already expressible via `YYMMDD` + per-batch `NN`; a true resetting counter is phase 3 if the global `XXXX` bothers anyone.
- **GS1-128 alignment** — only when labels leave the building (customer/regulator scanning). Formats avoid characters that would break GS1 later.

## Consequences

- **Good:** one numbering engine for documents, lots, and serials; one admin UI; no second config system.
- **Good:** zero-migration rollout — unconfigured = today's names, seeded configs = today's names; only an explicit admin edit changes anything.
- **Good:** vendor recall traceability at the cost of two nullable columns.
- **Tradeoff:** templates are admin-authored free text; a bad template (e.g. no counter token on serials) is guarded at render, not at save (save-time validation deferred with per-item overrides).
- **Caution:** printed labels are contracts — once bottles carry a format, changing the template orphans physical stickers. That is exactly why this is config, decided deliberately, not code.

## Related

- [[ADR-001 — Production Run Is the Production Ledger]] — serial → lot → run chain the names mirror
- [[ADR-014 — Spawn Cultivation Is a LAB Run; Serial WIP Output Is Lot-Finalized]] — the serial mint site
- [[ADR-016 — System Settings Are a Single-Tenant Key-Value Catalog; Values Are Effective-Dated]] — why this does NOT go in the settings catalog: number series need counters + a dedicated admin surface, which `GenNumberConfig` already is
