# ADR-024 — FG Assignment and Posting Key on the Run, Not the Order

#decision #module/production #status/built

## Status

**Accepted — BUILT (2026-07-27). All five steps complete; 328 tests passing.** Commits `416a4a2` (steps 1-2), `2cca511` (step 3), step 4 alongside. Step 5 dissolved — see Sequencing. **No FE work required.**

Decision §1-2 below were written before the QR question was answered and assumed an FE payload change; the QR decision in Consequences replaced that with a backend-only fan-out. They are kept as written for the record, with the correction noted inline.

Supersedes item **C2** in [[Extensibility Fix Plan]] as the fix for multi-item runs. C2 was filed as "the schema allows only one output per run, and multi-output is already happening." The second half is true; the diagnosis was wrong. **The schema is right and the posting layer is wrong** — this ADR replaces C2 for that problem. True joint production (co-products, by-products, grading) remains a separate and still-hypothetical need; see §5.

## Context

### The cardinality mismatch

Three layers disagree about what a unit of FG work is:

| Layer | Keyed by | Count for a 2-product order |
|---|---|---|
| **Demand** — `production_demand_service.sync_order_demands` | `(order, product)` — "one demand per (order, product) from the production's order lines" | **2** |
| **Run** — `mrp_service.generate_runs`, one run per demand | demand | **2** |
| **Assignment + posting** — `assign_production_bulk`, `get_production_assignments`, `mywork_target_service._record_order` | `production_order_id` | **1** |

The demand and run layers are correct and mutually consistent: [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]] puts the account on the order *line*, and a run has exactly one output item. The assignment and posting layers never followed.

**This is not a new decision — it is an unfinished one.** [[ADR-009 — Assignment Targets the Run, the Production-Layer Unit of Work]] already decided the run is the assignable unit, and the WIP lane does exactly that: `get_production_assignments` emits `run_id` for WIP runs and the planner posts it directly. The FG lane was left keyed on `production_order_id`.

### Verified consequences

Confirmed empirically 2026-07-26 (two demands sharing one `production_order_id`, one run each):

```
runs_for_line(production_id, production_order_id=po) → 2 runs
```

1. **Assignment raises for multi-product orders.** `assign_production_bulk` (`production_service.py:474`) rejects `len(runs) > 1` with `"พบรอบผลิตซ้ำสำหรับรายการนี้ — ตรวจสอบ MRP ก่อนจัดสรรงาน"`. Because the call is bulk, one such order blocks the whole batch. Multi-product orders are common, so this is a routine blocker, not an edge case.
2. **Posting attributes every product to one arbitrary run.** `mywork_target_service._record_order:340-350` loops the submitted products and passes `a.run_id` — the assignment's single run — for all of them. The remaining N−1 runs receive nothing.
3. **Those N−1 runs read 0 produced forever**, so their demands never close and MRP keeps seeing them as outstanding.
4. **Costing sees multiple items on one run.** This is the *symptom* that made C2 look like a multi-output problem. `run_unit_cost`'s divisor spans every item the run produced (see [[ADR-015 — Cost Is Derived From the Ledger; Only Purchase Cost Is Stored, Cache When Proven]] and the A5 revert), which conserves total value but prices a high-value and a cheap product identically.
5. **`runs_for_line`'s premise is false.** Its docstring says "Expected 1:1 (MRP emits one FG run per order-line/extra)". MRP emits one run per *(order, product)*. The Track A fix (`a951908`) scoped it to open runs, which resolves the ADR-012 top-up case but leaves the multi-product case raising.

### Why the QR premise is entangled

[[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]] justified one QR per order partly on "FG order ↔ FG produce run is **1:1**". That is false whenever an order has more than one product. ADR-011's *status* half survives — `demand.done` aggregates all contributing runs and is cardinality-agnostic by construction — but the QR and assignment consumers took the 1:1 literally.

## Decision

