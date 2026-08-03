# Extensibility Fix Plan

#module/production #module/stock #status/active

Triage of every finding in [[Extensibility Audit — 2026-07-26]] into three tracks. The audit says what is true; this says what we do about it.

~~**Nothing here is committed work.** Track assignment is a recommendation.~~ — superseded by the progress below.

---

## Progress — 2026-07-27

**Track A is closed. Four ADRs came out of it that were not in the original plan** (023, 024, 025 written; 011 step 3 and 021 finally built). Tests went **240 → 560**.

⚠️ **This is no longer code-only.** Two migrations — `locplan01` then `adr021tp01` — must be applied **before** deploying, or every MRP read raises: `on_hand_for_mrp` now always passes `planning_only=True` and the column will not exist. Rollback is no longer "redeploy the previous image".

| | State |
|---|---|
| **Track A** | **16/17 shipped.** A5 shipped then reverted (see its note). A1's remaining half became [[ADR-024 — FG Assignment and Posting Key on the Run, Not the Order]] step 1. |
| **[[ADR-024 — FG Assignment and Posting Key on the Run, Not the Order]]** | **BUILT, all steps.** Supersedes C2's live half. No FE work required — the QR decision removed it. |
| **[[ADR-023 — The Demand Names Its Commissioning Document Polymorphically; Readers Dispatch on a Registry]]** | Drafted, **not built**. This is B1. |
| **[[ADR-025 — Stock Coverage Is a Promise; It Must Be Reserved by a Pick, Not Merely Netted]]** | Drafted, **not built**. New — found in live data, not code reading. |
| **Track B** | **2/5 built.** **B2 ✅** — ADR-011 step 3, the fulfilment transition machine (`365df7e`). **B3 ✅ (partial)** — `Location.counts_for_planning` shipped (`c63bd98`, migration `locplan01`); the `ItemType` policy-row half is untouched. B1 has a spec ([[ADR-023 — The Demand Names Its Commissioning Document Polymorphically; Readers Dispatch on a Registry]]) and is unbuilt. B4/B5 untouched. |
| **Track C** | **0/7 built**, and C2 dissolved into ADR-024. |
| **[[ADR-021 — Fulfilment Relocates Stock by Transfer; FG Issues Out at Delivery, Extras Land in the Warehouse]]** | **BUILT** (`e66fa1a`, migration `adr021tp01`) — was listed here only as a downstream blocker. |
| **[[ADR-025 — Stock Coverage Is a Promise; It Must Be Reserved by a Pick, Not Merely Netted]]** | **steps 1–3 BUILT**; step 4 blocked. See [[Fulfilment Relocation Build Plan (ADR-011 step 3 → 021 → 025)]]. |

### Also fixed, found by auditing the frontend rather than the backend

- **`stage_gated` was never serialized** — computed since the LAB rollout but omitted from `_serialize_node`, so the planner's ADR-018 lock was dead: gated rows stayed editable, inflated the create count, and had their overrides posted.
- **`get_production_assignments` returned an empty `orders` list, always** — `ProductionOrder.order` is `lazy='noload'` with no eager load, so the guard was never true. Pre-existing and untested.
- **MyWork showed N cards per multi-product order** — the ADR-024 grouping existed only on the planner side. One card per order now, each line carrying its own run.
- **`requirements_summary` measured the wrong location** — netted against `EMP-<id>` unconditionally, so on a POOL stage the home card and the job screen contradicted each other.
- **A MyWork pick was delivered to `EMP-<id>`** even when the consume drew from a stage floor. The chain (consume → shortage → delivery) now agrees end to end.
- **`confirm_plan` silently dropped its overrides** — keys arrive from JSON as strings and are looked up as ints. Latent until the DRAFT worksheet became the first caller to send any.

### Frontend

- **Stage form** → one "ประเภทขั้นตอน" selector; invalid pairs are now unrepresentable rather than rejected by a 400. Legacy rows get a guided conversion.
- **Plan worksheet at DRAFT** → ยืนยันแผน now opens the editable worksheet *before* committing and submits the quantities, instead of confirming blind. Fixes the ADR-008 inversion.

### Open, none blocking

