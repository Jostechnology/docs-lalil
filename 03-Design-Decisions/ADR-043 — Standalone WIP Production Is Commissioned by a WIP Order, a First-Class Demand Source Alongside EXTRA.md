# ADR-043 — Standalone WIP Production Is Commissioned by a WIP Order, a First-Class Demand Source Alongside EXTRA

#decision #module/production #status/proposed

## Status

Proposed (2026-10-04). Not built. Exercises — does not reopen — [[ADR-023 — The Demand Names Its Commissioning Document Polymorphically; Readers Dispatch on a Registry]] and [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]]. First planned use of the "a new kind is a new registry row plus its own table" promise ADR-023 made.

## Context

The floor needs to produce a WIP / semi-finished item **on its own** — not because a customer order's BoM explosion surfaced it, but because someone decided to build that item to stock. The system can already *make* any WIP item; what it lacks is a **top-level door to commission one**.

### Why there is no door today

A `ProductionRun` is a contribution to a `ProductionDemand` (ADR-005). A demand is born one of four ways (`production_demand_service.py` docstring):

```
order FG → (production_id, item_id, production_order_id)   source_type ORDER
extra FG → (production_id, item_id, extra_item_id)         source_type EXTRA
LAB      → (lab_order_id, item_id)                         source_type LAB_ORDER
WIP      → (production_id, item_id) ALL refs NULL           source_type NULL  ← MRP-minted child only
```

The WIP shape exists, but it is an **MRP-minted aggregate** — the shared lowest-level-code node an explosion lands on, always created *under* a top-level FG demand, never commissioned directly by a user. There is no first-class "I want N of this WIP item" document.

A second gate sits above the demand: the only constructor for a `Production` is `production_service.create_production_from_orders(order_ids)`, which **requires** `order_ids`. A Production cannot even come into existence without customer orders, so there is nowhere order-less to hang a WIP demand.

### The trap in the obvious fix

The tempting shortcut is to let the cockpit write a top-level `ProductionDemand` directly with `source_type = NULL` and `parent_demand_id = NULL`. That reintroduces precisely the silent-NULL failures ADR-023 was written to kill:

- `on_source_done` has a legitimate no-op for the NULL case (it is how an MRP aggregate child is meant to behave). A top-level NULL demand would therefore **finish its run and close nothing** — an orphan account no document ever hears about.
- `_find_demand` matches the all-NULL + `parent_demand_id IS NULL` shape — the aggregate LLC node. A hand-written standalone demand for the same `(production_id, item_id)` would **silently collide/merge** with an explosion node.
- Nothing carries identity for tracking, attribution, or reporting.

NULL means "no commissioning source" and must keep meaning only that. A standalone WIP build **has** a commissioning source — it just needs one that did not exist yet.

### Why not simply reuse EXTRA

EXTRA is behaviourally almost identical to what is wanted: `production_service.add_extra_item` creates a `ProductionExtraItem` on a Production, `sync_extra_demand` makes its demand, the run parks output on the floor, and the registry's EXTRA handlers project **unconditionally** (no `order_done` gate) and close at `WAITING_STORE` — then a human transfers it to store. Dropping a `create_standalone_production()` next to it and calling `add_extra_item` would work with nearly no new code.

It is rejected as the *model*, kept as the *mechanism*. An EXTRA means "an extra of an order batch" — a rider on real customer work. A build-to-stock WIP order is an extra of nothing; overloading EXTRA to mean both makes the word lie, and the day the two lifecycles diverge (a WIP order wants a due date, an approval, its own report, its own numbering) the only place to branch is `if standalone` inside EXTRA's handlers — the exact inline-branch-by-kind the Seam Law forbids. A distinct kind gets a distinct classifier. Behaviour that is genuinely identical is **shared**, not duplicated (below), so the distinction costs nothing until it earns its keep.

## Decision

**Standalone WIP production is commissioned by a first-class `WipOrder` document, registered as a fourth demand `source_type = WIP_ORDER` whose behaviour is the floor-store (EXTRA) shape, shared with EXTRA rather than copied. It lives in an order-less `Production` that a new constructor creates.**

### 1. A Production may exist without orders

Add `production_service.create_standalone_production()` — a `Production` with zero `ProductionOrder` rows. `create_production_from_orders` is untouched; the order-sourced path keeps its `order_ids` requirement. A standalone Production is a plain container that holds **many** WIP orders (and may hold EXTRA items too — same container semantics). One MRP plan spans everything in it.

> Grouping decision (2026-10-04): **1 Production : N WipOrders.** The cockpit creates one standalone Production, then registers WIP orders into it; MRP explodes them together. Not one-Production-per-order.

