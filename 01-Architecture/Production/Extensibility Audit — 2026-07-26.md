# Extensibility Audit — 2026-07-26

#audit #module/production #module/stock #status/active

## What This Is

A structured audit of one question:

> **When the customer adds a new kind of floor, a new process, or a new product — where does the system break, or force core surgery instead of adding a row?**

Run as four independent passes over the vault **and** the backend (`lalil-api`, branch `dev`): one per lens (new floor · new process · new product · ADR corpus). Each pass was required to attempt to *refute* its own findings before reporting — the "Refuted" section below is as important as the findings, because it marks what is already good and must not be disturbed.

### The benchmark for good design

[[ADR-018 — LAB Work Is Ordered Through a LabOrder; Gated Stages Cannot Be Opened Directly]] is the reference shape: LAB is an **additive** flow — it reuses the demand core, contributes to the main ledger, and required no core surgery. A new thing of that shape is **not** a weak spot.

A weak spot is where adding a new thing forces one of: editing a Python enum or literal, adding an `if code == "X"` branch, a schema migration, a new table, a cloned service — or where the data model simply cannot represent the new shape.

### Method limits — read before acting

- All findings come from **reading code**. No tests were run, no queries against live data.
- Four items are marked **verified directly** (§5) — those were re-checked line by line.
- Where a finding depends on live data (does an extra's item ever differ from its run's output item? are there duplicate serial item names?), that is stated, not assumed.
- The FE repo (`lalil-web`) was out of scope. Two findings ([[ADR-003 — MRP Uses Low-Level-Code Aggregation; Planner Is a Flat Per-Item Worksheet]]'s `computeLLC.ts` mirror, [[ADR-004 — Demand May Be Satisfied From Stock Via Picking, Not Only Production]]'s pick column) are **unverified on the FE side**.

---

## 1. Four Root Causes

Everything found reduces to four. The rest of this document is downstream of them.

### RC-1 — The extension seam was built for stages only

`ProductionStage` was deliberately promoted from an enum to a **data row carrying policy** (`location_mode`, `execution_flow`, `open_mode`, `worker_gate`, `executor_key`, `required_input`). That was the right move and it works: a new routing stage is a seed row.

**Nothing else received the same treatment.**

| Axis | Carrier today | Should be |
|---|---|---|
| Production stage | data row + policy columns ✅ | — |
| Fulfilment stage | Python literals: `ALLOWED_TRANSITIONS` + 3 frozensets + ~6 scattered string compares | data row |
| Product family | `ItemType` table exists but **nothing reads it**; the closed `ItemCategory` enum (MATERIAL/WIP/FG) does the policy work | policy columns on `ItemType` |
| Location semantics | `LocationType` — a 3-value MySQL `ENUM` deciding MRP availability | an availability flag per location |
| Extra lifecycle | `extra_stage` as `String(20)`, four disagreeing vocabularies, no constraint | enumerated or catalogued |

So "add a row" works on exactly one axis out of five.

### RC-2 — The demand's ref is a widening column set, not a polymorphic key

`ProductionDemand` carries four nullable FKs (`production_order_id`, `extra_item_id`, `parent_demand_id`, `lab_order_id`) where `StockMovement` and `PickingRequest` already use the `(ref_type, ref_id)` pair.

Consequence: **every new work-entity kind is a migration plus edits to five readers** — `_find_demand`, `on_run_done`, `_group`, `exercised_lines`, `_ref_type`.

This is also why **ADR-018 is not the reusable pattern it appears to be**: `create_run`'s gate reads `demand.lab_order_id` *concretely*, so setting `open_mode='MODULE'` on any second stage causes it to reject **every** run at that stage. Compounding it, `open_mode` has **no write path anywhere in the codebase** — its only setter is a migration's `UPDATE ... WHERE code = 'LAB'`. Gating a new floor requires raw SQL.

> "Gated stage" is currently a LAB-shaped hole, not a socket.

### RC-3 — Cardinality is asserted in the schema — and the three assertions map exactly onto the customer's triad

| Customer asks for | Blocked by | Cost |
|---|---|---|
| a new **floor** mid-flow | `Item.production_stage_id` — item↔stage is 1:1, so there is **no routing/operation model** | migration + re-cut every parent BoM |
| a new **product** shape (co-product, by-product, A/B/C grading) | `Bom.output_item_id` scalar FK + `UniqueConstraint('output_item_id','version')`; `ProductionRun.output_item_id NOT NULL`; `ProductionRunLot` has no output item at all | migration + child table |
| a new **process** (partial delivery, 3 trucks) | `uq_production_order_order_id` + `TransportSheetOrder.production_order_id unique=True`; **no `delivered_qty` column exists on any model** | migration ×2 |

