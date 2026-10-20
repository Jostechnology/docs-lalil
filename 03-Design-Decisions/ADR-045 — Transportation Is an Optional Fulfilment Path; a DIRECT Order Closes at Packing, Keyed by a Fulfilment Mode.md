# ADR-045 — Transportation Is an Optional Fulfilment Path; a DIRECT Order Closes at Packing, Keyed by a Fulfilment Mode

#decision #module/production #module/transport #status/proposed

## Status

Proposed (2026-10-07). **BUILT on `dev` same day (api `c57f915`, 898 green, migration `adr045fm01` PENDING RDS). BE-only — no FE change: DIRECT orders close at packing, the transport cockpit shows an empty board (dormant).** Exercises — does not reopen — [[ADR-021 — Fulfilment Relocates Stock by Transfer; FG Issues OUT at Delivery]], [[ADR-030 — Fulfilment Is Order-Owned]], [[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]] §3 (the one fulfilment writer), and [[ADR-029 — Fulfilment Is a Staging→Dock→Ship Seam]].

## Context

A new requirement: some operations do not run the **transportation step** — no transport sheet, no dock, no scan-to-route, no depart. The order must still *fully close*, and — the part that is not about status — its finished goods must still **leave inventory**, now that fulfilment moves FG through real transport-staging locations (ADR-021/028/029).

### What the fulfilment machine already is

`progress_service` is the single fulfilment writer (ADR-011 §3) and is **already a per-kind registry**: `FULFILMENT_CHAINS[kind]` / `FULFILMENT_TRANSITIONS[kind]` / `_FULFILMENT_COLUMN[kind]`, with `fulfilment_kind(entity)` dispatching. The NORMAL order chain is:

```
PACKING → PACKED → WAITING_DELIVERY → DELIVERED
                   └── transport: sheet scan (route) + depart (ship)
```

Stock relocation is **transition-owned** (ADR-021), not screen-owned (`_apply_transition_effects`):
- `PACKED` → `on_order_packed`: FG transfers floor → **STAGING** pool (or, for a stock-dispatch order, releases its ADR-025 COMMITTED reservation and stages it).
- `WAITING_DELIVERY` → `on_order_routed`: staging → dispatch dock — **a guarded no-op when no dock is bound**.
- `DELIVERED` → `on_order_delivered`: issues FG **OUT from where it actually sits — dock if bound, else STAGING** (`production_fg_service._dispatch_dock_id_for_order` already falls back to the staging pool).

The decisive fact: **delivery already issues OUT from staging when no sheet/dock exists.** The stock plumbing was built to not assume transport. So "skip transport" needs no new ledger path — only a way for the machine to reach `DELIVERED` from `PACKED` directly.

## Decision

**Transportation is an optional fulfilment path selected by a per-order `fulfilment_mode`. A `DIRECT` order follows a shortened chain `PACKING → PACKED → DELIVERED` and closes at packing; a `TRANSPORT` order keeps the full chain. The mode is set in the service to `DIRECT` and NOT surfaced in the UI — the switch exists for a future per-order opt-in to transport.**

### 1. `fulfilment_mode` on OrderFulfilment

A new column `OrderFulfilment.fulfilment_mode` (`DIRECT` | `TRANSPORT`), default **`DIRECT`**. `order_fulfilment_repository.get_or_create_by_order_id` stamps `DIRECT` on new rows. There is no FE control; flipping an order to `TRANSPORT` is a future service/endpoint, not this ADR.

### 2. The mode selects the chain (no new source-kind leaks out)

`SOURCE_NORMAL` / the chain constants are **local to `progress_service`** (nothing outside references them). A second NORMAL chain is added and selected by mode:

```
ORDER_FULFILMENT_CHAIN          = (PACKING, PACKED, WAITING_DELIVERY, DELIVERED)   # TRANSPORT
ORDER_FULFILMENT_CHAIN_DIRECT   = (PACKING, PACKED, DELIVERED)                     # DIRECT (ADR-045)
```

