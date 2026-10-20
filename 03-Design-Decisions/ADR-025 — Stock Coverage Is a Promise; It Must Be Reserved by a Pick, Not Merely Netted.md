# ADR-025 — Stock Coverage Is a Promise; It Must Be Reserved by a Pick, Not Merely Netted

#decision #module/production #module/stock #status/partial

## Status

**Sequencing steps 1–3 BUILT 2026-07-27. Step 4 is BLOCKED — see §4-blocked.**

| Step | State |
|---|---|
| 1 — `Location.counts_for_planning`, COMMITTED excluded from planning | ✅ `c63bd98`, migration `locplan01` |
| 2 — settle the release question (§2b) | ✅ resolved; ADR-021 moved the exit to the PACKED transfer |
| 3 — `confirm_plan` creates the picks | ✅ `e34daba` |
| — attribution + release + reversal (build-plan stage 3) | ✅ `cea881a` |
| 4 — retire `unfulfilled_fg_order_qty` | ❌ **BLOCKED** — the premise is false, see §4-blocked |

Arose from a live observation on `lalil_dev`, not from code reading — see Evidence.

**What is true now:** a covered demand gets a self-approving `PRODUCTION_DEMAND` pick that moves the stock into `COMMITTED`, which is `counts_for_planning=False`, so the pool stops offering it. `held(demand) = Σ IN − Σ OUT` over that demand's picks, derived from the ledger. It releases automatically at `PACKED` and reverses on four administrative paths. ADR-012's cap was verified to count a pick and a run together (Open Question 1, answered).

**What is not:** §2's claim that `COMMITTED` and `unfulfilled_fg_order_qty` overlap is **false** — they cover disjoint categories, so the derived term could not simply be deleted. It was instead **re-keyed to the ledger and made correct** (`2f0d52f`): ownership now resolves lot → PRODUCE leg → run → demand → production_order, never through the colliding `StockLot.source_id`. On live data that took item 4 from netting 26 (of which 1 was genuinely spoken for) to netting 10, and availability from 0 to 16.

**The remaining gap** is the window from produce to `PACKED`, where an order's FG sits in a plannable location, correctly *netted* but not *reserved*. Closing it means extending the reservation to production **output** — which would also fix the observed theft where one order's anonymous FIFO ate 9 units out of another's lot, and would make §2's "COMMITTED owns the reservation" true rather than aspirational.

## Context

When MRP nets a demand against available stock and finds it covered, it creates **no run**. That decision is a **promise**: those units will be there when the order is fulfilled. Nothing keeps the promise.

- The units are not reserved.
- No pick is raised to claim them.
- Nothing re-checks the decision afterwards.

So the pool a covered line is relying on stays fully visible to every later production, which can take it. The earlier production is then left with a confirmed order line, **no run**, and **no signal** — the line simply never gets produced.

### Evidence — observed, not theorised

Two productions, one day apart, same two products. `m_item` 4 (สินค้าเห็ดหลินจือ): **26 physical** in `WH-MAIN`.

| Moment | Physical | Promised to open orders | Free | MRP decision |
|---|---|---|---|---|
| PROD-…-00037 (`production_id` 38) confirmed | 26 | 25 | **1** | covered → **no run**. Correct at the time. |
| `production_id` 39 confirmed | 26 | 26 | **0** | not covered → run created. Correct at the time. |

The delta is exactly one unit: production 39's own order line. **Both decisions were right when they were made.** No code is misbehaving.

But production 38 is now, silently:

```
item 4 | gross 1 | on_hand 0 | suggested_produce 1.0 | already False
```

MRP wants a run for it and there isn't one. Production 38 is `CREATED`, its line is committed to a customer, and nothing in the system will produce it or say so. It was discovered only because someone happened to re-open the worksheet.

### Why this is structural, not a bug to patch

[[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]] already got the model right: a demand is closed by **contributions**, and a contribution is either a run *or a pick*. Stock coverage is supposed to be claimed by a **pick** — that is what makes the demand's account balance without producing anything.