Each is a schema change, not a code change. `Item.production_stage_id` is the single most consequential line for long-term extensibility, because it also makes [[ADR-003 — MRP Uses Low-Level-Code Aggregation; Planner Is a Flat Per-Item Worksheet]]'s LLC identity item-keyed — a second operation on the same item has no LLC identity to hold.

### RC-4 — The ledger is monotonic

Produced is an **IN-only** sum. There is no reversing leg, idempotency guards are *existence*-based rather than *quantity*-based, `DONE` latches, `cancel_run` refuses a DONE run, and no API raises `demand.target_qty`.

Therefore **rework, customer return, scrap-and-remake, and QC hold-and-release are all unrepresentable.** [[ADR-012 — A Demand Cannot Be Over-Committed; Excess Is the Extra Path]] built a ceiling with no floor.

### The property that makes all four dangerous

**The failures are silent, not exceptions.** A short list of things that produce wrong numbers with no error raised:

- no projection posted for an unrecognised work-entity
- a line never locked → [[ADR-007 — Planning Is Iterative Until a Line Is Exercised; the Exercised Lock]] breached quietly
- an extra reported ready-to-store by one reader while another blocks the production from ever reaching DONE
- unshipped FG offered to MRP as free supply → next order under-produced
- grades B and C shipped at **zero** material cost, grade A absorbing 100%
- 500 litres booked as 500 kg
- serial `unit_cost` = 0 forever, so a whole LAB run's cost evaporates from genealogy
- returned-then-reshipped goods leaving the building with **no ISSUE leg at all**

Loud failures are cheap. This system's extensibility failures are quiet.

---

## 2. Findings — New Floor / Stage / Location

1. **No routing model.** Stage is an attribute of an *item* (`con_sqlalchemy.py:663`), read as such by `mrp_service.py:151,790`. To insert a floor you must invent a WIP item, re-cut every parent BoM, re-explode; existing productions keep the old tree. `generate_runs` can never emit two sequential runs for one item. *Fix direction:* `t_item_route_step(item_id, seq, stage_id)`; keep `Item.production_stage_id` as the single-step shorthand.
2. **The fulfilment lifecycle is a hardcoded Python state machine plus three bespoke service functions** — `progress_service.py:35-62,291-294,316`; `production_service.py:638-760,197-209`; `mywork_controller.py:82-101`; `pdf_service.py:1607`; `report_service.py:46-59`. Adding a cold-room hold means editing all of them plus adding a `start_x`/`finish_x` pair. Miss one and `derive_status_map` silently never reaches `PHASE_DONE`. See RC-1.
3. **ADR-018's gate is LAB-specific** — `production_run_service.py:591-600`, `con_sqlalchemy.py:1492`, `production_demand_service.py:319-326`. See RC-2.
4. **WORKER-flow produce ignores `stage.location_mode`.** `consume_bom_for_produced` always draws from `EMP-<id>` (`mywork_inventory_service.py:258`) while picks land at `run.working_location_id`. A POOL + WORKER floor (shared rack, team self-scan) raises `"สต็อก … ไม่เพียงพอ"` on **every** post, with no setting that fixes it. The OPERATOR path does it correctly (`production_lot_service.py:151`). *Fix:* route through `working_location_for_stage(run.stage, employee_id)`.
5. **`run.working_location_id` is stamped once at creation and never re-resolved** (`production_run_service.py:618-624`). An MRP-created run at an EMPLOYEE-mode floor has no worker yet, so it resolves to **WH-MAIN**: picks become WH→WH no-ops and FG parks in the warehouse — breaching [[ADR-006 — Produced Output Parks at the Stage Floor; Transfer Is Manual]] on the worker path. A cold room or QC quarantine cannot hold output at all. `produce_location_for_run` already has the correct fallback chain but is only called from `complete_run`.
6. **Only 2 of 6 `location_mode × execution_flow` combinations are implemented, and a new stage defaults into a broken one.** The axes are validated independently (`production_stage_service.py:84-93`) but dispatched jointly. A stage created with just `code` + `name` gets WORKER + WAREHOUSE: no lot console, no floor, and **silently zero labor cost** (`cost_conversion.py:235-242`). *Fix:* validate the **pair** against a whitelist and reject the rest — turn silent wrongness into a refusal.
7. **A WORKER run with no order/extra reports 0 produced / DRAFT forever.** The ledger is fetched at `production_run_service.py:258` then discarded at `:274` behind an order-or-extra guard that `production_status_service.py:269` does not have. Run list, stage console and supervisor console say 0; `/detail` says the truth. Exactly the case a new WIP floor introduces. Violates [[ADR-013 — One Production Projection; Qty and Status Read Through a Single Batched Service]].
8. **Location semantics ride a 3-value MySQL enum with no per-location availability flag** — `con_sqlalchemy.py:1282-1295`, `stock_service.py:739`. A cold room or QC quarantine must be typed WAREHOUSE or PRODUCTION and therefore counts as free supply. `POST /api/location/create` with an unknown type raises a bare `ValueError` → generic handler → **500, not 400**. A subcontractor floor has no representation at all (no party/vendor FK on `Location`). *Evidence it already broke once:* `location_repository.py:57-61` states COMMITTED is typed PRODUCTION *"so reserved stock is excluded from MRP"* — [[ADR-022 — Component Demand Explodes From Planned Production, Not From the Netted Remainder]] §5 added PRODUCTION to `MRP_LOCATION_TYPES`, so that comment is now false. Type-as-semantics silently inverted an invariant.
9. **[[ADR-020 — Stage Work Is Gated by a Per-Stage Qualification List; Empty Means Open]]'s gate never fires on the default path.** `ensure_employee_qualified` has three call sites (`production_lot_service.py:76,98`, `production_run_service.py:551`) — none in `assign_production_bulk` or `record_production`. Since new stages default to `execution_flow=WORKER`, work at a new gated floor flows entirely through the ungated path.
10. **`fulfill_order` issues FG FIFO across *every* location** (`production_fg_service.py:106-126`, `location_id=None`). Any unrelated order finishing packing can issue a cold-room or QC-hold lot out of the ledger. [[ADR-021 — Fulfilment Relocates Stock by Transfer; FG Issues Out at Delivery, Extras Land in the Warehouse]] exists to fix this and is unbuilt.

