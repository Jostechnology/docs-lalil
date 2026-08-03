# Model — Production Ledger

#model #module/production #module/stock #status/active

> The production spine: `ProductionDemand` is the fulfilment account; `ProductionRun` is the produce
> ledger account; produce/consume are `StockMovement` facts tagged `ref=run`; documents post into it;
> order/extra/production status is a projection.

> [!note] Demand layer (ADR-005)
> A `ProductionDemand` row (the persisted MRP requirement line) now sits **above** the run. Runs (produce)
> and picks (stock-satisfy) are uniform **contributions** to a demand; `fulfilled`/`done` are derived from
> them. `run → demand → order/extra` (the run's direct order/extra link is dropped). See
> [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]]. Produced output now
> **parks at the stage floor** (not `WH-MAIN`) and is transferred manually —
> [[ADR-006 — Produced Output Parks at the Stage Floor; Transfer Is Manual]].

## Why This Shape Exists

Production had two execution worlds and two completion engines writing produced qty + status in different places (see [[ADR-002 — Worker Work Posts via One Interface; Status Is a Projection]]). The fix mirrors the proven stock/spawn pattern ([[Spawn Flow]]): a thin **document layer** triggers a single **ledger layer**, and truth is derived from the ledger — never stamped onto rows.

## Diagram — two spines, split at `demand.done` (ADR-011)

The **execution spine** (produce) is *derived* from the ledger; the **fulfilment spine** (pack/transport, store)
is *stored on the entity*. They never write to each other — they meet only at the `demand.done` seam. The
`ProductionScan` is a pure **QR handle** (no status): the order-QR is re-scanned by each department and routes
down to its run.

```mermaid
flowchart TD
    subgraph EXEC["EXECUTION SPINE · produce (derived)"]
        direction TB
        DOC["<b>DOCUMENTS</b> · one posting interface<br/>worker scan · mywork · manual /progress<br/>→ post_production(run_id, qty)"]
        RUN["<b>ProductionRun</b> · produce account<br/>planned_qty (MRP-netted) · demand_id"]
        MV["<b>StockMovement</b> · TRUTH<br/>PRODUCE / CONSUME ref=PRODUCTION_RUN<br/>run.produced = Σ PRODUCE(ref=run)"]
        DOC -- "post (idempotent)" --> RUN
        RUN -- "posts" --> MV
        MV -- "derives run.produced" --> RUN
    end

    SCAN["<b>ProductionScan</b> · QR HANDLE only<br/>scan_token + key(order / extra / WIP-run) + run pointer<br/>NO status — current_stage/packing_stage DROPPED"]
    DEMAND["<b>ProductionDemand</b> · fulfilment account<br/>target_qty = GROSS · ref = order/extra/parent<br/>fulfilled = Σ produce + Σ pick · done — DERIVED"]
    PICK["<b>PickingRequest</b> · pick contribution<br/>demand_id · ISSUE"]
    SEAM{"<b>demand.done?</b><br/>fulfilled ≥ target_qty"}

    subgraph FUL["FULFILMENT SPINE · stored on the entity"]
        direction TB
        OFUL["<b>ProductionOrder.fulfilment_stage</b><br/>(WAITING_PACK*) → PACKING → PACKED → WAITING_DELIVERY → DELIVERED"]
        XFUL["<b>ProductionExtraItem.extra_stage</b><br/>(WAITING_STORE*) → STORING → STORED · Extra GR"]
    end
    OSTAT["CustomerOrder.status = รอแพ็ค<br/>thin listener · reports filter it in SQL"]

    SCAN -. "order → demand → run" .-> RUN
    RUN -- "produce contribution" --> DEMAND
    PICK -- "pick contribution" --> DEMAND
    DEMAND --> SEAM
    SEAM -- "yes · gate opens" --> OFUL
    SEAM -- "yes (extra)" --> XFUL
    SEAM -- "yes · stamp once" --> OSTAT
```

`*` = **derived**, not stored: `WAITING_PACK`/`WAITING_STORE` = `demand.done AND fulfilment_stage IS NULL`; the
first pack/store scan writes `PACKING`/`STORING`. Order vs Extra is **one model on the execution spine** (both
are runs/demands) and diverges **only on the fulfilment spine** into pack/transport vs store chains.

## Layer Walkthrough