The pick is therefore the reservation mechanism, and it already has somewhere to put the goods: [[ADR-004 — Demand May Be Satisfied From Stock Via Picking, Not Only Production]] and ADR-005 both route a demand-satisfying pick to the **`COMMITTED` location**, which is deliberately outside MRP's available pool precisely so that reserved stock stops being offered to anyone else.

**The machinery exists. Nothing invokes it at plan time.** ADR-004's planner Picking-qty column — *"Confirming the plan creates runs (produce qty) **and** picking requests (pick qty) in the same action"* — was never built, and ADR-004 is marked `#status/superseded`, so the one place a builder is told not to read is the only place that requirement is written down. [[Extensibility Audit — 2026-07-26]] §6 flagged this as "the clearest case in the corpus where the half-built state is worse than either endpoint". This ADR is that finding, observed in production data.

So the defect is not "MRP nets wrongly". It is that **netting decides not to produce, and then nothing claims what it decided to rely on.**

## Decision

**Confirming a plan must create the picking requests for the stock-covered portion of every demand, in the same action that creates the runs. A covered demand is closed by a reservation, never by an absence.**

### 1. Coverage becomes a contribution, not a silence

Today `confirm_plan` → `generate_runs_for_production` creates runs for `to_produce` and does nothing for the covered remainder. It must also raise a `PickingRequest` for `min(gross, available)` per covered demand, ref'd to that demand (`ref_type='PRODUCTION_DEMAND'`), which ADR-005 already routes to `COMMITTED`.

Consequence: the stock leaves `on_hand_for_mrp` the moment it is promised, so the next production nets against what is genuinely free. The race disappears — not by locking, but because the pool stops lying.

### 2. `COMMITTED` is the ONE reservation mechanism; the order-commitment netting is retired

**Decided 2026-07-27 (revised twice — see below).** There are currently **two** mechanisms claiming to reserve FG, and they overlap:

| Mechanism | How it reserves | State |
|---|---|---|
| **`COMMITTED` location** | stock is physically transferred there by a demand-satisfying pick | move works; **exclusion from MRP does not** |
| **`unfulfilled_fg_order_qty`** | derives "FG committed to unfulfilled orders" and subtracts it from availability | **reads the wrong key** — see below |

**Decision: `COMMITTED` owns the reservation. `unfulfilled_fg_order_qty` is retired from `on_hand_for_mrp`.** One mechanism, and a physical one: reserved stock is stock that has *moved*, not stock inferred to be spoken for. Availability becomes "what is in a location that counts for planning", full stop.

**Why the derived mechanism cannot be kept.** It is broken in a way that produces plausible numbers rather than errors:

```
mywork_target_service.py:337   produce_fg(..., ref_id=assignment_id, ...)
mywork_inventory_service.py:444     source_id = ref_id        ← stores an ASSIGNMENT id
stock_repository.py:430             po_id = int(source_id)    ← reads it as a PRODUCTION ORDER id
```

Both are small sequential integers, so they collide instead of failing. Observed on `lalil_dev`: lot `FG-PO34-4` carries `source_id 38`, `FG-PO35-4` carries `40`, and every such id also resolves to *some* valid production order — so the query happily nets against unrelated orders' fulfilment status. It also sweeps in `FG-EX*` lots, which are **extras, not order commitments**, and it covers only produced-FG-tagged lots — purchased stock and WIP demand picks are netted by nothing at all.

The `on_hand_for_mrp(item 4) = 0` that drove the Evidence case above was computed this way. It reached a defensible answer by luck.

Retiring it also deletes the bug rather than fixing it.

**Prerequisite that has not changed:** `COMMITTED` is typed `PRODUCTION`, and [[ADR-022 — Component Demand Explodes From Planned Production, Not From the Netted Remainder]] §5 widened `MRP_LOCATION_TYPES` to include `PRODUCTION`, so COMMITTED stock is still counted as available. The fix must not be another type special-case — that is exactly what broke it. Availability becomes a **property of the location**: [[Extensibility Fix Plan]] item **B3** (`Location.counts_for_planning`, read by `on_hand_for_mrp` instead of `MRP_LOCATION_TYPES`). Fulfilment keeps its own separate scope, so orders can still ship from COMMITTED.