**Minor:** stage display order is duplicated in Python (`production_status_service.py:43-48`) and ignores `ProductionStage.sort_order`, which already exists — a DRYING floor that runs first renders last. `ProductionStage.is_active` is enforced nowhere except `stage_catalog.all_active()`, so deactivating a floor does not stop `create_run` or MRP from opening runs on it.

---

## 3. Findings — New Process / Flow / Lifecycle

1. **The work-entity is a hardcoded binary (`order | extra`).** See RC-2. `on_run_done` is `if po_id: … elif ex_id: …` and **falls off the end silently**; `_group` skips unknown refs (`if gid is None: continue`); `exercised_lines` returns exactly two sets so a third entity's line is never locked. `order_stage_map` and `extra_stage_map` are the same ~40 lines twice.
   → **Direct answer to "is `fulfilment_stage` + `extra_stage` the next god-object?" Yes** — not because the columns are wrong, but because **nothing generalizes the readers.**
2. **Produced is IN-only with no reversing leg, and a DONE run's commitment is irrevocable.** Scrap 100 of 500 delivered: the sum stays 500, the order stays done. Remaking is refused (`remaining_qty` = 0 → `ValidationError` pointing at Extra), `cancel_run` refuses DONE, and nothing raises `target_qty`. The suggested Extra routes to the **store** chain, never to the customer order. See RC-4. *Fix direction:* let `run_produced_map` net a reversing leg tagged to the same run ref.
3. **Delivery is a whole-order one-shot flip enforced by a DB unique index.** No `delivered_qty` anywhere; truck 2 raises; relaxing the gate yields `IntegrityError` → opaque **500**. Splitting into 3 production orders is also blocked by `UniqueConstraint("order_id")`. [[ADR-021 — Fulfilment Relocates Stock by Transfer; FG Issues Out at Delivery, Extras Land in the Warehouse]] Open Question 1 asks exactly this and is unanswered.
4. **FG OUT idempotency is existence-based, not quantity-based** (`production_fg_service.py:97-101` — no direction or reason filter). A return booked as IN against the same `(ORDER, order_id)` ref makes the guard truthy, so the replacement shipment writes **no ISSUE leg at all**. Separately, one OUT leg marks the whole order fulfilled, so the unshipped remainder is offered to MRP as free supply. *Aggravating:* FG lots are keyed `source_type='PRODUCTION_ASSIGNMENT', source_id=assignment_id` (`mywork_inventory_service.py:340`) but `stock_repository.py:415-431` reads `source_id` as a `production_order_id` — so the commitment netting is already mostly matching nothing.
5. **The fulfilment chain has no transition table at all.** [[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]] step 3 was skipped: the pre-ADR-011 fused table survives at `progress_service.py:51`, `_is_valid_transition:105` has **zero callers**, `_PACKED_OR_LATER:316` is `{STAGE_DELIVERED}` (the name lies), and the real guards are ~6 string compares across four files. Worst of both states. **Verified directly — see §5.**
6. **`extra_stage` is an untyped `String(20)` carrying four disagreeing vocabularies.** Writers: `pdf_service.py:1434` (`STARTED`), `progress_service.py:284` (`WAITING_STORE`), `extra_item_service.py:70,87` (`STORING`, `STORED`). Readers: `production_status_service.py:105` (3 values only), `progress_service.py:334` (raw `!= "STORED"`), `pdf_service.py:1607` (a fifth ordered list consumed via `min()`, mapping unknowns to index 0 = PENDING). Two readers, opposite conclusions, no error — and the existing `"STARTED"` value already exercises the path. Same disease as `CustomerOrder.status`, which mixes English and Thai (`"รอแพ็ค"`) and whose `"COMPLETED"` value is counted but written by nobody.
7. **`Production` carries two stored forward-only lifecycles beside the derived phase** — an absorbing `status` enum and a hand-editable monotonic 0-5 `production_step` ladder raised by four code paths and lowered by none. Nothing moves `DONE → IN_PROGRESS`. A sixth process step raises `"production_step must be 0-5"`. Both are second and third truths beside [[ADR-002 — Worker Work Posts via One Interface; Status Is a Projection]]'s projection.
8. **Four event-payload-summing aggregators survive and gate real decisions** (not merely display): `progress_service.py:148-160,188-203,206-232`, consumed by the extra store gate, the extra delete guard, per-employee produced in `/detail`, and the QR page. An OPERATOR-flow lot posted for an extra writes no progress event → the gate raises `"ยังผลิตไม่ครบ (0/N)"` while the ledger shows it complete. **Verified directly — see §5.**
9. **`_stage_to_status` is a closed map with a permissive default** (`mywork_controller.py:82-101`). `WAITING_DELIVERY` and `DELIVERED` are in neither set, so they return `PENDING` and a finished job reappears as open work — **this misfires today**. `_ACTIVE_STAGES` contains `"QC"`, which nothing writes: direct evidence the literal drifts from the vocabulary.
10. **No "on hand but unavailable" pool** — see §2 finding 8. A subcontractor floor cannot be represented at all.

