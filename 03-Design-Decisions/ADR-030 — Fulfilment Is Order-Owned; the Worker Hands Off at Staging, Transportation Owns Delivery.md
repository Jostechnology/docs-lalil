# ADR-030 — Fulfilment Is Order-Owned; the Worker Hands Off at Staging, Transportation Owns Delivery

#decision #module/production #module/transport #status/built

## Status

**BUILT (2026-08-14), merged to `dev`, not yet deployed to RDS.** All of §1–§4 shipped: §1
`OrderFulfilment` home (`3ecea95`), §2 actor boundary + close-fold (`3ecea95`/`5c8475e`), §3
destination registry was already satisfied by `demand_source_registry.on_source_done`, §4 milestone
stamping. The dock layer on top (ADR-029 a+b) also built (`74a4765`); 742 green. Remaining is
deployment (9 pending migrations from current RDS state) + the FE follow-ups — the *decision* is
fully implemented. The one deliberate follow-up is dropping the dual-written legacy
`ProductionOrder.fulfilment_stage` column (a later deploy-ordered revision), which does not make the
ADR "unbuilt". Comes out of the fulfilment reshape session
(`00-Systems/Fulfilment Reshape — Ownership + Transport Plan`). This is the **foundation** decision:
it moves fulfilment status off the production layer and onto the order, and draws the actor boundary
between the production/worker domain and the transportation domain. It is **prior to**
[[ADR-029 — Fulfilment Is a Staging→Dock→Ship Seam; the Transport Sheet Carries the Dispatch Dock]],
which gets re-poured on top of it.

Supersedes the *placement* (not the mechanism) of
[[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]] §3,
which stored fulfilment on `ProductionOrder`. The stored-state machine ADR-011 built is kept; only
its home entity and its actor boundary change.

## Context

The codebase tracks **produce** as an account with derived status, at line grain:
`ProductionDemand` owes `target_qty` of an item toward a polymorphic source (order line / extra /
lab, ADR-023); runs and picks are contributions; `done` is derived, never stamped. But it tracks
**fulfilment** as a stored enum at order grain, on a production-layer row:
`ProductionOrder.fulfilment_stage` (`con_sqlalchemy.py:374`), where `ProductionOrder` is 1:1 with
`CustomerOrder` (`uq_production_order_order_id`). Two problems fall out of that placement:

1. **Fulfilment is a customer-order concern parked on a production artifact.** We do not put billing
   on the production entity; shipping is the same kind of concern. `fulfilment_stage` describes
   "this customer order's journey out the door," and it lives on the row that models the order's
   participation in a *production batch*. The 1:1 makes it mechanically work, but it is the wrong
   owner semantically — and it breaks outright for an order that has **no production**.
2. **The placement cannot express a stock-only order.** *(Refined after the Phase-0 trace,
   2026-08-13.)* Today there is in fact **no** `ProductionOrder`-less fulfilment: both creation sites
   are inside production create / `add_orders_to_production` (`production_service.py:150`, `:685`),
   and `PickingRequest` is a `MYWORK | PRODUCTION_RUN` document that feeds *produce* from stock
   (contributing to a demand) — it is not an order-shipping document. So "satisfy from stock"
   (ADR-005) is production-scoped, and every shipped order currently rides a production and has a
   `ProductionOrder`. The defect is therefore **not** a present orphan — it is that fulfilment is
   welded to the production layer, so the model *cannot represent* an order shipped directly from
   stock without inventing a production for it. Putting fulfilment on the entity that always exists
   for a deliverable — the `CustomerOrder` — both fixes the semantic owner and makes that future
   path expressible.
3. **Two parallel fulfilment machines.** Orders use `fulfilment_stage` on `ProductionOrder`; extras
   use `extra_stage` on `ProductionExtraItem`. ADR-023 already unified what demand *sources* look
   like; fulfilment is the un-unified twin.

