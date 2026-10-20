# ADR-044 — Misc and Packaging Consumption Rides a Consumable Picking Request; Phase 1 Records It, Phase 2 Allocates Its Cost to Packed Orders

#decision #module/production #module/cost #status/proposed

## Status

Proposed (2026-10-04). **Phased** — Phase 1 (recording) and Phase 2 (cost allocation) are independently shippable; Phase 1 stands alone and Phase 2 depends on it.

**BUILD STATUS (2026-10-05): Phase 1 BUILT on `dev` (888 green, no migration).** `MISC_CONSUMPTION` ref_type on the picking spine; `picking_request_service._resolve_destination` refactored if/elif → registry (`_REF_TYPE_REGISTRY`), the consumption entry declaring "no destination"; `_execute` depletes OUT-only (reason CONSUME) via `stock_service.consume`/`consume_serial`; the generic `POST /api/picking-requests` carries it (no new endpoint). FE: a "วัสดุที่ใช้" modal on the MyWork home page. Approval stays the picking default (REQUIRE_APPROVAL) — self-approve is a Phase-2 fork (one line in `picking_request_policy.SELF_APPROVING_REF_TYPES`). **Phase 2 (cost allocation) BUILT (2026-10-05, 893 green, no migration).** Forks locked: driver = UNITS SHIPPED, milestone = PACKED (`packed_at`). `packaging_cost_service` computes `pool(month)` (Σ MISC_CONSUMPTION consume-OUT cost) and `order_packaging_cost` = pool × units(order)/Σunits(month); `order_cost` / `order_cost_summary_view` / `production_cost_view` carry a `packaging` term, additive to total. 100%-absorption invariant tested. STILL DEFERRED forks: the direct-attribution escape hatch (pool is currently ALL misc OUTs) and the consumable-item marker (picker lists all items); period = calendar month, derived-on-read (no close hook). Exercises — does not reopen — [[ADR-004 — Demand May Be Satisfied From Stock Via Picking, Not Only Production]] / [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]] (the picking spine), [[ADR-015 — Cost Is Derived From the Ledger; Only Purchase Cost Is Stored, Cache When Proven]] (the costing spine), and [[ADR-023 — The Demand Names Its Commissioning Document Polymorphically; Readers Dispatch on a Registry]] (the registry seam).

An earlier draft folded cost into ADR-015's run-conversion overhead pool. A scrutiny pass refuted that: overhead is a **ProductionRun** term absorbed by production labor-hours (`cost_conversion`), and an order's cost is Σ its ADR-005 contributions × lot cost (`cost_service.order_cost`) — there is no order-level overhead term, packing is not a run, and a stock-dispatched order (ADR-004, no produce run) would carry **zero** packaging cost. Packaging is consumed at **packing**, so its cost must attach where packing happens — the **order** — not where production happens. Phase 2 below is rebuilt around that.

## Context

Production consumes items that are **not part of any recipe**: tape, boxes, labels, wrap, glue — packaging and sundry consumables. Two forces meet:

1. **They are real inventory with real cost** — received (GR), held, depleted. The money must land in cost of goods or COGS is understated. **This cost is required, not optional.**
2. **They do not belong in a BoM.** A BoM is the *deterministic recipe* MRP explodes to plan runs (ADR-003). Packaging quantity is ad-hoc, varies per batch, and nobody plans it. In the BoM it becomes phantom MRP nodes ("ต้องผลิต 3 เทป"), run-surfacing noise, and an override column per consumable. The BoM must stay the recipe.

So there is a class of stock that is **issued and costed but never planned**, with no home today: either forced into a BoM (wrong) or never recorded (stock drifts, cost leaks).

### What already exists and must be reused

- **The picking spine.** `PickingRequest` is the one way stock is pulled for a purpose (ADR-004/005), generic over `(ref_type, ref_id)`; `picking_request_service._resolve_destination` dispatches per ref_type and fails closed on an unknown one. [[ADR-034 — Spawn Withdrawal Rides the Picking-Request Spine]] is the precedent: a new withdrawal became a ref_type here, not a parallel ledger path.
- **A consumption movement reason.** `StockMovementReason.CONSUME` exists; the ledger already models an OUT that is depletion, not transfer.
- **Ledger-derived costing.** ADR-015: unit cost rides the lot (FIFO/moving-average), derived on read; only purchase cost is stored. A consumable's purchase cost is already captured at GR.
- **Order cost as contribution rollup.** `cost_service.order_cost` (`:462`) already assembles an order's cost from its demand contributions and returns a `{material, labor, machine, overhead}` breakdown — the natural seam to add a packaging term in Phase 2.

