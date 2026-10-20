# ADR-028 — Location Behaviour Is a Role Classifier Backed by a Capability Registry; Code Is Identity, Not Behaviour

#decision #module/production #status/built

## Status

**BUILT / CLOSED (2026-08-14).** Steps 1, 2a, 2b shipped (`1031645`, `1724408`, `9aaf0b3` — role enum
+ capability registry + planning/fulfilment scope repointed). Steps 4/5/6 (dock binding, choice,
singleton split) were **redesigned around [[ADR-029 — Fulfilment Is a Staging→Dock→Ship Seam; the Transport Sheet Carries the Dispatch Dock]] and built there** (`74a4765`): the `STAGING` role split TRANSPORT out of `DISPATCH_DOCK`, and the dock is chosen on the transport sheet, not at PACK. Step 3 (drop the orphaned `counts_for_planning` column) is **deliberately SKIPPED** — the column is still a live *test oracle* for the ADR-028 parity tests, so dropping it would blind the very checks protecting the repoint; cosmetic, left as-is. Nothing outstanding to build. The eventual `get_by_code`/`ensure_*` access cleanup is [[ADR-031 — Location Access Goes Through One Resolver Keyed by Intent; Locations Are Explicitly Provisioned, Never Silently Created]] (its own ADR), not this one.

**Proposed (2026-08-12). Rewritten** from an earlier draft that made each behaviour a separate `is_*` boolean property. That draft's step 1 shipped (`2bf6342`, `is_dispatch_dock` + `is_fulfilment_source`) and is now **superseded before completion** — those two booleans will be reworked into the role model below (new migration, never amend). The multi-dispatch-dock requirement that motivated the draft is unchanged; only the modelling is.

Arises from a location-system dig (2026-08-10) and a design challenge (2026-08-12): *"won't adding an `is_*` field per behaviour just become another debt? Wouldn't a real TYPE/CODE-based flow be better?"* — correct. This ADR applies the **same registry pattern [[ADR-023 — The Demand Names Its Commissioning Document Polymorphically; Readers Dispatch on a Registry]]** just brought to demand, to locations.

## Context

A location today is classified by **three** overlapping mechanisms, and every one of them carries behaviour:

1. **`location_code`** (string: `"WH-MAIN"`, `"TRANSPORT"`, `"COMMITTED"`, `"FLOOR-<stage>"`, `"EMP-<id>"`). Overloaded as a human name **and** a behaviour key: `get_by_code("TRANSPORT")` finds "the dock"; `location_code IN ('TRANSPORT','COMMITTED')` drives carve-outs. The behaviour use is structurally singleton — it cannot express two dispatch docks.
2. **`location_type`** (enum: `WAREHOUSE / EMPLOYEE / PRODUCTION`). Overloaded as a physical kind **and** a behaviour inference: `MRP_LOCATION_TYPES = (WAREHOUSE, PRODUCTION)` (`stock_service.py:792`) and `FULFILMENT_LOCATION_TYPES = (WAREHOUSE, PRODUCTION)` (`production_fg_service.py:39`) both mean "which types may planning / fulfilment draw from." This is the inference that silently broke once already: [[ADR-025 — Stock Coverage Is a Promise; It Must Be Reserved by a Pick, Not Merely Netted]] records that availability *"used to be INFERRED from `location_type` (`MRP_LOCATION_TYPES`) … COMMITTED was typed PRODUCTION precisely so MRP would skip it, and ADR-022 §5 later added PRODUCTION to that tuple — inverting the invariant."*
3. **`is_*` booleans** — `counts_for_planning` (ADR-025), and now `is_dispatch_dock` / `is_fulfilment_source` (this ADR's superseded step 1). Each new behaviour is a new column + a migration + a scattered set of direct `loc.is_*` reads.

### Why this is a debt, not a design

ADR-025 fixed *one* axis (planning visibility) by moving it off type-inference onto a boolean. But it left `MRP_LOCATION_TYPES` and `FULFILMENT_LOCATION_TYPES` in place — so behaviour is **still** inferred from type in two spots, **and** read from a property in a third (`planning_only` → `counts_for_planning`), **and** keyed off code in a fourth. The mechanisms coexist and partially duplicate. Adding a behaviour means picking one of four styles and hoping the others don't contradict it — the ADR-022-inverts-COMMITTED failure, latent again.

Boolean-per-behaviour also permits nonsense: nothing stops a row with `is_dispatch_dock=True, is_fulfilment_source=True, counts_for_planning=True`, which is meaningless. There is no place that says *what a location IS*; there is only a bag of independently-settable flags.

### The multi-dock driver

A real factory has several dispatch gates (gate 1, gate 2, …), loading different trucks. Today's singleton bakes "one dock" into three places (established in the dig): `_transport_id()` is a single `get_by_code("TRANSPORT")`; the order has no `transport_location_id`, so delivery re-resolves the singleton and cannot know which gate; and a second `WAREHOUSE`-typed dock would leak into the fulfilment **source** set and could cannibalise another gate's staged goods. Multiple docks is the concrete thing the model must express — and "dock" being a *behaviour*, it belongs in whatever mechanism replaces the four.

## Decision

**Location behaviour is one role classifier, and the capabilities of each role are declared in one registry. `location_type` is promoted to that role; `location_code` is demoted to pure identity; the `is_*` behaviour booleans and the `*_LOCATION_TYPES` tuples are folded into role-declared capabilities. This is the ADR-023 pattern applied to locations.**

### 1. `location_type` → `location_role`, the single behaviour classifier

The enum is promoted (and renamed `location_role` for honesty; the physical column can be repurposed in place — the rename is cosmetic, the semantics are the point). Its values become the named archetypes, gaining the ones code/booleans expressed ad-hoc:

```
WAREHOUSE       a physical store
FLOOR           work-in-progress on the production floor   (was PRODUCTION)
EMPLOYEE        stock in a worker's custody                 (carries employee_id)
DISPATCH_DOCK   a staging gate a packed order waits at      (was the TRANSPORT code)
RESERVATION     stock reserved to a demand                  (was the COMMITTED code)
```

A location has exactly one role. `location_code` keeps only its identity meaning — `GATE-1`, `GATE-2`, `WH-MAIN` are **names**; nothing ever finds behaviour by code again.

### 2. One capability table, keyed by role — with a per-instance override

`location_role_registry` declares what each role can do. It is honestly a **role → capability lookup table**, not a behavioural dispatch registry in the full `demand_source_registry` sense (locations carry no per-role *functions* — `on_source_done`, `is_openable` — only data flags). We keep the "registry" framing and the one-accessor discipline deliberately, so the codebase teaches **one** shape for "behaviour varies by a classifier" across demand (ADR-023) and locations — the mechanism underneath is simpler, and that is fine.

First capability set, derived from the mechanisms it replaces. Only capabilities with a real reader are declared — `has_custody` is **not** a location capability (custody lives in `SpawnEmployeeBottle`; EMPLOYEE's fulfilment exclusion is simply `is_fulfilment_source=False`, and nothing reads a location's "custody" as a flag):

```
                 counts_for_planning   is_fulfilment_source   is_dispatch_dock
WAREHOUSE              yes                    yes                   no
FLOOR                  yes                    yes                   no
EMPLOYEE               no                     no                    no
DISPATCH_DOCK          no                     no                    yes
RESERVATION            no                     no                    no
```

**Reads go through one accessor with a per-instance override:** `effective_cap(loc, key) = loc.capability_override.get(key) if set, else role_default(loc.role, key)`. In practice ~every row is just a role with no override (clean, one archetype); a genuine deviation (a cold room that is structurally a warehouse but must not be planned) sets **one** explicit override. This is the seam: default policy per role, explicit domain deviation when it truly varies — never a free-form flag on every row. **An unregistered role raises** (fail-closed). A new behaviour axis is one new key declared once per role; a new archetype is one new role row. Neither is a schema migration, and neither can silently invert an existing role.

### 3. The four old mechanisms collapse

- `MRP_LOCATION_TYPES` / `FULFILMENT_LOCATION_TYPES` (`stock_service`, `production_fg_service`) → gone. The scope becomes "roles whose `counts_for_planning`" / "roles whose `is_fulfilment_source`", resolved from the registry. `_issuable_location_ids` reads `is_fulfilment_source` (already true after step 1) but now sourced from the role, not a row boolean.
- `is_dispatch_dock` / `is_fulfilment_source` columns (step 1) → dropped; the capability is role-declared (with the §2 override).
- `get_by_code("TRANSPORT")` / `code IN ('TRANSPORT','COMMITTED')` → gone; replaced by "locations whose role is `DISPATCH_DOCK`" / a role check.
- `counts_for_planning` column → becomes the **default** declared by role, with the row-level override of §2 preserving ADR-025's per-instance intent (see §5). The `MRP_LOCATION_TYPES` / `FULFILMENT_LOCATION_TYPES` tuples that guarded a `location_types` param **no caller ever overrides** go with them — that dead param threading (the bulk of `stock_repository`'s location references) is deleted, not repointed, so the sweep is smaller than the raw reference count suggests.