| Layer | Entity | Role |
|-------|--------|------|
| Fulfilment account | `ProductionDemand` | the persisted MRP requirement line; `fulfilled`/`done` derived from contributions (runs + picks); owns the order/extra/parent ref |
| Document | worker scan / mywork, manual progress, lot, ProductionScanPage | record *who did what*; post into the ledger; store no balance |
| Produce account | `ProductionRun` | a produce contribution to a demand; the unit of producible work; carries plan + `demand_id` |
| Pick (contribution) | `PickingRequest` | a stock-satisfy contribution to a demand (`demand_id`); its ISSUE counts toward `fulfilled` |
| Ledger truth | `StockMovement` (`StockLot`/`StockSerial`) | the produce/consume facts, `ref=PRODUCTION_RUN` |
| Produce status (derived) | per-run state, `demand.fulfilled/done` | computed from the ledger — never stored on the scan ([[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]]) |
| Fulfilment status (stored) | `ProductionOrder.fulfilment_stage` (pack/transport), `ProductionExtraItem.extra_stage` (store) | the only stored stage; NULL until the stage physically begins; `WAITING_PACK`/`WAITING_STORE` derived |
| QR handle | `ProductionScan` | `scan_token` + key (order/extra/WIP run) + run pointer; **carries no status** (ADR-011) |
| Cross-module stamp | `m_order.status = รอแพ็ค` | the one materialized projection — stamped by a thin listener on the `demand.done` crossing (reports filter it in SQL) |
| Logistics | packing/delivery, Extra GR | downstream documents; `needs_packing = demand.done AND fulfilment_stage IS NULL` |

## Key Derivations

```
run.produced     = Σ StockMovement.qty  WHERE reason = PRODUCE AND ref = (PRODUCTION_RUN, run.id)
run.is_done      = run.produced ≥ run.planned_qty        # planned_qty already MRP-netted
demand.fulfilled = Σ produce(ref = demand's runs) + Σ issue(ref = demand's picks)   # contributions
demand.done      = demand.fulfilled ≥ demand.target_qty  # target_qty = GROSS (true requirement); derived, never stamped
# Over-commit cap (ADR-012) — INCL. in-flight; a new run/pick may not exceed remaining; excess → Extra:
demand.committed = Σ run.planned_qty(non-cancelled) + Σ pick.requested_qty(PENDING+APPROVED, item=demand.item)
demand.remaining = max(0, target_qty − committed)
order.done       = ALL of the order's demands are done   # produce + stock-satisfy both count
extra.stored     = its demand done AND an Extra GR exists
production.phase  = derive_production_status(...)  # reads demands; DRAFT/PLANNING/PLANNED/IN_PROGRESS/DONE
# Two status spines, split at the demand.done seam (ADR-011) — produce DERIVED, fulfilment STORED:
produce.state      = derived from run    # started_at + Σ PRODUCE(ref=run) vs planned_qty — NOT stored on scan
needs_packing      = order.demand.done AND order.fulfilment_stage IS NULL   # WAITING_PACK is derived, not stamped
order.fulfilment   = order.fulfilment_stage   # STORED: NULL → PACKING → PACKED → WAITING_DELIVERY → DELIVERED (first pack-scan writes PACKING)
extra.fulfilment   = ei.extra_stage           # STORED: own chain (… → STORING → STORED); never transport
# Material genealogy (ADR-010) — DERIVED from the ledger, both directions, no detail table:
run.materials_used = StockMovement WHERE reason = CONSUME AND ref = (PRODUCTION_RUN, run.id)   # item + lot_id/serial_id
trace.down         = order line → ProductionOrder → ProductionDemand → ProductionRun → ledger CONSUME/PRODUCE legs
trace.up           = a finished serial's PRODUCE movement → its run → demand → order
```

## Entity Field Notes (target state)

### ProductionDemand (NEW — ADR-005)
| Field | Status | Notes |
|-------|--------|-------|
| `production_id` | **new** | grouping — always set (the demand belongs to a production) |
| `item_id`, `target_qty` | **new** | the persisted requirement line. `target_qty` = **GROSS** (the true requirement) — the *netted* produce qty lives on the run's `planned_qty`; the stock-covered gap closes via a pick. No `stage_id` (stage is 1:1 with the item). |
| `production_order_id` / `extra_item_id` / `parent_demand_id` | **new** | **at most one** ref — order, extra, or parent WIP. An aggregate WIP demand carries **none** (just `production_id`). |
| `fulfilled` / `done` | **derived** | `Σ` produce(ref its runs) + issue(ref its picks); done = `fulfilled ≥ target_qty`; never stamped |

**Created demand-first:** order/extra demands are created **eagerly** at Production creation + extra-add (`target` = ordered qty); WIP demands at **MRP** (they need the BoM explosion). The account precedes the run/pick that satisfies it.

### ProductionRun
| Field | Status | Notes |
|-------|--------|-------|
| `output_item_id`, `stage_id`, `planned_qty` | existing | the plan; `planned_qty` MRP-netted |
| `demand_id` | **new** | the demand this run contributes produce to; `run → demand → order/extra` |
| `production_order_id` / `extra_item_id` | **dropped** | replaced by `demand_id` (ADR-005); demand owns the ref |
| `actual_qty` / stored produced | **derived** | not stamped — `Σ PRODUCE(ref=run)`; cache only if proven |

