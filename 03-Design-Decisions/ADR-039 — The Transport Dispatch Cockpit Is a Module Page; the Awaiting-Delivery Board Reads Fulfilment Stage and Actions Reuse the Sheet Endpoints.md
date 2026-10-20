# ADR-039 — The Transport Dispatch Cockpit Is a Module Page; the Awaiting-Delivery Board Reads Fulfilment Stage and Actions Reuse the Sheet Endpoints

#decision #module/production #status/built

## Status

**BUILT (2026-09-17), uncommitted on `dev`. 842 green (+5).** Sibling of
[[ADR-038 — The Warehouse Dashboard Is an Action Cockpit; Writes Reuse the Existing PO, GR, Pick and Stock Endpoints]]:
the transport team gets a dispatch cockpit. Unlike the WH cockpit (a location-dashboard tab), this is a
**page in the Transport module** — dispatch is not inventory, and the STAGING location keeps its generic
read-only inventory dashboard. One migration: `adr038dk01` seeds the default dispatch dock (PENDING RDS).

## Context

The transport team runs one loop all shift: packed orders pile up → build a transport sheet (one truck
run) → scan orders onto it → bind a dispatch dock → close the sheet, which departs it (ships its orders).
Every step already has an endpoint (ADR-029/030): create/close/set-dock/scan/depart sheets, companies
CRUD. What was missing to make it a cockpit: a board of *what is waiting to go*, and a real dock to bind.

Placement was a real fork. The WH cockpit lives on the WAREHOUSE location's overview tab, and the
STAGING (TRANSPORT) location is the transport analogue — but a location dashboard is an **inventory**
surface, and dispatch (sheets, docks, departures) is not inventory. Putting it there would overload the
location-dashboard idea. So the cockpit is a **Transport-module page**; the STAGING location keeps the
plain inventory dashboard (ADR-037).

## Decision

**The transport dispatch cockpit is the Transport module's landing page. Its awaiting-delivery board is
a new read over fulfilment stage; every action reuses an existing transport-sheet endpoint. A default
DISPATCH_DOCK location is seeded so bind-dock has a target.**

### 1. Placement — a module page, not a location tab

`TransportPage`'s index route becomes the cockpit; the sheet list moves to `/transport/sheets`. The
transport team navigates to their module, not to a location. The STAGING location's `ภาพรวม` tab is
unchanged (generic inventory dashboard).

### 2. The awaiting-delivery board — the one new read

`transport_service.get_dispatch_board()` returns two lists off `OrderFulfilment.stage`:
**PACKED** (แพ็คแล้ว — ready to load) and **WAITING_DELIVERY** (on a sheet, awaiting departure). Each
entry carries the customer, the destination snapshot (`snap_ship_address_text`) and an age; a WAITING
entry also resolves its sheet (order → production_order → `TransportSheetOrder` → sheet), flagging a
sheet with no dock bound. Batched — no N+1. Exposed at `GET /api/transport/dispatch-board`.

### 3. Actions reuse the sheet endpoints (no new write path)

- Create sheet → `POST /transport/sheets`.
- Scan order onto sheet → `POST /transport/scan` (sheet_token + scan_token); PACKED → WAITING_DELIVERY.
- Bind dock → `PUT /transport/sheets/:id/dock` (`set_sheet_dock`, fail-closed on a non-DISPATCH_DOCK).
- **Close = depart** → `PUT /transport/sheets/:id/close` (`close_sheet`: ships every linked order
  WAITING_DELIVERY → DELIVERED, per-order-committed and failure-isolated, then marks CLOSED; the
  per-order `delivery` result surfaces in the UI).

### 4. Seed a default dispatch dock

A DISPATCH_DOCK role is never code-derivable (ADR-029b) — a real gate is created with an explicit role.
`location_provisioning` now provisions one default dock (`DOCK-1`, role stamped DISPATCH_DOCK,
`counts_for_planning` false); migration `adr038dk01` seeds it on existing deployments. `GET
/api/transport/docks` lists active docks (read off the role, so a second dock appears automatically).

### 5. Permissions

Actions gate on `DELIVERY / DELIVERY_ORDER`: create sheet on `.create`, scan/bind/close on `.edit`.
Hidden (not disabled) when the user lacks the action, matching the WH cockpit.

## Consequences

- One new BE read + a dock seed; every mutation is an existing endpoint, so departure/fulfilment rules
  stay in one place (ADR-030).
- Multi-dock is already expressible: docks are read off the role, and a second seeded dock needs no code.
- **Deploy gate:** apply `adr038dk01` on RDS so bind-dock has a target (a fresh/ORM-provisioned DB
  already has it via `location_provisioning`).

Links: [[ADR-038 — The Warehouse Dashboard Is an Action Cockpit; Writes Reuse the Existing PO, GR, Pick and Stock Endpoints]] · [[ADR-030 — Fulfilment Is Order-Owned; the Worker Hands Off at Staging, Transportation Owns Delivery]] · [[ADR-029 — Fulfilment Is a Staging→Dock→Ship Seam; the Transport Sheet Carries the Dispatch Dock]] · [[ADR-037 — The Location Dashboard Is a Role-Composed, Read-Only Inventory Projection Assembled by One Registry-Keyed Service]]
