# ADR-032 — The Fulfilment Document Is an Order-Owned Sheet Minted at Confirm; Its QR Is the Produce→Pack→Transport Spine

#adr #module/production #module/transport #status/accepted

> **DUG.** The problem is reproduced and the direction is committed. This ADR resolves all six open
> questions into a built spec. It **extends** [[ADR-011 — The Scan Is a QR Handle]],
> [[ADR-029 — Fulfilment Is a Staging→Dock→Ship Seam]], [[ADR-030 — Fulfilment Is Order-Owned]] and
> supersedes nothing. Reference registry for the OQ4 seam: `app/services/demand_source_registry.py`.

## The problem (reproduced)

A demand can be fulfilled **entirely from stock** (a PickingRequest reservation into `COMMITTED`, no
production run).When it is, the order it belongs to **cannot reach transport at all**. Traced:

- The only door into transport is `transport_service.scan_order_into_sheet`
  (`app/services/transport_service.py:269`), which gates on the fulfilment machine advancing the order
  to `WAITING_DELIVERY` — reachable only from **`PACKED`** (`transport_service.py:299-308`).
- `PACKED` is reachable **only** through `production_service.start_packing` (`:758`) → `finish_packing`
  (`:810`), both of which take an `employee_id` — the **production floor's pack action**.

So transport-readiness is manufactured exclusively by a worker packing what they *produced*. A
stock-satisfied order has no run, no worker, no floor step → it is stranded at the derived
`WAITING_PACK` and transport can never see it.

**Root coupling:** one door (`start_packing`) fuses three separable things — the physical pack, the
fulfilment-state transition (`WAITING_PACK → PACKED`), and an assumption that goods originate on the
**stage floor**. None of that fits a stock order, whose finished goods already sit in the warehouse
(reserved in `COMMITTED`) and whose actor is dispatch/warehouse, not production.

**The wrinkle that kills the easy fix:** an order can be **mixed** — some demands produced (floor),
some picked (warehouse reservation). Its goods sit in two origins at once. So the split is not
per-order ("if stock-order, path B"); it is **per contribution**. A parallel "stock orders skip the
floor" path just forks the flow and *skips the document* — the wrong shape.

## The decision

**Don't fork the flow — make the document order-based so one path covers every order.**

Promote the ADR-011 order-QR (already order-level) into a **persistent Order Sheet, minted when the
plan is confirmed** (`confirm_plan`), and let that Sheet be the **single spine for produce → pack →
transport**. Because every order gets a Sheet at confirm — produced, stock-satisfied, or mixed —
transport scans the **same** QR regardless of how the goods were sourced. The document seam closes
*by construction*, not by a bypass.

**The Sheet is not a new table.** It is the existing `ProductionScan` row
(`app/con_sqlalchemy.py:1027`), which is already polymorphic — a scan carries a `run_id` (WIP), a
`production_order_id` (order), or an `extra_item_id` (extra). The order-kind row **is** the Order
Sheet. Today it is minted lazily at print time by `pdf_service._get_or_create_scan` (`pdf_service.py:148`);
this ADR moves the mint earlier (to confirm) and hardens the row into a persistent 1:1-per-order
handle. A rival `OrderSheet` table would orphan the transport link that already FKs the scan
(`TransportSheetOrder.scan_id`, `con_sqlalchemy.py:1979`) and duplicate the token/QR machinery — so
we **upgrade the scan, we do not add a document.**

The "where do the goods physically come from" question (floor vs `COMMITTED` reservation vs both)
becomes an **implementation detail *under* the Sheet** — a per-contribution staging step dispatched
by kind — not a second document path. The delivery side is already origin-agnostic
(`on_order_delivered` → `issue_order_fg_from_transport` → `fulfill_order` draws FIFO from all issuable
locations, `production_fg_service.py:361/455/496`; `release_for_order` unwinds the reservation,
`production_reservation_service.py:304`), so only the *entry* is hardwired.

## Why order-based, not run-based

The current printed WORK sheet is **run-keyed** (production work is executed per-run: ADR-009
assignment targets the run). Correct for *execution*, wrong as the *fulfilment* spine, because
fulfilment is an order concern (ADR-030) and a run does not map 1:1 to an order.

Two document levels, kept distinct:

| Document | Grain | Minted | Role |
|---|---|---|---|
| **Order Sheet** (`ProductionScan`, `scan_kind=ORDER`) | 1 : 1 order | at `confirm_plan` | identity + fulfilment/transport handle; its QR is scanned end to end |
| **Transport manifest** (`t_transport_sheet`) | 1 : N orders (a truck run) | at dispatch | *groups* Order Sheets; you scan the Order Sheet's QR *into* it |

"1 Order 1 Sheet" is the Order Sheet. The truck manifest sits on top. Do not merge them.

## The classifier — `scan_kind` (Seam Law)