Two RDS checks before deploy (unsupported stage pairs; `employee_id IS NULL` progress events) · the ADR-015 §Decision 2 text amendment that A3 created · unit dropdowns falling back to the global list · `AssignWipModal` silently wiping order assignments (pre-existing, worth a ticket) · `generate_runs_for_production` aborting a whole batch on one failing line · no test runner in `lalil-web`, so ADR-003's BE/FE algorithm parity is still enforced by discipline alone.

**Test plan: [[Release Test Plan — 2026-07-27]].**

---

## The three tracks

| Track | Character | Gate to start |
|---|---|---|
| **A — Silence** | Fixes a wrong number today, or converts silent wrongness into a loud refusal. No ADR, no migration, no design. Each item stands alone. | none |
| **B — Capability** | Generalizes a seam so future additions are data, not surgery. Needs an ADR. Internal order is fixed. | ADR per item |
| **C — Schema** | A cardinality or unit assertion in the schema. Migration + FE contract. Independent of each other. | **build on demand only** |

### Why A before the root causes

The root causes are about **capability** — what the system *can* represent. Most individual findings are about **silence** — wrong numbers produced today with no error. Silence is the urgent class: it corrupts data now. A capability gap only hurts when a customer actually asks.

Track C especially: do **not** pre-build. Its items are independent, expensive, and mostly demand-driven. Until one is genuinely needed, Track A's job is to make the system **refuse loudly** at that boundary rather than produce wrong numbers.

~~**The exception is C2.**~~ **RESOLVED 2026-07-27 — there is no exception; Track C is entirely on-demand again.** Implementing A5 suggested multi-output runs were already live on the worker path, which would have made C2 urgent. Investigating properly showed the opposite: those multi-item runs were an artifact of the posting layer keying on the order instead of the run, fixed backend-only by [[ADR-024 — FG Assignment and Posting Key on the Run, Not the Order]] with **no schema change**. Runs carry one item again. **True joint production (grading, co-products, by-products) remains hypothetical and deferred** — see C2's note below.

---

## Track A — Silence (no design, do now)

Ordered roughly by payoff per effort. Each is independently shippable and testable.

