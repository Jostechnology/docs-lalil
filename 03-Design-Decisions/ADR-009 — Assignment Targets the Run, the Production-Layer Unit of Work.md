# ADR-009 — Assignment Targets the Run, the Production-Layer Unit of Work

#decision #module/production #status/active

## Status

Accepted (supersedes the order/extra-keyed assignment premise; replaces the never-written [[Production assignment rule]])

## Context

`ProductionAssignment` today keys a worker to a **`production_order_id` or `extra_item_id`** — the *order/finance* layer. It carries no run reference. This works only because of an invariant the docs assert but never wrote down: **for the assignable set (PRODUCTION-stage FG, WORKER flow), there is exactly one run per order-line / per extra**, so `run ↔ order/extra` is 1:1 and assigning at either end is isomorphic ([[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]]; MRP emits one FG run per order). The other runs that make order-line→runs **1:many** — the LAB/PREPARING WIP runs — are `FLOW_OPERATOR`, worked at the floor console, and **never assigned**.

That invariant is about to break, by a confirmed requirement: **WIP work will be assigned to workers.** And a WIP run cannot be named by the order-keyed table at all:

- A WIP run's demand is the **aggregate** demand — `production_id` only, **no `production_order_id`, no `extra_item_id`** ([[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]]; the aggregate node feeds many orders, so it is deliberately order-less).
- `ProductionAssignment` has nowhere to put the reference — there is no order/extra to point at.

So this is not an ergonomics question, it is **expressibility**: order-keyed assignment is *structurally incapable* of representing WIP assignment. Once WIP is worker-assigned, the order/extra key is not the wrong end of an isomorphism — it is no key at all.

## Decision

**`ProductionAssignment` targets the run (`run_id`). The run is the production-layer unit of work; assignment names "who does this unit." Order/extra is *derived* for FG via `run → demand → order/extra`, not the assignment key.**

- **`ProductionAssignment.run_id`** is the assignment's reference. One model covers every assignable unit uniformly — per-order FG run, per-extra FG run, and per-stage WIP run — exactly the units [[ADR-001 — Production Run Is the Production Ledger]] already names ("one run = one unit of producible work").
- **FG / order ergonomics are preserved, not lost.** The order-centric execution layer (MyWork, the scan token, the job ticket, packing, delivery) keeps keying on the order — it just resolves the order **through** the run (`run → demand → order`) instead of *being* keyed by it. An FG run still maps 1:1 to its order, so nothing user-facing changes for FG workers.
- **WIP becomes assignable.** A worker is assigned a WIP run directly; there is no order to resolve, and none is needed.
- **The exercised lock simplifies.** [[ADR-007 — Planning Is Iterative Until a Line Is Exercised; the Exercised Lock]] keys on the run directly (`is_run_exercised` already exists), instead of resolving order-line → demand → run. An assignment is frozen when *its run* is exercised.
- **The demand is not the assignment target.** The demand is the fulfilment *account* (what's owed), and one aggregate WIP demand may split into several runs; you assign the run that does the work, not the account.

### Why the run, not patch the order key

Adding a third nullable key (a `run_id` *alongside* order/extra) keeps two truths for one fact — the drift [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]] fought when it made `run.demand_id` the sole source link. The run is the single coherent target: FG and WIP are both runs; the order is always reachable from the run when needed. One edge, one truth.

### Relationship to locked invariants

- **ADR-001 intact** — the run is still the unit of producible work and the ledger account; this ADR points *assignment* at it, nothing about what a run is changes.
- **ADR-005 intact** — `run → demand → order/extra` is unchanged; assignment now reads the order the same way every other consumer does.
- **ADR-007 realigned** — the exercised lock's natural key was always the run; this removes the order-line indirection.

## Consequences

- **Good:** WIP worker assignment is expressible — the blocking reason for this ADR.
- **Good:** one uniform assignment model for FG and WIP; the run is the single key.
- **Good:** the exercised lock and supervisor/people views key on the run directly.
- **Good:** order-centric MyWork/scan/packing/delivery keep working via `run → demand → order`.
- **Tradeoff (migration):** `ProductionAssignment` gains `run_id`; backfill from today's order/extra assignments (clean, since FG is 1:1 with its run right now); order/extra keys retire to derived.
- **Tradeoff (surface):** the assign modal allocates **runs** (grouped under their order for FG, standalone for WIP). Supervisor console, MyWork, the ADR-007 guard, and `get_production_assignments` re-point to `run_id`.
- **Open:** the execution surface for an assigned WIP worker (MyWork-style scan vs floor console with an owner) — a UX decision to settle when WIP assignment is built.
- **Phasing:** add `run_id` alongside → backfill → re-point readers → drop reliance on order/extra keying. Each phase ships independently.

## Implementation & status (landed 2026-06-27)

Built via a **property fast-path** rather than rewriting every reader (the "re-point readers" phasing above was reduced once we saw MyWork holds ~40 *instance* reads of `a.production_order_id`):

- **Schema** (`con_sqlalchemy.ProductionAssignment`): `production_order_id` / `extra_item_id` **columns dropped**; replaced by derived **`@property`** (`run.demand.production_order_id` / `.extra_item_id`). `run` relationship is now `lazy="selectin"`, so the ~40 MyWork instance reads resolve with no N+1 and **no call-site changes**.
- **The re-key is localized to ~4 spots** (the join `run → demand` now lives only here): `production_service.assignment_for(...)`, `production_repository.get_assignments(...)`, `remove_order_from_production` (deletes by `run_id`), and the two MyWork extra queries (routed through `get_assignments(extra_only=True)`).
- **Consolidation (Step 1):** ownership collapsed to one `assignment_for(employee_id, *, production_id|production_order_id|extra_item_id|run_id)`; the 6 repository assignment helpers + 2 hand-rolled `⟕ Employee` joins collapsed into one `get_assignments(...)` builder; deleted dead `assert_production_order_ownership` + `_UNUSED_generate_extra_section_pdf`.
- **Writes (Phases 1–2):** `assign_production_bulk` resolves + stores `run_id` (tight gate: one live run per order/extra, with a uniqueness guard); the ADR-007 exercised lock + assign guard key on `run_id`.
- **Migrations:** `f2c3d4e5a6b7` (add `run_id` + backfill) → `b9d0e1f2a3c4` (drop the two columns; FKs found via `information_schema`). Not yet applied to RDS.
- **Tests:** the lock/draft pytest suite is green; MyWork/auth/supervisor/PDF/reports have **no automated coverage** — verified by careful behaviour-preserving edits + manual testing.

**Deferred follow-up:** the MyWork worker-flow has heavy *readability* duplication (the same order/extra dispatch + produced-qty aggregation repeated ~15×). It is **decoupled** from this re-key (its aggregators key off the *event's* columns, untouched here) and is captured separately for a test-first pass — see [[MyWork dedup (deferred refactor)]].

**Not built:** the actual **WIP-worker-assignment feature** this ADR unblocks (assigning a worker to a WIP run + its execution surface) — the "Open" UX decision above. The plumbing is ready; the feature is future work.

## Related

- [[ADR-001 — Production Run Is the Production Ledger]]
- [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]]
- [[ADR-007 — Planning Is Iterative Until a Line Is Exercised; the Exercised Lock]]
- [[Production assignment rule]]
- [[MyWork dedup (deferred refactor)]]