There is also an actor confusion baked into the current flow. `finish_packing`
(`production_service.py:807`) — a **worker/packing** action — auto-walks the order PACKED →
WAITING_DELIVERY in one call (`:874`). So the "waiting for transport" stage is entered by the
packing floor, and no transportation actor ever drives a transition. That is the root cause of
WAITING_DELIVERY being a physically empty stage (see ADR-029) and of the delivery doors being
scattered across MyWork and the transport module.

## Decision

**Fulfilment is owned by the order in both senses: the *record* lives on a `CustomerOrder` child,
and the *responsibility* is split at staging — the worker/production domain ends when packed goods
reach staging; the transportation module owns everything in the delivery domain. Produced output's
destination is chosen by the demand's source type through the existing registry.**

### 1. Fulfilment status moves to an `OrderFulfilment` child of `CustomerOrder`

A new `OrderFulfilment` record, 1:1 with `CustomerOrder` today:

```
OrderFulfilment
  order_fulfilment_id   PK
  order_id              FK → m_order (unique NOW)
  stage                 PACKING … DELIVERED   (the ADR-011 machine, rehomed)
  packed_at / delivered_at   milestone timestamps
```

A child record, not a column on `CustomerOrder`, so partial/split shipment is a **future door left
open**: dropping the `unique` on `order_id` turns it 1:many (one fulfilment record per shipment)
with no re-migration of a status column. It also gives the transport seam (ADR-029) a place to hang
milestone state without bloating the order row. Grain stays **order** for now — we do not ship lines
independently today (confirmed this session).

**Creation rule** *(Phase-0 trace):* the row is **get-or-created lazily at the first fulfilment
transition (`start_packing`)**, keyed to `order_id`. Absence of a row is exactly today's
`fulfilment_stage IS NULL` — "not yet in fulfilment" — so no reader needs a new sentinel. This keeps
creation home-agnostic to production: the current production-scoped path and a future
direct-from-stock ship both mint the record the same way. Existing orders are backfilled 1:1 from
`ProductionOrder.fulfilment_stage`.

`OrderFulfilment.stage` does **not** subsume `CustomerOrder.status`: the trace showed `status` is the
*coarser* order lifecycle (`PENDING / CONFIRMED / COMPLETED / CANCELLED`, plus the `รอแพ็ค`
milestone), while `stage` is the fine pack→deliver sub-machine. Both stay; `status` remains a coarse
mirror updated at fulfilment milestones by the one writer (as `project_order_done` already does).

`ProductionOrder.fulfilment_stage` is retired (deploy-ordered: new table + dual-read + backfill,
drop the column only after readers move — never amend). The existing coarse `CustomerOrder.status`
string, which fulfilment already writes ("รอแพ็ค") and reports filter in SQL, is **consolidated**:
it becomes a derived mirror of the `OrderFulfilment.stage` (or is replaced — see OQ1), killing
today's two-representations duplication.

### 2. Actor boundary: the worker hands off at staging; transportation owns delivery

- **Worker / production domain ends at PACKED.** `finish_packing` advances to **PACKED** (floor →
  staging) and stops. Placing packed goods in staging is the worker's terminal act. The auto-walk to
  WAITING_DELIVERY is **removed**.
- **Transportation module owns the delivery domain.** WAITING_DELIVERY (the goods are picked up /
  routed) and DELIVERED (shipped out) are driven **only** by the transportation module — never by a
  worker/MyWork action. WAITING_DELIVERY stops being phantom precisely because a transportation
  actor now drives it.
- **The MyWork per-order confirm-delivery door is retired.** Delivery is not a worker action.

This makes the fulfilment lifecycle a clean two-party handoff at the staging line, and is what lets
ADR-029 attach the dock/route decision to the transportation actor where it belongs.

### 3. Destination is chosen by the demand's source type (the registry)

Produced output goes somewhere, and *where* depends on who commissioned the demand — the same axis
ADR-023 already classifies. The `demand_source_registry` gains a destination/fulfilment capability:

| Source type | Destination | Lifecycle home |
|---|---|---|
| ORDER | ship OUT to the customer | `OrderFulfilment` (this ADR) |
| EXTRA | store IN to the warehouse | `ProductionExtraItem.extra_stage` (unchanged) |
| LAB | its own | LAB module |

Extras stay separate **by destination, not by neglect**: an extra is inventory we keep; its job ends
at STORED (into stock). If an extra later reaches a customer, it does so as *stock satisfying an
order's demand via pick* (ADR-005) — routed through the ORDER machine at that point. So the two
lifecycles never need to merge, and neither is homeless.

### 4. Milestones are movement-backed; only the work-verbs are stored

Each completed milestone is 1:1 with a stock movement (ADR-021): PACKED = floor→staging, routed =
staging→dock, DELIVERED = OUT. Those are derivable from the movement ledger — the *reliable* ledger,
never the progress-event log (ADR-013 scar: events under-report). The genuinely stored part is the
transient work-verbs (PACKING in progress, before anything moves), which no ledger backs. The
`OrderFulfilment.stage` therefore stores the current work-state; the milestone timestamps are
stamped from the moves.

## Consequences

- **ADR-029 is re-poured on `OrderFulfilment`** and split per its scrutiny into (a) the phantom-stage
  cleanup + transport-actor trigger + OUT-from-where-goods-sit — which ships on this foundation —
  and (b) multi-dock, deferred behind a STAGING role and a real second gate.
- **`CustomerOrder.status` consolidation** touches every report that filters the string. They repoint
  to the derived mirror (or to `OrderFulfilment.stage`); a migration keeps the mirror populated
  during dual-read.
- **Migration surface:** new `OrderFulfilment` table + backfill from `ProductionOrder.fulfilment_stage`
  (a 1:1 copy), dual-read, deploy-ordered drop of the old column. New Alembic revision, never amend
  (mid-session deploys).
- **MyWork loses its delivery endpoints;** the transport module becomes the sole delivery surface.
  The MyWork *packing* surface is unchanged (worker still packs to staging).
- **Stock-only orders now have a fulfilment home** — `OrderFulfilment` keyed to `CustomerOrder`
  exists whether or not a `ProductionOrder` does.
- **`extra_stage` is untouched;** the registry simply names it as the EXTRA destination.

## Open Questions

- ~~**OQ1 — does `CustomerOrder.status` survive?**~~ **Resolved (Phase-0):** yes. `status` is the
  *coarser* order lifecycle, not the same axis as `stage`; it stays as a mirror updated at
  milestones, so report SQL does not grow a join.
- ~~**OQ2 — where does a stock-only order enter the chain?**~~ **Resolved (Phase-0):** moot today —
  there is no `ProductionOrder`-less fulfilment (picking is production-scoped produce satisfaction,
  not order shipping). Every order enters via `start_packing`, where `OrderFulfilment` is
  get-or-created. A future direct-from-stock ship uses the same lazy creation.
- **OQ3 — the two transportation moments' triggers** (WAITING_DELIVERY = routed/picked-up vs
  DELIVERED = departed) are ADR-029's to specify, but this ADR fixes that *both* belong to the
  transportation actor, and that departure is per-order (failure-isolated), not a batch on
  sheet-close.
- **OQ4 — is `OrderFulfilment` the right holder for the ADR-029 dock binding,** or does that stay on
  the transport sheet? Current lean: dock stays on the sheet (a transport concern); `OrderFulfilment`
  holds only the order's own stage + milestones.

## Related

`00-Systems/Fulfilment Reshape — Ownership + Transport Plan` · `00-Systems/Refactor Ledger` ·
[[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]] ·
[[ADR-005]] · [[ADR-021 — Fulfilment Relocates Stock by Transfer; FG Issues Out at Delivery, Extras Land in the Warehouse]] ·
[[ADR-023 — The Demand Names Its Commissioning Document Polymorphically; Readers Dispatch on a Registry]] ·
[[ADR-029 — Fulfilment Is a Staging→Dock→Ship Seam; the Transport Sheet Carries the Dispatch Dock]] ·
`01-Architecture/The Seam Law`