| #      | Fix                                                                                                                                                                                        | Anchor                                                                | Note                                                                                                                                                                                                                                                                                                                                             |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| A1 ✅  | `runs_for_line` counts DONE runs → bulk assignment permanently blocked                                                                                                                     | `production_run_service.py:62`, `production_service.py:474`           | **CLOSED.** Shipped `a951908` fixed only the ADR-012 DONE+top-up case; its docstring premise ("MRP emits one FG run per order-line") was false — MRP emits one per **(order, product)** — so multi-product orders still raised. That half became [[ADR-024 — FG Assignment and Posting Key on the Run, Not the Order]], now **built in full**. |
| A2     | Delete the order-or-extra guard so WORKER/WIP runs report real produced                                                                                                                    | `production_run_service.py:274`                                       | 1 clause. Kills the 0/DRAFT vs `/detail` divergence.                                                                                                                                                                                                                                                                                             |
| A3     | Labor from an events-first fallback chain, not `location_mode`                                                                                                                             | `cost_conversion.py:235-242`                                          | Resolves the ADR-010 ↔ ADR-015 contradiction. No schema.                                                                                                                                                                                                                                                                                         |
| A4     | Repoint the 4 event-payload-sum consumers at the ledger; delete the 3 helpers                                                                                                              | `progress_service.py:148,188,206` + 4 call sites                      | Finishes ADR-013. These currently **gate** the extra store + delete. Verified.                                                                                                                                                                                                                                                                   |
| ~~A5~~ | ~~`_run_total_good_qty`: add the `item_id` filter~~ **SHIPPED THEN REVERTED**                                                                                                              | `cost_service.py:94`                                                  | See note below. Net effect: no change to the divisor; the flaw it targeted is C2's to fix.                                                                                                                                                                                                                                                       |
| A6     | Serial cost: recurse through the already-set `lot_id`                                                                                                                                      | `cost_service.py:100`, `stock_service.py:161`                         | Stops every serial family costing 0 forever.                                                                                                                                                                                                                                                                                                     |
| A7     | WORKER consume → `working_location_for_stage`, not `ensure_employee_location`                                                                                                              | `mywork_inventory_service.py:258`                                     | Makes POOL+WORKER floors usable at all.                                                                                                                                                                                                                                                                                                          |
| A8     | Quantity-based FG OUT idempotency (`Σ OUT − Σ IN < ordered`)                                                                                                                               | `production_fg_service.py:97-101`                                     | Stops a reship writing no ISSUE leg.                                                                                                                                                                                                                                                                                                             |
| A9     | Validate the `location_mode × execution_flow` **pair** against a whitelist                                                                                                                 | `production_stage_service.py:84-93`                                   | Pure guard. Silent→loud for unbuilt combinations.                                                                                                                                                                                                                                                                                                |
| A10    | Call `ensure_employee_qualified` from the worker path                                                                                                                                      | `production_service.py:441-513`, `mywork_target_service.py:251`       | ADR-020's gate currently never fires on the default flow.                                                                                                                                                                                                                                                                                        |
| A11    | Scope `fulfill_order`'s source locations instead of `location_id=None`                                                                                                                     | `production_fg_service.py:106-126`                                    | Containment only. Full fix is B4.                                                                                                                                                                                                                                                                                                                |
| A12    | `_stage_to_status`: return status from the one map; default DONE-or-raise, not PENDING                                                                                                     | `mywork_controller.py:82-101`                                         | Misfires on `DELIVERED` **today**.                                                                                                                                                                                                                                                                                                               |
| A13    | Re-stamp or lazily resolve `run.working_location_id`                                                                                                                                       | `production_run_service.py:618`                                       | Stops MRP-created runs pinning to WH-MAIN.                                                                                                                                                                                                                                                                                                       |
| A14    | One `extra_stage` helper both readers call; never the raw column                                                                                                                           | `production_status_service.py:138`, `progress_service.py:334`         | Partial — full vocabulary fix is B3.                                                                                                                                                                                                                                                                                                             |
| A15    | `resolve_spawn_item`: require `item_id`, or key on the unique `item_code`                                                                                                                  | `spawn_ledger_bridge.py:37-70`                                        | `item_name` has no unique constraint.                                                                                                                                                                                                                                                                                                            |
| A16    | Stage display order from `ProductionStage.sort_order`; enforce `is_active` in `create_run`/MRP                                                                                             | `production_status_service.py:43-48`, `production_run_service.py:587` | Both already have the column/flag.                                                                                                                                                                                                                                                                                                               |
| A17    | Doc hygiene: make `#status/` the single carrier (7 of 22 disagree); fix `Production — Architecture` §6 (pre-ADR-021 text); fix `CLAUDE.md`'s dead `Model — Order to Work Order Chain` path | vault + repo                                                          | Cheapest items in the audit. This mis-briefed the audit itself.                                                                                                                                                                                                                                                                                  |

**Before editing any of these:** only A1, A2, A4 anchors were verified line by line. The rest are agent code-reads — re-check the anchor, since `dev` moves.

> **A5 was shipped and then reverted (`17e178b` → `227bec2`). Worth reading before anyone re-proposes it.**
>
> The filter looked obviously right: a per-unit divisor should not mix items, and across unit groups it literally adds kilograms to pieces. It was wrong in effect, for a reason that only shows up one call away — **`_lot_unit_cost` sends every produced lot on the run, foreign ones included, to `_run_unit_cost`.** So all of them read whatever the divisor produces, while `_run_material_in` correctly stays unfiltered. Filtering only the divisor made a run producing 100 A + 100 B book `200 × (total/100)` = **2 × total**: inventory overstated, COGS understated, on every multi-product run.
>
> It also did not fix what it targeted — A and B read the *same* per-unit number either way. The filter changed the magnitude of a shared number, not the sharing.
>
> **Lesson for the rest of this plan:** a containment fix that touches one side of a ratio must be checked against the invariant, not just the local expression. The invariant here is **Σ(qty × unit_cost) over everything a run produced == the run's total cost**, and there is now a test pinning it (`test_multi_output_run_conserves_total_value`). Quantity-average allocation is imprecise per item but correct in aggregate; that is the right interim, and precision is C2's job.
>
> The unit-group hazard is real and still standing. It is narrower than broken value conservation, and not worth trading for.

