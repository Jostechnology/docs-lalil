# Production — Architecture

#module/production #status/active

> The full current-state architecture of Production: how an Order (or an Extra) becomes a netted plan, gets **produced** or **satisfied from stock**, and is tracked to finished/stored/delivered goods. This is the depth reference — the ADRs hold the *why*, the focused notes ([[Production Stage Model]], [[Production Status (derived)]], [[Spawn Flow]]) hold more. For the one-screen essential flows + glossary, start at [[Essential Flows]]. Read [[Model — Production Ledger]] for the data spine first.

## The spine

```mermaid
flowchart TD
    SRC["Order line / Extra item<br/>(the requirement)"]
    DEMAND["<b>ProductionDemand</b> — fulfilment account<br/>target = GROSS · fulfilled/done DERIVED"]
    RUN["<b>ProductionRun</b> — produce contribution<br/>planned = netted produce"]
    PICK["<b>PickingRequest</b> — pick contribution<br/>satisfy from existing stock"]
    LEDGER["<b>StockMovement</b> ledger — single truth<br/>PRODUCE / CONSUME / ISSUE / TRANSFER"]
    SCAN["<b>ProductionScan</b> — QR handle (no status)<br/>one per order/extra/WIP-run · routes to its run"]
    PRODUCE["<b>Produce status</b> — DERIVED from the run ledger<br/>(not stored anywhere)"]
    SEAM{"demand.done?"}
    FUL["<b>Fulfilment</b> — STORED on the entity<br/>order.fulfilment_stage · ei.extra_stage<br/>pack → deliver · store (Extra GR)"]

    SRC -- "demand-first: created eagerly" --> DEMAND
    DEMAND -- "MRP sizes" --> RUN
    DEMAND -- "stock gap" --> PICK
    SCAN -. "scan = post to the run" .-> RUN
    RUN --> LEDGER
    PICK --> LEDGER
    LEDGER -- "fulfilled = Σ produce + Σ pick" --> DEMAND
    LEDGER -- "run.produced" --> PRODUCE
    DEMAND --> SEAM
    SEAM -- "no · still producing" --> PRODUCE
    SEAM -- "yes · gate opens" --> FUL
```

**In one line:** an Order line / Extra is a `ProductionDemand` (the account); MRP sizes `ProductionRun`s (produce) and the stock-covered remainder is closed by `PickingRequest`s (pick); both post facts to the `StockMovement` ledger; `fulfilled`/`done` are derived. Status is **two spines meeting at `demand.done`** (ADR-011): produce is **derived** from the ledger, fulfilment (pack/transport, store) is **stored on the entity**; the `ProductionScan` is a pure **QR handle** that routes to its run.

## 1. Demand — the core (the fulfilment account)

A `ProductionDemand` is the persisted requirement line: *"owe `target_qty` of `item_id` toward (order | extra | parent WIP)."* Everything hangs off it.

- **`target_qty` = GROSS** (the true requirement). The *netted* produce qty lives on the run's `planned_qty`; the stock-covered remainder is closed by a **pick**, not silent netting.
- **Ref = at most one** of `production_order_id` / `extra_item_id` / `parent_demand_id`. An **aggregate WIP** demand carries none (just `production_id`) — it's the shared LLC node feeding many parents.
- **`fulfilled` / `done` are derived:** `fulfilled = Σ produce(its runs) + Σ pick(its picks)`; `done = fulfilled ≥ target_qty`. Never stamped.
- **Demand-first timing:** order/extra demands are created **eagerly** at Production creation + extra-add (`target` = ordered qty); **WIP** demands at MRP (they need the BoM explosion). The account precedes the run/pick that satisfies it.
- **`run → demand → order/extra`** — the run's old direct `production_order_id`/`extra_item_id` columns were dropped; the demand owns the ref. See [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]].

## 2. Order & Extra — both are demands