This is a worked example of the audit's root cause 1: behaviour bound to a closed enum, where a later locally-correct change to that enum silently inverted an invariant elsewhere, leaving only a comment that had quietly become false.

### 2b. Reserved stock must say what it is reserved FOR

A reservation that cannot be released is a leak. Cancelling an order, removing a line from a plan, or re-planning must return the stock — which requires knowing **how much of the COMMITTED balance belongs to which demand**.

`StockBalance` is keyed `(lot, location)` and carries no demand, so the balance alone cannot answer it. The pieces to answer it already exist: the transfer INTO COMMITTED is a `StockMovement` with `ref_type='PICKING_REQUEST', ref_id=<pick>`, and `PickingRequest.demand_id` names the demand.

So attribution is **derivable from the ledger** — `Σ IN − Σ OUT` over COMMITTED movements grouped by pick → demand — which matches how this system already treats produced, picked and cost ([[ADR-001 — Production Run Is the Production Ledger]], [[ADR-015 — Cost Is Derived From the Ledger; Only Purchase Cost Is Stored, Cache When Proven]]). No reservation table, no third truth.

**RESOLVED 2026-07-27 — and the question above was overtaken by ADR-021.** It framed the choice around `fulfill_order` issuing location-agnostically. [[ADR-021 — Fulfilment Relocates Stock by Transfer; FG Issues Out at Delivery, Extras Land in the Warehouse]] moved the real stock exit to the **PACKED transfer**, and scoped the delivery issue to `TRANSPORT` alone — so the delivery issue never sees `COMMITTED` at all. **The release belongs at PACKED, not at delivery.**

**As built:** the release leg names the same picking document under a different type — `('PICK_RELEASE', picking_request_id)` — so both halves net on `ref_id`. Reusing `PICKING_REQUEST` would have been quieter and wrong: `production_demand_service.picked_qty` computes a demand's pick contribution as Σ of the **OUT** movements on that ref, so returning goods would have made the demand read as *more* fulfilled. Keying the release to the *demand* was also rejected — a demand may hold several picks, so a demand-keyed release cannot say which reservation it cleared.

**A defect this exposed, now fixed:** `COMMITTED` was inside `FULFILMENT_LOCATION_TYPES`, so the staging walk at PACKED — an anonymous FIFO — could draw *another* demand's reserved stock under its own ref, leaving the robbed demand holding a reservation over goods that were gone. `COMMITTED` is now excluded from that scope, and stock leaves it **only** through an attributed release. Reserved stock still ships: pack releases to `WH-MAIN` first, then the staging walk finds it.

### 3. The planner sees and controls the split

[[ADR-003 — MRP Uses Low-Level-Code Aggregation; Planner Is a Flat Per-Item Worksheet]] gives each node a produce qty. It gains the **pick qty** beside it, defaulted to the covered amount — reviving ADR-004's column. Editing either re-cascades as today. This is the affordance that makes the strictness usable, and it is the half ADR-005 shipped without.

**Blocked on a prerequisite: the planner is not available at the moment the decision is made.** `ProductionDetailV2` renders the plan worksheet (`GenerateRunsButton` → `PlanRow`, with its produce inputs, the `stage_gated` lock and the ADR-022 §4 force-edit) **only when the production is NOT draft**. While DRAFT the user gets a read-only BoM overview and a confirm button that calls `confirmProductionPlan(id)` with no payload — so `confirm_plan` always runs with `overrides=None` and MRP decides everything unaided.

The editable worksheet therefore appears only *after* the commit point, which inverts [[ADR-008 — Iterative Planning Runs on a Draft-Phase Production]]: DRAFT is supposed to be the sandbox you shape the plan in, and confirm the moment it is persisted.