---

## 4. Findings — New Product / Item / Tracking Unit

1. **A run and a BoM can express exactly ONE output item.** `Bom.output_item_id` + `UniqueConstraint('output_item_id','version')` (`con_sqlalchemy.py:1433,1443`); `ProductionRun.output_item_id NOT NULL` (`:1547`); `ProductionRunLot` has none and inherits the run's (`:1584-1611`). A harvest graded A/B/C, or spent compost sold as a by-product, has nowhere to go. The 3-runs workaround breaks costing: inputs are consumed once, so grades B and C get **zero** material cost and A absorbs 100%. MRP explodes only from `bom.output_item_id`, so a by-product never appears as supply and is **purchased instead**. *Fix direction:* `t_bom_output` / `t_production_run_output` child table with `output_role` (PRIMARY/CO/BY) and a cost-share basis; keep `output_item_id` as the PRIMARY row's cache during migration.
2. **Run unit cost divides by a quantity summed across different items and different units.** `_run_total_good_qty` (`cost_service.py:81-93`) sums every PRODUCE/IN leg on all the run's refs with **no `item_id` filter`**; `:152,156` then divides. Two failures at once: a 200฿/kg grade A and a 5฿ by-product receive the **identical** unit cost; and if the outputs are in different unit groups the divisor adds kilograms to pieces (`base_qty` normalises per item, never across). `run_cost`, `lot_unit_cost`, `order_cost`, `extras_cost` all inherit it silently. **CONFIRMED LIVE (2026-07-26, while implementing the A5 containment fix).** This was filed as "possibly live, unverified against data" — it is live, and by a wider path than the extras case originally suspected. `mywork_target_service._record_order:340-344` loops over **every product submitted in an order and stamps them all with the one assignment `run_id`**, so a multi-product order produces several items under a single run on the **mainline worker path** (same at `_record_extra:400-407` when the sibling assignment is missing). Foreign-item legs on a run's ref are routine, not an edge case. → the divisor was wrong in production; see [[Extensibility Fix Plan]] A5 (containment) and C2 (the actual fix, now the highest-priority Track C item).
3. **Lot-vs-serial is a data column, but the write API is bifurcated and the generic entry points raise.** `stock_service.receive:70` raises for SERIAL; `_draw_down:189` raises for SERIAL, making `issue`/`consume`/`scrap`/`transfer` unusable; `mywork_inventory_service.produce_fg:324-327` **rejects SERIAL outright** (`"…ยังไม่รองรับ…"`), so the worker app cannot produce any serial item. 28 branch sites across 11 files, all binary `== SERIAL` — a third mode (catch-weight, batch-expiry) falls into the BULK arm **silently**. Root cause: the two arms have different signatures (`serial_nos: list` vs `qty: Decimal`), so no caller can be mode-agnostic. *The read side is genuinely generic and should not be touched.* *Fix:* `receive_any` / `consume_any` / `transfer_any` façades owning the single remaining branch.
4. **`OrderItem.quantity` is `db.Integer` with no `unit_code`** (`con_sqlalchemy.py:296,290-294`) — unlike `BomLine.unit_code` and `StockMovement.entry_unit_code`. 12.5 kg cannot be ordered, and `unfulfilled_fg_order_qty` nets order quantity directly against `base_qty` with **no conversion**, so an order for 12 sacks nets 12 kg. The UnitGroup rollout reached GR, the ledger and BoM lines but **stopped at the order line** — the head of the demand spine.
5. **The spawn custody layer is 5 tables keyed on a `spawn_name` STRING.** `SpawnReceiptItem`/`SpawnWithdrawalRequest`/`SpawnEmployeeBottle`/`SpawnDamageLog`/`SpawnReturnLog` all identify their subject by free text rather than `item_id`, carry a duplicate `serial_no` beside the authoritative `StockSerial.serial_no`, and encode status as an unconstrained string. **Verdict on [[ADR-014 — Spawn Cultivation Is a LAB Run; Serial WIP Output Is Lot-Finalized]]:** it genuinely generalized the **stock half** (mirroring deleted, minting now via generic `receive_serials`) — that half is real and reusable. The **custody/document half was never generalized**, so a second family needing custody + damage + return has nothing to reuse. `spawn_receipt_service.py:68,103` compounds it by gating on `item_category != WIP`, excluding an FG-category serial family outright.
6. **Serial unit cost is STORED and defaults to zero** — `StockSerial.unit_cost` (`:1379`); `_leg_unit_cost:100-102` returns the stored value and **stops recursing**; `receive_serials(unit_cost=0)`; `complete_lot:205-209` passes no cost at all. A LAB run's substrate and labour evaporate from the genealogy, and every serial family costs 0 forever. This violates [[ADR-015 — Cost Is Derived From the Ledger; Only Purchase Cost Is Stored, Cache When Proven]] **by default value**, not by mis-entry — and note `set_lot_receipt_cost` explicitly refuses to touch a produced *lot's* cost because it is derived; the serial path has no equivalent guard. *Fix:* resolve a serial through its grouping `lot_id` (already set) and recurse into `_lot_unit_cost`.
7. **`ItemCategory` (a 3-value enum) does the policy work while `ItemType` — the table that looks like the extension point — is inert.** `item_type_service.py` is CRUD on a name; nothing reads it. A service line with no stock, or a kit of 3 FGs, must be mislabelled FG (→ counted as committed stock, MRP tries to produce it) or take an `ALTER TABLE` plus a branch at every gate. **This is the exact inverse of what was done right for stages** — see RC-1.
8. **No expiry or shelf-life anywhere.** A repo-wide grep for `expiry|expire|shelf_life|best_before|fefo` returns **zero** domain hits. FIFO is the `ORDER BY` clause of four separate repository functions (`stock_repository.py:54,86,105,151`; serials by `serial_id`), so FEFO means changing every draw site plus a sellability predicate in five availability queries. Expired stock counts as available supply. [[ADR-019 — Lot and Serial Names Come From the One Number-Series Engine; Supplier Batches Are Kept, Not Renamed]] added `supplier_lot_no` for recall traceability; the same use case needs expiry and it was not added.
9. **Run and lot quantities carry no unit.** `ProductionRun.planned_qty`/`actual_qty` and `ProductionRunLot`'s pair have no `unit_code`, and every produce call omits `entry_unit_code` — where `_to_base` is a documented **no-op**. So 500 litres books as 500 kg with no exception. The GR path passes `entry_unit_code` correctly: asymmetric within one rollout, and the conversion machinery already exists.
10. **`resolve_spawn_item` auto-creates Items by name** (`spawn_ledger_bridge.py:37-70`). `item_name` has **no unique constraint** (`item_code` does), so `.first()` on a non-unique predicate can hijack another family's stock — and the write path mutates `production_stage_id`, silently re-routing another family's item to LAB.

