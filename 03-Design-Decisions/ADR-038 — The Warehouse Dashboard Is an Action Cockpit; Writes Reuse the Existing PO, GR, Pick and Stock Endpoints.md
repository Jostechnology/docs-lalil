# ADR-038 — The Warehouse Dashboard Is an Action Cockpit; Writes Reuse the Existing PO, GR, Pick and Stock Endpoints

#decision #module/production #status/building

## Status

**BUILDING (2026-09-16).** Extends [[ADR-037 — The Location Dashboard Is a Role-Composed, Read-Only Inventory Projection Assembled by One Registry-Keyed Service]]: for the **WAREHOUSE** role the location dashboard becomes an **action cockpit** — the same screen now DOES the work, not just shows it. Design approved from the WH cockpit mockup (2026-09-16). Other roles keep the read-only dashboard.

## Context

Main WH is where purchasing and receiving happen. ADR-037's dashboard shows what needs attention (waiting picks, missing-cost lots, negative balances) but makes the user leave to resolve it. The cockpit closes that gap.

Every action already has a shipped, tested endpoint. This is **not** new business logic — it is a new *surface* wired to existing service calls. The one hard rule: **no bespoke write path.** The cockpit calls the same `create_po` / `create_gr` / `confirm_gr` / `picking-requests/approve|reject` / `stock/adjust` / `stock/lot/:id/cost` the dedicated pages call, so PO/GR provenance (ADR-026), reservation and cost rules cannot diverge.

## Decision

**For the WAREHOUSE role the dashboard is an action cockpit. Actions are wired to the existing endpoints — the dashboard never introduces its own write path. A new read panel, `receipts.pending`, feeds the receiving loop; everything else reuses ADR-037 panels.**

### 1. The five v1 actions (locked)

| Action | Endpoint(s) | Flow |
|---|---|---|
| Create PO | `POST /create_po` | full builder modal (supplier + lines) |
| Receive goods | `POST /create_gr` (po_receipts) → `POST /confirm_gr/:id` | one tap "รับ & ยืนยัน" per pending PO |
| Approve / reject pick | `PUT /picking-requests/:id/approve` · `/reject` | inline confirm modal (reverses ADR-037's deep-link, cockpit-only) |
| Set lot cost | `PATCH /stock/lot/:id/cost` | inline modal from a missing-cost alert |
| Adjust stock | `POST /stock/adjust` | modal from a negative-balance alert / toolbar |

Receive uses ADR-026's `po_receipts` (received_qty per line; the counted stock qty is auto-derived by unit conversion, so the operator taps once). Stock transfer and extra-GR are **deferred** (phase 2b).

### 2. `receipts.pending` — the new read panel

Open POs (`po_status = ACTIVE`) that still have a line not `RECEIVED`, newest first, each carrying supplier, an item summary, received/total line counts, total cost, and the **pending line details** the GR modal needs (line id, item, ordered qty, unit, status). It rides the one dashboard endpoint like every other panel; registered for `WAREHOUSE` only. POs are global (not location-scoped), so the panel is meaningful only where receiving happens — hence WAREHOUSE.

### 3. Placement & role split

The cockpit **replaces the ภาพรวม (overview) tab** on the location detail page for the `WAREHOUSE` role. Every other role keeps the read-only ADR-037 dashboard. The FE branches on `location_role`, so the location GET payload now carries it (`location_controller._serialize`), letting the page pick the surface without a second call.

### 4. Permissions & safety

Actions are permission-tree gated; a control the user may not use is **hidden**, not disabled (matches the app's pattern). Writes that hit the ledger (approve, GR confirm, adjust) confirm before firing; the dashboard refetches after. This is operator-mode (logged-in) — no anonymous kiosk writes.

## Consequences

- The cockpit is a thin FE surface over proven endpoints; BE adds only one read panel + `location_role` on the location payload. No migration.
- PO/GR/cost/reservation rules stay in one place — the cockpit cannot drift from the dedicated pages.
- Extending actions later (transfer, extra-GR) is more wiring, not new architecture.

Links: [[ADR-037 — The Location Dashboard Is a Role-Composed, Read-Only Inventory Projection Assembled by One Registry-Keyed Service]] · [[ADR-026 — Stock Is Recorded in the Item's Stock Unit; Goods Receipt Captures Per-PO-Line Purchase Provenance]] · [[ADR-028 — Location Behaviour Is a Role Classifier Backed by a Capability Registry; Code Is Identity, Not Behaviour]]
