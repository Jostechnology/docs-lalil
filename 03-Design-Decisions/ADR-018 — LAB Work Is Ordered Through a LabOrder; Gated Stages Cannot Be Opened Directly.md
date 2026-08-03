# ADR-018 — LAB Work Is Ordered Through a LabOrder; Gated Stages Cannot Be Opened Directly

#decision #module/production #module/lab #status/unverified

## Status

Accepted — backend BUILT (2026-07-08, uncommitted on dev; suite 192 green). Delivered: `ProductionStage.open_mode` gate + MRP suggest-only (`gated` flag on worksheet rows); `LabOrder`/`LabOrderLine` + `/api/lab-orders` (create/update/confirm/cancel/delete); `ProductionDemand.lab_order_id` (4th exclusive ref); GR destination `location_id` (NULL = main WH); FLOOR-LAB seeded by migration. Three migrations off `b7e2f6a4d1c9`: `a3c5e7f9b1d2` (open_mode) → `b4d6f8a0c2e4` (lab order) → `c5e7a9b1d3f5` (lab inbound). E2E proof: `tests/test_adr018_e2e_lab_chain.py`. **Pending:** run migrations on RDS + `flask seed` (LAB/LAB_ORDER permission modules added to seeds/permissions.yml).

FE BUILT (2026-07-08, lalil-web uncommitted): LAB module (`/lab/orders` list + detail w/ derived per-line progress, create modal), menu + LAB/LAB_ORDER permission wiring, planner "สั่งผ่าน Lab Order" lock badge on gated rows (BE sends `stage_gated` on LLC nodes), GR destination-location dropdown. Spawn lots page was already retired by ADR-014 FE cut.

Proposed (2026-07-07). Supersedes the **orchestration** half of [[ADR-014 — Spawn Cultivation Is a LAB Run; Serial WIP Output Is Lot-Finalized|ADR-014]] (MRP auto-opening aggregate LAB runs). ADR-014's **ledger mechanics** — OPERATOR lot-finalize, `receive_serials` mint at the LAB floor, receipt = floor→warehouse transfer, `spawn_ledger_bridge` — stay in force and are reused as-is.

## Context

ADR-014 unified spawn cultivation into the generic `ProductionRun`: MRP sees a spawn shortage and auto-creates an aggregate LAB draft run, opened and worked from the generic run surface. Built and committed.

In practice LAB is not a generic work-center that planners open runs at. It is a semi-autonomous department:

- LAB work is initiated deliberately by lab staff ("cultivate batch X"), not implicitly by an MRP sweep.
- The LAB floor behaves as **its own stock**: it raises its own purchase requests and receives goods (GR) directly to the LAB floor, consumes from that pool, and only later pushes finished WIP (spawn serials) into the main warehouse.
- Opening a LAB run from the generic create-run endpoint or the MRP generate step bypasses the department's own ordering discipline.

The architecture already has the slot for this: [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions|ADR-005]] models demand as a polymorphic fulfilment account (`production_order_id | extra_item_id | parent_demand_id | none`), with runs as contributions. A LabOrder is simply a **new demand source**, not a parallel accounting system.

## Decision

**LAB work is initiated by a `LabOrder` document in a dedicated LAB module. Confirming a LabOrder opens a `ProductionDemand` (new exclusive ref `lab_order_id`) and the LAB run(s) that contribute to it. Stages flagged as gated (LAB) cannot have runs opened through the generic create-run path or MRP generate — MRP becomes suggest-only for them. The LAB floor is a first-class stock location: inbound via its own PR→GR received directly to `FLOOR-LAB`, consumption from that pool, outputs minted at that pool, and pushed to the main warehouse by the existing floor→warehouse transfer.**

### 1. LabOrder feeds ProductionDemand (no parallel account)

`LabOrder` (header + lines; one line = one output item + planned qty) is a document. On **confirm**, each line opens a `ProductionDemand` with `lab_order_id` as its ref — the fourth exclusive ref alongside order/extra/parent, `production_id` NULL (LAB work is not owned by a production). Runs contribute to that demand exactly as ADR-005 prescribes; fulfilled/done stay derived. Projection (ADR-013), cost (ADR-015), genealogy read LAB work with zero new read paths.