---

## 5. Verified Directly (re-checked line by line)

These four were confirmed in code during the audit review, not merely reported:

1. `ALLOWED_TRANSITIONS` survives at `progress_service.py:51`; `_is_valid_transition:105` has **zero callers** outside its own file. → [[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]] step 3 was skipped.
2. `_extra_total_produced` survives at `progress_service.py:188` and is live-called by `extra_item_service.py:56,67` (store gate) and `production_service.py:421-422` (delete guard). → [[ADR-013 — One Production Projection; Qty and Status Read Through a Single Batched Service]] is **not** complete; the event-sum engine still gates decisions.
3. `runs_for_line` (`production_run_service.py:62-75`) filters only `status != CANCELLED` — **DONE included**. Its own docstring says "Expected 1:1 … the caller treats 0 or >1 as an error."
4. `run_id` is emitted in the assignment payload **only in the WIP lane** (`production_service.py:1360`), so FG lines always arrive without it and always take the `runs_for_line` path.

### → The live bug this produces

[[ADR-012 — A Demand Cannot Be Over-Committed; Excess Is the Extra Path]]'s revision deliberately opens a **top-up run** for a shortfall. Combined with (3) and (4), `assign_production_bulk` (`production_service.py:474`) raises:

```
พบรอบผลิตซ้ำสำหรับรายการนี้ — ตรวจสอบ MRP ก่อนจัดสรรงาน
```

