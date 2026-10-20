# Fulfilment Reshape — Ownership + Transport Plan

The one-page map connecting the fulfilment dig, ADR-029, its scrutiny, and the new
fulfilment-ownership decision — with the order things must be decided/built. Written 2026-08-13.

## The four threads

1. **Fulfilment dig** (done) → confirmed the `fulfilment_stage` machine is Seam-Law clean, but
   `WAITING_DELIVERY` is a phantom stage and `TRANSPORT` is a staging/dock singleton. Produced
   **ADR-029**.
2. **ADR-029** (proposed) — staging→dock→ship: give WAITING_DELIVERY a real move, put the dock on
   the transport sheet, drive delivery from the sheet lifecycle.
3. **Scrutiny of ADR-029** (done) — verdict **rework**. Key structural finding: ADR-029 welds two
   separable things — **(a)** kill the phantom stage / move the trigger to a transportation actor,
   and **(b)** multi-dock. (a) is safe now; (b) is speculative and causes the blockers.
4. **Fulfilment ownership** (new, this session) — fulfilment is an **Order** concern, not a
   production one. It must move off `ProductionOrder` onto the **CustomerOrder** spine. This is
   **prior** to ADR-029.

## How they connect (the through-line)

The dig found the *machine* is fine. Two independent problems sit on top of it:

- **WHERE the status lives** (ownership) — a modelling problem. Decide first.
- **HOW the pack→ship physical seam works** (transport/dock) — a mechanism problem. Sits on top of
  the ownership answer, because the transport seam writes fulfilment status and must write it to the
  *right home*.

So the ownership decision is the foundation; ADR-029 is re-poured on top of it and split per the
scrutiny.

## Decision already taken (this session)

- **Fulfilment is Order-owned.** Status moves `ProductionOrder.fulfilment_stage` →
  **CustomerOrder** (the always-present home; survives stock-only orders with no production —
  "we don't put billing on production, we don't put shipping on it either").
- **Grain = order**, not line. Partial/split shipment is a *future* door, deliberately not
  foreclosed, not built.
- **Extras stay separate, by destination, via the registry.** Produced output's destination depends
  on who commissioned the demand: `ORDER → ship OUT` (home: CustomerOrder), `EXTRA → store IN`
  (home: ProductionExtraItem), `LAB → its own`. The `demand_source_registry` (ADR-023) gains a
  destination/fulfilment capability. Extras are not homeless — an extra's job ends at stock; if it
  later ships, it ships as *stock satisfying an order* through the Order machine.
- **Milestones are movement-backed** (PACKED/routed/DELIVERED each = one stock move); only the
  transient work-verbs (PACKING/STORING) are genuinely stored. Derive from the movement ledger, not
  events (ADR-013 scar).

## Dependency order (what must happen first)

```
[ADR-030] Fulfilment ownership → CustomerOrder + destination registry   ← foundation, decide first
        supersedes ADR-011 §3 placement; consolidates CustomerOrder.status; extras via registry
   │
   ├─► [ADR-029 reshaped + split]
   │       (a) phantom-stage cleanup: trigger to transport actor, OUT-from-where-goods-are,
   │           write status to the NEW home.  ← ships now
   │       (b) multi-dock: dispatch_dock on sheet.  ← DEFERRED behind a STAGING role + a real 2nd gate
   │
   └─► [ADR-028 steps 4–6] fold into ADR-029 (b)
```

## Scrutiny findings, re-read through the ownership pivot

The ownership move does **not** erase these — they are transport-seam problems that still apply.
What it does: reorder them behind the foundation, and (a)/(b) split dissolves the worst.

| # | Finding | Still applies? | Resolved by |
|---|---|---|---|
| B1 | Dock-scoped OUT strands single-gate orders in the no-dock interim | Yes | (a): OUT from where goods sit, not an assumed dock + defer (b) |
| B2 | In-flight orders at deploy stranded | Yes | same as B1 + migration note (pre-existing WAITING_DELIVERY ships from staging) |
| M3 | Delivery narrows to sheet-only; MyWork queue empties; double-DELIVERED conflict | Yes | **DECISION NEEDED:** MyWork delivery door's fate |
| M4 | close=deliver-all loses failure isolation | Yes | **DECISION NEEDED:** close-all vs per-order (OQ2) |
| M5 | "no new coupling" false — fg→transport dependency | Yes | transport layer resolves the dock; drop the claim |
| M6 | No STAGING role — staging/dock fused in `DISPATCH_DOCK` | Yes | add a STAGING role — **gates (b)**, not (a) |
| N7 | "three moves" oversold; single-gate staging→dock is a self-transfer | Yes | guard same-location transfer; (b)-only concern |
| N8 | `order_stage_at_least` docstring rationale becomes a lie | Yes | update comment with the reshape |

