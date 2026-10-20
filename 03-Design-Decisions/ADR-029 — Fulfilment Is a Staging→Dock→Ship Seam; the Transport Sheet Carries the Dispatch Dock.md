# ADR-029 — Fulfilment Is a Staging→Dock→Ship Seam; the Transport Sheet Carries the Dispatch Dock

#decision #module/production #module/transport #status/built

## Status

**BUILT (2026-08-14), merged to `dev` (`74a4765`), not yet deployed.** ⚠ **As-built deviates from
the original text below** — this ADR was scrutinised (verdict: rework) and rebuilt on top of the
ADR-030 foundation. Three deviations to read the body through: (1) **DELIVERED issues OUT from where
the goods actually sit** (dock if bound, else STAGING) — NOT the "dock-scoped OUT" the draft implied,
which stranded single-gate orders; (2) **inert until a `DISPATCH_DOCK` location is seeded** — with no
dock, everything ships from staging exactly as before; (3) a **`STAGING` role** was added (the draft
assumed staging/dock were already split — they were fused in `DISPATCH_DOCK`). Also merged Phase 3
(physical move) and Phase 5 (multi-dock) into one build. Authoritative as-built:
`00-Systems/Fulfilment Reshape — Ownership + Transport Plan` (Phase 3+5). Comes out of the
**Fulfilment dig** (`00-Systems/Fulfilment Dig — Kickoff Brief`), which was the prerequisite blocking [[ADR-028 — Location Behaviour Is a Role Classifier Backed by a Capability Registry; Code Is Identity, Not Behaviour]] steps 4–6 (the dock work). The dig confirmed those steps modelled the dock at the wrong stage (PACK). This ADR relocates the dock decision to where it belongs — the transportation stage — and gives the empty `WAITING_DELIVERY` stage a real physical job. ADR-028 steps 4–6 get **redesigned around this** once it lands.

Charter ADRs it extends, not replaces:
- [[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]] — the stored `fulfilment_stage` machine. Untouched in shape; this ADR fills its one empty stage.
- [[ADR-021 — Fulfilment Relocates Stock by Transfer; FG Issues Out at Delivery, Extras Land in the Warehouse]] — relocation belongs to a transition. This ADR adds the missing third relocation and splits the destination TRANSPORT was overloading.
- [[ADR-028 — Location Behaviour Is a Role Classifier Backed by a Capability Registry; Code Is Identity, Not Behaviour]] — `DISPATCH_DOCK` as a role. This ADR is what finally *uses* it.

## Context

The fulfilment status machine (`app/services/progress_service.py`) is already Seam-Law clean: `FULFILMENT_CHAINS` is a registry keyed by source kind, `advance_fulfilment` is the one writer, `fulfilment_kind` fail-closes, and `_relocate_stock` is an effect dispatch table keyed by `(kind, to_stage)`. The **machine** is not the problem. Three concrete defects sit around it, all confirmed against `dev` during the dig.

### 1. `WAITING_DELIVERY` is a phantom stage

The order chain is `ORDER_FULFILMENT_CHAIN = (PACKING, PACKED, WAITING_DELIVERY, DELIVERED)` (`progress_service.py:217`). The relocation dispatch (`_relocate_stock`, `:335-339`) has effects for **PACKED**, **DELIVERED**, and the extra's **STORED** — but **none for `WAITING_DELIVERY`**. It is a status-only stage: the entity passes through it and nothing physical happens.

Worse, nothing with a *transportation role* ever drives it. `finish_packing` (`production_service.py:807`) does **two** advances in one call: `advance_fulfilment(po, PACKED)` at `:820` (floor→TRANSPORT), then `advance_fulfilment(po, WAITING_DELIVERY)` at `:874` (no effect). So the "waiting for transport" stage is *entered by the packing console, by a packing worker*. The transportation actor is absent from the machine entirely. This is the root of the "dock chosen at PACK" mistake ADR-028 step 5 made — the packing stage is the only actor the machine ever sees, so the dock got pinned there.

### 2. The `TRANSPORT` singleton does double duty

`_transport_id()` (`production_fg_service.py:60`) resolves one `ensure_transport_location()` row. Its own docstring calls it *"the single TRANSPORT staging pool — where a PACKED order's FG waits on the dock."* Staging pool **and** dock, one row. Both effects bind to it:
- `on_order_packed` → `stage_order_fg_to_transport` → destination hardcoded `transport_id` (`:290`).
- `on_order_delivered` → `issue_order_fg_from_transport` → `fulfill_order(order, location_id=_transport_id())` (`:309`).