The backend is already ready — `confirm_plan(production_id, data)` reads `overrides` and `extra_overrides` and forwards them. Only the frontend needs to surface the worksheet during DRAFT and submit the edited quantities with the confirm. Note the required split: `GenerateRunsButton` currently *creates runs on click*, which at DRAFT would violate "draft writes nothing" — the worksheet's UI must be separated from its create action.

*(Not to be confused with `MrpPlannerPage` at `/production/plan`: that is a standalone what-if calculator over ad-hoc item lines, carries no `production_id`, and is unrelated to this.)*

### 4. A covered demand still closes honestly

ADR-005's rule stands: `target_qty` is GROSS and the demand stays open until the pick's OUT leg contributes. With §1 the pick now exists, so a fully stock-covered order **closes on its own evidence** instead of staying open forever. That is the other half of the audit's finding.

### 5. What this does NOT do

- **No stock is moved at plan time beyond the transfer into `COMMITTED`.** Fulfilment still issues at packing (or at delivery under [[ADR-021 — Fulfilment Relocates Stock by Transfer; FG Issues Out at Delivery, Extras Land in the Warehouse]]).
- **No auto-regeneration.** This ADR removes the *cause* of silent shortfalls; it does not add a background process that re-plans confirmed productions. Existing productions stranded by the old behaviour are not backfilled.
- **No change to run creation** for the produced portion.

## Consequences

**Gained.** A netting decision becomes a fact in the ledger rather than an assumption. A later production cannot take stock an earlier one is relying on. A stock-covered order closes. ADR-004's design is finally built, in the place ADR-005 left for it.

**Cost.** Confirming a plan now writes picking documents, so it is a heavier action with more to roll back if it fails part-way. Note the existing hazard here: `generate_runs_for_production` calls `create_run` inline in its loop, so one failing line already aborts the whole batch — adding picks to the same loop widens that blast radius. **Fix the batch semantics first, or make the pick creation a second pass.**

**Tradeoff accepted.** Reserving at confirm makes the plan less freely revisable: un-confirming or re-planning must release the picks.

> **⚠ This paragraph originally said a pick "is exactly the 'exercised' signal [[ADR-007 — Planning Is Iterative Until a Line Is Exercised; the Exercised Lock]] describes", which implied a picked line is FROZEN — contradicting Open Question 3 and the build plan, which both say dropping a line must cancel its picks and return the stock. Settled 2026-07-27 in favour of REVERSAL**, on two grounds: `production_lock_service` does not in fact count a pick as an exercised signal, so the code already sided that way; and once Sequencing step 3 lands, *every* stock-covered line carries a pick, so treating a pick as frozen would make the common case permanently un-droppable. A pick reserves stock; it is not work begun.

**Risk.** If picks are created but the `COMMITTED` transfer fails, stock is promised twice. The pick must be transactional with the confirm.

## Sequencing — order is load-bearing, not a preference

Retiring the derived netting before the physical reservations exist would make every unit of committed FG look free at once. On the observed data that flips item 4 from **0 available to 26**, and MRP would immediately stop planning work it should plan. The two mechanisms must swap over, never both be absent.

1. **B3 — `Location.counts_for_planning`**, with `COMMITTED` seeded `false` and `on_hand_for_mrp` reading the flag instead of `MRP_LOCATION_TYPES`. Fulfilment's scope stays separate so orders still ship from COMMITTED. *At this point reservations become real, but nothing yet creates them — so availability is temporarily netted by BOTH mechanisms. That is over-strict, not wrong: MRP will over-plan slightly rather than under-plan. Acceptable as a transient, not as a resting state.*
2. **Settle the release question in §2b** — how a reservation's OUT leg at fulfilment is attributed. Without this, step 3 creates reservations nothing can clear.
3. **`confirm_plan` creates the picks** (§1), so covered demands hold real reservations.
4. ~~**Retire `unfulfilled_fg_order_qty`** from `on_hand_for_mrp`, and delete it.~~ **BLOCKED — investigated 2026-07-27 against live data. Do NOT delete it. See §4-blocked below.**
5. **Backfill or accept.** Stock currently reserved only in the old, derived sense has no COMMITTED movement behind it. Either backfill picks for open covered demands, or accept a one-off correction where MRP re-plans them. *Decide deliberately — this is where the numbers move.*