## Decisions taken (2026-08-13) — now in ADR-030

1. **Home shape:** a dedicated **`OrderFulfilment` child** of `CustomerOrder` (1:1 now, drop the
   unique for per-shipment split later — no re-migration).
2. **Actor boundary (sharper than a door toggle):** the **worker/production domain ends at PACKED →
   staging**; the **Transportation module owns the whole DELIVER domain** (WAITING_DELIVERY +
   DELIVERED). MyWork confirm-delivery is **retired**; `finish_packing` stops at PACKED;
   WAITING_DELIVERY becomes transport-triggered (which is *why* it stops being phantom).
3. **Ship trigger:** **per-order departure**, failure-isolated (not batch on sheet-close).

## Implementation plan (phased, deploy-safe)

Each phase is independently deployable; migrations are additive + dual-read, drops come later
(mid-session deploys). Phases 1–4 ship now; Phase 5 is deferred.

> **STATUS 2026-08-13:** Phases **1 + 2 BUILT + smoke-test-CLEARED, merged to `dev`** (`3ecea95` +
> close-fold amendment `5c8475e`, 732 green, migrations MySQL-validated). **Phase 4 already satisfied**
> (existing `demand_source_registry.on_source_done` — no build). **This is the natural end of the
> buildable reshape:** Phase 3 is a near-no-op until docks exist, Phase 5 is deferred pending real
> docks + a STAGING role. So nothing substantive is left to build now — remaining work is (a) user
> runs the foundation on dev (apply migrations from current RDS state, deploy) and (b) the 3 FE
> follow-ups (`Fulfilment Reshape — FE Follow-Ups`). The dock work (Phase 3/5) resumes when a real
> second gate exists.

### Status at a glance (updated 2026-08-14)

| Phase | What | State |
|---|---|---|
| 0 | traces (pick path, census) | ✅ **done** |
| 1 | `OrderFulfilment` + rehome the machine | ✅ **done** · `3ecea95` |
| 2 | actor boundary (worker→staging; transport route + depart) | ✅ **done** · `3ecea95` |
| 2+ | close folds in depart (ship-then-close-anyway + report) | ✅ **done** · `5c8475e` |
| 4 | destination registry (ADR-030 §3) | ✅ **already satisfied** — existing `demand_source_registry.on_source_done`, no build |
| 3+5 | dock seam (STAGING role + dock on sheet + relocation; closes ADR-029 a+b & ADR-028 4-6) | ✅ **done** · `74a4765` · 742 green · inert until a dock is seeded |
| ADR-028 step 3 | drop orphaned `counts_for_planning` | ⏭ **skipped** — still a live *test oracle* (parity tests); cosmetic, left as-is |

**Buildable reshape is complete.** Not-code remaining: (a) user applies `adr030of01`/`adr030of02` on
RDS + deploys; (b) 3 FE follow-ups (`Fulfilment Reshape — FE Follow-Ups`). Phase 3/5 resume when a
real second dispatch gate exists.

---

**Phase 0 — traces (no code). ✅ DONE 2026-08-13.**
- *Pick-fulfilment path:* **no `ProductionOrder`-less fulfilment exists.** Both PO creation sites are
  inside production create / `add_orders_to_production` (`production_service.py:150`, `:685`);
  `PickingRequest` is `MYWORK | PRODUCTION_RUN` (feeds produce from stock → a demand), not an
  order-shipping doc. So "stock-only orphan" is a *future* case, not a present bug. → `OrderFulfilment`
  is **get-or-created lazily at `start_packing`**, keyed to `order_id`; absence = today's stage-NULL.
- *`CustomerOrder.status` is broader than fulfilment* (`PENDING/CONFIRMED/COMPLETED/CANCELLED` +
  `รอแพ็ค`) — it is NOT replaced by `stage`; kept as a coarse mirror. (Resolves ADR-030 OQ1/OQ2.)
- *Census:* writers via the machine = `start_packing`, `finish_packing`, `scan_order_into_sheet`,
  mywork `confirm_delivery` (retiring). Readers of `fulfilment_stage` (7) = `demand_source_registry:106`,
  `production_service:867`, `production_status_service:201`, `transport_service:243`,
  `stock_repository:460-462`, `transport_repository:119`, `mywork_controller:1208`.

