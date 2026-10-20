# Flow — Order & Fulfilment

#architecture #module/production #module/order #status/active

> An Order from creation to delivered (or closed): demand → confirm → produce → pack → the DIRECT
> or TRANSPORT fork → delivered. Extras diverge into the store chain. See [[Essential Flows]] for
> the glossary and [[Flow — BoM & MRP]] for how the plan is sized.

## The lifecycle

```mermaid
flowchart TD
    CREATE["Order created<br/>→ ProductionDemand(s) (demand-first)"]
    CONFIRM["confirm_plan<br/>persist runs · mint Order Sheet · hold stock reservation"]
    PRODUCE["Produce / pick to done<br/>FG parks on the stage FLOOR"]
    PACK["finish_packing → PACKED<br/>FG transfers FLOOR → STAGING"]
    FORK{"fulfilment_mode"}
    DIRECT["DIRECT (default)<br/>auto-advance PACKED → DELIVERED<br/>closes at the pack step"]
    TRANSPORT["TRANSPORT<br/>sheet → dock → depart"]
    DELIVERED["DELIVERED<br/>FG ISSUES OUT — the one true stock exit"]

    CREATE --> CONFIRM --> PRODUCE --> PACK --> FORK
    FORK -- DIRECT --> DIRECT --> DELIVERED
    FORK -- TRANSPORT --> TRANSPORT --> DELIVERED
```

## 1. Creation → demand

An order line *is* a `ProductionDemand` with a `production_order_id` ref, created **eagerly** at
Production creation (`target_qty` = ordered gross). Order and Extra are **one model at the demand**,
diverging only downstream. A demand can never be over-committed — the ADR-012 cap governs opening
work; surplus goes through the Extra path. [ADR-005, ADR-012]

## 2. Confirm (`confirm_plan`)

Confirm is the commit point of the planning sandbox ([[Flow — BoM & MRP]] §4). It also:

- **Mints the Order Sheet** — an idempotent `ProductionScan(scan_kind = ORDER)` for **every** order
  on the plan (produced, stock-satisfied, or mixed), so every order owns a `scan_token` now.
  `UNIQUE(production_order_id)` enforces one Sheet per order. Its QR is the single
  produce→pack→transport spine; transport later FKs it. No Sheet is minted for an extra. [ADR-032]
- **Holds** covered stock in the **COMMITTED** reservation (ADR-025) — it is *not* consumed at
  confirm. Consumption happens later at PACKED, so PACKED must fire at real dispatch intent. [ADR-032]

## 3. Produce → done

Produced FG is **born parked on the stage floor** (ADR-006) — moving it onward is a transfer, never
a teleport. **Stock does not leave at produce-done.** The demand's `done` is derived
(`fulfilled ≥ target`). [ADR-021, ADR-006]

## 4. Pack — the worker's terminal act (ADR-030, ADR-021)

The worker/production domain **ends at PACKED**. `finish_packing` advances to PACKED and stops; the
old auto-walk onward was removed. Placing packed goods in staging is the worker's last act. [ADR-030]

- **Stock at PACKED** (the transition-owned `on_order_packed` effect): FG **transfers FLOOR →
  STAGING** (cost-neutral, lot-preserving). *No OUT leg.* Staging legs use `ref_type =
  ORDER_TRANSPORT` so they don't read as a delivery. STAGING is a seeded system location
  (`counts_for_planning = False`), not a stage. [ADR-021, ADR-029]
- **Pure-stock order** (zero runs, nobody ever packs it): `stage_stock_order_for_dispatch` does a
  no-employee `NULL → PACKING → PACKED` advance, releasing its reservation and staging the FG in one
  origin-agnostic move — so staging doesn't vary by kind. A produced/mixed order returns False here
  (it has a run). [ADR-032]

## 5. The fork — DIRECT vs TRANSPORT (keyed by `fulfilment_mode`)

`OrderFulfilment.fulfilment_mode` (NOT NULL, **default DIRECT**) selects the chain. There is **no
`if mode ==` branch** — the per-kind chain decides. [ADR-045]

