# ADR-007 — Planning Is Iterative Until a Line Is Exercised; the Exercised Lock

#decision #module/production #status/active

## Status

Accepted

## Context

Planning is not a one-shot. A planner stages a production, adds and removes orders, runs MRP to see the BoM and the produce plan, assigns workers in the morning, re-assigns in the afternoon as new orders arrive or get cancelled, and adjusts quantities when a customer wants more or less. The model must let the **same production be re-planned repeatedly** — yet still protect work that has already begun: once a worker has started Order A, A must not be silently handed to someone else, re-quantified, or removed from under them.

Today the model has lock points but they are **uneven and partly missing**:

- **Runs lock correctly.** `planned_qty` freezes when `started_at` is set; output freezes irreversibly at `complete_run()` → the append-only `StockMovement` ledger ([[ADR-001 — Production Run Is the Production Ledger]]).
- **MRP is idempotent** by demand identity ([[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]]) — re-running tops up, it doesn't double-create.
- **Assignment is wide open.** `assign_production_bulk` does a full delete-and-reinsert per `production_id` with **no check** for started work — a planner can reassign an order whose worker has already scanned. This is the gap.
- **The order set is frozen too hard.** Orders link only at Production creation; there is no add/remove. Iterative planning needs the opposite — the set should be *editable*, just not for lines already in flight.

There is no single, named notion of *"this line has begun, hands off"*. Each guard re-invents a different test (`status == DRAFT`, `started_at is None`, `status != DONE`). The fix is to name the concept once and apply it uniformly, at the **right granularity**.

## Decision

**The unit of locking is the demand line (and its run / its order-line), never the whole production. A line is freely re-plannable until it is *exercised* — the first irreversible touch — after which it is frozen. "Exercised" is one predicate, used by every guard.**

### The predicate

A demand line (equivalently: its order-line, its run) is **exercised** when its first irreversible contribution exists — the first of:

- the line's `ProductionRun.started_at` is set (work began — lots started / pool picked for LOT flow), **or**
- a `ProductionScan` / progress event exists for the order (WORKER flow began), **or**
- any `StockMovement` references the line's run (consume into pool, produce, or issue).

Before exercised: the line is **soft** — re-MRP, re-assign, re-quantify, remove all allowed. After exercised: the line is **frozen** — its worker, its planned_qty, and its existence are immutable; surplus or change goes through the **Extra** path ([[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]]), never by mutating an in-flight line.

### Per-line, not per-production

The lock is evaluated **per line**, so a production can hold a mix of frozen and soft lines at once. This is what makes mid-flight events safe:

- **New order arrives** → add a new demand line (soft); re-MRP tops up; assign it. Existing lines untouched.
- **Order cancelled** → if its line is soft, remove it; if exercised, it cannot be silently removed (it already consumed/produced) — cancel follows the run/Extra rules.
- **Qty up/down** → only on soft lines; an exercised line's plan is fixed (more via Extra, less is already produced).

### The assignment guard (the missing piece — ship now)

`assign_production_bulk` stops being an unconditional full-replace. It becomes **a replace of the soft lines only**:

- Assignments for **exercised** order-lines are **preserved** — never deleted, never reassigned to a different worker. An attempt to change an exercised line's worker is rejected (`ValidationError`), not silently applied.
- Only **un-exercised** lines are deleted-and-reinserted from the payload.
- Same-worker re-submit stays idempotent (matches the bulk-assign re-send semantics already relied on).

### Runs and the ledger are unchanged

This ADR does not touch [[ADR-001 — Production Run Is the Production Ledger]] or the run state machine — `started_at` and `complete_run()` are *already* exercised-triggers. ADR-007 only **names** the predicate they already embody and **extends** it to assignment and order-set edits, which previously had no lock at all.

## Consequences

- **Good:** one named predicate (`is_exercised`) replaces three ad-hoc tests; every guard reads the same truth.
- **Good:** the assignment bug is closed — an in-flight order can't be reassigned out from under its worker.
- **Good:** per-line granularity makes sudden add / cancel / re-quantify safe without disturbing work in progress — the core requirement for iterative planning.
- **Good:** opens the door to add/remove-order endpoints (soft lines only), the foundation [[ADR-008 — Iterative Planning Runs on a Draft-Phase Production]] builds on.
- **Tradeoff:** `assign_production_bulk` is no longer a blind replace — it must partition lines by `is_exercised` and preserve the frozen ones; the FE's full-set payload is reconciled against that partition server-side.
- **Tradeoff:** "exercised" spans three signals (started_at / scan / ledger); it must be computed consistently in one place (a single predicate function), or the guards drift again.
- **Open:** how an *exercised* line's removal/cancellation is surfaced to the planner (vs. a silent no-op) — UX, follow-up.

## Related

- [[ADR-001 — Production Run Is the Production Ledger]]
- [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]]
- [[ADR-008 — Iterative Planning Runs on a Draft-Phase Production]]
- [[Production Status (derived)]]
- [[Production assignment rule]]