**One under-produced FG run plus its top-up permanently blocks bulk assignment for the entire production** — and because the call is bulk, one bad line kills the whole batch. `runs_for_line` has exactly one caller and no test.

This is [[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]]'s stated premise being falsified by another accepted ADR:

> "**The work-unit is atomic.** Workload balancing assigns *whole* orders to workers — an order **never splits** across workers … So **one QR per order** (and per extra), and FG order ↔ FG produce run is **1:1**."

Note the split verdict: the **status** half of ADR-011 is cardinality-agnostic by construction (its own second premise, `demand.done`, aggregates all contributing runs and picks) and is genuinely good design. It is **QR keying and assignment** that took the 1:1 as licence — treating >1 run as corruption rather than as a state.

---

## 6. ADR Corpus Problems

### Two outright contradictions between accepted ADRs

**A. [[ADR-015 — Cost Is Derived From the Ledger; Only Purchase Cost Is Stored, Cache When Proven]] Decision 2 re-fuses the axis [[ADR-010 — Dispatch and Produce-Form Are Orthogonal; the Worker Surface Is Run-Centric and Data-Driven]] exists to split.**

ADR-010: *"Split the fused axis. `execution_flow` becomes DISPATCH only."*
ADR-015 D2: labor depends on the stage's `location_mode` — *"Per-person stages (`location_mode = EMPLOYEE`, `WORKER` execution_flow)"*. That parenthetical treats two axes as one.

The break is a feature ADR-010 shipped: assigned workers at POOL stages produce real per-employee events, and `cost_conversion.py:235-242` throws them away. A stage created no-code as WAREHOUSE + WORKER — which [[Production Stage Model]] explicitly blesses as *"100% data, no deploy"* — costs **zero labor forever, silently**.

*Fix needs no schema:* replace the `location_mode` switch with a fallback chain — do completed per-employee events exist for this run? use them; else `work_count`; else the stage standard. That makes the two axes independent in cost the way ADR-010 made them independent everywhere else. **Cheap; a bug rather than a trap — but it will recur every time a data-only stage is created.**

**B. [[ADR-021 — Fulfilment Relocates Stock by Transfer; FG Issues Out at Delivery, Extras Land in the Warehouse]] vs [[ADR-022 — Component Demand Explodes From Planned Production, Not From the Netted Remainder]] §5 on availability.**