Today a scan's kind is *implicit* in which FK is set; `_resolve_scan` branches on that. This ADR names
the kind as an explicit classifier column on `ProductionScan`:

```
scan_kind ∈ { ORDER, WIP_RUN, EXTRA }   -- fail-closed; an unrecognised kind raises
```

| `scan_kind` | Carrying FK | Minted at | Fulfilment chain |
|---|---|---|---|
| `ORDER` | `production_order_id` | `confirm_plan` / `add_orders_to_production` | order chain → transport |
| `WIP_RUN` | `run_id` | at print (unchanged) | none — execution handle only |
| `EXTRA` | `extra_item_id` | at extra creation (unchanged) | extra chain → warehouse |

The named column makes mint fail-closed and keeps `_resolve_scan` from inferring intent from NULL
patterns. Adding a fourth handle kind later = one enum value + one mint site, not an edit to the
resolver's branch tree.

## Resolving the open questions

**OQ1 — Shared WIP runs are not 1-order.** Kept separate by the classifier. The Order Sheet is the
**FG / fulfilment** handle (`scan_kind=ORDER`); aggregate WIP execution keeps its **run-scoped** handle
(`scan_kind=WIP_RUN`, minted at print by `_get_or_create_wip_run_scan`, `pdf_service.py:932`). The
Order Sheet's QR routes down to the order's FG runs; it is **never** forced onto an aggregate WIP run —
that mapping genuinely does not exist. This is exactly why one polymorphic scan table with a kind
classifier is the right shape: both handles live in it without collapsing.

**OQ2 — Extras are not orders.** A `ProductionExtraItem` (`con_sqlalchemy.py:908`) fulfils to the
warehouse (`STORING → STORED`, `extra_item_service.py:71-101`), never transport. `scan_kind=EXTRA`
keeps its own handle + destination; the `demand_source_registry` already routes EXTRA to its store
chain. **No Order Sheet is minted for an extra.**

**OQ3 — Mint point + late orders.** Mint is a single idempotent get-or-create keyed on
`production_order_id`, called from two sites:
- `confirm_plan` (`production_service.py:659`, after `generate_runs_for_production`, before commit) —
  mints an `ORDER` scan for **every** `ProductionOrder` on the plan. The ADR-008 sandbox ends here, so
  the commitment is real; this covers produced, stock, and mixed orders uniformly.
- `add_orders_to_production` (`production_service.py:694`, inside the existing `status != DRAFT`
  guard) — mints for orders staged **post-confirm**, mirroring the MRP top-up. DRAFT-time additions
  defer to `confirm_plan`.

Print time (`pdf_service._get_or_create_scan`) then **reuses** the pre-minted scan — get, never create.

**OQ4 — Per-contribution staging (the mechanism under the Sheet).** A formal registry keyed by
contribution kind turned out **unnecessary**, and building one would have been gold-plating. The
staging is *already* unified: the `PACKED` transition effect `production_fg_service.on_order_packed`
releases the order's reservations (`release_for_order`, the `PICK` half) **and** stages all its FG
into `TRANSPORT` (`stage_order_fg_to_transport`, the `PRODUCE` half) in one origin-agnostic move. So
staging does not vary by kind across N call sites — it is one effect behind one transition. The only
thing that varies is **which trigger fires that transition** (see OQ5). No registry; one guarded
function.

**OQ5 — What replaces the `PACKED`-gate / who fires PACKED.** `scan_order_into_sheet` already gates on
a *rank* test (`can_advance_fulfilment(of, WAITING_DELIVERY)`, not `== PACKED`; machine reasoning at
`progress_service.py:428`). A **produced or mixed** order reaches `PACKED` through its worker's
`finish_packing` — and that pack already releases the order's picked contributions too, so a mixed
order was never actually stranded. The **only** stranded case is a **pure-stock order** (zero runs,
fully covered by a reservation): no worker ever packs it. For that case the **transport scan itself**
is the trigger — scanning it onto a sheet carries it `NULL → PACKING → PACKED → WAITING_DELIVERY` in
one act, **without an `employee_id`** (`production_service.stage_stock_order_for_dispatch`, called
from `scan_order_into_sheet` before the gate). The fulfilment machine stays the single writer
(ADR-011 §3); no new gate column.

**OQ6 — Does a stock order need a physical pack? And when is it consumed?** No physical pack — the
scan stages it automatically. But the trigger is the **dispatch scan, NOT confirm.** Auto-at-confirm
was considered and **rejected: it contradicts ADR-025**, which holds the covered stock in `COMMITTED`
as a live reservation from confirm onward (hidden from planning, returnable if the line is dropped).
Reaching `PACKED` *consumes* that reservation (`on_order_packed` releases it), so `PACKED` must fire
at real dispatch intent. The transport scan is that moment: the reservation rests in `COMMITTED` from
confirm until the truck scans the order, then is consumed and the goods staged. A produced/mixed order
is untouched by this path (it has a run → `stage_stock_order_for_dispatch` returns False).