**The FG lane keys on the run, exactly as the WIP lane already does. `production_order_id` stops being an assignment or posting key and remains only a display/grouping attribute.**

### 1. The assignment payload carries `run_id` for FG

> ⚠ **SUPERSEDED before build by the QR decision (see Consequences). Not implemented, and not needed.**
> Written when it was still open whether an order could split across workers. It cannot: the order is one worker's parcel with one QR. So the planner surface stays **order-level** and `assign_production_bulk` **fans one order-keyed line out into N run-keyed assignments** for the same employee instead — same ADR-009 outcome (the run is the assignment key), no FE change. `get_production_assignments` groups them back into one row per order.

### 2. `assign_production_bulk` resolves by `run_id`

> ⚠ **Also superseded — see §1.** What shipped: `runs_for_line` gained the `product_id` half of the key (used by posting, §3), and the `> 1` case in assignment became a fan-out rather than a refusal — **except** where two runs share one product, which is a genuine MRP duplicate and is still refused. That distinction is load-bearing; blurring it was a real defect in the first cut.

### 3. Posting attributes each product to its own run

`_record_order` resolves the run per product — via the product's demand — instead of reusing `a.run_id` for all of them. Each product's PRODUCE legs land on the run that planned it, so every run's produced quantity is real and its demand closes on its own evidence.

**This removes informal multi-output entirely.** After this change a run's PRODUCE legs carry one item again, which is what the schema, ADR-015's divisor, and MRP's netting all already assume.

### 4. What does NOT change

- **The schema.** `Bom.output_item_id`, `ProductionRun.output_item_id NOT NULL`, and the unique constraint all stay. No migration on the output cardinality.
- **The demand model.** One demand per (order, product), gross target, ADR-005 intact.
- **ADR-011's status derivation** and the `demand.done` seam.
- **The ledger and genealogy.**

### 5. True joint production stays deferred

A single process that inherently yields several items — a harvest grading into A/B/C, a by-product — is a **different** problem and is *not* solved here. It needs a real multi-output model plus an allocation policy (by sales value, not quantity), and it remains genuinely demand-driven: nothing in the current business requires it. It should get its own ADR when a customer asks.

Recording the distinction explicitly, because conflating them is what produced the wrong diagnosis:

| | Multi-**product order** | Multi-**output run** |
|---|---|---|
| Cause | several independent products batched under one assignment | one process inherently yielding several items |
| Costs | separable — each product has its own BoM and run | genuinely joint — no non-arbitrary split |
| Fix | **this ADR** — key on the run | a real allocation policy |
| Status today | live and common | hypothetical |

## Consequences

**Gained.** Multi-product orders become assignable. Every run's produced quantity becomes real, so demands close on their own evidence. Costing stops seeing foreign items on a run, which removes the *practical* impact of the quantity-average divisor without any allocation work. ADR-009 is finished for FG.

**Cost.** ~~An FE contract change: the assignment surface goes from one row per order to one row per run.~~ **None, as built.** The QR decision removed it — the planner keeps assigning an order, the service fans out, the read path groups back. The only response change is that the assignments payload now actually returns its `orders` list (it was silently empty; see Sequencing step 3).

**The QR — DECIDED 2026-07-26. One QR per order stands; the split is invisible to the floor.**

> "In physical site, an Order will be entirely for a worker and we'll need to use 1 QR… from the worker's perspective, Order will be the main guy and it covers all products in that order with 1 QR."

So [[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]]'s "one QR per order" survives — but on the **operational** ground it was really resting on (an order is one worker's parcel of work), not on the arithmetic claim that an order has one run. **ADR-011's premise was wrong and its conclusion was right.**

This draws the seam precisely: **order-level is the human boundary; run-level is the accounting boundary.**

| | Unit | Why |
|---|---|---|
| QR, produce sheet, worker submission, planner assignment | **the order** | it is one worker's parcel of work; the floor never sees a run |
| demand, run, produce leg, cost, lock, `done` | **the (order, product) run** | each product is separately planned, costed and closed |