ADR-021 requires: *"Staged-for-delivery goods must **not** count as sellable warehouse stock."*
ADR-022 §5, built: *"`on_hand_for_mrp` counts `LocationType.WAREHOUSE` **and** `LocationType.PRODUCTION`."*

Availability is scoped by location **type**, not identity, so a seeded TRANSPORT location will be counted — precisely what ADR-021 forbids. The only thing preventing it is an accidental legacy tag in `unfulfilled_fg_order_qty`, and **ADR-001's own deferred FG-lot re-key would remove that rescue** (per [[Model — Production Ledger]]: *"FG lot key | target (deferred) … re-key not yet done"*). Neither ADR references the other on this point.

### Two half-built pairs where build order is not a preference

**Pair 1 — ADR-011 step 3 must precede *any* of ADR-021.**

ADR-021 hangs both of its stock movements on exactly the transitions ADR-011 never re-derived, and names the exposure itself: *"delivery now does stock work (was a pure status flip). The delivery scan path must be transactional and idempotent over the OUT."* Idempotency guarantees over a machine whose transition set was never narrowed are guarantees over an unknown state space. Today's bug (FG issued at PACKED, global FIFO) is **known and contained**; half-doing ADR-021 replaces it with mis-timed transfers plus a reversal path ADR-021 explicitly defers (*"cancel/return after PACKED … Handled as its own path, not in scope here"*).

This is a **corpus** flaw, not a design flaw: ADR-021 lists ADR-011 only under "Related", so a reader has no signal it is unsafe to build first. [[ADR-014 — Spawn Cultivation Is a LAB Run; Serial WIP Output Is Lot-Finalized]] shows the vault knows how to do this properly — *"Nothing downstream is safe to start before Step 1."*

**Pair 2 — ADR-005 shipped without ADR-004's pick affordance. This is the clearest case where the half-built state is worse than either endpoint.**

[[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]] shipped the strict half: *"`target_qty = GROSS` … An order fully coverable by stock has demands that stay open until picked — it is not silently auto-done."* The affordance that makes strictness usable lives only in the **superseded** [[ADR-004 — Demand May Be Satisfied From Stock Via Picking, Not Only Production]]: *"Planner gains a Picking-qty column … Confirming the plan creates runs and picking requests in the same action."*

So a fully stock-covered order yields `suggested = 0`, refuses a manual run, has no pick, and its demand **never closes**. ADR-004's "invisible arithmetic" at least closed the order. A superseded ADR is the one place a builder is told not to read.

*Compounding:* [[Production — Architecture]] §6 still documents the **pre-ADR-021** behaviour as current (*"Packing issues an order's FG location-agnostically"*) — the bug ADR-021 was written to fix.

### The meta-risk: `#status/` tags are not usable as build state

Seven of 22 ADRs are tagged `#status/proposed` while their bodies say BUILT with migration ids and test counts:

| ADR | Tag | Body says |
|---|---|---|
| 013 | `#status/proposed` | "ACCEPTED — COMPLETE. 84 tests passing." |
| 014 | `#status/proposed` | "backend cutover BUILT (2026-07-01)" |
| 015 | `#status/proposed` | "Proposed — design-first" |
| 017 | `#status/proposed` | built uncommitted, 166 green |
| 018 | `#status/proposed` | "Accepted — backend BUILT … 192 green" |
| 019 | `#status/proposed` | "Accepted — phases 1–2 BUILT … 217 green" |
| 020 | `#status/proposed` | "Accepted — BUILT … 221 green" |
| 021 | `#status/proposed` | "Proposed (2026-07-13)" — genuinely unbuilt |

One tag spanning four distinct real states. **This mis-briefed this very audit** on three ADRs. And the bodies are not fully trustworthy either: ADR-011's and ADR-013's both claim COMPLETE while §5 above proves otherwise.

*Cheapest fix in this document:* make the tag the single carrier and let the prose hold detail, or drop the tag.

### A standing two-implementation tax

[[ADR-003 — MRP Uses Low-Level-Code Aggregation; Planner Is a Flat Per-Item Worksheet]] mandates *"The same LLC algorithm runs in BE and FE … so preview == create"*, with no shared test. Every netting change above pays twice, in two languages; ADR-022 already paid it (*"The defect is symmetric in the FE mirror (`computeLLC.ts`)"*). Defensible today, and increasingly the wrong trade with each rule added.