## Schema delta — `ProductionScan` (`con_sqlalchemy.py:1027`)

Additive only. The scan stays a pure QR handle (no stage columns — fulfilment lives on
`OrderFulfilment.stage`).

1. **`scan_kind`** `String` NOT NULL — `ORDER | WIP_RUN | EXTRA`. Backfill by FK precedence
   (`production_order_id` → `ORDER`, else `run_id` → `WIP_RUN`, else `EXTRA` — the employee-scoped
   extras scan folds into `EXTRA`). Mirrors `mywork_target_service._resolve_scan`. **BUILT** —
   migration `adr032sk01`.
2. **`UNIQUE(production_order_id)`** — the 1:1 order↔Sheet guarantee. Clean on MySQL: only `ORDER`
   scans set `production_order_id`; `WIP_RUN`/`EXTRA` leave it NULL and MySQL permits many NULLs, so
   they never collide. **BUILT** — migration `adr032uq01` + model `UniqueConstraint`. Historical
   duplicate scans (reprint minted a fresh `GENERATED` row once the prior flipped to `STARTED`) are
   collapsed to one survivor per order — `MIN(scan_id)`, the row `get_order_scan` already resolves to —
   with the two FK children (`t_production_progress_event.scan_id`, `t_transport_sheet_order.scan_id`,
   both `SET NULL`) repointed onto the survivor **before** the losers are deleted. Downgrade drops the
   constraint but does not restore deleted rows (inherent).

## Build Plan

**Milestone 1 — the mint spine (this ADR's core; unblocks the document seam). BUILT (762 green).**
1. `scan_kind` column + backfill migration `adr032sk01`. UNIQUE constraint deferred (see Schema delta).
2. New `app/services/production_scan_service.py` — `mint_order_scan(production_id, production_order_id)`,
   the single idempotent get-or-create, `scan_kind=ORDER`, keyed on the order. Kind constants
   `SCAN_KIND_{ORDER,WIP_RUN,EXTRA}` live here.
3. Wired the two mint sites: `confirm_plan`, `add_orders_to_production` (`!= DRAFT` guard).
4. Repointed `pdf_service._get_or_create_scan` to reuse via the service (get-or-create by order, no
   longer a fresh `GENERATED` row per print — the QR is now stable across reprint). The WIP-run and
   extras mints in `pdf_service` now stamp their `scan_kind`.

At this point every order — stock included — owns a `scan_token` at confirm. **Necessary but not
sufficient:** a pure-stock order now has a Sheet but still cannot reach `PACKED` (Milestone 2).

**Milestone 2 — the pure-stock dispatch path (OQ4/OQ5/OQ6; closes the state gate). BUILT (766 green).**
5. `production_service.stage_stock_order_for_dispatch(po)` — a guarded, no-employee advance
   `NULL → PACKING → PACKED` for a pure-stock order (produce-done, no run, stage NULL). Returns False
   for a produced/mixed/already-packing order. **No registry** — the `PACKED` effect
   (`on_order_packed`) already unifies release + staging (OQ4).
6. Wired into `transport_service.scan_order_into_sheet` **before** the rank gate: the transport scan
   is the trigger. A pure-stock order becomes routable at the scan; the existing gate then routes it
   to `WAITING_DELIVERY`.

**Trigger correction (design conflict caught in build):** M2 was first wired at `confirm_plan` (auto).
That broke 3 ADR-025 tests — confirm must *hold* the reservation in `COMMITTED`, and reaching `PACKED`
consumes it. Moved the trigger to the transport scan (real dispatch intent); ADR-025's hold is
preserved. A regression test (`test_confirm_holds_the_reservation_and_does_not_pack`) guards the
boundary.

Sequence was deliberate: **spine first (M1), state gate second (M2).** M1 changed no transport gate;
M2 relaxed it so a pure-stock order reaches dispatch through the one QR scan.

## What the Sheet buys (the payoff)

Being order-keyed, the Sheet reads everything off one handle: its `OrderFulfilment.stage` (ADR-030),
its demands (produced + picked contributions), and its transport link. One place to verify "made?
packed? on a truck? delivered?" — instead of inferring order state from runs.

## Related
[[ADR-011 — The Scan Is a QR Handle]] · [[ADR-024 — FG Assignment and Posting Key on the Run]] ·
[[ADR-029 — Fulfilment Is a Staging→Dock→Ship Seam]] · [[ADR-030 — Fulfilment Is Order-Owned]] ·
[[ADR-023 — The Demand Names Its Commissioning Document Polymorphically]] ·
[[ADR-025 — Coverage Reservation]] · [[00-Systems/Refactor Ledger — Deferred & Remaining Work]]
