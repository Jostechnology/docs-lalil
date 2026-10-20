# Refactor Ledger — Deferred & Remaining Work

The single map of what is **built**, **deferred**, and **not started** across the current
seam-refactor push (see `01-Architecture/The Seam Law`). Keep this current — it is the handoff
"what's left" and the answer to "did we ever finish X?". Last updated **2026-08-13**.

## Deploy state (READ FIRST)

- **19 commits unpushed** on `dev` (everything from `1fc6fc9` onward; newest `74a4765` =
  dock seam closure, 2026-08-14).
- **9 migrations pending on RDS**, apply in this order (`alembic upgrade head` from the CURRENT
  applied state — NEVER a from-empty replay, the chain is broken at `b2c3d4e5f6a8`, see below):
  `adr027pk01` → `adr023sp01` → `adr023sp04` → `adr028rl01` → `adr023lb01` → **`adr030of01`**
  (t_order_fulfilment) → **`adr030of02`** (1:1 backfill) → **`adr030of03`** (STAGING role + re-role
  TRANSPORT) → **`adr030of04`** (transport_sheet dock column). `adr030of01/02` MySQL-validated
  (2026-08-13); `adr030of03/04` upgrade-validated, downgrade NOT yet MySQL-checked.
- ⚠ **The migration chain cannot replay from empty on MySQL** — `b2c3d4e5f6a8` fails with a
  duplicate `serial_no` column (merge artifact). Apply incrementally from RDS's current revision.
- Nothing here is live yet. Several deferred items are **deploy-ordered** (a column can only be
  dropped after the code that stopped reading it is live) — see each entry.
- **ADR-030 Ph1-2 FE follow-up (not started):** the worker delivery screen is retired (its
  endpoints are deprecation stubs). Transport UI: the existing **`/close`** now ships + closes (BE
  fold, commit `5c8475e`) — FE close button already works; a separate depart UI is optional. Sheet
  **detail lines should render `production_order.order_no` + `.customer_name`** (already in the
  payload) instead of `production_no` — FE-only fix. Safe on `dev`; must land before prod.
- **FE:** ADR-023 step 4 added `open_mode` + `open_source_type` to the stage create/edit forms
  (a MODULE stage must name a known source type). ADR-028 step 5 (not started) will add a dock
  choice at pack. Nothing else needs FE work.

## Status by ADR

### ADR-027 — one produce door — **COMPLETE (closed at 4b)**
Shipped `1fc6fc9` (steps 1–3), `6de60e4` (4a), `c10acaa` (4b). Worker path + operator one-shot
post through `post_production`; operator produced-qty is ledger-derived.
- **Closed won't-do:** 4c (serial + per-lot `complete_lot`) and 4d — the `PRODUCTION_RUN_LOT` ref
  is load-bearing for cost/genealogy/lock, so per-lot produce stays its own primitive. Not a gap.
- ⏳ **Optional quality follow-up (not started):** DRY the location + lot-key + pick-consume
  prelude duplicated between `complete_run`'s one-shot branch and `complete_lot`. Refactor only.