`DISPATCH_DOCK` exists as a role (ADR-028) but **no location plays it** — there is one hardcoded singleton, so the machine physically cannot express "gate 1 vs gate 2."

### 3. A transition cannot carry a decision (the real seam gap)

The relocation effect signature is `effect(entity)` (`progress_service.py:341`). A transition carries **no place to name a destination**. The destination is hardcoded *inside* each effect (`transport_id` / `warehouse_id`), varying by nothing. To move staged goods to a *chosen* dock, the seam as built has no channel for "which dock." This — not the enum — is the fishy part: the machine is a clean **stage** seam wrapped around a **destination** that is not a seam at all.

### What the transport module is today

- `TransportCompany` (`m_transport_company`) — carrier master data.
- `TransportSheet` (`t_transport_sheet`) — a delivery run: `sheet_no`, `transport_company_id`, `driver_name`, `vehicle_plate`, `sheet_token` (QR), `status` (OPEN/CLOSED/CANCELLED). **No dock, no route, no origin location.**
- `TransportSheetOrder` (`t_transport_sheet_order`) — join bundling `ProductionOrder`s onto a sheet (order is `unique` — one order, one sheet).

The flow: create sheet (OPEN) → `scan_order_into_sheet` QR-scans each order, which does `WAITING_DELIVERY → DELIVERED` in one scan (`transport_service.py:255`) and links it → close sheet. The sheet is already the transportation bundle (a truck picking up N orders); it just has nowhere to record *where it loads from*, and it collapses the two transportation moments (route-to-dock, ship) into a single scan the same way `finish_packing` collapses pack-done and enter-queue.

## Decision

**Fulfilment is a three-move seam — floor→staging, staging→dock, dock→out — mapped one move per stage transition. The dispatch dock is a `DISPATCH_DOCK`-role location persisted on the transport sheet before the routing transition fires; the relocation effect reads it. The transport sheet's OPEN→CLOSED lifecycle drives the two transportation transitions, so a transportation actor — not the packing console — owns them.**

### 1. Three moves, one per transition; `WAITING_DELIVERY` gets its job

The 4-stage chain stays; each of its three transitions owns exactly one relocation:

| Stage entered | Physical move | Effect |
|---|---|---|
| PACKING | (packing in progress — no move) | — |
| PACKED | floor → **STAGING pool** | `on_order_packed` (retargeted from the singleton to the staging pool) |
| WAITING_DELIVERY | STAGING → **chosen DISPATCH_DOCK** | **new** `on_order_routed` |
| DELIVERED | dock → **OUT** | `on_order_delivered` (issue OUT scoped to the chosen dock, not the singleton) |

`WAITING_DELIVERY` stops being a phantom — it is "routed to a dock." The empty dispatch slot in `_relocate_stock` is filled, and fail-closed: a `WAITING_DELIVERY` transition on an order with no dock bound **raises** (see §3), never silently moves nothing.

### 2. `finish_packing` stops at PACKED; the sheet drives the rest

`finish_packing` no longer auto-walks to `WAITING_DELIVERY`. It ends at **PACKED** — goods rest in the staging pool, the packing actor's job is done. The transportation transitions are then driven by the sheet:

- **Add order to an OPEN sheet** ⇒ `advance_fulfilment(po, WAITING_DELIVERY)` ⇒ staging → the sheet's dock.
- **Close/depart the sheet** ⇒ `advance_fulfilment(po, DELIVERED)` for every linked order ⇒ dock → OUT.

This gives the sheet lifecycle real physical meaning: an OPEN sheet is a dock's load-list (orders staged and routed to its gate, waiting for the truck); CLOSE is departure (everything ships out from that gate). The transportation actor now appears in the machine at exactly the two transitions that are transportation decisions.

### 3. The dock is data on the sheet; the transition reads it (Seam-Law resolution of gap #3)

The effect signature stays `effect(entity)` — it is **not** grown to thread a dock argument through the transition call. Instead the decision is **persisted before the transition fires**: `TransportSheet` gains `dispatch_dock_location_id` (FK → a `DISPATCH_DOCK`-role location, resolved via the ADR-028 role registry). `on_order_routed(po)` looks up the order's `TransportSheetOrder → sheet → dispatch_dock_location_id` and relocates staging→that dock; `on_order_delivered(po)` issues OUT scoped to that same dock.

This is the Seam-Law shape: the dock is a **row value**, not an inline branch, and adding a dock is adding a location row with the role — never editing the machine. Fail-closed at both ends: an unresolvable dock (sheet with no dock, or order not on a sheet) **raises** at the transition, so an order can never "deliver" from an unknown place. Because the ordering `PACKED → WAITING_DELIVERY → DELIVERED` is enforced by the chain, DELIVERED is physically guaranteed to have a dock bound (WAITING_DELIVERY set it).