Order and Extra are **one model at the demand**, diverging only downstream:
- **Order line** (product, qty) → an order demand (`production_order_id`). PRODUCTION-stage FG demands are **per order** (one run per order), so each order has exactly one FG run — and **assignment keys on that run** (`run → demand → order`); scan / job-doc resolve the order from the run ([[ADR-009 — Assignment Targets the Run, the Production-Layer Unit of Work]]).
- **Extra** (ad-hoc produce-extra) → an extra demand (`extra_item_id`), created when the extra is added. Same close rule.
- Downstream they split: order → `รอแพ็ค` → pack → deliver; extra → `รอจัดเก็บ` → Extra GR → STORED.

## 3. BoM & MRP — sizing the plan

The **BoM** defines *what consumes what* (FG → WIP → raw). **MRP** explodes it via Low-Level-Code: each item is one node, gross summed across every parent that needs it ([[ADR-003 — MRP Uses Low-Level-Code Aggregation; Planner Is a Flat Per-Item Worksheet]]).

- MRP **nets**: `suggested produce = max(0, gross − on-hand − already-committed)`, where committed = the demand's fulfilment (produced + picked, location-agnostic) + in-flight DRAFT-run remaining. So **produced output (even parked on a floor) and picks both reduce the suggestion.**
- MRP **sizes the runs** (`planned_qty` = the netted suggestion) and creates **WIP demands** (aggregate). The demand `target` stays gross.
- Re-running MRP reconciles against stable demand ids → idempotent (no double-create).

## 4. Runs — the produce contribution

A `ProductionRun` produces qty of an item toward its demand. `run.produced = Σ PRODUCE movements (ref = run)` — derived, never stamped ([[ADR-001 — Production Run Is the Production Ledger]]).

- Execution is decided by **two orthogonal axes** ([[ADR-010 — Dispatch and Produce-Form Are Orthogonal; the Worker Surface Is Run-Centric and Data-Driven]]):
  - **Dispatch** (`execution_flow`) — *who works the run*: **OPERATOR = SHARED_FLOOR** (LAB/PREPARING — worked at the console by whoever is on the floor) vs **WORKER = ASSIGNED** (a specific worker is assigned the run + gets a QR/job-doc + self-scans). This is *all* `execution_flow` decides.
  - **Produce-form** — *what the run captures* — is **data-driven, not a flow**: the output item's `tracking_mode` drives output lot/serial; each consumed material's `tracking_mode` drives its input form (`SERIAL` → scan serials, `LOT` → pick the lot, `BULK` → qty); `required_input` adds machine/employee. The assigned-scan surface is **run-centric**, so FG and WIP share one surface, rendering whatever form the run's data requires.
- Every produce document posts through **one interface** ([[ADR-002 — Worker Work Posts via One Interface; Status Is a Projection]]); produced FG and consumed BoM are `StockMovement`s tagged `ref=(PRODUCTION_RUN, run_id)` — the CONSUME legs carry the **lot/serial of materials used** (run-anchored material genealogy; no detail table).
- Output **parks at the stage floor**, not `WH-MAIN` ([[ADR-006 — Produced Output Parks at the Stage Floor; Transfer Is Manual]]).

> **Fulfilment relocation is now built (supersedes the old §6 warning).** FG no longer issues out
> location-agnostically at packing. Packing **transfers** FG floor → STAGING (`PACKED`); the single
> stock exit (ISSUE OUT) is at **DELIVERED**; extras transfer to `WH-MAIN` at STORED. Fulfilment is
> order-owned (`OrderFulfilment`), and a DIRECT order auto-closes at the pack step while a TRANSPORT
> order routes staging→dock→ship. See [[Flow — Order & Fulfilment]] and
> [[ADR-021 — Fulfilment Relocates Stock by Transfer; FG Issues Out at Delivery, Extras Land in the Warehouse]] ·
> [[ADR-030 — Fulfilment Is Order-Owned; the Worker Hands Off at Staging, Transportation Owns Delivery]] ·
> [[ADR-045 — Transportation Is an Optional Fulfilment Path; a DIRECT Order Closes at Packing, Keyed by a Fulfilment Mode]].

## 5. Picks — the stock contribution