**Confirm opens ONLY the account — never a run** (revised 2026-07-08; the first build auto-opened one draft run per line, which conflated account with contribution). Runs are opened at the **LAB console** from its work queue (`GET /api/lab-orders/open-demands`: CONFIRMED lab demands with ADR-012 remaining > 0): the operator picks ONE demand, sets a qty ≤ remaining, and opens the run when actually ready to work. One run = one demand (`run.demand_id` is a single FK — a run can never span lab orders); several batch runs per demand are natural.

### 2. Gated stages: runs open only through their module

`ProductionStage` gains an open-mode flag (e.g. `open_mode = 'PLANNER' | 'MODULE'`). LAB is `MODULE`:

- `create_run` rejects a gated-stage run unless it carries a demand whose ref is a **CONFIRMED** LabOrder (2026-07-08 scrutiny fixes: a cancelled/draft order's surviving demand row is history, not capacity; and — generic guard, all demand types — the run's `output_item_id` must equal the demand's `item_id`, else a run for item B could credit item A's account and ride the gate).
- MRP `generate_runs` skips gated stages entirely; the planner worksheet still **shows** the shortage line (suggest-only) so visibility is not lost — the action moves to the LAB module.
- **The module owns the execution surface too** (2026-07-08): gated stages are excluded from the generic floor console; the LAB module carries its own console (`/lab/console`, permission `LAB_CONSOLE`) — same generic console component, locked to MODULE stages. The line is *execution vs visibility*: LAB runs stay read-only-visible in the run list, supervisor overview, MRP worksheet, cost and genealogy.

### 3. LAB floor is its own stock

`FLOOR-LAB` is seeded explicitly (no lazy creation). Inbound:

- **Own PR→GR**: GoodsReceipt gains a destination location; a LAB-scoped GR receives purchased inputs directly to `FLOOR-LAB` (today GR always lands at the main warehouse).
- Transfers WH→FLOOR-LAB remain possible but are not the primary feed.

Runs/lots consume inputs from the `FLOOR-LAB` pool. Outputs (spawn serials, any LAB WIP) mint at `FLOOR-LAB` per ADR-006/ADR-014. "Push into the main ledger" is already true at mint (one ledger, location=FLOOR-LAB); the **hand-off to the main warehouse** is the existing manual floor→warehouse serial transfer (`SpawnReceipt` / `move_serials`).

### 4. Keep ADR-014 ledger mechanics

No rebuild of: OPERATOR lot-finalize flow (`production_lot_service`), serial mint (`stock_service.receive_serials`), `spawn_ledger_bridge.resolve_spawn_item`, receipt-as-transfer, the ADR-014 data migrations. Only the *opening* of LAB runs changes.

## Consequences

- **Good:** LAB gets a real module boundary — deliberate ordering, own inbound stock, own console — without forking the ledger or the fulfilment accounting.
- **Good:** demand stays the single account; LabOrder is one more ref. Projection/cost/genealogy untouched.
- **Good:** MRP keeps shortage visibility (suggest-only) but stops silently opening department work.
- **Tradeoff:** new surface — LabOrder CRUD/confirm/cancel, stage gate, GR destination location — plus FE module pages.
- **Tradeoff:** two-step flow (raise LabOrder, then work runs) where ADR-014 had one implicit step. Accepted: that discipline is the point.
- **Open:** whether other stages later become gated (PREPARING stays `PLANNER` for now).
- **Open:** LabOrder line granularity default = one line → one demand → one run; multi-run-per-line deferred until a real case.

## Related

- [[ADR-014 — Spawn Cultivation Is a LAB Run; Serial WIP Output Is Lot-Finalized]] — mechanics kept; orchestration superseded
- [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]] — LabOrder is a demand ref
- [[ADR-006 — Produced Output Parks at the Stage Floor; Transfer Is Manual]] — floor park + manual transfer
- [[ADR-003 — MRP Uses Low-Level-Code Aggregation; Planner Is a Flat Per-Item Worksheet]] — suggest-only for gated stages
- [[Spawn Flow]] — document/custody layer unchanged