### ADR-023 — demand names its source polymorphically — **steps 1–4 BUILT, step 5 DEFERRED**
Shipped `7dddd11` (pair + registry + dual-write), `1c0888d`/`0c2b0d5`/`05d8416` (6 readers),
`6eaba51` (ADR-018 gate is now a socket + `open_mode` write path).
- ⏳ **Step 5 DEFERRED — drop the 3 legacy FK columns** (`production_order_id`, `extra_item_id`,
  `lab_order_id`). Bigger than a migration: a pre-drop sweep found ~20 *incidental* column
  filter/reads still reference them (mrp `.is_(None)` netting, stock/genealogy repos, `mywork_*`,
  `production_demand_service.serialize`'s **FE output key**, `run_order_id`/`run_extra_id`), and
  `demand_source_registry.derive_from_fk` **reads the FKs to produce the pair** (it is the
  dual-write source). Cutover = (a) invert the write direction (creation sites write the pair;
  `derive_from_fk` retires), (b) repoint the ~20 incidental readers, (c) drop the columns
  deploy-ordered. `parent_demand_id` stays (real self-ref). Deferred deliberately — the registry +
  socket *value* is fully shipped; the columns are harmless dual-written belt-and-suspenders.

### ADR-028 — location role classifier — **steps 1, 2a, 2b BUILT; 3 partial+deferred; 4–6 not started**
Shipped `1031645` (role enum + registry + `capability_override` + backfill + dual-write listener),
`1724408` (2a: planning + fulfilment scope read the registry — registry now LIVE), `9aaf0b3`
(2b: deleted dead `location_types` param + the two type-tuple constants).
- ⚠ **Behaviour change shipped in 2a (intended):** the general `fulfill_order(order)` path (no
  explicit location) no longer treats TRANSPORT as a fulfilment source. Delivery (explicit
  `location_id=TRANSPORT`) is unaffected. No test covered the old dock-as-source path.
- ⏳ **Step 3 — DEFERRED (the drop) / DONE (the fold).** The `counts_for_planning` *default* is
  already role-declared (done in 2a). The column is now **orphaned** — nothing reads it; the
  generic `capability_override` JSON is the override store (build improved on the ADR's
  reuse-the-column plan). **Dropping the column is deferred** — deploy-ordered (a pre-2a instance
  still reads it). No data migration needed. When taken: remove the redundant
  `ensure_committed`/`ensure_transport` `counts_for_planning=False` writes + drop the column.
- 🚧 **Steps 4, 5, 6 — BLOCKED, deferred pending the Fulfilment dig (2026-08-13).** A domain review
  found the dock work rests on a wrong assumption (dock is chosen at PACK). It is not: real flow is
  **PACK → place in STAGING (ends packing) → TRANSPORTATION (bundle, route to a gate) → ship from
  the DOCK.** The gate (gate1/gate2) is a **transportation** decision, not a packing one — it
  belongs at the `WAITING_DELIVERY` stage, which today has **no relocation hook** at all
  (`_relocate_stock` only hooks `PACKED` and `DELIVERED`). And the single `TRANSPORT` location's own
  docstring conflates "staging pool" with "the dock" — the double-duty at the root of this. So:
  - Step 4 (bind dock at PACK), step 5 (choose dock at PACK + FE), step 6 (retire TRANSPORT
    singleton) are ALL deferred — they modelled the gate at the wrong stage.
  - The role model (steps 1–2) STANDS: `DISPATCH_DOCK` as a role is still right; *when/where* a dock
    is chosen is what the dig must settle. The `TRANSPORT` singleton may be *correct* as the staging
    pool, with docks a separate concept at the transport layer.
  - **Prerequisite: the Fulfilment dig** — the fulfilment status machine (ADR-011 stored
    `fulfilment_stage` + ADR-021 relocation), the `PACKED → WAITING_DELIVERY → DELIVERED` span, and
    how the transport module (`transport_service`, `t_transport_sheet`, `m_transport_company` —
    a partial transportation seam) fits. The missing STAGING→TRANSPORT→DOCK seam lives at
    `WAITING_DELIVERY`. Redesign steps 4–6 (and OQ5) after that dig; implement step 5 then.

### LAB-doc-closing bug — **FIXED** (`4d9441c`)
Was: a LAB demand fully produces and closes on the ledger, but its `LabOrder` stayed `CONFIRMED`
forever. Fixed additively on the registry: `LabOrderStatus.DONE` (migration `adr023lb01`),
`lab_order_service.lab_order_done`/`project_lab_done`, and `_on_source_done_lab_order` now calls it
(was a no-op) — no reader edited, the ADR-023 payoff proven.
- **Also completed ADR-027 step 4d as a side effect** (was closed as "moot"): LAB is a TIMED/OPERATOR
  stage, so its runs finish via `complete_run`'s operator branch, which never fired `on_run_done`.
  The first cut was a FALSE-GREEN (tests fired `on_run_done` by hand). Fixed by firing `on_run_done`
  from `complete_run`'s operator branch (that branch only), proven by real-path tests that drive the
  genuine console flow (`create → confirm → create_run → add_lot → start_lot → complete_lot →
  complete_run`) without calling `on_run_done` directly. Migration `adr023lb01` applies after
  `adr028rl01`.

## One-line "is it done?" table

| Item | State | Deploy-ordered? |
|---|---|---|
| ADR-027 produce doors | ✅ complete | migration `adr027pk01` |
| ADR-027 DRY complete_run/complete_lot prelude | ⏳ optional, not started | no |
| ADR-023 registry + gate socket (steps 1–4) | ✅ built | migrations `adr023sp01`, `adr023sp04` |
| ADR-023 step 5 — drop 3 FK columns | ⏳ deferred (big) | yes |
| ADR-028 role model (steps 1, 2a, 2b) | ✅ built | migration `adr028rl01` |
| ADR-028 step 3 — drop orphaned `counts_for_planning` | ⏳ deferred | **yes** |
| **Fulfilment dig** (pack→staging→transport→dock seam) | ✅ done → produced **ADR-029** + **ADR-030** | — |
| **ADR-030 fulfilment ownership** (Ph1 order-owned home + Ph2 actor boundary + close-fold) | ✅ **built + smoke-cleared on `dev`** (`3ecea95`, `5c8475e`, 732 green) | migrations `adr030of01`, `adr030of02` |
| ADR-030 §3 destination registry (ORDER→ship / EXTRA→store / LAB) | ✅ **already satisfied** — existing `demand_source_registry.on_source_done` | no |
| ADR-029 (a+b) dock seam + ADR-028 steps 4/5/6 | ✅ **built + CLOSED** (`74a4765`, 742 green) — STAGING role, dock-on-sheet, routed effect; inert until a dock is seeded | migrations `adr030of03`, `adr030of04` |
| ADR-028 step 3 — drop orphaned `counts_for_planning` | ⏭ **skipped** — still a live test oracle; cosmetic | — |
| LAB-doc-closing fix | ✅ FIXED (`4d9441c`) | migration `adr023lb01` |
| **ADR-031 location resolver** (intent-keyed resolver + explicit provisioning; completes ADR-028) | ✅ **BUILT — all 3 steps green (2026-08-19/20, 782, uncommitted on `dev`)** — S1: `location_resolver.py` seam, 7 intents, 47 sites repointed. S2: `provision_singletons()` + `seed_locations` CLI + migration `adr031pv01`. S3: deleted the 3 singleton `ensure_*` creators → get-only accessors + `require_main_warehouse`; resolver returns `NONE(error)` on absence; conftest provisions; ~30 test files renamed. Only creators now = `provision_singletons` + `adr031pv01`. **⚠ Deploy gate: apply `adr031pv01` BEFORE the S3 code serves** | migration `adr031pv01` **PENDING RDS apply** |

## Where the fulfilment reshape stands (2026-08-14)

The dig produced **ADR-030** (fulfilment is order-owned; worker hands off at staging; transport owns
delivery) as the FOUNDATION, and **ADR-029** (staging→dock→ship) as the dock layer on top. **ADR-030
Phases 1–2 + the close-fold are BUILT and smoke-cleared on `dev`** (`3ecea95`, `5c8475e`); §3
(destination registry) was already satisfied by existing code. **The buildable reshape is complete.**

**Remaining is NOT backend building:**
- **Deploy:** user applies `adr030of01`/`adr030of02` on RDS (from current state; `entrypoint.sh`
  auto-migrate is commented out, so it's manual) + deploys.
- **FE:** 3 follow-ups in `00-Systems/Fulfilment Reshape — FE Follow-Ups` (remove worker delivery
  screen; render order_no/customer_name on sheet lines; surface close's `delivery` report).

**Deferred, dock-gated (ADR-029 a/b + ADR-028 steps 4–6):** the physical dock relocation and
multi-dock picker resume only when a **real second dispatch gate** exists (they also need a STAGING
role). Nothing to build until then — a clean stopping point, not a mid-refactor cliff.

**→ Full phase-by-phase status: `00-Systems/Fulfilment Reshape — Ownership + Transport Plan`
(Status-at-a-glance table).**

Historical dig context (findings + first-move trace):
- **Finding that triggered it:** real flow is PACK → STAGING (ends packing) → TRANSPORTATION
  (bundle/route to a gate) → DOCK → ship. Today `WAITING_DELIVERY` is a status-only stage with no
  physical hook, and `TRANSPORT` conflates staging-pool + dock.
- **Read:** ADR-011 (stored `fulfilment_stage`), ADR-021 (relocation / TRANSPORT pool),
  `progress_service.py` (`ORDER_FULFILMENT_CHAIN`, `_relocate_stock`), the transport module
  (`transport_service.py`, `t_transport_sheet`, `t_transport_sheet_order`, `m_transport_company`).
- **Likely outcome:** a transportation seam at `WAITING_DELIVERY` that moves staged goods to a
  chosen `DISPATCH_DOCK`, at which point ADR-028 steps 4–6 get redesigned and built.
