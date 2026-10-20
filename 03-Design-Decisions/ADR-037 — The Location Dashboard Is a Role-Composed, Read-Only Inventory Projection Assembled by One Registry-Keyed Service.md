# ADR-037 — The Location Dashboard Is a Role-Composed, Read-Only Inventory Projection Assembled by One Registry-Keyed Service

#decision #module/production #status/built

## Status

**BE + FE BUILT (2026-09-15/16), uncommitted on `dev`.** 834 green. No migration — pure read surface.
Now composes **four roles**: `WAREHOUSE` and `FLOOR` (incl. LAB) get the full panel set;
`STAGING` (Transport pool) gets stock + flow, no picking; `RESERVATION` (COMMITTED) is watch-only.
`EMPLOYEE` is intentionally unregistered (redirects to MyWork); `DISPATCH_DOCK` and the
Transport-specific ops (sheets, awaiting-delivery kanban) and reservation-by-demand grouping are the
deferred **special-ops** depth, a later ADR. Design brief + wireframes: the Location Dashboard artifact
(2026-09-15). This applies the
[[ADR-028 — Location Behaviour Is a Role Classifier Backed by a Capability Registry; Code Is Identity, Not Behaviour]]
role classifier to a **read** surface, the same way ADR-028/ADR-023 apply a registry to behaviour.

**Built (BE):** `location_dashboard_service.py` (`PANEL_REGISTRY`, `build`, `version`);
`GET /api/location/<id>/dashboard` + `/dashboard/version` in `location_controller.py`; location-scoped
reads in `stock_repository.py` (`recent_movements_at_location`, `movement_series_at_location`,
`sku_count_at_location`, `negative_balances_at_location`, and the shared `_loc_direction_predicates`);
`location_id`/`direction` filter + `pending_summary_at_location` on `picking_request_service.py`. Tests:
`tests/test_adr037_location_dashboard.py`.

## Context

Workers on the floor want a standing screen — often a wall display — that answers, at a glance, *what
is going on at this location*: what needs action, what is moving, what is sitting here. The customer
framed it as a screen they open and keep open, sometimes acting from it.

Two traps to avoid up front:

1. **A page per location kind.** A warehouse screen, a lab screen, a transport screen built as three
   bespoke pages is exactly the `if kind == …` fan-out the Seam Law kills. Location behaviour is
   already a role classifier ([[ADR-028 — Location Behaviour Is a Role Classifier Backed by a Capability Registry; Code Is Identity, Not Behaviour]]);
   the dashboard must compose off that same classifier.
2. **Scope creep into production and purchasing.** The dashboard is keyed to a **location**, not to a
   production floor. Open production runs, a lab work queue, "open a run" — these belong to the *stage/
   floor* surfaces ([[ADR-018 — LAB Work Is Ordered Through a LabOrder; Gated Stages Cannot Be Opened Directly]],
   the stage console), not to a location dashboard. Reorder points, min-stock and purchasing are the
   **buy side** — also out. The dashboard is **pure inventory**.

### What the ledger already gives us for free

Every panel but the dashboard-assembly itself reads existing projections — nothing new is stored:

- On-hand: `stock_repository.lot_balances_at_location`, `serial_lot_balances`, `on_hand_by_item_location`.
- Movements: `t_stock_movement` is the append-only ledger; balances are its projection. A location's
  in/out feed and volume are a filter + a group-by on it.
- Waiting picks: `PickingRequest` (status `PENDING`) already carries `source_location_id` /
  `destination_location_id`; only a location filter on `list_requests` is missing.
- Hygiene: `stock_repository.lots_missing_cost` already flags cost-less lots (ADR-017).

### The transfer-panel correction

The design brief proposed a `transfers.pending` panel. There is **no pending-transfer entity**:
`stock_service.transfer` / `transfer_lot` / `transfer_serial` post to the ledger **immediately**, with
no waiting state. The only "stock is waiting to move to/from here" concept in the system is the
`PickingRequest`, which the `pr.waiting` panel already owns. So `transfers.pending` is **dropped**;
completed transfers appear as history in `movements.recent` (reason `TRANSFER`), and pending moves are
the picking-request queue. This is a fail-closed-by-honesty call: a panel with no source is not built.

## Decision

**The location dashboard is one read-only endpoint, `GET /api/location/<id>/dashboard`, backed by one
service that resolves the location's `location_role` and composes its panels from a single
role→panel-builders registry. Every panel is a projection of existing stock/ledger/picking reads; the
service stores nothing and mutates nothing. An unregistered role returns an explicit
`{supported: false}`, never a defaulted set of panels.**

### 1. One registry, keyed by the ADR-028 role

`location_dashboard_service.PANEL_REGISTRY` maps a `LocationRole` to an ordered list of panel builders.
v1 registers `WAREHOUSE` only. The role is resolved through `location_role_registry.resolve_role(loc)`
— the same classifier readers already dispatch on. Adding `FLOOR` / `STAGING` / `RESERVATION` later is
adding a registry row, not editing the assembler.

**Fail-closed.** A role absent from the registry returns `{"role": role, "supported": false,
"panels": {}}`. This is explicit ("no dashboard for this role yet"), never a silent fall-through to a
default panel set — the exact bug the Seam Law forbids. The FE renders its `fallback.unknown` panel
from that flag.

