# Essential Flows — What Is What

#architecture #status/active

> The one-screen map of how LALIL works. Read this first, then the four flow docs it links.
> The *why* lives in the ADRs (`03-Design-Decisions/`); the data spine lives in
> [[Model — Production Ledger]] (`04-Data-Models/`). This doc is the digest — the current
> flows and the vocabulary, nothing else.

LALIL turns an **Order** into **production** and tracks every step to finished, stored, or
delivered goods. One rule governs everything below:

> **Derive, never stamp.** The `StockMovement` ledger is the single truth. On-hand, produced
> quantity, and "done" are all *computed by summing ledger legs* — never written onto a row.
> A status you can read off a column is either a stored **fulfilment** stage (pack/deliver/store)
> or a cached mirror a single writer keeps in step. [ADR-001, ADR-002, ADR-005]

## The four flows

| Flow | What it covers | Doc |
|---|---|---|
| **BoM & MRP** | what consumes what; sizing the plan; draft → confirm; spawn chain | [[Flow — BoM & MRP]] |
| **Order & Fulfilment** | order → confirm → produce → pack → deliver/close; extras → store | [[Flow — Order & Fulfilment]] |
| **Worker & Console** | who works a run; MyWork vs the floor console; the one produce door | [[Flow — Worker & Console]] |
| **Inventory & Stock** | the ledger; locations; goods receipt; picking; transfer/adjust; cost | [[Flow — Inventory & Stock]] |

## The spine in one picture

```mermaid
flowchart TD
    SRC["Order line / Extra / WIP order<br/>(the requirement)"]
    DEMAND["<b>ProductionDemand</b> — fulfilment account<br/>target = GROSS · fulfilled/done DERIVED"]
    RUN["<b>ProductionRun</b> — produce contribution<br/>planned = netted produce"]
    PICK["<b>PickingRequest</b> — pick contribution<br/>satisfy from existing stock"]
    LEDGER["<b>StockMovement</b> ledger — single truth<br/>PRODUCE · CONSUME · ISSUE · TRANSFER · ADJUST · SCRAP"]
    SEAM{"demand.done?<br/>fulfilled ≥ target"}
    FUL["<b>Fulfilment</b> — STORED on the entity<br/>order: pack → deliver · extra: store"]

    SRC -- "demand-first (created eagerly)" --> DEMAND
    DEMAND -- "MRP sizes (netted)" --> RUN
    DEMAND -- "stock gap" --> PICK
    RUN --> LEDGER
    PICK --> LEDGER
    LEDGER -- "fulfilled = Σ produce + Σ pick" --> DEMAND
    DEMAND --> SEAM
    SEAM -- "no · still producing" --> RUN
    SEAM -- "yes · gate opens" --> FUL
```

**In one line:** an Order line / Extra / WIP order *is* a `ProductionDemand` (the account);
MRP sizes `ProductionRun`s (produce) and the stock-covered remainder is closed by
`PickingRequest`s (pick); both post facts to the `StockMovement` ledger; `fulfilled`/`done`
are derived. When a demand is done, the **fulfilment** spine takes over (pack/deliver, or store).

## Status is two spines that meet once (ADR-011)

- **Produce status — DERIVED.** `run.produced = Σ PRODUCE(ref=run)`; `demand.done = fulfilled ≥ target`.
  Nothing produce-related is stored; the `ProductionScan` is a pure **QR handle** with no status.
- **Fulfilment status — STORED on the entity.** `OrderFulfilment.stage` (pack→deliver) and
  `ProductionExtraItem.extra_stage` (store). `NULL` until the stage physically starts.
- **The seam.** The two never write to each other. They meet only at `demand.done`, where one
  thin listener stamps the coarse `CustomerOrder.status = รอแพ็ค` mirror (so reports can filter it
  in SQL).

## What is what — the entity glossary

| Entity | It is… |
|---|---|
| **ProductionDemand** | the **fulfilment account** — one row per item per source: "owe `target_qty` of item X toward (order \| extra \| WIP \| parent)". `target_qty` is GROSS; `fulfilled`/`done` derived. The thing everything hangs off. [ADR-005] |
| **ProductionRun** | a **produce contribution** to a demand (`run.demand_id`). `planned_qty` is the *netted* produce qty; `produced` is derived from the ledger. Runs at one **stage**. [ADR-001] |
| **PickingRequest** | the one spine for **pulling stock for a purpose** `(ref_type, ref_id)` — a stock-satisfy contribution to a demand, a component pull into a run's pool, a transfer, a spawn withdrawal, or a misc/packaging consumption. [ADR-004/005, ADR-034, ADR-044] |
| **StockMovement** | the **ledger leg** (IN/OUT) over `StockLot`/`StockSerial`, with `qty`, `lot_id`/`serial_id`, `(ref_type, ref_id)`, and a `reason`. Carries **quantity only, never value**. The single truth. [ADR-001] |
| **ProductionStage** | a data-driven work-center row (LAB / PREPARING / PRODUCTION). `execution_flow` decides **dispatch** (who works it, where it surfaces); the rest is data. [ADR-010] |
| **ProductionAssignment** | the assigned-worker key — **keys on the run** (`run_id`); order/extra is derived via `run → demand`. [ADR-009] |
| **ProductionScan** | a **QR handle** — `scan_token` + `scan_kind ∈ {ORDER, WIP_RUN, EXTRA}` + its ref; carries **no status**. The ORDER scan is the order's produce→pack→transport spine. [ADR-011, ADR-032] |
| **OrderFulfilment** | the order-owned home of **fulfilment state** (child of `CustomerOrder`, 1:1): `stage`, `fulfilment_mode` (DIRECT/TRANSPORT), `packed_at`/`delivered_at`. Created lazily at first fulfilment transition. [ADR-030, ADR-045] |
| **ProductionExtraItem** | an ad-hoc produce-extra; sources an extra demand; its `extra_stage` is the **store** chain (never transport). [ADR-011] |
| **WipOrder** | commissions a **standalone build-to-stock** WIP item — a first-class demand source (`source_type = WIP_ORDER`) alongside order/extra/lab. [ADR-043] |
| **BoM** (`m_bom`/`t_bom_line`) | what consumes what (FG → WIP → raw, recursive); MRP's explosion input. [ADR-003] |
| **StockLot / StockSerial** | a lot (carries the one stored cost, `unit_cost`) / an individually-tracked serial unit. [ADR-015, ADR-019] |

## The two orthogonal axes (internalise these)

1. **The Seam Law.** Behaviour that varies *by kind* lives in **one registry keyed by a classifier**,
   fail-closed — never an inline `if kind == …`. Demand sources, produce doors, and location roles
   are all built this way. See [[The Seam Law — How This Codebase Handles Variation]].
2. **Dispatch vs produce-form.** A stage's `execution_flow` decides only *who works the run*
   (shared floor vs assigned worker). *What the run captures* (serial/lot/bulk) is derived from the
   item's `tracking_mode`, independently. Any combination is valid. [ADR-010]

## Deeper references

- [[Model — Production Ledger]] — the authoritative data spine. **Read first for depth.**
- [[The Seam Law — How This Codebase Handles Variation]] · [[Comment Standard — What a Comment Must Earn]] — the two conventions.
- The ADRs in `03-Design-Decisions/` hold every *why*. The flow docs cite them inline.