### 4. Split the TRANSPORT singleton: STAGING pool vs DISPATCH_DOCK set

`TRANSPORT`'s two duties separate:
- **STAGING pool** — the one post-pack holding area. The singleton is *correct here* (there is one place packed goods wait before they are routed). `on_order_packed`'s destination becomes this pool.
- **DISPATCH_DOCK** — the `DISPATCH_DOCK`-role location set (many; gate 1, gate 2, …), per ADR-028. Chosen on the sheet, never a singleton.

Both must stay out of the fulfilment **source** set (`location_role_registry.fulfilment_source_location_ids()`), exactly as `TRANSPORT` already is — a dock's staged goods must never be cannibalised as a fulfilment source for another order. This is a role-capability declaration, not a new carve-out.

### 5. The transport module is where the dock choice lives — and it grows to hold it

Answering the dig's "where does the seam attach": the **transport sheet**. It already bundles orders and names the carrier/driver/vehicle; the dock is the origin gate that bundle loads from. The module gains `dispatch_dock_location_id` on the sheet (and the UI to choose it when building the sheet — the ADR-028 step 5 FE, relocated from PACK to sheet-build). No per-order dock pick; the dock falls out of the sheet, one per run.

## Consequences

- **`WAITING_DELIVERY` becomes load-bearing.** Anything that read it as ""just a queue label" must tolerate it meaning "routed to dock <x>." The derived `order_stage_map` is unaffected (it already treats it as a chain stage).
- **The delivery trigger moves** from per-order QR scan (`scan_order_into_sheet` doing `WAITING_DELIVERY→DELIVERED`) to a two-moment sheet lifecycle (add=route, close=ship). The QR scan becomes the *add* action (route to dock); a new *close/depart* action issues the OUT. MyWork's confirm-delivery front door must be reconciled — it can stay, but DELIVERED now requires the order to already be routed to a dock (on a sheet), which the chain ordering enforces anyway.
- **Deploy discipline (mid-session deploys).** `dispatch_dock_location_id` is additive + dual-read; new migration, never amend. The staging/dock split is behavioural (retarget effects) and can ship before docks are seeded — until a `DISPATCH_DOCK` location exists the routing effect falls back to the staging pool (a documented interim, removed once docks are seeded). No column drop here.
- **ADR-028 steps 4–6 unblock and get redesigned** around "dock chosen on the sheet at transportation," and step 5's FE moves from the PACK form to the sheet-build form.
- **The po/order split stays explicit.** Effects take `ProductionOrder`; the staging/dock relocation keys on `order.order_id` (CustomerOrder) for the ref, as `stage_order_fg_to_transport` already does. The sheet links by `production_order_id`. Any dock lookup must cross that boundary deliberately — no new coupling introduced.

## Open Questions

- **OQ1 — one dock per sheet, or per sheet-order?** This ADR takes one dock per sheet (a truck loads at one gate). If a single sheet can straddle two gates, the dock moves to `TransportSheetOrder`. Confirmed one-per-sheet unless the floor says otherwise.
- **OQ2 — is "close sheet = deliver all" the right ship trigger,** or is there a distinct depart/gate-out action separate from administratively closing the sheet? If a sheet can be closed without the truck having left, DELIVERED needs its own trigger and CLOSE stays administrative.
- **OQ3 — does a transport sheet vary by kind** (own-fleet vs 3rd-party carrier, different dispatch flows)? If dispatch behaviour ever varies by such a kind, that is a classifier + registry (Seam Law), not an `if company_id is None`. Not needed now; flagged so the sheet does not accrete booleans.
- **OQ4 — cancellation / un-route.** Reversing WAITING_DELIVERY (pull an order off a sheet before it ships) implies a dock→staging reversal. `staged_qty_at_transport` already reads Σ IN − Σ OUT so a reversal leg is expressible; the un-route path is out of scope here but must exist before the sheet gets an edit-after-route flow.

## Related

`00-Systems/Fulfilment Dig — Kickoff Brief` · `00-Systems/Refactor Ledger — Deferred & Remaining Work` · `01-Architecture/The Seam Law` · [[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]] · [[ADR-021 — Fulfilment Relocates Stock by Transfer; FG Issues Out at Delivery, Extras Land in the Warehouse]] · [[ADR-028 — Location Behaviour Is a Role Classifier Backed by a Capability Registry; Code Is Identity, Not Behaviour]] · [[ADR-023 — The Demand Names Its Commissioning Document Polymorphically; Readers Dispatch on a Registry]]