Steps 1 and 4 must not be separated by long, and step 4 must never precede step 3.

## §4-blocked — why retiring the derived netting is not safe

Investigated against `lalil_dev` on 2026-07-27. **§2's premise that the two mechanisms overlap is FALSE. They cover disjoint categories.**

- **`COMMITTED`** only ever holds stock **drawn from existing inventory** by a `PRODUCTION_DEMAND` pick. Verified: every movement touching that location carries `ref_type='PICKING_REQUEST'`.
- **`unfulfilled_fg_order_qty`** nets **FG produced for an order that has not shipped**. That stock never enters COMMITTED, so `held_qty` for it is structurally 0.

**The unreserved window.** From the produce post until `PACKED`, an order's FG sits in a **plannable** location with no pick, no COMMITTED transfer and no TRANSPORT staging. ADR-021's TRANSPORT starts at `PACKED` — the *end* of the window, not its span. Nothing else covers it: `_committed_pools` and `exclude_run_ids` are same-production only (the latter by explicit design), and `staged_elsewhere` sums run **input** picks, never FG output.

**Live instance:** PO 33 / order 33 — ordered 10, `fulfilment_stage IS NULL`, nothing issued, demand fully produced. Ten units are owed to it and unreserved. Retiring the term takes `on_hand_for_mrp(item 4)` from 0 to 26 and offers all ten to the next production.

**Combined with step 3 that becomes a hard shipment failure, not just under-planning.** A later production nets against those units, `confirm_plan` reserves them into COMMITTED, and order 33's `PACKED` then finds nothing: `stage_order_fg_to_transport` cannot see COMMITTED, and a staging gap deliberately does not raise. **Order 33 silently ships zero.**

**But keeping it is also wrong.** The derived term does not protect its own category either. On live data it nets 26 while only 1 unit is genuinely spoken for — three of four lots resolve to the wrong order through the `source_id` key mismatch, and one is an *extra* (free inventory). It also measures the surviving balance of a producing lot rather than the order's outstanding claim, so when order 35's anonymous FIFO took 9 units out of order 33's lot, the protection for order 33 fell to 1 while it still owed its customer 10. It is structurally incapable of protecting the right quantity.

**So: replace, don't delete.** Two things must land *with* step 4:

- **(a) A correctly-keyed replacement** — the outstanding fulfilment claim of production orders still in the plannable pool (`fulfilment_stage IN (NULL, 'PACKING')`), excluding the production being planned, keyed through `ProductionRun.demand_id → ProductionDemand.production_order_id` — the join the rest of the system already trusts — and **never** through `StockLot.source_id`.
- **(b) Fix the provenance tag.** `_run_provenance_filter` matches `source_type IN ('PRODUCTION_RUN','PRODUCTION_RUN_LOT')`, but mywork stamps `'PRODUCTION_ASSIGNMENT'` even when the run is known. So **ADR-022 §3's own-output exclusion never fires for worker-produced order FG** — verified: `produced_on_hand_item(item 4, runs=(70,72,74,75)) = 0` for the very runs that made those lots. Today the double-count is accidentally cancelled by the term being retired. Remove the term and it goes live: gross 100 with 40 produced computes 20 instead of 60 — exactly the bug ADR-022 §3 says it fixed. **This one is worth fixing on its own merits, independent of step 4.**

**The better endpoint**, and what this ADR is really reaching for: extend the reservation to production *output* — a run whose demand names a production order transfers its output into COMMITTED attributed to that demand. `release_for_order` at PACKED already returns it to WH-MAIN before staging, so the plumbing exists. That also fixes the observed theft (order 35's FIFO eating 9 of order 33's units), which (a) does not, and it makes §2's "COMMITTED owns the reservation" true rather than aspirational.