---

## Track B — Capability (ADR each, order is fixed)

```
B1 → B2 → B3 → B4 → B5
```

| # | Work | Root cause | Why this position |
|---|---|---|---|
| **B1** | Collapse the demand ref to `(source_type, source_id)`; one `entity_stage_map` + one `on_source_done` registry keyed by source type | RC-2 | **Start here.** Cheapest per unit of payoff. Makes ADR-018 a real socket instead of a LAB-shaped hole, deletes the duplicated `order_stage_map`/`extra_stage_map` readers, and stops a third entity silently skipping projection + locking. → **ADR-023** |
| **B2** | The fulfilment-only transition table + one `advance_fulfilment(entity, to_stage)`; retire the fused `ALLOWED_TRANSITIONS` | RC-1 | ADR-011 **step 3**, never built. Needs B1's registry to hang on or it gets written twice. Collapses the ~6 scattered string guards. **Hard prerequisite for any ADR-021 work.** |
| **B3** | Enumerate/catalogue the extra chain; promote `ItemType` to a policy row; add `Location.counts_for_planning` and read it instead of `MRP_LOCATION_TYPES` | RC-1 | Mechanical, mostly additive. The Location flag also resolves the ADR-021 ↔ ADR-022 §5 contradiction and removes the "on hand but unavailable" gap (cold room, QC hold, subcontractor). |
| **B4** | A reversing leg on the produced sum; make `DONE` re-derivable rather than latched; then build ADR-021 | RC-4 | Highest chance of being **forced** by real operations — a customer rejection will happen. Unblocks rework / return / scrap-and-remake / QC hold. ADR-021 lands here, not earlier. |
| **B5** | Mode-agnostic stock façades (`receive_any`/`consume_any`/`transfer_any`) owning the single tracking-mode branch | — | Serial FG cannot be produced by the worker app at all today. Read side is already generic — do not touch it. |

**Also in B, decision-only (no code):** revive ADR-004's planner pick column. ADR-005 shipped the strict half without it, so a fully stock-covered order can never close — the one case where the half-built state is worse than either endpoint. Needs a call on whether to un-supersede that piece.

---

## Track C — Schema (on demand only)

Independent of each other. Each is a migration + an FE contract change + its own ADR. **Do not pre-build — with one exception: C2, which is already happening informally and carries a standing cost (see its note).**

| # | Assertion to remove | Triggered when the customer asks for | Note |
|---|---|---|---|
| C1 | `Item.production_stage_id` (item↔stage 1:1) → a route-step table | a new floor **mid-flow** (QC between stages, drying, subcontract) | Largest and most consequential. Also changes ADR-003's LLC node identity from `item` to `(item, stage)` — and ADR-005 *argues against* modelling this, so it needs an explicit amendment, not just code. |
| **C2** ⚠ | `Bom.output_item_id` scalar+unique; `ProductionRun.output_item_id NOT NULL` → output child table with `output_role` | **already happening — see below** | Pairs with a cost **allocation policy** (by sales value, not raw qty). A5 is containment, not preparation. |