**Phase 1 — `OrderFulfilment` entity + rehome the machine (ADR-030 §1, no behaviour change). ✅ DONE (`3ecea95`).**
*(Summary; the detailed record is the build spec below. As-built: 25 files, 731 green, migrations
`adr030of01`+`adr030of02` MySQL-validated.)*
1. Migration: create `t_order_fulfilment` (order_id unique, stage, packed_at, delivered_at) — additive.
2. Model + schema + repository (lightweight/detail).
3. Backfill migration: 1:1 copy `ProductionOrder.fulfilment_stage` → `OrderFulfilment.stage`.
4. Repoint `progress_service`: `SOURCE_NORMAL`'s entity + `_FULFILMENT_COLUMN` become `OrderFulfilment`;
   call sites resolve the order's fulfilment record and pass it. Dual-write the old column (interim).
5. Repoint readers (`stock_repository` still_plannable, `transport_repository` label,
   `production_status_service.order_stage_map`, timeline) — dual-read (new, fall back to old).
6. `CustomerOrder.status` stays a derived mirror written by the one writer (OQ1).
7. Green → deploy. **Later revision:** drop `ProductionOrder.fulfilment_stage`.

### Phase 1 — detailed build spec (hand-off) ✅ DONE (`3ecea95`)

Invariant: **additive + legacy column dual-written throughout.** `ProductionOrder.fulfilment_stage`
is NOT dropped in Phase 1 — it stays authoritative-compatible (dual-written) so un-repointed readers
keep working and rollback is safe. `OrderFulfilment` becomes the authoritative store. Behaviour
(stages, transitions, effects) is unchanged. Sequenced 1A→1B→1C — do not parallelise (the spine
touches `progress_service` + every call site).

**1A — additive substrate (zero behaviour change).**
- `con_sqlalchemy.py`: `class OrderFulfilment(AuditMixin)` — `order_fulfilment_id` PK; `order_id` FK
  → `m_order` (unique, not null, index, `ondelete=CASCADE`); `stage` String(20) nullable; `packed_at`,
  `delivered_at` DateTime nullable. Add `CustomerOrder.fulfilment = relationship(uselist=False,
  lazy="noload")`.
- Migration (new revision on current head — resolve via `alembic heads`; never amend): create
  `t_order_fulfilment`. Separate backfill revision: for every `ProductionOrder` with non-null
  `fulfilment_stage`, insert `OrderFulfilment(order_id, stage)` + best-effort `packed_at`/`delivered_at`
  from the progress-event log if cheap, else leave null.
- `ma_sqlalchemy.py`: `OrderFulfilmentSchema(SQLAlchemyAutoSchema)`.
- `app/repositories/order_fulfilment_repository.py`: `get_by_order_id(order_id)` and
  `get_or_create_by_order_id(order_id)` (add + flush) — `query = db.session.query(...)`, no `.get()`.
- Gate: tests green, migration upgrades+downgrades clean. No service edits yet.

**1B — rehome the spine (`progress_service.py`).**
- `fulfilment_kind`: `OrderFulfilment → SOURCE_NORMAL`, `ProductionExtraItem → SOURCE_EXTRA`, else raise.
- `_FULFILMENT_COLUMN[SOURCE_NORMAL] = "stage"`; `fulfilment_stage_of` reads `of.stage`.
- `advance_fulfilment(of, to_stage)`: set `of.stage`; stamp `packed_at`/`delivered_at` at the milestone;
  **dual-write** the legacy `ProductionOrder.fulfilment_stage` for the same `order_id` (resolve the PO;
  interim). `_relocate_stock` for NORMAL resolves `OrderFulfilment → ProductionOrder` (by `order_id`)
  and calls the **unchanged** `on_order_*` effects.
- Call sites resolve `of = order_fulfilment_repository.get_or_create_by_order_id(po.order_id)` and pass
  `of`: `start_packing`, `finish_packing` (`production_service`), `scan_order_into_sheet`
  (`transport_service`). (`mywork confirm_delivery` is retired in Phase 2 — leave it working here.)
- Gate: full suite green; the pack→deliver flow writes both `of.stage` and the legacy column identically.

**1C — repoint readers (7) to `OrderFulfilment`; legacy column stays dual-written.**
- Mechanical/display: `transport_service:243`, `transport_repository:119`, `mywork_controller:1208`,
  `production_service:867`, `production_status_service:201`.