The service translates between them. Nothing about the split reaches the floor.

**Consequence for the payload — this is smaller than first scoped.** Steps 2–3 were written assuming the FG assignment payload had to carry `run_id`, i.e. an FE change. Given this decision it does not: the planner keeps assigning an **order** to a worker, and `assign_production_bulk` **fans that one order-keyed item out into N run-keyed assignments for the same employee** — which is what ADR-009 wanted all along, and is backend-only. The read path groups them back by order so the planner surface is unchanged.

Fan-out also makes ADR-007's exercised lock behave correctly per product: a run whose work has begun keeps its worker while its siblings stay re-plannable, instead of the whole order locking as a unit.

**Risk.** Existing assignments are keyed on `run_id` already (ADR-009 shipped that), so no assignment data migration is expected — but this must be verified against RDS before building, not assumed.

## Sequencing

1. ✅ **Re-key `runs_for_line` to `(order, product)`** and add the missing multi-product test. Ships alone; makes the existing guard honest. — *shipped `416a4a2`*
2. ✅ **`_record_order` resolves the run per product.** The one that fixes costing and the stuck runs. — *shipped `416a4a2`* (was step 4)
3. ✅ **Fan out assignment.** `assign_production_bulk` turns one order-keyed item into N run-keyed `ProductionAssignment` rows for the same employee, workload split in proportion to `planned_qty` (remainder to the last run, so an employee's `total_workload` is unchanged); `get_production_assignments` groups them back into one row per order. **Backend-only.** — *shipped `2cca511`*
   - The uniqueness guard is preserved on a distinction that must not be blurred: **one run per PRODUCT fans out; two runs for the SAME product is a genuine MRP duplicate and is still refused.** Conflating them was a defect in the first cut, caught by two existing tests.
   - Fixed en route: `ProductionOrder.order` and `CustomerOrder.customer` are both `lazy='noload'` and this payload had no eager load, so `if po and po.order` was never true and **every order row was silently dropped** from the assignments response. Pre-existing, untested, now `selectinload`ed.
4. ✅ **`_record_order` refuses an unresolvable product** instead of attributing it to the assignment's run. A product with no run, or with duplicate runs, now raises and names the product. — *shipped*
5. ~~**Retire `production_order_id` as a resolution key.**~~ **DISSOLVED — already satisfied by steps 3 + 4.** `runs_for_line` is the only order→run resolver in the codebase and has exactly two callers: assignment (order alone → N runs → fan out, which is now the *intended* path, not a fallback) and posting (order + product → exactly one, or refuse). Every remaining order-keyed use is legitimately order-level: the QR/scan, fulfilment, and the planner display. Nothing was left to retire, so nothing was changed.

**All steps complete.** Steps 1–2 carried the costing and stuck-run fixes, step 3 unblocked assignment, step 4 closed the guess. **No FE work is required by this ADR.**

**No FE work is required by this ADR.** The QR, the produce sheet, the worker submission and the planner's assign action all stay order-level.

## Open Questions

1. ~~**The QR.** One per run, or one per order routing by product?~~ **RESOLVED 2026-07-26 — one QR per order; the service fans out.** See Consequences. This also removed the FE dependency from steps 2–3.
2. **Does any live assignment row carry a null `run_id`?** If so, step 3 needs a backfill.
3. **Is `_record_extra:400-407`'s fallback to `a.run_id` the same bug?** It looks like it. Confirm and fold in, or split it out.

## Related

[[ADR-009 — Assignment Targets the Run, the Production-Layer Unit of Work]] · [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]] · [[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]] · [[ADR-012 — A Demand Cannot Be Over-Committed; Excess Is the Extra Path]] · [[ADR-015 — Cost Is Derived From the Ledger; Only Purchase Cost Is Stored, Cache When Proven]] · [[Extensibility Audit — 2026-07-26]] · [[Extensibility Fix Plan]]
