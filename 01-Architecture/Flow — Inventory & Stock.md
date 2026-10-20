# Flow — Inventory & Stock

#architecture #module/stock #status/active

> The ledger that is the single truth, the locations stock lives in, and the flows that move it in,
> around, and out: goods receipt, picking/reservation, transfer/adjust/scrap, and derived cost. See
> [[Essential Flows]] for the glossary.

## 1. The ledger — the single truth

Stock is a ledger of **`StockMovement`** legs (IN/OUT), each with `qty`, `lot_id`/`serial_id`, a
`(ref_type, ref_id)` pointer, and a `reason` (PRODUCE / CONSUME / ISSUE / TRANSFER / ADJUST / SCRAP).
The ledger carries **quantity only, never value**. [ADR-001]

- **`StockLot`** — a lot; carries `unit_cost` (the one stored cost fact, for purchased lots) and
  `supplier_lot_no` (nullable). **`StockSerial`** — an individually-tracked serial unit.
- **`StockBalance`** — balance keyed `(lot, location)`; carries **no** demand/owner attribution.
- **On-hand is derived** by summing legs, scoped by location. Nothing stores a running balance that
  the ledger doesn't back. [ADR-015, ADR-025]

## 2. Locations are a role + capability registry (ADR-028)

Behaviour is **one role classifier** (`location_role`) + a **capability registry**. `location_code`
(`WH-MAIN`, `GATE-1`) is pure identity, never a behaviour key. A location has exactly one role.

| Role | Is | `counts_for_planning` / `is_fulfilment_source` / `is_dispatch_dock` |
|---|---|---|
| **WAREHOUSE** | the physical store (`WH-MAIN`) | yes / yes / no |
| **FLOOR** | WIP on a production floor (`FLOOR-<stage>`) | yes / yes / no |
| **EMPLOYEE** | a worker's custody (`EMP-<id>`, carries `employee_id`) | no / no / no |
| **DISPATCH_DOCK** | a staging gate a packed order waits at (many: `GATE-1`…) | no / no / yes |
| **RESERVATION** | stock reserved to a demand (`COMMITTED`) | no / no / no |

Reads go through one accessor `effective_cap(loc, key)` = per-instance `capability_override` JSON
else the role default; an unregistered role **raises**. Overrides are rare and explicit (a cold room
= WAREHOUSE but `counts_for_planning = false`). This collapsed four older mechanisms (code lookups,
type inference, `is_*` booleans, type tuples) into one registry. [ADR-028]

## 3. Location access — one intent resolver (ADR-031)

All location access goes through **`location_resolver.resolve(intent, **ctx)`** — callers name an
*intent*, not a code. Each intent declares `{role, kind, zero/many policy}`; the resolver settles
deterministic policies itself and only `NONE(ERROR)` (raises) or the single dock `MANY` reaches a
caller. The catalog:

- **Singletons** (exactly one; zero = error): `WAREHOUSE_MAIN` → WH-MAIN (also the universal
  fallback terminus), `RESERVATION_BUCKET` → COMMITTED, `STAGING_POOL` → TRANSPORT.
- **Keyed** (1:1 shadow, zero = auto-derive/mint): `EMPLOYEE_HOLDING(employee_id)` → EMP-<id>,
  `STAGE_FLOOR(stage)` → FLOOR-<code>.
- **Policy** (dispatch then fall back to WH-MAIN): `WORK_INPUT(stage, employee)` → floor / employee /
  WH; `PRODUCE_OUTPUT(run)` → parked-off-WH / working / floor, else WH.
- **Dock** (0..N): `DELIVERY_DOCK(order)` → the sheet's bound dock, else STAGING;
  `ROUTE_DOCK_CHOICE()` → choose at sheet-build.

**Explicit provisioning:** the three singletons are provisioned (`provision_singletons()`), never
silently created — absence raises. Keyed shadows still auto-derive (creating the employee/stage is
the explicit act). [ADR-031]

## 4. Goods receipt — PO → GR → stock in

A GR brings purchased goods into stock, creating `StockLot`s. Cost at receipt: GR allocates the PO
cost → `StockLot.unit_cost = allocated_cost / qty` — the **one stored cost fact**. Provenance kept:
`supplier_lot_no` on the GR line and the lot (the vendor's batch, searchable); the internal `lot_no`
stays system-generated so supplier collisions can't break `(item, lot_no)` uniqueness. [ADR-015,
ADR-019]

> **Current state / proposal.** Two GR front doors exist today: **manual/no-PO** (per-line qty/cost/
> unit → one lot per line, correct) and **PO-created** (header qty/unit + ratio re-split, **buggy**
> for multi-line/multi-unit POs). **ADR-026 is proposed, not built**: it would record stock strictly
> in the item's own `stock_unit_code` (purchase unit as provenance only) and capture per-PO-line
> provenance with two independent axes — *delivery completeness* (purchase unit, adds a PARTIAL PO-line
> status) vs *yield* (counted stock unit). Treat the per-line model as a proposal.

## 5. Picking & reservation (ADR-004/005, ADR-025)

