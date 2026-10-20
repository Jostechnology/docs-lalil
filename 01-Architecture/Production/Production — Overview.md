# Production — Overview

#module/production #status/active

> Turn an Order (or an Extra) into a `ProductionDemand`, satisfy it by producing (`ProductionRun`) or
> picking from stock (`PickingRequest`), and track it to finished/stored/delivered goods — `ProductionDemand`
> is the fulfilment account; the `StockMovement` ledger is the single truth.

> New reader? Start at [[Essential Flows]] — the one-screen glossary + the four flow docs
> (Order & Fulfilment, BoM & MRP, Worker & Console, Inventory & Stock).

## Context

Production is the platform's centre of gravity. It grew several subsystems (MRP, stages, runs, worker scanning, spawn, status) that each solved a slice but drifted apart — most damagingly into two completion engines writing produced qty + status independently (see [[ADR-002 — Worker Work Posts via One Interface; Status Is a Projection]]). The current design consolidates everything onto one ledger.

## How It Works

### Plan — demand-first, then MRP sizes runs
**Demands exist before planning.** An order line / extra IS a `ProductionDemand` (`target` = the ordered **gross** qty), created eagerly at Production creation and extra-add — one per `(item, ref)` where ref is the order, extra, or (for WIP) the parent. MRP then explodes each FG demand through its BoM, adds the **WIP demands** (aggregate, created at MRP since they need the explosion), and **sizes the runs**: a run's `planned_qty` is the *netted* produce qty (`gross − on-hand − in-flight contributions`), while the demand's `target` stays **gross**. The stock-covered remainder closes via a **pick**, not silent netting. So each demand is satisfied by **contributions** — a `ProductionRun` (produce) and/or a `PickingRequest` (stock-satisfy); surplus beyond demand goes through the **Extra** path. MRP must run before assignment. See [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]] and [[Production Status (derived)]] ("MRP gates assignment").

### Stage — where & how a run executes
A run's `stage` (LAB / PREPARING / PRODUCTION, a DB row) decides *dispatch* — `execution_flow`: **OPERATOR = SHARED_FLOOR** (worked at the console by anyone) vs **WORKER = ASSIGNED** (assigned to a worker who self-scans) — plus the working location and required input. The **produce-form** (output serial/lot shape **and** which consumed-material lot/serial to capture) is *derived* from `tracking_mode`, **independent** of dispatch ([[ADR-010 — Dispatch and Produce-Form Are Orthogonal; the Worker Surface Is Run-Centric and Data-Driven]]). See [[Production Stage Model]] and [[Production Stage Flow]].

### Execute — documents post into the run ledger
Workers are assigned (order or extra), scan to open work, and record produced qty. Every produce document — worker scan / mywork, manual progress, lot completion — posts through **one interface** into the run ledger; produced FG and consumed BoM become `StockMovement`s tagged `ref=(PRODUCTION_RUN, run_id)`. Spawn consumption follows the same document→ledger pattern ([[Spawn Flow]]).

### Track — status is derived
A run is DONE when `produced ≥ planned_qty`. A **demand** is DONE when its contributions (produce + pick) reach `target_qty` — derived, never stamped. Order/extra/production status is a **projection** of demand state; a single downstream handler advances logistics. Produced output **parks at the stage floor**, not `WH-MAIN` ([[ADR-006 — Produced Output Parks at the Stage Floor; Transfer Is Manual]]). See [[Production Status (derived)]] and [[Model — Production Ledger]].

### Close — logistics downstream
Order: demand DONE → `รอแพ็ค` → pack → deliver. Extra: demand DONE → `รอจัดเก็บ` → Extra GR → stored. An order satisfied entirely from stock closes on **pick** contributions alone — no token run. Moving parked output to `WH-MAIN` (for packing) or to another floor is a **manual transfer** (`PickingRequest`). These are separate downstream documents, not part of the run state machine.

## Key Design Principles

1. **`ProductionDemand` is the fulfilment account; `ProductionRun` is the produce account.** A demand owns the requirement (item, gross target, order/extra/parent ref); runs (produce) and picks (stock-satisfy) are contributions to it — `run → demand → order/extra`.
2. **Output and input are stock-movement facts** tagged `ref=run`; produced is derived, never stamped.
3. **One posting interface.** Documents record *who did what* and post into the ledger; no inline truth.
4. **Status is a projection** of demand/run state; logistics live downstream.
5. **Order vs Extra is one model at the demand,** diverging only into different downstream documents.

## Key Decisions

- [[ADR-001 — Production Run Is the Production Ledger]]
- [[ADR-002 — Worker Work Posts via One Interface; Status Is a Projection]]
- [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]] (supersedes ADR-004)
- [[ADR-006 — Produced Output Parks at the Stage Floor; Transfer Is Manual]]

## Connects To

- **[[Model — Production Ledger]]** — the central spine. Read first.
- [[Production Stage Model]] · [[Production Stage Flow]] — stage/run/ledger wiring
- [[Production Status (derived)]] — derived status + MRP-gates-assignment
- [[Production — Architecture]] — the full current-state architecture
- [[Spawn Flow]] — the document/ledger pattern, applied to spawn

## Open Questions

- MRP re-run idempotency now reconciles against stable **`ProductionDemand`** ids (ADR-005) — remaining detail: whether re-run tops up a demand's `target_qty` and its DRAFT run's `planned_qty`, or only adds new demands.
- Caching `run.produced` if the on-read `Σ` becomes a list-view perf problem.
- Final disposition of legacy stored fields once projections fully supersede them (`production_step`, `m_order.status` vocab, extra `status` vs `extra_stage`).
- Folding spawn cultivation (`SpawnLot`) into a `LAB`-stage `ProductionRun` (see [[Spawn Flow]] debt).