### 4. Multiple dispatch docks, expressed by role

`DISPATCH_DOCK` is a role with **many instances** (`GATE-1`, `GATE-2`, …), not a singleton code. Concretely:
- `dispatch_docks()` = locations whose role is `DISPATCH_DOCK`. `_transport_id()` (the singleton) is retired.
- The **order binds its dock**: `CustomerOrder` (or its fulfilment record) gains `transport_location_id`, set at PACK (from the chosen gate), read at DELIVER — delivery issues from *that* gate, not a re-resolved singleton.
- The fulfilment **source** set is "roles where `is_fulfilment_source`", which `DISPATCH_DOCK` is not — so no gate can ever be a staging source for another. The `- {transport_id}` / COMMITTED carve-outs both vanish; the exclusion whack-a-mole ends because "not a source" is now a role fact.

### 5. Reconciliation with ADR-025 (`counts_for_planning`) — default + override, NOT a reversal

ADR-025 deliberately made planning-visibility a **per-instance** property, arguing *"a place that holds stock without offering it … is a row, not an enum change."* This ADR does **not** overturn that — an earlier draft folded `counts_for_planning` into a role-uniform capability, which would have reversed ADR-025 on no evidence (planning-visibility is role-uniform in today's data, but "no case yet" is not proof the hedge was wrong). Instead, ADR-025's intent is **re-expressed** through the §2 default+override:

- The **role declares the default** — `WAREHOUSE`/`FLOOR` plannable, `RESERVATION`/`DISPATCH_DOCK`/`EMPLOYEE` not. This centralises the common case (was a scattered property + two type-tuples).
- A **row may override** — a cold room, structurally a `WAREHOUSE`, sets `counts_for_planning=false` on its own row. Exactly ADR-025's "a row, not an enum change," now sitting on top of a role default instead of standing alone.

So planning-visibility stays per-instance-capable (ADR-025 upheld, not superseded), while the *default* is declared once per role instead of hand-set on every row. The override is the domain's escape hatch for genuine same-role-different-behaviour; it is rare and explicit, never the free-form per-row flag the boolean model made every location carry.

### 6. What does NOT change

- **ADR-021's transfer-not-teleport fulfilment model.** Pack transfers to a dock, deliver issues OUT from the dock, extras land in WH-MAIN. Only *which* dock and *how it's classified* change.
- **ADR-025's reservation account semantics.** Only the storage of the planning-visibility flag moves (property → role capability).
- **The ledger, movements, genealogy, cost.** No change.
- **The `employee_id` FK and per-employee custody logic.** `EMPLOYEE` becomes a role; the structural `employee_id` column stays as row data.
- **`location_code` as a unique human identifier.** It stays — it just stops being a behaviour key.
- **Multi-warehouse.** Still out of scope; WH-MAIN stays one logical store. This ADR is about the role classifier and dispatch docks, not plural warehouses.

## Consequences

**Gained.** One classifier, one read accessor — the four overlapping mechanisms (code-behaviour, type-inference, `is_*` booleans, `*_LOCATION_TYPES` tuples) become one role + a capability table. A new behaviour axis is one table key; a new archetype is one role row; neither is a migration and neither can silently invert another (the ADR-022-breaks-COMMITTED failure mode is designed out). A location's behaviour is its named role, not a free-form bag of per-row flags — deviation is the rare, explicit override, not the default state. Multiple dispatch docks fall out for free, and the source-cannibalisation carve-out whack-a-mole ends. The whole system speaks **one pattern** — a classifier + a single policy point — for produce paths (ADR-027), demand sources (ADR-023), and locations (this ADR): the seam a new owner extends by adding a declaration, not editing call sites.

**Cost.** Larger than the boolean draft: a migration that repurposes `location_type` into `location_role` (adds `DISPATCH_DOCK` / `RESERVATION`, renames `PRODUCTION`→`FLOOR` if we take the rename), backfills roles from today's codes+types, and drops the step-1 booleans + eventually `counts_for_planning`. A sweep of every `location_type` / `*_LOCATION_TYPES` / `get_by_code` behaviour reader onto the registry (the dig-plus-survey found these in `stock_repository`, `stock_service`, `production_fg_service`, `location_repository`, `location_controller`). The step-1 work is partially reworked, not wasted — its backfill logic and tests transfer.

**Tradeoff accepted.** Capability *defaults* are a function of role (archetype); an individual row overrides only when the domain genuinely deviates (§2/§5). This is the discipline the design *wants* — name the kind of place, deviate explicitly — and it matches how the business talks about locations.

**Why do this at all (the real driver).** This is not a feature; it is a handoff-readiness change. The codebase is being handed to another owner, and locations are its worst violation of the seam the rest of the system is converging on: [[ADR-027 — Every Produce Path Posts Through post_production; the Poster Joins the Caller's Transaction]] (one produce door), ADR-023 (one demand-source dispatch), and this ADR are the **same move** — a classifier + a single policy point replacing conditionals smeared across services. The value is that the next owner extends by *adding a declaration*, not editing N call sites. That is worth a pervasive sweep here even though it ships no new user-facing behaviour beyond multi-dock.

**Supersedes.** The property-per-behaviour approach (this ADR's own prior draft, step 1 `2bf6342`). **Does NOT supersede ADR-025** — `counts_for_planning` stays per-instance-capable via the §5 default+override; only its *default* is now role-declared.

## Sequencing

Step 1 of the old draft is already on `dev` (`is_dispatch_dock` / `is_fulfilment_source`). The rework:

1. **Role enum + registry, dual-read.** Introduce `location_role` (values incl. `DISPATCH_DOCK`, `RESERVATION`) and `location_role_registry` with the capability table + the row `capability_override`. Backfill role — note `location_type` is **overloaded**: `PRODUCTION` is used for *both* floors and the COMMITTED bucket (`location_repository.py:77,160`), so the backfill is **code-assisted**, not a clean type→role map (`code='TRANSPORT'`→`DISPATCH_DOCK`, `code='COMMITTED'`→`RESERVATION`, else `PRODUCTION`→`FLOOR`, `WAREHOUSE`→`WAREHOUSE`, `EMPLOYEE`→`EMPLOYEE`). Registry reads fall back to deriving from type+code during coexistence. Ships alone; no behaviour change.
2. **Repoint the behaviour readers** onto `effective_cap(loc, key)` — `_issuable_location_ids` (source), `MRP_LOCATION_TYPES` / planning scope, and the `get_by_code`/`code IN (...)` behaviour lookups — each fail-closed, one at a time, behaviour-identical. **Delete, don't repoint, the `location_types` param threaded through ~20 `stock_repository` signatures** — no caller passes a non-default value (verified), so it is dead flexibility, and deleting it shrinks the sweep far below the raw reference count. Retire the step-1 booleans as their capability moves to the registry.
3. **Fold `counts_for_planning`'s default into the registry** — ✅ *done as part of step 2a* (`1724408`): `plannable_location_ids()` reads `effective_cap(loc,'counts_for_planning')` = role default (+ override), no longer the column. **Build/ADR divergence, resolved in the build's favour:** §5 above imagined *reusing the `counts_for_planning` column* as the override store; the build instead added a **separate generic `capability_override` JSON** column (step 1) — better, because it is one override store for *every* capability, not a per-capability column. So `counts_for_planning` is now **fully orphaned** (nothing reads it for any decision; only `ensure_committed`/`ensure_transport` still write it, and comments reference it).
   - **The column DROP is DEFERRED (2026-08-13).** It is orphaned and harmless, so it stays until a dedicated, deploy-ordered cleanup: the drop is only safe once the step-2a code (which stopped reading it) is live on RDS — a running pre-2a instance still reads the column, so dropping it mid-deploy would crash it. No data migration is needed (zero genuine per-instance deviations exist today: `EMPLOYEE`'s column value `True` was already dead, masked by the old type-tuple; the role default `False` is the correct effective value). When taken: remove the redundant `ensure_*` writes, drop the column, and the `capability_override` JSON is the sole override store. Tracked in `00-Systems/Refactor Ledger — Deferred & Remaining Work.md`.
4. **Order→dock binding.** Add `transport_location_id`; set at PACK, read at DELIVER. Still single dock in effect.
5. **Choose the dock at pack.** `stage_order_fg_to_transport(order, dock)`; the picker/UI supplies it — this is the step that enables gate 1 / gate 2, and the only one with an FE change.
6. **Retire the singleton.** Remove `_transport_id()` / the `TRANSPORT` code lookup and the `- {transport_id}` exclusion; docks are only ever the `DISPATCH_DOCK` role set.

Steps 1–3 are the consolidation (no FE change); 4–5 deliver multi-dock; 6 is cleanup. As with ADR-023, the column drops (step 1 booleans, `counts_for_planning`) come only after the readers are deployed off them (mid-session deploys — a running old instance must never see a dropped column).

## Open Questions

1. **Rename `location_type` → `location_role`, or repurpose in place?** The rename is honest but touches every reference and the `LocationType(...)` API in `location_controller`. Leaning: rename, since the whole point is that it is no longer a mere "type." Could be staged (keep column name, rename the Python enum first).
2. ~~**Is `has_custody` a role capability?**~~ **RESOLVED (scrutiny 2026-08-12): no.** Custody lives in `SpawnEmployeeBottle`; EMPLOYEE's fulfilment exclusion is just `is_fulfilment_source=False`. Nothing reads a location's custody as a flag — `has_custody` was a phantom capability, dropped from §2. Declare only capabilities with a reader.
3. ~~**Does the per-instance override ever get built?**~~ **RESOLVED: yes, now — it is the `counts_for_planning`/ADR-025 reconciliation (§5), not a deferred YAGNI.** Built as the general `capability_override` in step 1; `counts_for_planning` is its first user.
4. **Where does the dock binding live — `CustomerOrder`, `ProductionOrder`, or the fulfilment record?** As with ADR-021's `fulfilment_stage`, the dock is fulfilment state; likely `ProductionOrder`. Confirm against how delivery resolves the order.
5. **What picks the dock at pack (step 5)?** Packing station, transport route/company, or a manual choice — decides whether step 5 needs new master data or just a dropdown.

## Related

[[ADR-023 — The Demand Names Its Commissioning Document Polymorphically; Readers Dispatch on a Registry]] · [[ADR-021 — Fulfilment Relocates Stock by Transfer; FG Issues Out at Delivery, Extras Land in the Warehouse]] · [[ADR-025 — Stock Coverage Is a Promise; It Must Be Reserved by a Pick, Not Merely Netted]] · [[ADR-022 — Component Demand Explodes From Planned Production, Not From the Netted Remainder]] · [[ADR-017 — Transfer Is Cost-Neutral; Adjustments Are Derived Gain-Loss Lines Valued at Lot Cost]] · [[Model — Production Ledger]]