### 2. `WipOrder` — the thin commissioning document

A new table, shaped after `ProductionExtraItem` (the twin), carrying only what a build-to-stock order needs:

```
WipOrder
├── wip_order_id   PK
├── production_id  FK → t_production  (CASCADE)   the order-less container from §1
├── product_id     FK → m_item                     the WIP item to build
├── product_name   str                             display (item name snapshot)
├── quantity       int  (> 0)                       demand target
├── due_date       date, nullable                  optional
├── remark         text, nullable
└── status         str  default PENDING             PENDING → … → DONE
```

`production_service.create_wip_order(production_id, data)` mirrors `add_extra_item`: validate qty > 0, resolve the item, create the row, flush, then commission its demand.

### 3. The demand is commissioned with `source_type = WIP_ORDER`, carried by a typed FK

A `sync_wip_demand(wip_order)` (mirror of `sync_extra_demand`) creates/updates the demand with `wip_order_id = wip_order.wip_order_id`, target = quantity. This is a genuine commissioning source, so it is **not** the NULL shape — no collision with aggregate nodes, no orphaned close.

**The pair cannot be set directly — it must ride a typed FK column, like every other source.** The `before_insert`/`before_update` listener `_sync_demand_source_pair` (`con_sqlalchemy.py`) re-derives `(source_type, source_id)` from `demand_source_registry.derive_from_fk` on every flush and would clobber a hand-set `source_type='WIP_ORDER'` back to NULL. ADR-023 step 5 (drop the typed FKs) is deferred, so the FKs are still authoritative and the pair still mirrors them. WIP_ORDER therefore adds a `wip_order_id` FK on `ProductionDemand` (mirroring ADR-018's `lab_order_id`), and `derive_from_fk` gains a WIP_ORDER branch. `_find_demand`, `get_or_create_demand`, and `upsert_demand` gain a `wip_order_id` kwarg — the same threading EXTRA's `extra_item_id` already has.

### 4. One new registry row — behaviour shared with EXTRA, not duplicated

In `app/services/demand_source_registry.py`:

- New constant `WIP_ORDER = "WIP_ORDER"`, added to `SOURCE_TYPES`.
- New `_REGISTRY` row:
  - `ref_type` — `"WIP"` (the existing display vocabulary for floor-parked, non-order output; distinct `source_type`, same ledger ref).
  - `on_source_done` — projects **unconditionally** (EXTRA's gate semantics: no `order_done` gate) via a thin `_on_source_done_wip_order` that flips `WipOrder.status → DONE`, shaped like LAB's `project_lab_done`. It does NOT replicate EXTRA's `project_extra_done` apparatus (milestone + `extra_stage` advance + store-confirm) — see Consequences for why WIP output needs none of it. A WIP order carries a single demand, so unconditional-vs-done-gated collapse to the same thing.
  - `stage_config` — **none registered**, exactly like LAB_ORDER. No WIP stage-map reader exists, so asking the registry for one correctly RAISES (fail-closed). Nothing generic iterates `stage_config` over arbitrary source types (the LAB_ORDER precedent proves this), so no path crashes.
  - `lock_bucket` — `EXTRA`. A WIP order's lines are not customer-order lines; they contribute to the same non-order exercised set EXTRA does. (Revisit only if WIP ever needs its own bucket — then it is a one-line change to this row, not to `exercised_lines`.)
  - `is_openable` — the `WipOrder` row exists (coarsest live check, as ORDER/EXTRA). Sharpen if a WIP-gated stage is ever configured.

Adding WIP_ORDER touches **no reader** — every reader already dispatches through the registry. This is the ADR-023 promise being collected.

### 4b. MRP root sources must become polymorphic — they are NOT reused unchanged

The one place the "one registry row" promise does **not** hold. `mrp_service.build_llc_plan` gathers roots from exactly two hardcoded paths — `_gather_demand` (ORDER lines) and `_gather_extras` (EXTRA items) — the expansion seed tests `kind in ("order_fg", "extra_fg")`, and the netting pools key on a binary discriminator (`_committed_pools._add`: `extra_id is not None` → extra bucket, else order bucket, keyed by `extra_item_id`). A WIP order is a **third root source**, and today that means editing ~8 sites: both gatherers, the two root loops in `build_llc_plan`, the expansion seed, `_committed_pools`, the node committed/inflight lookups, `run_extra_id`, `plan_formula`'s wiring, and `create_run_from_requirement`.

This is exactly the non-polymorphic-demand-ref root cause the [[Extensibility Audit — 2026-07-26]] named. The Seam-Law-correct fix is to **key MRP roots and their netting pools on `(source_type, source_id)`** — a root spec list `{source_type, source_id, product_id, qty, nets_on_hand}` replacing the order/extra split, and `_committed_pools` keyed by the pair via `demand_source_registry` rather than the `extra_id`-or-`item_id` branch. An inline third `elif` for WIP is explicitly rejected: it adds the very branch the audit flagged and the Seam Law forbids.

Because this is a real refactor with its own blast radius (and only two callers — `plan_formula` for run-surfacing and run creation), it is sequenced as a **separate increment** from the additive spine (§1–§4, §5): the spine lands first (WIP orders can be created and their demand exists), MRP root-polymorphism lands second and is what lights up run-surfacing for WIP. It may warrant its own ADR if the root-spec generalization proves broad.

### 5. The cockpit flow

```
Production Cockpit
  → "New standalone production"            create_standalone_production()      → Production P
  → "Register WIP: item X, qty N, [due]"   create_wip_order(P, …)              → WipOrder + demand (WIP_ORDER)
      (repeatable: X, Y, Z into the same P)
  → run MRP over P                         (existing)                          → explodes each WIP item's BoM
  → open runs                              create_run (existing)               → runs against the demands
  → produce                                (existing)                          → output parks on floor
  → run done                               on_source_done(WIP_ORDER)           → WipOrder DONE, WAITING_STORE
  → manual transfer to store               (existing)
```

Steps 3–6 are entirely existing machinery.

## Consequences

- **New (spine increment):** `create_standalone_production`, `WipOrder` table, `create_wip_order`, `sync_wip_demand`, the `wip_order_id` FK on `ProductionDemand` + its threading through `_find_demand`/`get_or_create_demand`/`upsert_demand`, one registry constant + row (+ `derive_from_fk` branch), a cockpit page + endpoints, Marshmallow schema.
- **New (MRP increment, §4b):** MRP root sources re-keyed on `(source_type, source_id)` so a WIP root explodes and nets like any other — NOT reused unchanged.
- **Reused unchanged:** the run spine, `create_run` and its `is_openable` gate, posting, floor parking, store transfer, projection/status/lock readers.
- **A WipOrder with produced output cannot be freely deleted** — mirror `delete_extra_item`'s ledger guard (block if `produced > 0`; cancel its runs via run→demand).
- **The migration adds a table AND a column.** `t_wip_order` (new) plus `t_production_demand.wip_order_id` (the typed FK §3 requires while ADR-023 step 5 is deferred). Standalone Productions need no schema change — the order-lessness is the *absence* of `ProductionOrder` rows.
- **WIP_ORDER's close is EXTRA's gate SEMANTICS, not EXTRA's store apparatus.** `on_source_done` projects unconditionally (no `order_done` gate) and flips `WipOrder.status → DONE` — a thin document-lifecycle flip like LAB's `project_lab_done`. It deliberately does NOT replicate EXTRA's `extra_stage` vocabulary, store-confirm scan, or ExtraGR: WIP output lands in the ledger at produce time and moves onward by ordinary stock transfer, so the store-confirm apparatus would be cargo-culted weight. If WIP ever grows a genuine store-confirm need, that is a later increment, not this one.
- **Reporting/filtering gains a clean axis:** WIP_ORDER demands are queryable as their own kind, not entangled with order riders.

## Alternatives considered

1. **Bare top-level NULL demand from the cockpit.** Rejected — resurrects the three silent-NULL failures (orphan close, aggregate collision, no identity) ADR-023 exists to prevent. See Context.
2. **Reuse EXTRA directly (`create_standalone_production` + `add_extra_item`).** Rejected as the model (kept as the mechanism) — overloads "extra of an order" to also mean "build-to-stock of nothing", and forces an inline `if standalone` the moment the lifecycles diverge. See Context.
3. **One Production per WIP order.** Rejected — more rows, no shared MRP plan, contradicts the cockpit "container first, register into it" framing. See §1 grouping decision.
4. **Full ORDER-shaped fulfilment (pack → transport → deliver).** Rejected — standalone WIP is internal stock, not a customer shipment; the `order_done`/packing/transport chain is wrong for it.

## Open questions

- **Numbering.** Does a WipOrder get a human-facing number via the ADR-019 number-series engine (a `WIP`-prefixed token), or is `wip_order_id` enough for v1? Leaning: a series token, for floor paperwork parity with orders/lab orders.
- **Permissions.** Which module/action gates `create_wip_order` and the cockpit page? Likely a Production-module create action; confirm against the permission tree before wiring.
