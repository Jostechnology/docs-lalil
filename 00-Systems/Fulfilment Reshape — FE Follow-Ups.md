# Fulfilment Reshape — FE Follow-Ups

The front-end work created by the ADR-030 fulfilment reshape (backend Phases 1–2 + the close
amendment, on `dev` at commits `3ecea95` / `5c8475e`). Hand this to the FE session. Written
2026-08-13. **All backend contracts below are already live on `dev`.**

## The work (all from ground already broken — safe to start now)

### 1. Worker app — remove the delivery surface
Delivery is no longer a worker action (it moved to the Transportation module).
- `GET /api/mywork/delivery` (the delivery queue) and `POST /api/mywork/<id>/confirm-delivery` are
  now **deprecation stubs** — they return a `400` with `"การจัดส่งย้ายไปที่โมดูลขนส่งแล้ว"`.
- **FE:** remove the worker delivery screen / confirm-delivery button. The worker's job ends at
  **PACKED** (packed → placed in staging). Packing UI is unchanged.

### 2. Transport sheet detail — render the ORDER, not the production
The sheet-detail lines currently show `production_no`. The payload already carries the order.
- Each line in `orders[].production_order` has `order_no` and `customer_name` (and `production_no`).
- **FE:** render `production_order.order_no` + `production_order.customer_name` on each line.

### 3. Transport sheet — `/close` now ships, and returns a delivery report
`PUT /api/transport/sheets/<id>/close` was administrative-only; it now **ships every linked order**
(WAITING_DELIVERY → DELIVERED, per-order, failure-isolated) and closes **anyway** on failures.
- Response gained `delivery: { departed: [production_order_id...], failed: [{production_order_id,
  message}...] }` alongside the sheet fields.
- **FE:** the existing close button already triggers shipping (no new call needed). **Surface the
  `delivery` report** — especially `failed` (orders that couldn't ship), so a partial close is
  visible rather than silent. A separate "depart" button is optional (`POST .../depart` exists as an
  alias but is not needed — close does it).

## What is NOT changing (so you can scope confidently)
- Order/stage vocabulary is unchanged (`PACKING → PACKED → WAITING_DELIVERY → DELIVERED`); only who
  drives each transition moved. `CustomerOrder.status` still exists as the coarse mirror.
- Produce/worker flows (assignment, scan, produce, **material picking**, extra **confirm-storage**)
  are untouched.

## Later (NOT now) — Phase 5 will add one FE thing
When multi-dock (ADR-029 b) is eventually built (deferred — needs real docks + a STAGING role), the
transport **sheet-build** form gains a **dispatch-dock picker** (gate 1 / gate 2). That is the only
future FE addition from this reshape, and it will be flagged explicitly when Phase 5 starts. Backend
Phases 3 and 4 (next) are **FE-invisible**.

## Related
`00-Systems/Fulfilment Reshape — Ownership + Transport Plan` · ADR-030 · ADR-029