> **⚠ C2 WAS MISDIAGNOSED — superseded by [[ADR-024 — FG Assignment and Posting Key on the Run, Not the Order]] (2026-07-26).**
>
> The observation was right: `mywork_target_service._record_order:340-350` stamps **every product of a multi-product order with the one assignment `run_id`**, so runs really do carry several items. The conclusion — "the schema's one-output-per-run is too narrow" — was wrong.
>
> Verified empirically: `sync_order_demands` creates **one demand per (order, product)**, MRP creates **one run per demand**, so a 2-product order has 2 runs. `runs_for_line(production_order_id=…)` returns **2**. The demand and run layers are correct and consistent; it is the **assignment and posting layers that key on `production_order_id`** — which [[ADR-009 — Assignment Targets the Run, the Production-Layer Unit of Work]] already said they must not, and which the WIP lane already does correctly.
>
> So the multi-item runs are an **artifact of a posting bug**, not genuine joint production. The schema is right. ADR-024 fixes it with no output-cardinality migration.
>
> **True joint production** — one harvest grading into A/B/C, a by-product — is a separate problem, still genuinely demand-driven, still unbuilt. It keeps the C2 slot below; ADR-024 takes the live half.
>
> **Track A could not contain this — it tried and backed out.** A5 scoped the cost *divisor* to `run.output_item_id` and was reverted once multi-product runs were confirmed common: because every produced lot on a run reads that one divisor while `_run_material_in` stays (correctly) unfiltered, the filter broke value conservation without fixing the per-item imprecision it targeted. See the A5 note in Track A.
>
> **So there is no interim mitigation in place.** The divisor is quantity-average across all of a run's outputs: aggregate-correct, per-item blind. A high-value grade and a cheap by-product from one run are priced identically, and across unit groups the divisor adds kilograms to pieces. Both are live today and only C2 fixes them.
>
> **Consequence for triage:** C2 should be treated as a live correctness problem with a known workaround, not as a capability to build when asked. It is the one Track C item with a standing cost to *not* doing it.
| C3 | `uq_production_order_order_id` + `TransportSheetOrder.production_order_id unique`; add `delivered_qty` | partial delivery, multiple trucks, split shipment | ADR-021 Open Question 1, unanswered. |
| C4 | `OrderItem.quantity` `Integer`→`Numeric` + `unit_code` + `base_qty` | selling anything by weight or volume | Smaller than C1-C3. The head of the demand spine is the one place UnitGroup never reached. |
| C5 | `ProductionRun`/`ProductionRunLot` qty → add `qty_unit_code`, thread as `entry_unit_code` | producing in a unit other than the stock unit | Conversion machinery already exists and is simply never reached. |
| C6 | `StockLot` → add `expiry_date`; `Item`/`ItemType` → `shelf_life_days`; one shared `_issue_order()` so FIFO→FEFO is one change | a perishable, or expiry-based recall | Zero domain hits for expiry today. FIFO is the `ORDER BY` of 4 repo functions. |
| C7 | The 5 spawn custody tables: `spawn_name` string → `item_id` FK; drop the duplicate `serial_no` | a second serial family needing custody/damage/return | ADR-014 generalized the **stock** half; the **custody** half is still a per-family clone. |

**Deferred decision, not scheduled:** ADR-003's BE+FE double LLC implementation. The hatch (`generate_runs(dry_run=True)`, debounced) would make BE the single implementation and give preview==create by construction. Increasingly the wrong trade as netting rules accumulate — but a real UX cost to change.

---

## Open questions — answer before A5, C2, C7

Three findings depend on live data, not code. Each could make an item urgent or a non-issue:

1. ~~**Does a `ProductionExtraItem`'s item ever differ from its run's `output_item_id`?**~~ **ANSWERED 2026-07-26 — yes, and by a wider path than the question assumed.** Not just extras: `mywork_target_service._record_order:340-344` stamps every product of a multi-product order with the one assignment `run_id`. Foreign-item legs are mainline, not an edge case. The cost divisor **was** wrong in production. A5 contains it; C2 closes it. See the C2 note above.
2. **Are there duplicate serial item names?** Gates whether C7's collision is live or theoretical.
3. **How often is a run finalised short?** Gates how often A1's assignment block actually fires.

---

## Do not disturb

[[Extensibility Audit — 2026-07-26]] §7 lists nine things investigated and found **already good** — data-driven routing stages, the ADR-018 additive module shape, satisfy-from-stock contributions, per-employee attribution, the read side of lot-vs-serial, the naming engine, spawn stock mirroring, multi-lot cost spreading, and ADR-006's no-auto-routing bet. Read it before touching adjacent code.

The pattern to hold new work to: **ADR-018 for additive flows, ADR-022 §5 for amendments** — widen what the system *sees* without automating what people *do*, and name the superseded line to the sentence.

## Related

[[Extensibility Audit — 2026-07-26]] · [[Model — Production Ledger]] · [[Production — Architecture]] · [[Production Stage Model]] · [[ADR-011 Build Plan]]
