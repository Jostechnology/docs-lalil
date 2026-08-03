# ADR-008 — Iterative Planning Runs on a Draft-Phase Production

#decision #module/production #status/active

## Status

Accepted

## Context

A planner wants to **stage a production before committing to it**: create it, add and remove candidate orders, run MRP to see the BoM explosion and the produce plan, adjust, and only then lock it in and open it for work. Today a Production is "real" the instant it is created — orders link only at `create_production_from_orders`, demands are synced eagerly, and there is no editable staging window. There is also no add/remove-order endpoint at all, so the order set is frozen too early and too hard ([[ADR-007 — Planning Is Iterative Until a Line Is Exercised; the Exercised Lock]]).

The TMS planner solves the analogous problem two ways: a persisted **draft** (`PlanningDraft` — owner + date + a `trips_json` blob) that a **commit** action materialises into real `WorkOrder`s and then deletes; and an FE-only **staged plan** committed in one shot. Both share the shape *stage freely → commit materialises real entities and locks*.

LALIL is already most of the way there:

- The derived status machine already has a **`PLANNING`** phase — *"no non-cancelled runs yet (MRP not run)"* ([[Production Status (derived)]]).
- MRP is already a **dry-run**: *"preview == create"* — the same LLC algorithm runs in FE (preview) and BE (create), and `generate_runs(dry_run=True)` + BoM coverage write nothing ([[ADR-003 — MRP Uses Low-Level-Code Aggregation; Planner Is a Flat Per-Item Worksheet]]).
- [[ADR-007 — Planning Is Iterative Until a Line Is Exercised; the Exercised Lock]] makes the order set editable at the line level (soft lines add/remove freely).

So we do **not** need a separate scenario entity to get the "create then experiment" workflow. We need to make the existing `PLANNING` phase a real, editable staging window with an explicit commit.

## Decision

**Iterative planning runs on the real Production while it is in a DRAFT/PLANNING phase. Add/remove orders and preview MRP are editing operations on that draft; a "Confirm plan" action is the commit point that persists runs and opens the production for assignment. No separate scenario entity — the draft *is* the Production, pre-commit.**

- **A Production is created in a draft/planning phase** (the existing `PLANNING` derived phase, made an explicit editable window). In this phase:
  - **Add / remove orders** is allowed (new endpoints), re-syncing `ProductionDemand` lines ([[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]]). Removal is unconditional here because no line is exercised yet.
  - **MRP is preview-only** — no runs persisted; the planner sees the BoM/coverage and the produce plan via the existing dry-run path. No assignment (already gated: assignment requires runs).
- **"Confirm plan" is the commit.** It persists the MRP runs and moves the production out of the editable window — the order set at confirm time is the **baseline plan**, and assignment opens. This mirrors the TMS commit (*materialise + lock*).
- **Post-confirm, planning stays iterative — at the line level.** Confirm does **not** seal the production forever; it seals the *exercised* lines only ([[ADR-007 — Planning Is Iterative Until a Line Is Exercised; the Exercised Lock]]). After confirm the planner may still add orders (new soft lines), remove un-exercised lines, re-run MRP (idempotent top-up), and re-assign soft lines. Only exercised lines are frozen.
- **Orders are claimed when staged.** Because an order belongs to exactly one production (`uq_production_order_order_id`), adding it to a draft claims it. This is acceptable for Option 1: a draft is a real commitment-in-progress, not a throwaway what-if.

### Why the draft *is* the Production (not a separate blob)

The `PLANNING` phase and *preview == create* already exist; reusing them is far less surface than a parallel `ProductionDraft` entity with its own BoM/MRP preview off a JSON blob. The draft-phase production extends the model the team already maintains, and the commit is a status transition, not a materialisation of a foreign shape.

### This does not close the scenario route

A future **multi-scenario / what-if** layer (compare "produce 50% vs 100%", branch competing plans over a shared order pool — the TMS `PlanningDraft`-blob shape) remains open as a **helper on top**, not a rewrite: a scenario would simply be another way to *produce* a draft-phase Production at commit. Option 1 is the core; the scenario blob is an optional future affordance, deferred until a real need for side-by-side comparison appears. The sandbox is a helper, not the core.

## Consequences

- **Good:** "create → experiment with orders → see BoM/plan → confirm" works on the real entity with minimal new modelling — a status window + add/remove-order endpoints + a confirm transition.
- **Good:** reuses the existing `PLANNING` phase and *preview == create* MRP; no duplicate planning engine.
- **Good:** confirm is a clear, nameable commit point (the order-set baseline), aligned with the TMS *materialise + lock* pattern and with [[ADR-007 — Planning Is Iterative Until a Line Is Exercised; the Exercised Lock]]'s per-line lock for everything after.
- **Good:** leaves the multi-scenario route open as a future helper rather than foreclosing it.
- **Tradeoff:** staging on the real entity **claims** its orders (one-production-per-order); true side-by-side what-if over shared orders needs the deferred scenario layer.
- **Tradeoff:** need explicit add/remove-order endpoints with demand re-sync, and a `confirm` transition with its guards — new surface, but small and additive.
- **Open:** exact phase representation (a real stored `DRAFT` status vs. leaning on the derived `PLANNING` phase) is an implementation choice to settle at build time; the decision here is the *workflow*, not the column.

## Related

- [[ADR-003 — MRP Uses Low-Level-Code Aggregation; Planner Is a Flat Per-Item Worksheet]]
- [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]]
- [[ADR-007 — Planning Is Iterative Until a Line Is Exercised; the Exercised Lock]]
- [[Production Status (derived)]]
- [[Production — Overview]]