- **Semantic gates — repoint with care:** `stock_repository:460-462` (MRP `still_plannable`:
  `stage IN named OR IS NULL` — use a LEFT JOIN so "no `OrderFulfilment` row" = NULL, preserving the
  gate) and `demand_source_registry:106` (the ADR-023 order-stage derive reader).
- Gate: suite green. Column drop is a **later** revision (not this phase).

### Phase 2 — actor boundary (ADR-030 §2). ✅ DONE (`3ecea95` + close-fold `5c8475e`).

Scope: **status transitions + who triggers them only.** Physical moves are UNCHANGED from today
(PACKED still fires `on_order_packed` floor→staging; DELIVERED still fires `on_order_delivered`
OUT). The WAITING_DELIVERY *physical* relocation is Phase 3, not here. Behaviour that changes is
purely *which actor drives each transition*. Builds on the Phase-1 worktree.

**2A — worker terminates at staging.**
- `finish_packing` (`production_service.py`): delete the second advance to WAITING_DELIVERY (and its
  progress event / scan touch). It ends at **PACKED**. The worker's pack task now terminates at
  "goods in staging." Everything else in `finish_packing` (the PACKED advance, step-5 gate) stays.

**2B — transportation owns route + depart (per-order, failure-isolated).**
- `scan_order_into_sheet` (`transport_service.py`) becomes **ROUTE**: it advances PACKED →
  WAITING_DELIVERY (not DELIVERED) and links the order to the sheet. Gate on `can_advance(...,
  WAITING_DELIVERY)`. Remove the DELIVERED advance + the `maybe_rollup_production` from this path.
- Add a **depart** operation on the transport module: advances WAITING_DELIVERY → DELIVERED for a
  sheet's linked orders, **committing per order in its own transaction, collecting failures** (one
  order's raise never rolls back the others) — this is the "per-order departure" decision. It fires
  the existing `on_order_delivered` effect + `maybe_rollup_production` per order. *(Decision baked in:
  depart is a per-order-committed loop, not a second QR scan and not a batch-atomic close.)*
  - **AMENDED 2026-08-13 (commit `5c8475e`): closing a sheet IS departing.** The real trigger is
    `close_sheet` (the existing FE `/close` call) — it now runs the per-order departure (shared
    `_depart_linked_orders` helper) and then marks CLOSED **anyway even on failures**, returning
    `{...sheet, delivery:{departed, failed}}`. `depart_sheet` (`POST .../depart`) stays as a thin
    alias over the same helper. Smoke-test finding: FE fired `/close`, which was administrative-only,
    so orders stuck at WAITING_DELIVERY — this fold makes `/close` ship them.

**2C — retire the MyWork delivery surface.**
- `mywork confirm_delivery` (`POST /api/mywork/<id>/confirm-delivery`) and the delivery queue
  (`GET /api/mywork/delivery`): **deprecation stub, not hard-delete** — the route stays but raises a
  clear `ValidationError` ("การจัดส่งย้ายไปที่โมดูลขนส่งแล้ว") so a stale worker app gets a signal,
  not a 404, during mid-session deploys. *(Decision baked in: stub over delete.)* The service
  functions behind them are removed/emptied. **FE coordination flag:** the worker app must drop the
  delivery screen; transport UI gains route + depart. FE is a separate follow-up.

Gate: full suite green (migrate the pack→deliver tests — finish_packing no longer reaches
WAITING_DELIVERY; delivery now goes through transport depart; mywork confirm-delivery now raises).

**Phase 3+5 — dock seam closure (ADR-029 a+b; closes ADR-028 steps 4-6). ✅ DONE (`74a4765`, 742 green).**
*As-built: `LocationRole.STAGING` + `derive_role` remap TRANSPORT→STAGING; nullable
`TransportSheet.dispatch_dock_location_id` + `PUT /api/transport/sheets/<id>/dock`; `on_order_routed`
at WAITING_DELIVERY (staging→dock if bound, else no-op); `on_order_delivered` OUT from where goods
sit; `dock_for_order` resolver; migrations `adr030of03`+`adr030of04`. A found-and-fixed bug: the QR
scan linked the order to the sheet AFTER advancing, so the route effect couldn't see the dock —
reordered to link-then-advance. Carry-forward caveats: downgrade of the 2 migrations not
MySQL-validated; ADR-028 step 3 skipped (see table).*

**Governing invariant — INERT UNTIL A DOCK IS SEEDED.** With no `DISPATCH_DOCK` location present,
every order ships from STAGING exactly as today (zero behaviour change). The mechanism is complete;
multi-dock "just works" once a real gate row exists. This is what lets us CLOSE the ADRs safely
without a physical second gate, and it resolves every scrutiny finding (B1/B2/M5/M6/N7/N8).

