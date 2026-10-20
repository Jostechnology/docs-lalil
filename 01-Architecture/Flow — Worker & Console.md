# Flow — Worker & Console

#architecture #module/production #status/active

> Who works a run and how they record it: the stage model, assignment-on-run, the two worker
> surfaces (MyWork vs the floor console), the one produce door, and the LAB gate. See
> [[Essential Flows]] for the glossary.

## 1. What a stage is

A stage is a mostly-runtime-editable DB row (`t_production_stage`). An item points at its stage
(`Item.production_stage_id`), a run carries `stage_id`. Its fields are **data** — one axis is
code-bound: [ADR-010]

- **`execution_flow` — the only code-bound axis = DISPATCH** (who works the run, where it surfaces):
  - **`OPERATOR` = SHARED_FLOOR** — no per-worker assignment; worked at the floor console by whoever
    is on the floor, in lots; the run is **finalised** at the end. LAB + PREPARING today.
  - **`WORKER` = ASSIGNED** — the run is assigned to a specific worker who gets a QR/job-doc and
    self-scans via MyWork; produced is **derived** from the ledger (so many workers can split one run
    safely). PRODUCTION today.
  - Neither is "one-shot": SHARED_FLOOR accumulates over many lots, ASSIGNED over many scans.
- **`location_mode`** (data) — where work pulls from / parks: `POOL` = the shared floor
  `FLOOR-{code}` (LAB/PREP); `EMPLOYEE` = the worker's own location, WH-MAIN fallback (PRODUCTION);
  `WAREHOUSE` = consume straight from WH-MAIN.
- **`required_input`** (data) — the produce-time capture: `MACHINE` (PREPARING steamer), `EMPLOYEE`
  (LAB person-driven), or none.

**Produce-form is derived, not a flow** (ADR-010 Axis B, orthogonal to dispatch): the output item's
`tracking_mode` drives output lot/serial; each BoM material's `tracking_mode` drives its input form
(SERIAL → scan serials, LOT → pick the lot, BULK → qty); the choice is captured on the CONSUME
movement (`lot_id`/`serial_id`, `ref = run`) — **run-anchored genealogy, no detail table**. Any
dispatch × produce-form combination is valid; LAB and PREPARING differ only in `required_input`.

Seeded stages: **LAB** = POOL / OPERATOR / EMPLOYEE · **PREPARING** = POOL / OPERATOR / MACHINE ·
**PRODUCTION** = EMPLOYEE(→WH) / WORKER / none. [ADR-010]

## 2. Assignment targets the run (ADR-009)

`ProductionAssignment` keys on `run_id` — the production-layer unit of work ("who does this unit").
Order/extra is **derived** via `run → demand → order/extra`, not stored on the assignment. One
uniform model covers per-order FG runs, per-extra runs, and per-stage WIP runs. The ADR-007
exercised lock and the assign guard key on `run_id`; `assign_production_bulk` replaces **soft lines
only** and rejects reassigning an exercised line.

*(Assigning a worker to a WIP run — flipping a WIP stage's dispatch to ASSIGNED — is plumbing-ready
but a future feature; ADR-009/010.)*

## 3. Two worker surfaces

| Surface | For | The flow |
|---|---|---|
| **MyWork** | the **assigned** worker (WORKER/ASSIGNED) | request materials into own location → start → produce → pack. Produced derived from the ledger; order shown via `run → demand` (a WIP run has no order). |
| **Floor console** (คอนโซลหน้างาน, `StageConsolePage`) | **SHARED_FLOOR** (LAB/PREP) | the stage's shared floor stock + every open run parked there, across productions; worked by whoever is on the floor. |

### Lot flow on the floor console

The operator adds N child **lots** (each its own machine/employee) → **start** a lot (issues its
inputs) → **complete** a lot (produces its slice) → **finalise** the run. Two distinct completions,
and they are **not** the same event:

- `complete_lot` produces one lot's output (`ref = PRODUCTION_RUN_LOT`), branching on the output
  item's tracking mode (`SERIAL → receive_serials`, else `produce`).
- `complete_run` **finalises** the run: sums the done lots, stamps `status = DONE`, and fires
  `on_run_done` (the downstream projection that closes the demand/LabOrder doc). For an OPERATOR run
  this finalize is **mandatory and separate** — reaching plan via the last lot does *not* finalise.
  *(This is why the console keeps a produced-to-plan-but-unfinalised run in the active list until the
  operator finalises it.)*

## 4. The one produce door — `post_production` (ADR-002, ADR-027)

Every produce document posts through **one interface**, `post_production(run_id, produced_qty, …)`.
It: (1) appends the worker/timeline event, (2) posts PRODUCE/CONSUME movements **once** (idempotent),
(3) recomputes the run's derived produced/status, (4) on run→DONE fires **one** downstream handler,
`on_run_done`. Status is a **projection**, never written independently; `on_run_done` is the single
writer of cached projections. [ADR-002]

