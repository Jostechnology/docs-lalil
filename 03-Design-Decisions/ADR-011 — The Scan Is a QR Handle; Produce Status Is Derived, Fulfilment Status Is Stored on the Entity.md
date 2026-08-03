# ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity

#decision #module/production #status/partial

> **Step 3 BUILT 2026-07-27** (`365df7e`, 85 tests). The fulfilment-only transition machine exists: `ORDER: PACKING → PACKED → WAITING_DELIVERY → DELIVERED` and `EXTRA: STORING → STORED`, both generated from one chain tuple so they cannot drift, with `advance_fulfilment(entity, to_stage)` the single validated writer that ten guards across four files now route through. `_is_valid_transition`, `_PACKING_OR_LATER`, `_PACKED_OR_LATER` and the produce half of `ALLOWED_TRANSITIONS` are retired; `next_actions` (a live FE field computed from the old table) is preserved behind `produce_form_actions()` and pinned by a parity test. `WAITING_PACK`/`WAITING_STORE` are **not** states of either table — the column physically cannot be given those values through the machine (§4).
>
> This unblocked [[ADR-021 — Fulfilment Relocates Stock by Transfer; FG Issues Out at Delivery, Extras Land in the Warehouse]], which hangs its stock relocation off `advance_fulfilment` so the move happens once per transition regardless of which call site drove it.
>
> **Still open — step 4.** `progress_service.project_extra_done` writes `ei.extra_stage = WAITING_STORE`, materialising a stage §4 says must be derived. The order side is clean (`WAITING_PACK` is never stored); the extra side is not. Removing that write needs step 4's replacement in place, so the machine simply refuses to participate. Also outstanding: `pdf_service` writes `"STARTED"` onto `extra_stage` at QR scan — a produce-era marker on the fulfilment column, and the remaining reason that column is dual-purpose.

## Status

Accepted

## Context

`ProductionScan.current_stage` is a **god-object welding two unrelated lifecycles** into one stored column:

```mermaid
flowchart LR
    subgraph PE["produce execution"]
        direction LR
        G[GENERATED] --> S[STARTED] --> IP[IN_PROGRESS] --> WP[WAITING_PACK]
    end
    subgraph FL["fulfilment logistics"]
        direction LR
        PK[PACKING] --> PD[PACKED] --> WD[WAITING_DELIVERY] --> DV[DELIVERED]
    end
    WP --> PK
    classDef der fill:#eef,stroke:#66c
    classDef sto fill:#efe,stroke:#393
    class G,S,IP,WP der
    class PK,PD,WD,DV sto
```

One column, two concerns: **produce execution** (blue) is *per-run · already derivable from the ledger* — it should be derived, not stored; **fulfilment logistics** (green) is *order/demand-level* and genuinely stored. ADR-011 cuts the weld at the `WP → PK` boundary (`demand.done`).

The left half (produce) is **per-run** and, since [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]], already a *derivation* of the ledger (`run.produced = Σ PRODUCE(ref=run)`). Storing it on the scan is a second, drifting truth — exactly the duplicate-engine defect [[ADR-002 — Worker Work Posts via One Interface; Status Is a Projection]] set out to kill, still alive in `_auto_complete_order_if_done` / `_sum_produced` (event-payload summing) and `project_order_done`.

The right half (pack/transport, and for extras store/inventory-flow) is **order/demand-level and cannot be run-centric**: one FG order is fulfilled by N runs + M picks (ADR-005), so you pack the *order*, not a run; packing isn't a `ProductionStage` and transforms nothing.

The fuse caused the same symptoms as ADR-002: scattered status writers, and a `WORKER`-flow path (mywork) treated as if "scanning" were a property of the WORKER dispatch, when scanning is just one **capture form** (the other is the OPERATOR lot) — both should post to the run and read status out of it ([[ADR-010 — Dispatch and Produce-Form Are Orthogonal; the Worker Surface Is Run-Centric and Data-Driven]]).

Three facts make a clean split cheap now:

- **The work-unit is atomic.** Workload balancing assigns *whole* orders to workers — an order **never splits** across workers (two orders of workload 1000 and 1, two workers → one worker gets the 1000-order, the other the 1-order). So **one QR per order** (and per extra), and FG order ↔ FG produce run is **1:1**. ([[Production assignment rule]].)
- **The demand account already gates completion.** `demand.done = fulfilled ≥ target` aggregates *all* contributing runs + picks, so it is the run-cardinality-agnostic "produce finished" signal — true whether an order has one run (FG) or an extra is split across several.
- **The fulfilment-on-the-entity pattern is half-built.** Extras already store their lifecycle on `ProductionExtraItem.extra_stage` (`PENDING…STORED`); only FG was left on the scan.

## Decision

**Split the scan god-object along the `demand.done` seam. The scan becomes a pure QR handle that carries no status; produce status is derived from the run; fulfilment status is stored on the work-entity. The two spines never write to each other — they meet only at the seam.**

### 1. The scan is a QR handle, not a status

`ProductionScan` keeps only its physical role: the `scan_token` (the QR on the job-doc), its key (one per **order**, per **extra**, or per **WIP run**), and the run pointer for genealogy. **`current_stage` is dropped.** One QR per order/extra (FG/extra); one per run (WIP). The QR is keyed to the order but **routes down to its run** (`order → demand → run`) for execution and genealogy.

The QR is **dumb**; the lifecycle routes it. The same physical sheet is scanned by produce *and* by packing/transport — see §4.

### 2. Produce status is DERIVED from the run

