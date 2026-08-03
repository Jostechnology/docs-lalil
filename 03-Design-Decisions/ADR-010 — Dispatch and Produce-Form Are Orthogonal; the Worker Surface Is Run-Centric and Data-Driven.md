# ADR-010 — Dispatch and Produce-Form Are Orthogonal; the Worker Surface Is Run-Centric and Data-Driven

#decision #module/production #status/active

## Status

Accepted

## Context

`execution_flow` (OPERATOR / WORKER) currently decides **two unrelated things at once**:

1. **Dispatch** — *who picks up the run*: a shared floor where whoever is there works it (the stage console), vs a specific assigned worker who scans a QR to claim and work it (MyWork).
2. **Produce-form** — *what the run captures while producing*: just a quantity, or a machine, or which **lot** of a consumed material, or the **serials** of consumed materials, etc.

Because the two are fused, the system grew **two parallel execution stacks** — the operator/console/lots stack and the worker/assignment/scan/MyWork stack — each with its own hard-coded produce behaviour. That is why "assign a worker to a WIP run" and "record the heating lot / spore serial used" both feel like missing, awkward features: they need a *combination* the fused model can't express (an **assigned** run that **records material serials**, say).

Two enablers now make a cleaner model cheap:

- **[[ADR-009 — Assignment Targets the Run, the Production-Layer Unit of Work]]** made assignment **key on the run**, not the order. So the assigned-scan surface can become run-centric (FG *and* WIP), instead of order-centric.
- **Material lot/serial capture is already data** — every material carries a `tracking_mode` (BULK / LOT / SERIAL). Whether the worker must pick a lot or scan serials of a *consumed* material is implied by that material's mode; it doesn't need a new per-stage flag.

## Decision

**Split the fused axis. `execution_flow` becomes DISPATCH only. The produce-form is a separate, data-driven concern. The assigned-scan worker surface is run-centric, so one surface serves FG and WIP, rendering whatever form the run's data requires.**

### Axis A — Dispatch (`execution_flow`, kept)

*Who works the run, and where it surfaces.* Two values (stored names unchanged to avoid churn; meaning clarified):

- **`OPERATOR` = SHARED_FLOOR** — no per-worker assignment; worked at the stage console (คอนโซลหน้างาน) by whoever is on the floor. Produced is stored at finalize.
- **`WORKER` = ASSIGNED** — the run is assigned to a specific worker ([[ADR-009 — Assignment Targets the Run, the Production-Layer Unit of Work]]), who gets a QR/job-doc and self-scans to work it. Produced is derived from the ledger.

Dispatch is the *only* thing `execution_flow` decides. It says nothing about what the run records.

### Axis B — Produce-form (data-driven, not a flow)

*What the worker captures when producing.* Composed, not hard-coded:

- **Output** — the output item's `tracking_mode` drives output lot/serial generation (existing).
- **Consumed materials** — each BoM material's `tracking_mode` drives its input form: `SERIAL` → scan/select the serials consumed; `LOT` → pick the lot consumed (the "heating lot"); `BULK` → quantity only. **Derived from the material, per line** — no new stage field.
- **Explicit stage inputs** — `required_input` (MACHINE / EMPLOYEE) stays as the human/machine produce-time input. If a stage ever needs a capture not derivable from a material (batch metadata, a reading), it extends here — but the default is *derived*, not declared.

The produce-form is therefore (mostly) **already in the data**; the gap is that the worker surface doesn't *render* it (the pushed-back lot/serial functions).

### Axis B storage — the ledger, run-anchored (no new table)

*Where "which lot/serial did this run use" lives.* In the **`StockMovement` ledger**, keyed to the run — **not** a new `t_run_material_detail`, **not** the demand. A consumed material IS a CONSUME movement: `reason=CONSUME, item_id=M, lot_id=L, serial_id=S, ref=(PRODUCTION_RUN, run_id)`; the output is the PRODUCE movement `ref=(PRODUCTION_RUN, run_id)` with the output lot/serial. Per [[ADR-001 — Production Run Is the Production Ledger]] the ledger is the single source of truth; a parallel detail table would be a second truth that drifts. The demand is the *fulfilment account* (qty owed/done), not material genealogy.