A `PickingRequest` with a `demand_id` satisfies a demand from existing stock (an ISSUE), counting toward `fulfilled`. A demand-satisfy pick (`ref_type = PRODUCTION_DEMAND`) reserves the stock into a **COMMITTED** location. This lets an order or WIP close from stock with **no token run** — the explicit, documented "satisfy from stock" path (the principle of [[ADR-004 — Demand May Be Satisfied From Stock Via Picking, Not Only Production]], realised as a contribution under ADR-005). Component-into-pool picks (`ref_type = PRODUCTION_RUN`) feed a run's working location.

## 6. Park-on-floor & manual transfer (ADR-006)

Produced output parks at its stage's floor. Moving it onward — floor→`WH-MAIN` or floor→floor — is a **manual** `PickingRequest` TRANSFER; there is no auto-routing engine. Packing issues an order's FG **location-agnostically** (from wherever it sits), so a manual transfer is organisational, not a hard gate.

> **Resolved (was a known defect as of 2026-07-26).** The old location-agnostic packing issue was
> the bug [[ADR-021 — Fulfilment Relocates Stock by Transfer; FG Issues Out at Delivery, Extras Land in the Warehouse]]
> was written to fix — **now built**. Packing transfers FG to STAGING and the stock exit moved to
> DELIVERED (per the note in §4). The historical audit/fix-plan notes were archived under
> `01-Architecture/Production/_archive/`.

## 7. Status — two spines, split at `demand.done` (ADR-011)

Status is **two decoupled spines that meet only at the `demand.done` seam** ([[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]]):

- **Produce (derived).** `demand.done = fulfilled ≥ target`; `order.done = all its demands done` (produce + pick both count); per-run produce state derived from the ledger (`started_at` + `Σ PRODUCE(ref=run)` vs `planned_qty`). Nothing produce-related is stored on the scan — **`ProductionScan.current_stage` is dropped**; the scan is a pure QR handle.
- **Fulfilment (stored on the entity).** `ProductionOrder.fulfilment_stage` (`PACKING → PACKED → WAITING_DELIVERY → DELIVERED`) and `ProductionExtraItem.extra_stage` (`STORING → STORED`) — same theme, distinct chains (extra never transports). `fulfilment_stage` is **NULL until packing physically starts**; `WAITING_PACK` is *derived* (`demand.done AND fulfilment_stage IS NULL`), and the first pack-scan writes `PACKING`.
- **The seam.** The produce spine writes only the ledger; the fulfilment spine writes only the entity stage. The lone bridge is a thin listener that stamps `CustomerOrder.status = รอแพ็ค` on the `demand.done` crossing (reports filter it in SQL, so it stays materialized) — it does **not** touch `fulfilment_stage`.
- `production.phase` is derived (**DRAFT** / PLANNING / PLANNED / IN_PROGRESS / DONE — DRAFT is the editable planning sandbox, [[ADR-008 — Iterative Planning Runs on a Draft-Phase Production]]). See [[Production Status (derived)]].

## 8. The ledger — single truth

`StockMovement` (over `StockLot` / `StockSerial`) is the one source of truth. PRODUCE / CONSUME are tagged `ref=PRODUCTION_RUN`; pick ISSUE / TRANSFER are tagged `ref=PICKING_REQUEST`. On-hand balances, `run.produced`, and `demand.fulfilled` are all **projections** of the movement log.

## 9. Operational surfaces (who works what)

| Surface | For | Lens |
|---|---|---|
| **MyWork** | the **assigned** worker (ASSIGNED dispatch) | their own location + scan. *Target (ADR-010): run-centric + form-driven, so FG and assigned-WIP share it.* |
| **Floor/Stage console** (คอนโซลหน้างาน) | SHARED_FLOOR dispatch (LAB/PREP) | the shared floor's stock + every open run there, across productions |
| **Planner console** (`/production/list/<id>`) | the planner (per production) | plan-only — create/confirm runs, add/remove orders, assign; execution lives on the consoles ([[ADR-007 — Planning Is Iterative Until a Line Is Exercised; the Exercised Lock]] · [[ADR-008 — Iterative Planning Runs on a Draft-Phase Production]]) |
| **Supervisor console** | the PRODUCTION boss | all worker-driven runs + assigned workers + scan-stage + KPIs |
| **BoM coverage + readiness** | the planner (per production) | coverage tree (covered by which run/pick) + per-run input readiness |
| **Demands view** | per production | each demand's target/fulfilled/done + "satisfy from stock" |
| **MRP planner** | the planner | the worksheet — "เหลือผลิต" per item → creates runs |