`can_advance_fulfilment` / `advance_fulfilment` / `fulfilment_stage_of` resolve the chain for a NORMAL entity through its `fulfilment_mode`; EXTRA is unchanged. `fulfilment_kind` still returns `SOURCE_NORMAL` for an OrderFulfilment, so every other reader and the `_apply_transition_effects` NORMAL path are untouched — only the *chain/transition table* varies by mode. The relocation effects (`on_order_packed`/`on_order_delivered`) are the same for both modes; `on_order_routed` simply never fires for DIRECT (its stage is not in the chain).

### 3. A DIRECT order auto-closes at packing — mode-driven, no branch

`PACKED → DELIVERED` is legal **only** in the DIRECT chain. So `production_service.finish_packing`, after advancing to `PACKED`, attempts:

```python
if progress_service.can_advance_fulfilment(of, STAGE_DELIVERED):
    progress_service.advance_fulfilment(of, STAGE_DELIVERED, message=…)
```

For DIRECT this fires `on_order_delivered` (FG OUT from staging + production rollup) and the order closes **at the pack step** — the packer does nothing extra. For TRANSPORT, `can_advance(…DELIVERED)` is False (next legal stage is `WAITING_DELIVERY`), so the auto-close is skipped and transport takes over. The chain decides; there is no `if mode == …`.

### 4. Transport surfaces hide DIRECT orders

`transport_service.get_dispatch_board` filters to `fulfilment_mode == TRANSPORT`, so a DIRECT order (which can never be routed) never appears on the cockpit's awaiting-delivery board. While everything is DIRECT the board is empty and the sheet/scan/depart endpoints lie dormant — not removed, so a future TRANSPORT order lights them back up.

### 5. Migration & backfill

Add the column (NOT NULL, default `DIRECT`). Backfill **existing** rows whose stage is `WAITING_DELIVERY` or `DELIVERED` to `TRANSPORT` — they are mid- or post-transport and must finish on the path they started; every other existing row (and all new rows) is `DIRECT`.

## Consequences

- **Orders close at packing with no transport doc/scan, and stock still leaves** — `on_order_delivered` issues OUT from the staging pool it was staged into at PACKED. No phantom TRANSPORT inventory.
- **Stock-dispatch orders (ADR-004) close too**: their PACKED effect releases the ADR-025 reservation and stages the FG (the same thing the transport scan used to do), and the auto-advance to DELIVERED then issues it OUT. The reservation release no longer depends on a transport scan.
- **The transport feature is intact, just dormant** — a one-field flip re-enables the full chain for an order.
- **New column only; no change to the ledger, the effects, or the demand/cost spines.** The packaging cost allocation (ADR-044) keys on `packed_at`, which DIRECT still stamps — unaffected.
- **In-flight pre-ADR orders are preserved** by the stage-based backfill; they drain on their original path.

## Alternatives considered

1. **Issue FG OUT at PACKED and make PACKED terminal.** Rejected — reopens ADR-021 (issuing at pack draws location-agnostic FIFO and parks goods in a phantom window); unnecessary, since DELIVERED-from-staging already does the right OUT and keeps one issue point.
2. **Globally drop `WAITING_DELIVERY` from the one NORMAL chain.** Rejected — burns the built transport feature (ADR-029/030/039) and makes re-enabling it a code change rather than a field; the mode keeps both paths alive.
3. **A separate "direct close" endpoint/screen.** Rejected — the user's requirement is *fewer* steps; closing at the existing pack action (no new screen) is the whole point. The machine's chain, not a new call site, encodes the skip.
4. **Surface the mode as a UI toggle now.** Deferred — set to DIRECT in the service; a future ADR adds the opt-in control when a real TRANSPORT case returns.

## Open questions

- **Re-enabling transport.** When a per-order TRANSPORT opt-in is wanted, what sets it — order type, customer, a cockpit toggle? Out of scope here; the field + dormant endpoints are ready.
- **ADR-032 order sheet.** Confirm the order-sheet (`ProductionScan scan_kind=ORDER`) lifecycle does not strand a DIRECT order that never gets a transport scan; the OUT and reservation release ride PACKED/DELIVERED, but verify no M2 hold waits on a scan that never comes.