### 2. The WAREHOUSE panel set (v1)

- **`pr.waiting`** — `PickingRequest`s with status `PENDING` whose destination **or** source is this
  location, oldest-first, with age. The one act-surface: approve/reject **deep-link** into the
  existing picking-request confirm flow (lot/serial overrides + validation stay in one place); no
  inline ledger write from the dashboard.
- **`stock.onhand`** — lots (`lot_balances_at_location`) + serial batches (`serial_lot_balances`)
  currently at this location.
- **`movements.recent`** — the ledger feed touching this location, most-recent-first, each event
  classified `IN` / `OUT` **relative to this location** (see §3). Includes transfers as history.
  **Serial legs sharing one source event** (a lab producing 30 spawn serials in one run —
  same `ref_type`/`ref_id`/`item`/`reason`/`direction`) **collapse into a single grouped row** carrying
  the count and the serial list, expandable in the UI, so a batch is one line, not thirty. Non-serial
  movements stay individual. Grouping is done in the service over a bounded raw scan (`FEED_RAW_CAP`).
- **`movement.reason_mix`** — a donut of movement **event counts** by reason over the trend window
  (unit-agnostic, so mixing units is never misleading). One of the 2–3 visualizations the surface wants.
- **`pr.by_ref`** — a donut of PENDING picks touching this location grouped by `ref_type`
  (MYWORK / PRODUCTION_RUN / …), so what's driving demand on the location reads at a glance.
- **`movement.trend`** — in-qty vs out-qty per day for the last N days, in each item's **base unit**,
  bucketed by **Asia/Bangkok calendar day** (`bangkok_now`).
- **`stock.alerts`** — inventory hygiene only: lots missing cost (`lots_missing_cost`) + **negative**
  balances (a physically-impossible qty < 0 that flags a ledger error). **No ageing / days-on-hand**
  and **no low-stock/reorder** — both deliberately cut.
- **`serial.batches`** — serial/lot batches present + their state. Spawn-phase enrichment is deferred
  (phase is derived from serial genealogy + the BoM chain, [[ADR-035 — A Spawn Recipe Is an N-Phase Chain of Independent WIP Items; a Setup Wizard Generates the Items and BoMs, the Spine Runs Them]] — no single read yet).

The KPI header derives from the same reads: waiting-PR count + oldest age; SKU count on hand; today's
in/out; alert count.

### 3. Movement direction is relative to the location, and dedupes the double-entry

The ledger writes transfers as **double entries** for BULK/LOT (an `OUT` leg and an `IN` leg that both
carry `from=source, to=dest`) and a **single entry** for SERIAL (one `direction='OUT'` leg carrying the
move in both ends) — the shapes documented on `stock_repository.net_at_location_by_ref`. Reusing that
same predicate, a movement is, **at this location**:

- **IN (arrived)** when `to_location_id == loc AND (direction == 'IN' OR serial_id IS NOT NULL)`;
- **OUT (left)** when `from_location_id == loc AND direction == 'OUT' AND (to_location_id IS NULL OR
  to_location_id != loc)`.

Any leg that matches neither is the mirror of a counted leg and is dropped — so a transfer contributes
exactly one classified event per involved location, and daily volume never double-counts. This rule is
the single source of "movement direction at a location" for both the feed and the trend.

### 4. Read-only, and cheap to poll

The service returns a plain dict (mirrors `order_service.get_dashboard_by_date_range`); the controller
`jsonify`s it under `@verify_required`. No writes, no session mutation. Realtime is **polling**, not
sockets — Gunicorn's sync workers would starve holding one connection per always-on wall screen. A
light `GET /api/location/<id>/dashboard/version` (a max-id / max-updated fingerprint) lets a poll
304-short-circuit when nothing changed. v1 runs **operator mode** (logged-in); no anonymous kiosk, so
the deep-linked act flows are always available.

### What is NOT in scope

- Production runs / progress, lab work queue, "open a run" — the stage/floor surfaces own these.
- Reorder point, min-stock, purchasing — the buy side.
- Ageing / days-on-hand alerts.
- `transfers.pending` — no such entity (§ transfer correction).
- Transport-specific ops (sheets, awaiting-delivery kanban) and reservation-by-demand grouping — the
  special-ops depth; `STAGING`/`RESERVATION` ship as inventory surfaces only. `DISPATCH_DOCK` unbuilt.

## Consequences

- The dashboard is a thin read projection: almost all data comes from existing repository functions,
  so the new surface area is one service + one controller + a few location-scoped repo reads (recent
  movements, daily in/out series, SKU count, negative balances) + the `location_id`/`direction` filter
  on `list_requests`. No new tables, no migration.
- Extending to a new role is a registry row; the assembler and controller never change.
- The movement-direction rule is stated once and shared, so the feed and the trend can never disagree
  about whether a transfer was an in or an out at a given location.

Links: [[ADR-028 — Location Behaviour Is a Role Classifier Backed by a Capability Registry; Code Is Identity, Not Behaviour]] · [[ADR-025 — Stock Coverage Is a Promise; It Must Be Reserved by a Pick, Not Merely Netted]] · [[ADR-017 — Transfer Is Cost-Neutral; Adjustments Are Derived Gain-Loss Lines Valued at Lot Cost]] · [[The Seam Law — How This Codebase Handles Variation]]