1. **STAGING role (fixes M6).** Add `LocationRole.STAGING` + its `_REGISTRY` row (counts_for_planning
   False, is_fulfilment_source False, is_dispatch_dock False — same carve-outs as DISPATCH_DOCK).
   Re-map `derive_role`: `location_code == "TRANSPORT"` → **STAGING** (was DISPATCH_DOCK). Migration:
   update the one TRANSPORT location's stored `location_role` to STAGING. `DISPATCH_DOCK` is now
   reserved for real gate rows only. (is_dispatch_dock has no readers, so the capability change is safe.)
2. **Dock on the sheet.** Add `TransportSheet.dispatch_dock_location_id` — **nullable** FK → m_location
   (a DISPATCH_DOCK-role location). Migration additive. Expose on the sheet schema; add a service to
   set it (optional FE dock picker — nullable, so FE is not blocked).
3. **on_order_packed → STAGING** (the re-roled TRANSPORT). Same physical location as today; just named
   correctly now.
4. **New `on_order_routed` effect at WAITING_DELIVERY.** Wire `(SOURCE_NORMAL, WAITING_DELIVERY)` into
   `_apply_transition_effects` (progress_service). Resolve the order's sheet → `dispatch_dock_location_id`;
   if a dock is bound AND differs from staging → transfer staging→dock; else **no-op** (guard the
   same-location self-transfer, fixes N7).
5. **on_order_delivered → OUT from where goods actually sit** (fixes B1/B2): dock if the order's sheet
   bound one, else STAGING. Never an assumed dock. In-flight/no-sheet orders ship from staging.
6. **Dock resolution coupling (M5).** fg resolves the order's dock via a named transport-layer helper
   (e.g. `transport_service.dock_for_order`) — a real, acknowledged fg→transport dependency; drop
   ADR-029's "no new coupling" claim.
7. **N8:** fix the `order_stage_at_least` docstring (orders now DO rest at PACKED).
8. Tests: **no-dock path == today** (ship from staging); with-dock path (staging→dock→OUT-from-dock);
   in-flight/no-sheet still delivers from staging.

**ADR-028 step 3 — drop orphaned `counts_for_planning`. ASSESS-OR-SKIP (not forced).**
`stock_service.py:774` (`planning_only`) still references the column — assess whether that path is
dead or trivially repointable to `location_role_registry`. If clean: remove the redundant
`ensure_committed`/`ensure_transport` `counts_for_planning=False` writes + drop the column
(deploy-ordered, apply-last revision). If the reader is live/non-trivial: **STOP and report** — do
not force the drop. This is cosmetic; behaviour must not change.

**Phase 4 — destination registry (ADR-030 §3). ✅ ALREADY SATISFIED (verified 2026-08-13) — no build.**
The "destination by source type" the ADR describes is the **existing** `demand_source_registry`:
- Produce-completion routing is already registry-dispatched — `production_posting_service.on_run_done`
  (`:90`) calls `dsr.on_source_done(run.demand, run)`, keyed on source_type (ADR-023 step 2 folded the
  old if/elif into it; registry comment `:196` says so).
- The three destinations exist as `_REGISTRY` rows: `ORDER→_on_source_done_order` (→
  `project_order_done`, ship lifecycle), `EXTRA→_on_source_done_extra` (→ `project_extra_done`,
  store), `LAB→_on_source_done_lab_order`. Fail-closed on an unregistered source_type.
- Remaining `extra_item_id` refs are posting-entry validation, the fulfilment-chain machine's own
  per-entity mechanics, and run→extra helpers — not inline destination decisions.
No new capability added (aliasing a working dispatch would be make-work). ADR-030 §3 is realized.

**Phase 5 — ADR-029 (b): multi-dock. ▶ MERGED INTO "Phase 3+5 — dock seam closure" above.**
No longer a separate deferred phase: the STAGING role + `dispatch_dock_location_id` + dock relocation
are all built in the merged spec, inert until a `DISPATCH_DOCK` location is seeded. Seeding a real
gate row (data, not code) + wiring the optional FE dock picker is all that remains once a physical
gate exists.

## Related

`00-Systems/Refactor Ledger` · `00-Systems/Fulfilment Dig — Kickoff Brief` · ADR-011 · ADR-021 ·
ADR-023 · ADR-028 · ADR-029 · `01-Architecture/The Seam Law`