The produce sub-states (`GENERATED / STARTED / IN_PROGRESS / done`) are **no longer stored**. They are computed from the run: assigned + `started_at` + `Σ PRODUCE(ref=run)` vs `planned_qty` (today's `effective_run_status`). This finishes [[ADR-002 — Worker Work Posts via One Interface; Status Is a Projection]] for FG and closes [[ADR-010 — Dispatch and Produce-Form Are Orthogonal; the Worker Surface Is Run-Centric and Data-Driven]] Step 4 for FG (the FG produce sheet stops being order-keyed for *status*; it routes to the run like WIP already does).

### 3. Fulfilment status is STORED on the entity

A new column **`ProductionOrder.fulfilment_stage`** holds the pack/transport chain; the existing **`ProductionExtraItem.extra_stage`** holds the store chain. Symmetry: *order ↔ `fulfilment_stage`*, *extra ↔ `extra_stage`*. The `ALLOWED_TRANSITIONS` machine in `progress_service` **shrinks to fulfilment-only**:

```mermaid
flowchart LR
    subgraph O["Order — fulfilment_stage"]
        direction LR
        OWP["WAITING_PACK*"] --> OPK[PACKING] --> OPD[PACKED] --> OWD[WAITING_DELIVERY] --> ODV[DELIVERED]
    end
    subgraph X["Extra — extra_stage"]
        direction LR
        XWS["WAITING_STORE*"] --> XST[STORING] --> XSD[STORED]
    end
    classDef der fill:#eef,stroke:#66c,stroke-dasharray:4 3
    classDef sto fill:#efe,stroke:#393
    class OWP,XWS der
    class OPK,OPD,OWD,ODV,XST,XSD sto
```

`order ↔ ProductionOrder.fulfilment_stage` (pack → transport); `extra ↔ ProductionExtraItem.extra_stage` — its **own chain, never transport**. `*` = **derived** (§4), not stored: `WAITING_PACK`/`WAITING_STORE` = `demand.done AND fulfilment_stage IS NULL`; the green nodes are the only **stored** stages, written by the first pack/store scan.

Same **theme** (derived-produce → entity-stored-fulfilment), **distinct chains**: an extra follows its own store / inventory-flow vocabulary, **never** transport, and may grow its own flow later. Don't force the extra through the order's enum.

### 4. `WAITING_PACK` is derived; `fulfilment_stage` is NULL until packing begins

`fulfilment_stage` starts **NULL** and is written only when packing **physically starts**. "Needs packing" is the *computed* join of the two spines:

```
needs_packing(order) = demand.done AND order.fulfilment_stage IS NULL
```

The **first pack-scan** writes `PACKING`. There is **no produce-side trigger** into the fulfilment spine — the produce code writes only the run ledger; the fulfilment code writes only `fulfilment_stage`. `project_order_done`, `_auto_complete_order_if_done`/`_auto_complete_extra_if_done`, and the `_sum_produced`/`_extra_total_*` event-summing all **delete**; `demand.done` already absorbs picks (ADR-005), so the proportional-stock net math goes with them.

**One exception — the cross-module order-status stamp.** `CustomerOrder.status = รอแพ็ค` is read *outside* production and **filtered in SQL** (`report_service`, `order_repository`), so it must stay materialized. A **thin eager listener** stamps **only** `CustomerOrder.status` on the `demand.done` crossing — it does **not** touch `fulfilment_stage`. That single stamp is production honoring its contract to the Order module; the two internal spines stay decoupled.

### 5. The progress event log is unchanged in role

`ProductionProgressEvent` remains the append-only **audit timeline** (polymorphic key order/extra/run; `run_id` already added). It records *who did what when*; it is not the status spine and never was authoritative for produced qty (ADR-002 demoted `payload_json.produced_quantity`).

## Consequences

- **Good:** the duplicate produce-status truth is gone — produce status is read from the run, one place; the scan can't drift from the ledger.
- **Good:** the two spines are genuinely decoupled — produce writes the ledger, fulfilment writes the entity, and they meet only in a derived worklist query. `WORKER` stops being "the scanning flow"; scan and lot are just two capture forms (ADR-010 realized).
- **Good:** FG and extra fulfilment share one shape but keep independent chains — extra can evolve its own (store / inventory-flow) without disturbing orders.
- **Good:** fewer writers — `project_order_done` + both auto-complete engines + the event-summing helpers delete; one thin order-status listener remains.
- **Tradeoff:** every reader of `scan.current_stage` for *produce* progress (FE worklists, `get_production_detail`, supervisor/console views) must repoint to the derived run status. Real surface area — this is the load-bearing part.
- **Tradeoff:** a migration that adds `ProductionOrder.fulfilment_stage`, **backfills** in-flight scans (`current_stage ≥ WAITING_PACK` → `fulfilment_stage`; the rest → NULL), then drops `scan.current_stage`. A cutover window where both shapes coexist until callers move.
- **Supersedes:** the scan/status portions of [[ADR-002 — Worker Work Posts via One Interface; Status Is a Projection]] (its single-downstream-writer becomes the thin order-status listener; its "logistics downstream" principle stands) and closes ADR-010 Step 4 for FG.

## Sequencing

1. This ADR + add `ProductionOrder.fulfilment_stage`; reuse `ProductionExtraItem.extra_stage`.
2. **Derive produce status** — repoint all `scan.current_stage` produce reads to the run derivation (`effective_run_status` / `derive_production_status`). Test-first; no current coverage.
3. **Fulfilment-only transition machine** — shrink `ALLOWED_TRANSITIONS`; first pack/store scan writes the entity stage; `WAITING_PACK`/`WAITING_STORE` computed.
4. **Thin order-status listener** — stamp only `CustomerOrder.status` on `demand.done`; delete `project_order_done` + auto-complete engines + event-summing.
5. **Migration** — backfill `fulfilment_stage`, drop `scan.current_stage`.

## Related

- [[ADR-002 — Worker Work Posts via One Interface; Status Is a Projection]] — superseded in part (scan/status writers)
- [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]] — `demand.done` is the seam
- [[ADR-009 — Assignment Targets the Run, the Production-Layer Unit of Work]] — run is the work-unit; order resolved via `run → demand → order`
- [[ADR-010 — Dispatch and Produce-Form Are Orthogonal; the Worker Surface Is Run-Centric and Data-Driven]] — this closes its Step 4 for FG
- [[Model — Production Ledger]] · [[Production — Architecture]] · [[Production Status (derived)]]
- [[Production assignment rule]] — the order-is-atomic rule