### Two separable concerns

Recording the consumption (deplete stock, book the spend) and allocating that spend to orders are **different features with different risk**. Recording is concrete and high-value ("just do PR → OUT"). Allocation is a finance policy with a real correctness trap (see Status). They ship as two phases so the first is not held hostage to the second.

## Decision

**Misc and packaging are never a BoM line. Phase 1 records their consumption as a consumable PickingRequest and books the spend to a consumables expense pool. Phase 2 allocates that pool to the orders actually packed in the period, by a shipping-volume driver, as a new order-level cost term — so 100% of the spend lands in COGS with no leakage.**

Packaging and misc are the **same mechanism** throughout — "packaging" is just the commonest consumable. One ref_type, one pool.

---

### Phase 1 — Record the consumption (standalone)

**1.1 Consumption is a PickingRequest with ref_type `MISC_CONSUMPTION`.** A new ref_type on the existing spine (ADR-034's pattern). **OUT-only**: stock leaves inventory (reason `CONSUME`) with no destination IN leg — depletion, not transfer, the shape a serial ISSUE already has. One PR may carry several consumable lines. The requester is the employee who consumed them (audit + the floor surface it came from).

**1.2 The destination resolver becomes a registry (ADR-023 applied here).** `_resolve_destination` is an if/elif chain whose own comment invokes the Seam Law; adding a fifth kind is the moment to make good on it. Convert it to a registry keyed by ref_type; `MISC_CONSUMPTION` registers as **no destination** (OUT-only) — a declared, first-class answer, not a fall-through. Unregistered ref_types keep raising.

**1.3 Consumption is depletion from where the stock lives — not via employee personal stock.** The consumable OUT draws from the holding/floor location directly. The MYWORK/EMPLOYEE_HOLDING "personal stock" shape (which moves stock *to* an employee) is the wrong direction for consumption and is **not** used here — only its *surface* (a simple page that raises a PR) is reused.

**1.4 Where it is recorded — reuse surfaces, add no silos.**
- **Workers and Packers** raise `MISC_CONSUMPTION` from a small "วัสดุที่ใช้" widget on their **existing** produce/pack surface.
- **Other employees** use the existing MYWORK-style surface (list items, raise a PR), extended to raise a consumable PR.

**1.5 The spend is captured as a derived consumables pool.** The consumable OUT carries a cost (ADR-015, derived from the lot). The period's **consumables pool** = Σ cost of the OUT legs of executed `MISC_CONSUMPTION` picking requests in the period. This is **ledger-derived, nothing stored** — computed by joining `StockMovement` (`ref_type='PICKING_REQUEST'`, direction OUT) → its `PickingRequest` → `ref_type='MISC_CONSUMPTION'`. (Movements are tagged `PICKING_REQUEST`, never `MISC_CONSUMPTION` — the tag lives on the PR, so the sum is a join, not a movement filter.)

Phase 1 alone already makes stock honest and the spend visible as a pool. It does not yet touch any order's cost.

---

### Phase 2 — Allocate the pool to packed orders (order-level, shipping-driven)

**Required because the cost must reach COGS.** Built *not* on ADR-015's run-overhead (which is production-scoped and would miss packed/stock-dispatch orders — see Status), but as a new order-level term.

**2.1 Driver = shipping volume in the period.** The pool is allocated across the orders that reached the packed/shipped state in the period (the packing driver, since packaging is a packing cost), weighted by **units shipped** (so a larger order bears more; per-order-flat is the alternative). An order with no production run this period — including a fully stock-dispatched one (ADR-004) — still gets its share, because the driver is *shipping*, not *production*.

**2.2 Allocation = a new `packaging` term on `order_cost`.** For an order o in period p:
`packaging(o) = pool(p) × units_shipped(o, p) / Σ units_shipped(*, p)`.
Surface it as a distinct `packaging` (or `consumables`) category in the `cost_service.order_cost` breakdown (today `material/labor/machine/overhead`) — not folded into `overhead`, so the number is legible. It is **derived on read** like every other ADR-015 cost, nothing stored until proven.

**2.3 The 100%-absorption invariant.** Σ `packaging(o)` over all orders in the period == `pool(p)` (minus any directly-attributed OUTs, 2.4). No consumable spend leaks out of COGS and none is double-counted — this is the property that makes "we need the cost 100%" true, and it is the one Phase 2 must be tested against.

**2.4 Direct attribution is an opt-in exception, excluded from the pool.** A `MISC_CONSUMPTION` PR MAY carry a `production_order_id` (a premium/custom package costed to one order). Such an OUT is attributed to that order directly and **excluded from `pool(p)`** — so it is counted once, never both directly and via the driver. The pool is strictly the *un-attributed* consumable OUTs.

**2.5 The period is the finance close period (month by default), and allocation is provisional until close.** The driver denominator (Σ units shipped in the period) is only final at period end, so an order's `packaging` term is provisional intra-period and final at close. Overhead-style cost caching (ADR-015 "cache when proven") must therefore treat the packaging term as *not proven* until the period closes — don't freeze it mid-period.

## Consequences

**Phase 1**
- **New:** `MISC_CONSUMPTION` ref_type + its registry entry (resolver refactored if/elif → registry); a consumable-PR raise path from the floor surfaces; the derived consumables-pool sum.
- **Reused unchanged:** the PickingRequest create/approve/execute spine, the ledger OUT + CONSUME reason, GR purchase-cost capture.
- **BoM stays the recipe** — consumables never enter MRP/run-surfacing/the planner.
- **Stock stops drifting** — consumables are received and depleted like any item.

**Phase 2**
- **New:** a `packaging`/`consumables` category in `order_cost`'s breakdown; the pool-÷-shipping-driver allocation; a `units_shipped(order, period)` reader; exclusion of direct-ref'd OUTs from the pool.
- **Cost is period-pooled, not per-strip-exact** — two orders packed the same month share the pool by shipping volume. That is the accepted model for a cost nobody will attribute per strip of tape; 2.3 guarantees the *total* is right even though the per-order split is averaged.
- **Allocation attaches to shipping, not production** — deliberately, so stock-dispatch orders are covered. It does **not** reuse `cost_conversion._overhead`; that pool stays production-only.
- **Order cost is final at period close**, provisional before — a reporting nuance finance must accept.

## Alternatives considered

1. **Put packaging in the BoM.** Rejected — pollutes the deterministic recipe and MRP with unplanned quantities. The whole ADR exists to avoid this.
2. **Feed misc cost into ADR-015's run-conversion overhead pool** (the earlier draft). Rejected — overhead is run-scoped and absorbed by production labor-hours, so it lands on items *produced* this period, never reaches *packed*/stock-dispatch orders, and misattributes the rest (`cost_service.order_cost` has no order-level overhead term; packing is not a run). Refuted by tracing the cost path; replaced by the order-level shipping-driven term in Phase 2.
3. **Direct per-order attribution as the default.** Rejected as default — reimposes the per-order floor burden that keeping packaging out of the BoM was meant to kill; packers won't reliably attribute tape per order. Kept as the opt-in exception (2.4) for genuine cases.
4. **A parallel OUT path outside the PickingRequest spine.** Rejected — ADR-034 set the precedent that a new withdrawal is a ref_type on the one spine, not a bespoke ledger write; a parallel path re-forks approval, custody and costing.
5. **Ship recording and allocation as one change.** Rejected — they are separable, with very different risk; phasing lets the concrete, high-value recording land without waiting on the finance-policy allocation.

## Open questions

- **Driver weight (2.1): units shipped vs per-order-flat vs order value.** Units shipped is the default; confirm with finance. A mix (e.g. by package count if captured) is possible later without changing the spine.
- **Shipped-state definition (2.1).** Which fulfilment milestone counts as "shipped in the period" — PACKED, WAITING_DELIVERY, or DELIVERED (ADR-030/032)? This is the driver's event; pick one and read it off `OrderFulfilment.stage` transitions.
- **Consumable marker.** How is a consumable item distinguished for the floor picker and the pool sum — a new `ItemCategory` (CONSUMABLE/PACKAGING), a boolean flag, or a dedicated location?
- **Approval.** Does a consumable PR self-approve (like SPAWN_WITHDRAWAL) or need a supervisor step? Self-approving matches "the packer just records what they used"; confirm.
- **Permissions.** RESOLVED (2026-10-06): a dedicated `CONSUMABLE` permission module gates the consumption, via a dedicated endpoint `POST /api/misc-consumption` (CONSUMABLE.create) and a standalone `/consumables` page — so non-production staff can be granted it without MyWork (which would make them assignable). The shared picking route fails closed on a consumption. Viewing the packaging cost term rides the existing cost views' gating.
- **Period close hook (2.5).** Is there an existing month-close event to freeze the packaging term against, or does it stay derived-on-read indefinitely (recomputing historical periods each time)?
