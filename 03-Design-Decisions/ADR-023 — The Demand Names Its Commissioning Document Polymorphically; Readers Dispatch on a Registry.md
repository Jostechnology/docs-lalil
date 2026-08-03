# ADR-023 — The Demand Names Its Commissioning Document Polymorphically; Readers Dispatch on a Registry

#decision #module/production #status/proposed

## Status

Proposed (2026-07-26). Not built. Arises from [[Extensibility Audit — 2026-07-26]] root cause 2; scheduled as B1 in [[Extensibility Fix Plan]].

## Context

[[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]] made `ProductionDemand` the one fulfilment account: runs and picks are contributions, `done = fulfilled ≥ target`. That decision holds and is not reopened here.

What it did not settle is **how a demand names the document that commissioned it**. The answer grew by accretion — one nullable FK per kind of work-entity:

```
ProductionDemand
├── production_order_id   → the FG order line
├── extra_item_id         → the extra
├── parent_demand_id      → the upstream WIP demand
└── lab_order_id          → the LabOrder (added by ADR-018)
```

Elsewhere the codebase already solved this problem the other way: `StockMovement` and `PickingRequest` both carry a `(ref_type, ref_id)` pair. The demand is the one spine object that did not.

### What the column-per-kind shape costs

**Every reader is an if/elif chain over a closed set, and each one fails silently on an unrecognised demand.** Adding a fifth kind means editing all of them, and forgetting any one produces wrong data rather than an error:

| Reader | Failure when the ref is unrecognised |
|---|---|
| `production_demand_service._find_demand` | matches on the three it knows → aliases the new demand onto an unrelated aggregate-WIP demand |
| `production_posting_service.on_run_done` | `if po_id … elif ex_id …` falls off the end → **posts no projection at all** |
| `production_projection_service._group` | `if gid is None: continue` → never appears in `orders`/`extras` |
| `production_status_service.derive_status_map` | never counted → the production reaches `PHASE_DONE` with work outstanding |
| `production_lock_service.exercised_lines` | returns exactly two sets → the line is **never locked**, silently breaching [[ADR-007 — Planning Is Iterative Until a Line Is Exercised; the Exercised Lock]] |
| `production_demand_service._ref_type` | an if-chain that must learn each new kind |

**The stage-level consequence: [[ADR-018 — LAB Work Is Ordered Through a LabOrder; Gated Stages Cannot Be Opened Directly]] is not a reusable pattern.** ADR-018 reads as the model for additive work — a gated stage, commissioned by a module, contributing to the main ledger. But `production_run_service.create_run`'s gate reads `demand.lab_order_id` *concretely*. Setting `open_mode='MODULE'` on any second stage therefore rejects **every** run at it, because the only ref the gate will accept is LabOrder's. Compounding this, `open_mode` has **no write path anywhere in the codebase** — its only setter is a migration's `UPDATE ... WHERE code = 'LAB'`.

So "gated stage" today is a LAB-shaped hole, not a socket.

**And the fulfilment readers are duplicated per kind.** `production_status_service.order_stage_map` and `extra_stage_map` are the same ~40 lines twice, one per entity. [[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]] §3 deliberately stored fulfilment state *on the entity* (`ProductionOrder.fulfilment_stage`, `ProductionExtraItem.extra_stage`) — which is right, and is not reopened here. But nothing generalizes the **readers** of those columns, so a third entity means a third near-identical map. That is the god-object ADR-011 split, recurring one level up.

### Why now

The audit's benchmark for good design is ADR-018's *shape* — additive, reuses the demand core, contributes to the main ledger. That shape is correct and should be cheap to repeat. It currently is not.

## Decision

**A demand names its commissioning document as a polymorphic `(source_type, source_id)` pair, and every reader that branches on the kind of work-entity dispatches through one registry keyed by `source_type`.**

### 1. The demand's ref becomes a pair

`ProductionDemand` carries `source_type` (a short string code) and `source_id`. `parent_demand_id` **stays a real column** — an upstream WIP demand is a genuine self-referential parent, not a commissioning document, and the tree walk depends on it.

Seed source types: `ORDER` (FG order line), `EXTRA`, `LAB_ORDER`. A new kind is a new registry entry plus its own table — **no migration on `t_production_demand`, and no edit to any reader.**

### 2. One registry, keyed by source type

A single module owns what each source type can do. Every site listed in the Context table resolves its behaviour from the registry instead of an if/elif chain:

| Registry capability | Replaces |
|---|---|
| `stage_map(ids)` — fulfilment stage per entity | `order_stage_map` ‖ `extra_stage_map` |
| `on_source_done(id)` — the completion hook | `on_run_done`'s `if po_id … elif ex_id …` |
| `lock_lines(...)` — exercised-line identity | `exercised_lines`' two hardcoded sets |
| `label(id)` / `ref_type()` — display and ledger ref | `_ref_type`'s if-chain |
| `group_key(demand)` — projection bucket | `_group`'s `gid is None: continue` |

**An unregistered `source_type` raises.** This is the point of the ADR: the current design's failure mode is silence, and the replacement's must be a loud refusal.

### 3. The gated-stage check reads the stage, not a named FK

`create_run`'s ADR-018 gate stops naming LabOrder. The stage row declares which module may open it (`open_module_code`, or equivalent), and the gate asks the registry whether this demand's source satisfies it. **`open_mode` also gains a write path** — it is stage configuration and belongs in `production_stage_service`, not in a migration.

This makes ADR-018 a socket: a second gated stage (QC-request, subcontract order) is a new source type, its own order table, and a stage row.

### 4. What does NOT change

Explicitly out of scope, so the blast radius stays legible:

- **ADR-005's account semantics.** `target_qty` is still gross, contributions are still runs + picks, `done` is still `fulfilled ≥ target`.
- **[[ADR-012 — A Demand Cannot Be Over-Committed; Excess Is the Extra Path]]'s cap** and the delivered-commit basis.
- **ADR-011 §3's storage choice.** Fulfilment state stays on the entity. Only its *readers* generalize.
- **The ledger.** No change to `StockMovement`, produce/consume, or genealogy.
- **No stage polymorphism.** ADR-005 declined to put a stage on the demand; this ADR does not revisit that.

### 5. Cutover

Backfill `(source_type, source_id)` from the three existing FKs, run both in parallel behind the registry, then drop `production_order_id` / `extra_item_id` / `lab_order_id`. The old columns are dropped only once no reader references them.

## Consequences

**Gained.** A new commissioned work-entity is additive — the ADR-018 shape becomes genuinely repeatable. Five silent-failure sites become one loud one. The duplicated stage maps collapse. `open_mode` becomes usable configuration.

**Cost.** A migration on the spine table and a mechanical sweep of every reader. `source_type` as a string is weaker than an FK — the registry's raise-on-unknown is what replaces the database's referential guarantee, so it must be genuinely fail-closed.

**Tradeoff accepted.** Losing per-kind FK constraints is a real loss of database-level integrity. It is accepted because the constraints were never doing the work — nothing prevented a demand from carrying two refs at once, and the readers already had to disambiguate by hand.

**This is a prerequisite, not a standalone win.** [[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]] step 3 (the fulfilment-only transition table, never built) needs this registry to hang on, or it gets written once per entity and then rewritten. And ADR-011 step 3 is itself the hard prerequisite for [[ADR-021 — Fulfilment Relocates Stock by Transfer; FG Issues Out at Delivery, Extras Land in the Warehouse]].

## Sequencing

1. **Registry + `(source_type, source_id)` columns, backfilled, dual-read.** Ships and tests alone. Nothing downstream is safe to start before this.
2. **Repoint the six readers** through the registry, one at a time, each with a test proving an unknown source type raises rather than silently skipping.
3. **Collapse `order_stage_map` / `extra_stage_map`** into `stage_map`.
4. **Move the ADR-018 gate onto the stage row; give `open_mode` a write path.**
5. **Drop the three legacy FK columns.**

Steps 1–2 are the whole safety argument; 3–5 are cleanup and can lag.

## Open Questions

1. **Is `source_type` a seeded catalogue row or a code constant?** [[ADR-016 — System Settings Are a Single-Tenant Key-Value Catalog; Values Are Effective-Dated]] would suggest data; the registry binds behaviour, which is code. Leaning: code constant, since an entry without a handler is meaningless.
2. **Does `PickingRequest` reuse the same source-type vocabulary?** It has its own `(ref_type, ref_id)`. Sharing one vocabulary is tidier; conflating two lifetimes is a risk.
3. **What happens to a demand whose source row is deleted?** Today the FK's `ondelete` decides. With a polymorphic pair there is no FK — the registry needs an explicit answer.

## Related

[[Extensibility Audit — 2026-07-26]] · [[Extensibility Fix Plan]] · [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]] · [[ADR-018 — LAB Work Is Ordered Through a LabOrder; Gated Stages Cannot Be Opened Directly]] · [[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]] · [[ADR-007 — Planning Is Iterative Until a Line Is Exercised; the Exercised Lock]] · [[Model — Production Ledger]]