## Entity map

| Entity | Role |
|---|---|
| `ProductionDemand` | fulfilment account; target (gross); owns the order/extra/parent ref; fulfilled/done derived |
| `ProductionRun` | produce contribution to a demand; produces to the stage floor; produced derived |
| `PickingRequest` | pick contribution (stock-satisfy) or component-into-pool pick |
| `ProductionStage` | data-driven work-center: `execution_flow` = **dispatch** (SHARED_FLOOR/ASSIGNED) + `location_mode` + `required_input`; produce-form derived from `tracking_mode` ([[ADR-010 — Dispatch and Produce-Form Are Orthogonal; the Worker Surface Is Run-Centric and Data-Driven]]) |
| `StockMovement` (`StockLot`/`StockSerial`) | the ledger — single truth; CONSUME legs carry material lot/serial genealogy (`ref=run`) |
| `ProductionAssignment` | the assigned-worker key — **keys on the run** (`run_id`); order/extra derived via `run → demand` ([[ADR-009 — Assignment Targets the Run, the Production-Layer Unit of Work]]) |
| `ProductionScan` | a **QR handle** only — `scan_token` + key (order / extra / WIP run) + run pointer; carries **no status** (`current_stage` dropped, [[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]]). One QR per order/extra/WIP run; the order-QR routes down to its run |
| `ProductionProgressEvent` | append-only **audit timeline** (who did what when; polymorphic key order/extra/run) — not the status spine |
| `ProductionOrder.fulfilment_stage` / `ProductionExtraItem.extra_stage` | the **stored fulfilment** chains (pack/transport vs store) — same theme, distinct vocab; `WAITING_PACK`/`WAITING_STORE` derived, NULL until the stage physically begins (ADR-011) |
| `ProductionExtraItem` | an ad-hoc produce-extra; sources an extra demand |
| BoM (`m_bom` / `t_bom_line`) | what consumes what; MRP's explosion input |

## Decisions (ADRs)

- [[ADR-001 — Production Run Is the Production Ledger]] — run is the produce account; output/input are `ref=run` movements; produced derived.
- [[ADR-002 — Worker Work Posts via One Interface; Status Is a Projection]] — one posting interface; status is a projection.
- [[ADR-003 — MRP Uses Low-Level-Code Aggregation; Planner Is a Flat Per-Item Worksheet]] — the netted explosion.
- [[ADR-004 — Demand May Be Satisfied From Stock Via Picking, Not Only Production]] — satisfy-from-stock principle (superseded by ADR-005).
- [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]] — the demand account; demand-first; target = gross.
- [[ADR-006 — Produced Output Parks at the Stage Floor; Transfer Is Manual]] — park-on-floor + manual transfer.
- [[ADR-007 — Planning Is Iterative Until a Line Is Exercised; the Exercised Lock]] — per-line exercised lock; plan vs execute split.
- [[ADR-008 — Iterative Planning Runs on a Draft-Phase Production]] — the DRAFT planning sandbox + confirm.
- [[ADR-009 — Assignment Targets the Run, the Production-Layer Unit of Work]] — assignment keys on the run; order/extra derived.
- [[ADR-010 — Dispatch and Produce-Form Are Orthogonal; the Worker Surface Is Run-Centric and Data-Driven]] — dispatch vs produce-form axes; run-centric form-driven surface; ledger-anchored genealogy.
- [[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]] — scan carries no status; produce derived from the run, fulfilment stored on order/extra; the two spines meet only at `demand.done`.

## Related

- [[Production — Overview]] — the one-screen intro.
- [[Model — Production Ledger]] — the data spine.
- [[Production Stage Model]] · [[Production Stage Flow]] · [[Production Status (derived)]] · [[Spawn Flow]].