**Unexercised hatch the ADR never names:** [[ADR-008 — Iterative Planning Runs on a Draft-Phase Production]] already relies on `generate_runs(dry_run=True)` writing nothing. A debounced dry-run call would make BE the single implementation and give preview == create **by construction** rather than by discipline.

---

## 7. Refuted — Already Good, Do Not Disturb

As important as the findings. Each was investigated as a suspected weak spot and **dropped**:

- **A new routing stage (QC, DRYING, SUBCONTRACT) as a step.** Genuinely data-driven: `ProductionStage` carries `location_mode`/`execution_flow`/`required_input`/`open_mode`/`worker_gate`/`executor_key`, and `stage_catalog` is the single resolver. Adding one is a seed row. Leaks are cosmetic only (display order, Thai labels) and degrade gracefully.
- **A new gated work-ordering module — the ADR-018 LAB shape.** `open_mode='MODULE'` + a demand ref + `create_run`'s gate + MRP's suggest-only skip make this genuinely additive. *It is RC-2's evidence, not a separate defect.*
- **Satisfy-from-stock as an alternative to producing.** `PickingRequest` → demand contribution is fully generic, and correctly OUT-only so transfer legs aren't double-counted.
- **Per-employee produced attribution.** Reads the ledger actor, not a proportional split.
- **The read side of lot-vs-serial.** `on_hand`, `on_hand_for_mrp_batch`, `on_hand_batch`, `location_items` all dispatch cleanly; callers never branch. **Only the write path is bifurcated.**
- **The naming engine** ([[ADR-019 — Lot and Serial Names Come From the One Number-Series Engine; Supplier Batches Are Kept, Not Renamed]]). Properly data-driven — a new family adds a series row, not code.
- **Spawn stock mirroring** — genuinely removed by ADR-014; minting is the generic `receive_serials`. Only the custody half remains family-specific.
- **Multi-lot cost spreading** — already fixed; `_run_total_good_qty` correctly spreads across all lots of a run. The residual flaw is cross-**item** only.
- **[[ADR-006 — Produced Output Parks at the Stage Floor; Transfer Is Manual]]'s "no auto-routing engine."** A justified scale bet for a single site — *and the corpus has already absorbed one round of pressure on it the right way.*

### The amendment benchmark

ADR-022 §5 widened what the system **sees** without automating what people **do**, and named the superseded line to the sentence:

> "This amends ADR-006's practical consequence. Produced output still parks on the stage floor and transfer is still manual — but the manual transfer is now a *stock movement*, no longer a precondition for MRP to admit the stock exists."

> **ADR-018 is the additive-flow benchmark. ADR-022 is the amendment benchmark.** The half-built ADRs above should be held to it.

---

## 8. Recommended Order

Nothing here is decided — this is the audit's recommendation, not a plan of record.

| # | Work | Why this position |
|---|---|---|
| 0 | The live assignment block (§5) | A shipped blocker, ~1 line, no design needed. Add the missing test. |
| 1 | RC-2 — collapse the demand ref to `(source_type, source_id)`; one `entity_stage_map` + one `on_source_done` registry | Cheapest per unit of payoff. Unblocks every future gated module and deletes the duplicated readers. Prerequisite for treating ADR-018 as a real pattern. |
| 2 | ADR-011 step 3 — the fulfilment-only transition table + one `advance_fulfilment(entity, next_stage)` | **Hard prerequisite for any ADR-021 work.** Also collapses the 6 scattered guards and the `extra_stage` vocabulary problem. |
| 3 | ADR-015 D2 fix — labor from an events-first fallback chain, not `location_mode` | No schema change; stops silent zero-cost on every data-only stage. |
| 4 | RC-1 — promote `ItemType` to a policy row; add `Location.counts_for_planning` | Mechanical and mostly additive. |
| 5 | RC-4 — a reversing leg on the produced sum; quantity-based idempotency | Highest chance of being forced by real operations — a rejection *will* happen. |
| 6 | RC-3 — the three schema cardinality assertions | The expensive structural work. `Item.production_stage_id` → a route-step table is the largest and the most consequential. |

Then, and only then, ADR-021.

**Every finding in this document is triaged into three tracks in [[Extensibility Fix Plan]]** — Silence (no design, do now) · Capability (ADR each, fixed order) · Schema (on demand only).

---

## Related

[[Model — Production Ledger]] · [[Production — Architecture]] · [[Production Stage Model]] · [[Production Status (derived)]] · [[Production assignment rule]] · [[ADR-011 Build Plan]]