### PickingRequest
| Field | Status | Notes |
|-------|--------|-------|
| `demand_id` | **new** | the demand this pick contributes stock-satisfaction to (replaces ADR-004's `ref_type=PRODUCTION_ORDER`) |

### StockMovement
| Field | Status | Notes |
|-------|--------|-------|
| `ref_type`/`ref_id` | existing → target | `PRODUCTION_RUN` for both PRODUCE and CONSUME (LOT-flow consume is `PRODUCTION_RUN_LOT`). Worker FG **consume** still refs `PRODUCTION_ORDER`; re-point to the run for clean genealogy ([[ADR-010 — Dispatch and Produce-Form Are Orthogonal; the Worker Surface Is Run-Centric and Data-Driven]]) |
| `lot_id`/`serial_id` | existing | **the material genealogy** — Axis B writes the consumed lot/serial here on each CONSUME leg; the PRODUCE leg carries the output lot/serial. No `t_run_material_detail` — the ledger is the single source of truth ([[ADR-001 — Production Run Is the Production Ledger]]) |
| `(ref_type, ref_id)` index | **target** | add a composite index for genealogy queries (`ref_id` is currently unindexed) |
| FG lot key | **target (deferred)** | ADR-001 target is `FG-RUN{run_id}`; code still keys `FG-PO…`/`FG-EX…` (resolved via the run's demand) — re-key not yet done |

### ProductionScan (ADR-011)
| Field | Status | Notes |
|-------|--------|-------|
| `scan_token` + key (`production_order_id` / `extra_item_id` / `run_id`) | existing | a **QR handle** — one per order/extra (FG/extra), one per WIP run. The order-QR routes down to its run (`order → demand → run`) |
| `current_stage` | **dropped** | produce status is derived from the run; fulfilment status moves to the entity. The scan carries **no status** |

### ProductionOrder (ADR-011)
| Field | Status | Notes |
|-------|--------|-------|
| `fulfilment_stage` | **new** | the stored pack/transport chain: NULL → `PACKING` → `PACKED` → `WAITING_DELIVERY` → `DELIVERED`. NULL until packing physically starts; `WAITING_PACK` is derived (`demand.done AND fulfilment_stage IS NULL`) |

### ProductionExtraItem (ADR-011)
| Field | Status | Notes |
|-------|--------|-------|
| `extra_stage` | existing → **the** fulfilment column | the store / inventory-flow chain (… → `STORING` → `STORED`); **never** transport. Same theme as `order.fulfilment_stage`, distinct vocabulary; gate is `demand.done` (event-summing completion retired) |

### ProductionProgressEvent
| Field | Status | Notes |
|-------|--------|-------|
| `payload_json.produced_quantity` | **DEMOTED** | no longer authoritative; event is a worker/timeline document |
| role | unchanged | append-only **audit timeline** (polymorphic order/extra/run key) — not the status spine (ADR-011) |

## Decisions Captured Here

| ADR | Decision |
|-----|----------|
| [[ADR-001 — Production Run Is the Production Ledger]] | Run is the produce account; output/input are `ref=run` movements; produced derived |
| [[ADR-002 — Worker Work Posts via One Interface; Status Is a Projection]] | One posting interface; status is a projection; logistics downstream |
| [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]] | Demand is the fulfilment account above the run; runs + picks are contributions; `run → demand → order` |
| [[ADR-006 — Produced Output Parks at the Stage Floor; Transfer Is Manual]] | Produce lands at the stage floor; floor→floor / floor→WH transfer is a manual PickingRequest |
| [[ADR-009 — Assignment Targets the Run, the Production-Layer Unit of Work]] | Worker assignment keys on the run, not order/extra; order resolved via `run → demand → order` |
| [[ADR-010 — Dispatch and Produce-Form Are Orthogonal; the Worker Surface Is Run-Centric and Data-Driven]] | `execution_flow` = dispatch only; produce-form derived from `tracking_mode`; material genealogy = run-anchored CONSUME legs (no detail table) |
| [[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]] | scan carries no status (`current_stage` dropped); produce status derived from the run, fulfilment stored on `order.fulfilment_stage` / `ei.extra_stage`; the two spines meet only at `demand.done` |
| [[ADR-012 — A Demand Cannot Be Over-Committed; Excess Is the Extra Path]] | `committed = Σ run.planned + Σ pending/approved pick` (incl. in-flight); new runs/picks hard-capped at `target − committed`; over-production goes via Extra |

## Related

- [[Production — Overview]]
- [[Production Stage Model]] · [[Production Stage Flow]]
- [[Spawn Flow]] — the document/ledger pattern this mirrors
- [[Production Status (derived)]]
- [[ADR-009 — Assignment Targets the Run, the Production-Layer Unit of Work]] · [[ADR-010 — Dispatch and Produce-Form Are Orthogonal; the Worker Surface Is Run-Centric and Data-Driven]]