ADR-027 refined this to *one door per produce kind* and finished the migration:

- `post_production` is the door for **run-level, non-serial FG** produce — the worker path (volume)
  and the operator one-shot. It **joins the caller's transaction** (`commit=False`), can skip its own
  event (`emit_event=False`), and carries a `selections` passthrough (the worker's chosen lots/serials,
  ADR-010 Axis B). Idempotency rides a durable `t_production_post_key(run_id, post_key)` table.
- `on_run_done` gates completion on the **demand seam** `order_done` (produced + picks ≥ target),
  unifying the worker and modal paths. The worker path (`mywork`) is now a thin adapter — it deleted
  its own produce/done/projection calls.
- **Serial minting** (`receive_serials` + ADR-019 naming) and **per-lot produce**
  (`ref = PRODUCTION_RUN_LOT`) stay **distinct primitives beside** the poster — the per-lot ref is
  load-bearing for cost/genealogy/locking, so they are deliberately *not* forced through the
  non-serial poster. [ADR-027]

Produced output parks at the stage's floor, moved onward only by a manual `PickingRequest` TRANSFER
(ADR-006, no auto-routing).

## 5. Who may WORK a stage — qualification gate (ADR-020)

A stage carries an optional qualification list (`t_stage_qualification`) under a tri-state
`worker_gate`: **OPEN** (default) = all; **QUALIFIED + non-empty** = only listed employees;
**QUALIFIED + empty** = none (fail-closed). Enforced at the produce-time employee-capture seams
(`add_lot`, lot/run input apply); FE pickers at a gated stage show only the qualified list. It is
one-directional — a qualified lab tech may still take WORKER-flow site work. [ADR-020]

## 6. Which floors a user SEES — floor access (ADR-040)

Floor access is a `UserFloorAccess` relation keyed on FLOOR-role locations, **fail-closed**: a
non-admin with no assignment sees no floors; full-access/admin roles see all. The server enforces
SCOPE — `stage_console_service.build` raises if the requested stage's floor isn't in the caller's
visible set (a hand-typed `?stage=` can't bypass). LAB is **exempt** (governed by its own
`LAB_CONSOLE` module gate, ADR-018). VIEW opens the board; EDIT permits recording production + pick
requests; EDIT-less viewers see controls disabled with a reason (it's a shared terminal).
*(Proposed / building; a backfill makes the fail-closed flip non-disruptive.)* [ADR-040]

## 7. LAB — ordered through a LabOrder (ADR-018)

LAB work is initiated by a **LabOrder** document (header + lines) in a dedicated LAB module. On
confirm, each line opens a `ProductionDemand` with a `lab_order_id` ref (`production_id` NULL — LAB
isn't owned by a production); confirm opens **only the account, never a run**. The operator opens
runs from the LAB console's work queue (one run = one demand, qty ≤ remaining).

LAB is a **gated stage** (`open_mode = MODULE`): `create_run` rejects a gated-stage run unless its
demand's source is a CONFIRMED LabOrder for the same item; MRP skips gated stages (suggest-only). LAB
has its own console and its own floor `FLOOR-LAB` (own PR→GR received straight there; outputs mint
there; hand-off to the warehouse by manual serial transfer). [ADR-018]

## 8. The demand-source registry (ADR-023)

A demand names its commissioning document as a polymorphic **`(source_type, source_id)`** pair; every
reader that branches on work-entity kind dispatches through **one registry** keyed by `source_type`
(`ORDER`, `EXTRA`, `LAB_ORDER`, `WIP_ORDER`), fail-closed — an unregistered kind **raises**. The
registry declares, per kind: `stage_map`, `on_source_done` (completion hook), `lock_lines`, `label`,
`group_key`. This is the Seam-Law charter that fixed the LAB-doc-closing bug (a fully-produced LAB
demand closed on the ledger but its LabOrder stayed CONFIRMED, because `on_run_done`'s old
`if po … elif ex …` fell off the end for LAB). `parent_demand_id` stays a real column (the WIP
parent lineage). [ADR-023]

## Decisions

[[ADR-002 — Worker Work Posts via One Interface; Status Is a Projection]] ·
[[ADR-009 — Assignment Targets the Run, the Production-Layer Unit of Work]] ·
[[ADR-010 — Dispatch and Produce-Form Are Orthogonal; the Worker Surface Is Run-Centric and Data-Driven]] ·
[[ADR-027 — Every Produce Path Posts Through post_production; the Poster Joins the Caller's Transaction]] ·
[[ADR-020 — Stage Work Is Gated by a Per-Stage Qualification List; Empty Means Open]] ·
[[ADR-018 — LAB Work Is Ordered Through a LabOrder; Gated Stages Cannot Be Opened Directly]] ·
[[ADR-023 — The Demand Names Its Commissioning Document Polymorphically; Readers Dispatch on a Registry]] ·
ADR-006 · ADR-040
