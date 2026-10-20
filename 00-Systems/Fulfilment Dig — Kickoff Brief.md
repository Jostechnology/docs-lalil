# Fulfilment Dig — Kickoff Brief

> **✅ DIG COMPLETE (2026-08-13) → produced [[ADR-029 — Fulfilment Is a Staging→Dock→Ship Seam; the Transport Sheet Carries the Dispatch Dock]] (proposed, not built).** All three findings below were
> confirmed on `dev`. Outcome: three moves one-per-stage (floor→staging, staging→dock, dock→out),
> the dispatch dock persisted on the transport sheet and read by the routing effect,
> `finish_packing` stops at PACKED, and the sheet's OPEN→CLOSED lifecycle drives the two
> transportation transitions. ADR-028 steps 4–6 are unblocked and redesigned around it. The brief
> below is kept as the investigation record.

**Start here for the fulfilment/transportation investigation.** This is a design dig, not a build
task — the goal is to understand the real pack→ship flow, find the missing seam, and only then
redesign ADR-028 steps 4–6 (the dock work, currently blocked on this). Written 2026-08-13.

## One-line goal

Model the real path **PACK → STAGING → TRANSPORTATION → DOCK → SHIP** correctly, so that choosing a
dispatch gate (gate 1 / gate 2) happens at the *transportation* stage where it belongs — not at
PACK, where ADR-028 step 5 wrongly put it.

## The finding that triggered this (verify first, it's the whole premise)

The current fulfilment model collapses "staging after packing" and "the dock" into one thing, and
leaves the transportation step physically empty:

1. **Chain has a stage with no job.** `ORDER_FULFILMENT_CHAIN = (PACKING, PACKED, WAITING_DELIVERY,
   DELIVERED)` (`app/services/progress_service.py:217`). But `_relocate_stock` (`:336-338`) only
   hooks `PACKED` (floor→TRANSPORT) and `DELIVERED` (issue OUT). **`WAITING_DELIVERY` has no
   physical relocation hook at all** — it is a status-only stage. That empty stage is where the
   transportation seam belongs.
2. **TRANSPORT is doing double duty.** `ensure_transport_location`'s own docstring
   (`app/repositories/location_repository.py`) calls it *"the single TRANSPORT **staging pool** —
   where a PACKED order's FG waits **on the dock**."* Staging pool AND dock, one singleton. The
   real world: pack ends when goods are *placed in a staging/holding area*; a separate
   transportation process (bundle, open docs, route) then moves them to a specific dock to ship.

## First-move checklist (do these in order)

1. **Re-confirm the two findings above** against current `dev` (line numbers may have shifted).
   Grep `_relocate_stock`, `ORDER_FULFILMENT_CHAIN`, `ensure_transport_location`.
2. **Read the two charter ADRs** — `03-Design-Decisions/`:
   - **ADR-011** — *The Scan Is a QR Handle; Fulfilment Status Is Stored on the Entity* (the
     `ProductionOrder.fulfilment_stage` machine — how stages are stored and advanced).
   - **ADR-021** — *Fulfilment Relocates Stock by Transfer; FG Issues Out at Delivery, Extras Land
     in the Warehouse* (the TRANSPORT pool, the pack/deliver relocation, the "phantom transit
     window" it fixed). Pay attention to whether ADR-021 ever *intended* TRANSPORT to be one pool
     or just hadn't split staging from docks yet.
3. **Trace the pack→deliver flow end to end** (who triggers each transition, what moves):
   - PACK: `production_service.py` (~`:778/:821`) → `advance_fulfilment(po, STAGE_PACKING/PACKED)`
     → `_relocate_stock` → `production_fg_service.on_order_packed` → `stage_order_fg_to_transport`.
   - DELIVER: `transport_service.py` (~`:255`) → `advance_fulfilment(po, STAGE_DELIVERED)` →
     `on_order_delivered` → `issue_order_fg_from_transport`.
   - Note: `on_order_packed/delivered` take a **ProductionOrder**; the transport ref uses
     `order.order_id` (the **CustomerOrder**). Understand that split before adding a dock column.
4. **Map the existing transport module** — it is a *partial* transportation seam already:
   `transport_service.py`, `t_transport_sheet`, `t_transport_sheet_order`, `m_transport_company`.
   What does a transport sheet bundle? Does it already group orders for a truck/route? Is the
   `DELIVERED` transition driven from a sheet? This is likely where the dock choice attaches.
5. **Locate `WAITING_DELIVERY`'s consumers** — who sets it, who reads it, why it exists today with
   no physical effect. That tells you what a transportation hook there would/should do.

## The questions the dig must answer

- **Is `TRANSPORT` really the STAGING pool, the DOCK, or both?** If both, split them: staging =
  one post-pack holding area (the singleton may be *correct* here); docks = the `DISPATCH_DOCK`
  role set (many), chosen during transportation.
- **What physically happens at `WAITING_DELIVERY`?** Should PACKED move floor→staging, and
  WAITING_DELIVERY move staging→chosen-dock (a new `_relocate_stock` hook)? Or does the goods stay
  in staging and only the *document* routes to a dock?
- **Where does the transportation seam attach — the transport sheet, or a new concept?** Does
  bundling orders onto a sheet already imply a dock/route, so the dock falls out of the sheet
  rather than a per-order pick?
- **Re-answer the old OQ5 in the right place:** what chooses the dock during transportation — the
  transport sheet's route/company, a manual pick when building the sheet, or a station map?

## Constraints / what NOT to reopen

- **The location role model (ADR-028 steps 1–2) STANDS.** `DISPATCH_DOCK` is a role; the registry
  is live. The dig decides *when/where* a dock is chosen, not whether roles are the model.
- **Apply the Seam Law** (`01-Architecture/The Seam Law`): if transportation behaviour varies by a
  kind (route type, sheet type, dock), it's a classifier + registry, not inline branches.
- **Deploy discipline** (mid-session deploys): new columns are additive + dual-read; drops come
  after readers deploy; every schema change is a new Alembic revision.

## Likely outcome (a hypothesis to test, not a conclusion)

A transportation seam at `WAITING_DELIVERY` that (a) moves staged goods from the staging pool to a
chosen `DISPATCH_DOCK`, (b) binds the order/sheet to that dock, and (c) has `DELIVERED` issue OUT
from the dock — at which point ADR-028 steps 4–6 get redesigned around "dock chosen in
transportation" and built. Confirm or refute against what the transport module already does before
committing to it.

## Related

`00-Systems/Refactor Ledger — Deferred & Remaining Work` · `01-Architecture/The Seam Law` ·
ADR-011 · ADR-021 · ADR-028