| | DIRECT (today's live default) | TRANSPORT (built, dormant) |
|---|---|---|
| Chain | `PACKING → PACKED → DELIVERED` | `PACKING → PACKED → WAITING_DELIVERY → DELIVERED` |
| At PACKED | `PACKED → DELIVERED` is legal → auto-closes; **the order closes at the pack step** — no transport doc, dock, scan, or depart | `PACKED → DELIVERED` illegal (next is WAITING_DELIVERY); auto-close skipped, transport takes over |
| Surfaces | never appears on the transport cockpit | cockpit/sheet/scan/depart endpoints drive it |

TRANSPORT is fully built but **dormant**: every new order is DIRECT and there is **no UI to set
TRANSPORT** (a future opt-in). Transport surfaces filter to `fulfilment_mode == TRANSPORT`, so DIRECT
orders never show there. [ADR-045]

## 6. The TRANSPORT path (staging → dock → ship) — dormant

A three-move seam driven by the **transport sheet**, not the packing console. One relocation per
transition: [ADR-029]

1. **PACKED** → FLOOR → STAGING (`on_order_packed`).
2. **WAITING_DELIVERY** → STAGING → the sheet's bound **DISPATCH_DOCK** (`on_order_routed`).
   Triggered by scanning the order's QR onto an **open sheet**. Fail-closed: a WAITING_DELIVERY
   transition with no dock bound **raises**.
3. **DELIVERED** → dock → OUT (`on_order_delivered`), triggered by **close/depart** of the sheet
   (ships every linked order, per-order-committed, failure-isolated).

The **Transport Dispatch Cockpit** (ADR-039, built) is a page in the Transport module. Its
awaiting-delivery board is one read off `OrderFulfilment.stage` (PACKED = ready to load;
WAITING_DELIVERY = on a sheet). Actions reuse the existing sheet endpoints (create sheet, scan order,
bind dock — fail-closed on a non-dock location, close = depart). A default dock `DOCK-1` is seeded.
[ADR-039]

> **As-built (ADR-029):** DELIVERED issues OUT from where goods actually sit — the bound dock, else
> STAGING. With no dock seeded everything ships from staging as before. That staging-fallback is
> exactly what lets a DIRECT order issue OUT from staging with no dock.

## 7. Delivered — the one true stock exit

FG **ISSUES OUT at DELIVERED** (`on_order_delivered`), never earlier. Origin-agnostic: draws the
order's staged FG (bound dock if any, else STAGING; FIFO within scope; idempotent per `(order, item)`;
clamped to on-hand) and unwinds any reservation. The coarse `CustomerOrder.status` mirror rolls to
COMPLETED. [ADR-021, ADR-029]

## 8. Extras diverge — the store chain (not transport)

An extra is a `ProductionExtraItem` with its own `extra_stage` column; its chain ends at **STORED**
(warehouse) and it **never enters transport, never delivers**. At the STORED transition (Extra GR)
the `FG-EX{id}` lot **transfers from the production floor into WH-MAIN** (the GR does the real move,
not paper; an anti-double-count guard keys on the lot). The destination registry routes it: ORDER →
ship OUT to customer, EXTRA → store IN to warehouse, LAB → its own module. [ADR-021, ADR-030, ADR-032]

## Where stock physically moves (summary)

| Step | Movement |
|---|---|
| Produce-done | FG **born/parked on the stage FLOOR** — no ledger exit |
| Confirm | covered stock **held in COMMITTED** reservation (no physical move) |
| PACKED | FLOOR → **STAGING** (transfer); pure-stock order also releases its reservation |
| WAITING_DELIVERY *(transport)* | STAGING → bound **DISPATCH_DOCK** (transfer) — dormant |
| DELIVERED | dock (else STAGING) → **OUT** — the real stock exit |
| Extra STORED | FLOOR → **WH-MAIN** (transfer) |

## Not built / dormant

- **TRANSPORT path** (sheet/dock/scan/route/depart): fully built but **dormant** — no live order
  uses it; no UI sets `fulfilment_mode = TRANSPORT` (deferred to a future ADR). [ADR-045]
- **Partial/split shipment**: `OrderFulfilment` is 1:1 with the order today; multi-shipment is a
  future door, not built. [ADR-030]
- **Cancel/return reversal after PACKED** (reverse the transfer, or a real issue past DELIVERED):
  not built. [ADR-021, ADR-029]

## Decisions

[[ADR-030 — Fulfilment Is Order-Owned; the Worker Hands Off at Staging, Transportation Owns Delivery]] ·
[[ADR-045 — Transportation Is an Optional Fulfilment Path; a DIRECT Order Closes at Packing, Keyed by a Fulfilment Mode]] ·
[[ADR-032 — The Fulfilment Document Is an Order-Owned Sheet Minted at Confirm; Its QR Is the Produce→Pack→Transport Spine]] ·
[[ADR-021 — Fulfilment Relocates Stock by Transfer; FG Issues Out at Delivery, Extras Land in the Warehouse]] ·
[[ADR-029 — Fulfilment Is a Staging→Dock→Ship Seam; the Transport Sheet Carries the Dispatch Dock]] ·
[[ADR-039 — The Transport Dispatch Cockpit Is a Module Page; the Awaiting-Delivery Board Reads Fulfilment Stage and Actions Reuse the Sheet Endpoints]] ·
ADR-011 · ADR-012 · ADR-025