**Until then**, §2's *"availability becomes what is in a location that counts for planning, full stop"* is only true once produced-for-an-order FG stops sitting in a plannable location.

## Open Questions

1. **Partial coverage.** A demand covered 3-of-10 gets both a pick (3) and a run (7). Confirm that ADR-012's `committed ≤ target` cap counts them together — it should, since both are contributions, but it has never been exercised with both present.
2. **Who approves the pick?** `picking_request_policy` decides approve-vs-auto-execute. A plan-time reservation that sits `PENDING` reserves nothing until approved. Likely it must auto-execute, which is a policy change.
3. **Release on re-plan.** Removing an order line from a confirmed production already deletes its un-exercised runs; it must also cancel its picks and return the stock from `COMMITTED`.
4. **Existing stranded lines.** Production 38 and any like it have a committed order line with no run and no pick. Out of scope by decision — new work is fixed, history is not backfilled.

## Amendment 2026-09-05 — Order-FG netting is ALL-OR-NOTHING (A′); partial coverage is no longer auto-split

The original decision netted an order FG's on-hand *partially*: a line covered 3-of-10 was confirmed
as a run of 7 **and** an automatic reservation of 3. In practice that silent make-vs-take split was
the wrong default — a planner confirming a *produce* order did not ask the system to carve part of it
off to stock, and the split was invisible on the worksheet (the row showed only `committed` as
"หักแล้ว", not the on-hand it had quietly netted). Superseded as follows:

- **An order FG nets on-hand ALL-OR-NOTHING.** *Full* coverage still reserves and the order ships
  from stock (this ADR's core promise, and the ADR-032 stock-dispatch trigger — kept). *Partial*
  coverage nets **nothing**: confirm produces the FULL order and reserves nothing. WIP/raw keep
  partial netting (correct MRP — don't re-make / re-buy what you have).
- **Partial satisfy-from-stock is now EXPLICIT**, raised on the demand row in the cockpit drawer as a
  `PRODUCTION_DEMAND` pick. It reserves through the SAME machinery (auto-approve policy → COMMITTED →
  `production_reservation_service`, reversal on re-plan) — only the *automatic* pass at confirm for
  the partial case is gone. `_reserve_covered_demands` still runs and still reserves the full-cover
  case.
- **Open Question 1 (run + pick together fill one demand under the ADR-012 cap)** is unchanged and
  still holds — it is now exercised via the explicit pick rather than the auto-split.

Implementation: `mrp_service.build_llc_plan` order-FG branch (`avail = on_hand if on_hand ≥ gross
else 0`), mirrored in the FE `computeLLC`. Tests:
`test_adr025_confirm_creates_picks` (full-cover unchanged; partial-cover produces full).

**Picking against a covered demand (opt-in run-shrink).** Because a partial produce order now plans
its full remaining, a covered demand has nothing left to reserve — so the drawer's satisfy-from-stock
pick can *reclaim* from the open run. A `PRODUCTION_DEMAND` pick carrying `shrink_runs_to_fit` frees
the shortfall by shrinking (or cancelling) the demand's DRAFT, unstarted runs
(`production_run_service.free_demand_capacity`) and then re-checks the ADR-012 cap. The shrink is
committed before the document-number step (which rolls the session back under the no-format fallback,
the same guard the reserve pass uses). Without the flag the cap stands as-is, so no other caller ever
loses a run. This keeps "produce full by default, take from stock explicitly" while letting the take
reduce the make in one action.

## Related

[[ADR-004 — Demand May Be Satisfied From Stock Via Picking, Not Only Production]] · [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]] · [[ADR-003 — MRP Uses Low-Level-Code Aggregation; Planner Is a Flat Per-Item Worksheet]] · [[ADR-007 — Planning Is Iterative Until a Line Is Exercised; the Exercised Lock]] · [[ADR-008 — Iterative Planning Runs on a Draft-Phase Production]] · [[ADR-012 — A Demand Cannot Be Over-Committed; Excess Is the Extra Path]] · [[Extensibility Audit — 2026-07-26]] · [[Extensibility Fix Plan]]