`PickingRequest` is the **one spine** for pulling stock for a purpose `(ref_type, ref_id)`, posting
ISSUE/TRANSFER/CONSUME legs; `_resolve_destination` dispatches per `ref_type` through a fail-closed
registry. A demand is satisfied by producing (a run) **or** picking existing stock (a pick) — uniform
contributions (ADR-005 supersedes ADR-004's standalone path).

- **Coverage is a promise reserved by a pick, not mere netting.** When MRP finds a demand
  stock-covered, it raises a self-approving `PRODUCTION_DEMAND` pick that **transfers the stock into
  COMMITTED** (RESERVATION role, not plannable), so the pool stops offering it. `held(demand)` is
  derived from the ledger over that demand's COMMITTED movements. COMMITTED is the **one** reservation
  mechanism. [ADR-025]
- **Release** happens automatically at **PACKED** (not delivery — ADR-021 moved the exit there), on a
  distinct `('PICK_RELEASE', picking_request_id)` key so a release doesn't read as more-fulfilled. It
  reverses on cancel-order / drop-line / re-plan. A pick is a reservation, **not** an "exercised"
  freeze — dropping a line cancels its picks and returns the stock.
- **All-or-nothing order-FG netting** (2026-09-05): an order FG nets on-hand all-or-nothing — full
  coverage reserves + ships from stock; partial coverage reserves nothing (produces the full order).
  Partial satisfy-from-stock is an explicit `PRODUCTION_DEMAND` pick in the cockpit drawer. WIP/raw
  keep partial netting.

Related picking riders: **spawn withdrawal** (ADR-034 — resolve the scanned serial → guard →
delegate to the pick spine with the serial's real lab source → record custody; self-approving, the
exact serial moves) and **misc/packaging consumption** (ADR-044, below). [ADR-034]

## 6. Transfer vs adjustment vs scrap (ADR-017)

- **Transfer is cost-neutral by invariant.** It moves an **existing lot** between locations
  (preserving `lot_id`), writing TRANSFER OUT + IN legs **excluded from every cost derivation**. No
  transfer may re-receive (create a new lot) at the destination — that would break genealogy. Cost
  follows the lot for free.
- **Adjustments never store cost** — gain/loss are **derived** lines valued at lot cost
  (`Σ ADJUST qty × lot_unit_cost`). Found stock is an explicit gain line, not retroactive production.
- **Scrap** is a SCRAP leg → a derived loss (`Σ SCRAP qty × lot.unit_cost`), not absorbed into
  produced-lot cost.
- Missing cost must be explicit (manual GR needs a cost or an `is_free` flag), visible (a
  missing-cost report), and correctable (a receipt-cost fix self-heals downstream derived cost on
  next read). *(ADR-017 is built but marked unverified.)* [ADR-017]

## 7. Cost is derived from the ledger (ADR-015)

The **only stored cost is a purchased lot's `unit_cost` at GR**. Everything else is **computed on
read** over the quantity ledger (cache only when profiling proves it); there are **no cost tables**.

```
material      = Σ CONSUME.qty × drawn_lot.unit_cost        (FIFO for bulk/lot, specific for serial)
conversion    = labor + machine + overhead from run-lot attrs, rates effective-dated as-of prod date
produced cost = (material_in + conversion) / good_output_qty     (recurse genealogy to purchased lots)
run.cost      = material(ref=run) + conversion(run)
order.cost    = Σ (contribution_qty × contribution_lot.unit_cost) over the demand's runs + picks
```

See [[Model — Cost]] for the full model. *(ADR-015 / Model — Cost are the proposed design reference;
the derive-on-read cost system is built. ADR-033 — snapshotting unit conversions on each document so a
drifted catalog ratio can't retro-corrupt historical cost — is proposed, not built.)*

## 8. Misc / packaging consumption (ADR-044 — built)

Packaging/misc (tape, boxes, labels) are **never a BoM line**. Consumption rides a consumable
`PickingRequest` with `ref_type = MISC_CONSUMPTION` — **OUT-only** (CONSUME, no destination IN leg).
A period **consumables pool** = Σ cost of executed MISC_CONSUMPTION OUT legs (ledger-derived). The
pool is allocated to orders **packed in the period** (milestone `packed_at`), driven by **units
shipped**, surfaced as a distinct `packaging` term on `order_cost` (100%-absorption invariant). It
does **not** reuse run-overhead (which is production-scoped and would miss stock-dispatched orders).
[ADR-044]

## 9. Naming (ADR-019 — built)

Lot and serial names are rendered by the **one number-series engine** (`GenNumberConfig` /
`DocGenNumber`), the same registry as document numbers, extended with mint-context tokens
(`NNNN`, `ITEM`, `RUN`, `LOT`). Two seeded series reproduce legacy names byte-identical
(`PRODUCTION_LOT`, `PRODUCTION_SERIAL`); unconfigured series fall back to the hardcoded f-strings
(zero-migration). [ADR-019]

## Decisions

[[ADR-028 — Location Behaviour Is a Role Classifier Backed by a Capability Registry; Code Is Identity, Not Behaviour]] ·
[[ADR-031 — Location Access Goes Through One Resolver Keyed by Intent; Locations Are Explicitly Provisioned, Never Silently Created]] ·
[[ADR-025 — Stock Coverage Is a Promise; It Must Be Reserved by a Pick, Not Merely Netted]] ·
[[ADR-017 — Transfer Is Cost-Neutral; Adjustments Are Derived Gain-Loss Lines Valued at Lot Cost]] ·
[[ADR-015 — Cost Is Derived From the Ledger; Only Purchase Cost Is Stored, Cache When Proven]] ·
[[ADR-019 — Lot and Serial Names Come From the One Number-Series Engine; Supplier Batches Are Kept, Not Renamed]] ·
[[ADR-044 — Misc and Packaging Consumption Rides a Consumable Picking Request; Phase 1 Records It, Phase 2 Allocates Its Cost to Packed Orders]] ·
ADR-004 · ADR-006 · ADR-026 (proposed) · ADR-033 (proposed) · ADR-034