**Genealogy is derived, both directions:** down — `Order line → ProductionOrder → ProductionDemand → ProductionRun → StockMovement(ref=run)` (CONSUME legs = materials+lots+serials used; PRODUCE leg = output lot/serial); up — a finished serial's PRODUCE movement → its run → demand → order.

The only change Axis B needs here: the **worker FG consume must `ref` the run** (today `produce_order_fg` refs `PRODUCTION_ORDER`; LOT-flow already refs `PRODUCTION_RUN_LOT`). Plus a composite index on `StockMovement(ref_type, ref_id)` for genealogy queries (`ref_id` is currently unindexed). A future `t_run_material_detail` is justified **only** for usage that is *not* a stock movement (e.g., planned-vs-actual intent) — and even then as a projection, never the source of truth.

### The unified, run-centric worker surface

The ASSIGNED surface keys on the **run** (not the order). For an FG run it resolves the order for display (`run → demand → order`); for a WIP run there is no order — just the run. The produce form it shows is built from Axis B. Consequences:

- **WIP-worker-assignment is almost free** — set a WIP stage's dispatch to `ASSIGNED`; its runs appear in the same worker surface, with whatever lot/serial form their materials require. No new page, no floor-console hack ([[MyWork dedup (deferred refactor)]] becomes this run-centric consolidation).
- **The lot/serial recordings become first-class** — reusable across FG and WIP, driven by material `tracking_mode`, not bolted onto one stack.
- **SHARED_FLOOR is preserved** — batch work nobody is individually accountable for (steam a batch) stays unassigned at the console. We do **not** collapse everything to scan; the flexibility comes from *separating* the axes, not unifying the surface.

## Consequences

- **Good:** any combination is expressible — assigned + serial-capture, shared-floor + lot-pick, etc. — because dispatch and form are independent.
- **Good:** one run-centric worker surface for FG and WIP; the produce form is composed from existing `tracking_mode` data.
- **Good:** WIP assignment and the lot/serial recordings stop being bespoke gaps; they fall out of the model.
- **Good:** builds on ADR-009 (run-keyed assignment) — no new key concept.
- **Tradeoff:** MyWork must be made **run-centric** (today order-centric) and **form-driven** — this is the [[MyWork dedup (deferred refactor)]] refactor, now load-bearing rather than cosmetic. Must be test-first (no current coverage).
- **Tradeoff:** the produce surface must render per-material lot/serial capture (consume the chosen lot/serials into the ledger) — touches the consume path. Real work, but reusable.
- **Open / naming:** `execution_flow`'s stored values stay `OPERATOR`/`WORKER`; a later rename to `SHARED_FLOOR`/`ASSIGNED` is cosmetic and optional.
- **Open:** whether any stage needs an *explicit* produce-capture descriptor beyond what materials derive (revisit only if a real case appears).

## Sequencing

1. This ADR (the two axes + run-centric, form-driven surface).
2. **Run-centric MyWork consolidation** ([[MyWork dedup (deferred refactor)]], test-first): `resolve_target` resolves a *run*; `record_production` is driven by Axis B. Load-bearing.
3. **Render Axis B** — per-material lot/serial capture in the produce form + consume path.
4. **WIP assignment** — flip a WIP stage to `ASSIGNED`; it surfaces in the worker view and just works.

Steps 3 & 4 are spec'd in detail in [[ADR-010 Steps 3 & 4 — implementation plan]] (Step 4 carries a real wrinkle: scan/progress are order/extra-keyed, WIP has neither → needs `run_id` on those tables).

## Related

- [[ADR-009 — Assignment Targets the Run, the Production-Layer Unit of Work]]
- [[ADR-001 — Production Run Is the Production Ledger]]
- [[ADR-002 — Worker Work Posts via One Interface; Status Is a Projection]]
- [[ADR-006 — Produced Output Parks at the Stage Floor; Transfer Is Manual]]
- [[MyWork dedup (deferred refactor)]] — Step 2 (built)
- [[ADR-010 Steps 3 & 4 — implementation plan]] — Step 3 (lot/serial capture) + Step 4 (WIP assignment), detailed
- [[Production assignment rule]]
