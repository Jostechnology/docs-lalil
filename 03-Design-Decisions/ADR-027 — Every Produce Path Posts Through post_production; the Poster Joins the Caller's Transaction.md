# ADR-027 — Every Produce Path Posts Through post_production; the Poster Joins the Caller's Transaction

#decision #module/production #status/built

## Status

**Accepted — BUILT (2026-08-10), CLOSED at step 4b.** Steps 1–3 (worker path) + 4a (operator produced derived) + 4b (operator one-shot non-serial through the poster) shipped on `dev` — commits `1fc6fc9`, `6de60e4`, `c10acaa`; 608 tests passing. Migration `adr027pk01` must be applied on RDS with the deploy. **Steps 4c and 4d are closed as won't-do** — see the Sequencing note; the remaining operator produce sites (serial-minting and per-lot produce) are legitimately distinct primitives that must NOT be forced through the run-keyed non-serial poster.

This was not a new decision. ADR-002 §1 already decided that *every* produce document posts through one interface (`post_production`) and that "worker scan / mywork, manual progress, and lot completion all become thin adapters that call this." It had shipped for exactly one caller — the manual `/progress` modal — and stopped. This ADR stated *why* the migration stalled (a transaction-ownership mismatch, not a disagreement) and finished it for the paths where "one door" is the right shape.

**What "one door" means, as built:** `post_production` is the one door for **run-level, non-serial FG produce** — the worker path (the volume) and the operator one-shot. That is where a single interface pays off. Serial-minting (`receive_serials` + ADR-019 naming) and per-lot produce (keyed `ref=PRODUCTION_RUN_LOT`) are *distinct primitives beside it*, each with a single home, because collapsing them into the run-keyed non-serial poster would be a net loss (see step 4c/4d note). This is a deliberate refinement of ADR-002's "one interface" language: one door per produce *kind*, not one function for physically different produce.

Same relationship ADR-024 has to [[ADR-009 — Assignment Targets the Run, the Production-Layer Unit of Work]]: an unfinished decision, completed.

## Context

### Three produce doors, one ledger

A trace of the produce seam found three independent code paths that each write `PRODUCE` `StockMovement`s and each decide "done" their own way:

| # | Door | Entry | Produce write | Idempotent? | Completion / projection |
|---|---|---|---|---|---|
| 1 | **`post_production`** | manual `/progress` modal (`post_manual_progress`) | `mwi.consume_bom_for_produced` + `mwi.produce_fg` | ✅ `post_key` | `on_run_done` (the single downstream handler) |
| 2 | **worker scan** | `PUT /api/mywork/<assignment_id>` → `mywork_target._produce_one` | **the same** `mwi.*` leaf, called directly | ❌ none | reinvents: own `order_done` check → own `project_order_done` |
| 3 | **operator / LOT** | `production_run_service.complete_run` | `stock_service.produce` / `receive_serials`; stamps `run.actual_qty` | ❌ none | own completion; stamped `actual_qty` column |

The important observation: **door 2 already shares door 1's produce leaf.** `_produce_one` (`mywork_target_service.py:335-337`) and `post_production` (`production_posting_service.py:139-144`) both bottom out in `mwi.consume_bom_for_produced` + `mwi.produce_fg`. What door 2 skips is the *envelope* around that leaf — the idempotency key, the completion check, and the single projection handler. It reimplements the last two and drops the first.

Door 3 is a larger gap: it uses a different produce primitive (`stock_service.produce` / `receive_serials`), stamps a stored `actual_qty` (against "produced is derived"), and also finalizes lots and mints serials ([[ADR-014 — Spawn Cultivation Is a LAB Run; Serial WIP Output Is Lot-Finalized]]), which `post_production` does not yet do.

### Why the migration stalled: transaction ownership

`post_production` **self-commits** — twice (`production_posting_service.py:170`, `:175`, once for the produce legs + timeline event, once for the projection). That was fine for its one batch caller.

It is incompatible with the worker path, which **already owns its transaction the way the rest of the codebase does**: `mywork_target.record_production` only `flush`es (`:393, :518, :588`); the *controller* commits once at `mywork_controller.py:1026` and rolls back at `:1019`. A worker submission produces several products in one atomic unit and writes **one consolidated timeline event** across them (multi-product payload + scan `active_item_name` handling, `_record_order:511-527`).

A poster that commits mid-loop cannot join that transaction. So the worker path could not adopt `post_production` without either giving up its atomicity or accepting per-product commits and per-product events. That mismatch — not any disagreement about the ledger — is why door 2 was never migrated. **Fixing the poster's transaction posture is the unblock.**

### Idempotency rides the event

`_already_posted(run, post_key)` (`:42`) detects a duplicate by scanning prior `ProductionProgressEvent` payloads for a matching `_post_key`. So today the idempotency marker and the timeline event are the same object. Any change that lets a caller emit its *own* consolidated event (as the worker path must) has to give `post_key` a home that does not depend on `post_production` writing the event. This is load-bearing and is called out again in Consequences.

## Decision

**Every produce path posts through `post_production`. The poster does the produce accounting and nothing else; it joins the caller's transaction rather than owning one.**

Two changes to the poster, then the callers become thin adapters.

### 1. The poster stops owning the transaction (option a)

`post_production` gains `commit=False` and stops self-committing when asked. Under `commit=False` it `flush`es its writes into the caller's session and returns; the caller commits once. The existing sole caller (`post_manual_progress`) keeps `commit=True` for identical behavior, or is moved to own its commit in the same change — either is a one-line adjustment at one call site.

This mirrors how `_relocate_stock` ([[ADR-021 — Fulfilment Relocates Stock by Transfer; FG Issues Out at Delivery, Extras Land in the Warehouse]]) already works: a shared writer that *joins* the caller's transaction and commits nothing, so "it happens once, atomically" is true by construction.

### 2. Event emission decouples from posting; idempotency gets a durable anchor

`post_production` gains `emit_event=False`. Under it the poster writes the produce/consume legs and the completion projection but **not** the timeline `ProductionProgressEvent` — the caller writes its own (the worker path's consolidated multi-product event stays exactly as it is today). Because idempotency currently lives on that event, `post_key` moves to a durable anchor independent of event emission — a small `posted_keys` marker keyed `(run_id, post_key)`, or a tag on the produce movement. `_already_posted` reads the anchor, not the event payload.

### 3. The worker path becomes a thin adapter

`_produce_one` stops calling the `mwi.*` leaf directly and calls, per resolved (product → run):

```
post_production(run_id, qty, employee_id=..., post_key=<submission line key>,
                source_doc={"type": "MYWORK", "id": assignment_id},
                commit=False, emit_event=False)
```

`mywork_target` **keeps** everything that is genuinely the worker surface and has no equivalent in the run layer — and **deletes** the produce mechanics it was reimplementing:

| mywork keeps | mywork deletes (poster owns it) |
|---|---|
| scan resolution (`resolve_scan` / `resolve_target`) | direct `mwi.consume_bom_for_produced` + `mwi.produce_fg` |
| run-per-product resolution (ADR-024, `runs_for_line`) | its own `order_done` completion check for stage/projection |
| per-run remaining cap (ADR-012/013) | its own `project_order_done` call |
| the consolidated worker timeline event | — |
| worker queue grouping, session totals | — |

The completion projection now fires from the poster's `on_run_done` — the one downstream writer ADR-002 named — so `WAITING_PACK` / `m_order.status` / `extra_stage` stop being written from the worker path at all.

### 4. The operator / LOT path (door 3) is sequenced, not solved here

`complete_run` routes through `post_production` too, but it carries extra weight `post_production` does not yet handle — the stamped `actual_qty` column (must become derived), lot finalize, and serial minting (ADR-014). Folding it in is a separate step behind its own test surface; it is **listed** in Sequencing, not decided in detail here, so this ADR can ship the worker path without waiting on the serial mechanics.

### Why option (a) and not per-run commits (option b)

Option b — let the worker loop `post_production` per run and accept its per-run commits + per-run events — keeps the poster's self-commit but shreds one worker submission into N transactions and N timeline events. A partial failure would leave some products posted and others not, with no single rollback, and the worker's one-scan-one-record mental model would fracture into per-product records. Option a keeps the submission atomic and the timeline consolidated, at the cost of one flag on the poster. The flag is strictly less code than the duplicated completion logic it retires.

### Why not leave the worker path alone since it "works"

It works and drifts. It is not idempotent — a retried submission double-posts real ledger movements (there is no `post_key`). Its completion math is a second implementation of "done" that ADR-002 already caught drifting once (the extra-stored bug). Two implementations of one flow is the defect ADR-002 exists to remove; this is the same defect, still live on the busiest path.

## Consequences

**Gained.** One produce envelope for the live worker path. Retried worker submissions stop double-posting (idempotency arrives where the volume is). The second "done" implementation and the scattered status write disappear from mywork — `on_run_done` becomes the single completion writer in practice, not just for the modal. ADR-002 §1 is finally true for the path that matters.

**Gained, poster shape.** `post_production` becomes composable — a produce primitive that joins a transaction — so future callers (door 3, imports, corrections) adopt it without inheriting a commit.

**Cost.** The poster grows two flags (`commit`, `emit_event`) and idempotency moves off the event onto a durable anchor (a tiny table or a movement tag + a migration). This is the one piece of genuinely new mechanism; everything else is deletion.

**Cost, migration window.** Until door 3 is folded in (its own step), the operator/LOT path still stamps `actual_qty` and posts its own way. The system runs with two doors, not three, during that window — an improvement, but not yet the single door.

**Risk.** The consolidated worker event and the poster's completion projection must fire in the right order within the caller's one transaction: produce legs → (poster) `on_run_done` projection → (caller) consolidated event, all before the single controller commit. Get the ordering wrong and a done order could emit its timeline event before its status projection in the same transaction — cosmetically confusing though not a data split, since it all commits together. Covered by a test that asserts one transaction, one event, correct final `demand.done` and `m_order.status`.

## Sequencing

1. **Poster joins the caller's transaction.** Add `commit=False` to `post_production`; move `post_manual_progress` to own its commit. No behavior change; pure enabling step. Ships alone.
2. **Rehome idempotency.** Add the durable `post_key` anchor + migration; `_already_posted` reads it. Add `emit_event=False`. Still no caller change.
3. **Migrate the worker path.** `_produce_one` calls `post_production(commit=False, emit_event=False, selections=…, post_key=…)`; delete mywork's `mwi.*` direct calls and its `project_order_done` call. The consolidated worker event stays (that is why `emit_event=False`). This is the step that retires door 2. Three gaps surfaced during scoping and were decided 2026-08-10 — they make step 3 a faithful refactor rather than a naive reroute:

   - **Worker lot `selections` must survive.** `_produce_one` passes the worker's chosen lots/serials per consumed material (ADR-010 Axis B) into `consume_bom_for_produced`; the poster auto-consumes and would ignore them. **Decision:** `post_production` gains a `selections` param and passes it through to `consume_bom_for_produced`. The poster owns consume+produce, as the Decision says — it just has to carry the selection the worker made.
   - **The completion predicate unifies on the DEMAND seam.** `on_run_done` gated the order projection on `_order_all_runs_done` (runs only, produced ≥ planned); the worker path gated on `production_demand_service.order_done` (produced **+ satisfy-from-stock picks** ≥ target, ADR-005). A naive switch would regress a mixed pick+produce order — it might never flip `รอแพ็ค`. **Decision:** `on_run_done` switches to gate on `order_done` (the demand seam), so the worker and modal paths agree and both count picks. This is a deliberate, correctness-improving change to `post_manual_progress`'s behavior too — the one projection now reads the ADR-005 truth on every path ([[ADR-013 — One Production Projection; Qty and Status Read Through a Single Batched Service]]). mywork keeps *reading* `order_done` only to label its own timeline event's stage; it stops *writing* the projection.
   - **WIP keeps its `WIP-RUN{id}` lot key.** `_fg_lot_no` returned `FG-RUN{id}` for a WIP run, but the worker path writes `WIP-RUN{id}` — routing WIP through the poster would re-key live WIP stock. **Decision:** fix `_fg_lot_no`'s WIP branch to `WIP-RUN{id}` so the reroute is byte-identical. The uniform `FG-RUN{id}` flip stays deferred to Phase 5 exactly as `_fg_lot_no`'s own docstring already promises — not smuggled in here. Order (`FG-PO{po}-{item}`) and extra (`FG-EX{ei}`) keys already match and route cleanly.

   Note the movement attribution is already run-anchored: `produce_fg`/`consume_bom_for_produced` route through `_fg_ref`, where `run_id` wins over the assignment `ref_id`, so the poster's run-scoped ref loses nothing the worker path recorded.
4. **Migrate the operator/LOT path (door 3).** This is the last door — `production_run_service.complete_run` and its per-lot sibling `production_lot_service.complete_lot`. It is NOT a thin reroute like the worker path; it carries four things the worker path did not, so it is split into four sub-steps behind their own tests. Decided 2026-08-10.

   Door 3 is really two produce sub-paths: a **per-lot** path (LAB/PREPARING stages produce per lot, ref=`PRODUCTION_RUN_LOT`, then `complete_run` just *finalizes* by summing done lots) and a **one-shot** path (generic/`/quick`, produces once, ref=`PRODUCTION_RUN`). Both stamp a stored `actual_qty`, consume **run-picks** (not BoM auto-explosion), mint **serials** for serial-tracked items (`receive_serials` + ADR-019 naming — which `post_production`'s `produce_fg` currently *rejects*), and park output at `produce_location_for_run(run)` (vs the poster's `run.working_location_id`).

   **Shape (decided): `post_production` stays single-purpose; a `complete_run` adapter owns the operator-only work.** The adapter keeps pick-consumption, serial-minting, and lot-finalize; it calls `post_production` only for the non-serial produce leg with `consumed_inputs=<already handled>` (skip auto-consume) and an explicit location. Serials do NOT go into the poster (this resolves Open Q2 — beside it, not inside).

   - **4a — Derive `actual_qty` first (its own commit).** ✅ *Shipped `6de60e4`.* Flipped the operator produced-qty readers from the stored column to the ledger `run_produced` SUM: `production_run_service._effective`/`_serialize_many`/`_produced_qty` and `production_status_service._eff`. The `actual_qty` column stays a display cache. **Status stays split** (both `_effective` and `_eff` agree): worker runs derive status from produced-vs-planned; operator runs keep their stored workflow state (they have an explicit `complete_run`/`complete_lot`). An interim cut over-derived operator status in `_effective` and disagreed with `_eff` — reconciled. Cost (ADR-015) verified unaffected (reads the ledger, never `actual_qty`).
   - **4b — Route the one-shot non-serial leg** through `post_production`. ✅ *Shipped `c10acaa`.* `produce_fg`/`post_production` gained optional `location_id` + `lot_no` passthroughs; the adapter passes `produce_location_for_run(run)` (ADR-006) and the historic `PR-{run_no}` key explicitly (the poster's own defaults differ), keeps `consume_run_picks` and calls `consumed_inputs=[]` to skip BoM auto-consume, and owns its commit (`commit=False`, `emit_event=False`). **Noted behaviour change (pinned by test):** an order-ref'd run completed directly via `complete_run` now fires `on_run_done` → projects the order to `รอแพ็ค`; the old one-shot branch touched no order status. Intrinsic to the shared poster and consistent with the one-projection thesis — kept.
   - **~~4c — Serial + per-lot legs~~ — CLOSED, won't-do.** The recheck found nothing left that *can* route through the poster without harm. **Serials** stay in the adapter by the decision above (the poster is non-serial). **Per-lot produce** (`complete_lot`) is keyed `ref=PRODUCTION_RUN_LOT`, and that ref is load-bearing: `cost_service` maps cost back through the lot, `production_genealogy_service` walks it, `production_lock_service` locks on it. The run-keyed poster produces `ref=PRODUCTION_RUN`, so routing per-lot produce through it would collapse the lot ref and destroy lot-level cost attribution, genealogy, and locking (`run_produced` sums both so totals survive, but provenance is lost). Per-lot produce is therefore a distinct primitive that stays where it is.
   - **~~4d — `on_run_done` for operator runs — CLOSED, moot~~ — REOPENED and DONE (`4d9441c`, 2026-08-13).** This was closed as moot on the reasoning that operator runs carry no order/extra ref. That became FALSE the moment the ADR-023 LAB fix taught the demand registry to handle a `LAB_ORDER` source: a LAB run's completion now *must* fire `on_run_done` to close its LabOrder, but LAB finishes through `complete_run`'s operator branch, which never routed through `post_production` and so never fired it. Wiring `on_run_done` into that operator branch (that branch only — the one-shot branch already fires it via `post_production`) is what actually closed the LAB bug. Lesson recorded: 4d was not moot, it was *premature* — a dormant gap that a later registry handler made live. See the LAB-doc-closing entry in `00-Systems/Refactor Ledger`.

Steps 1–3 delivered the worker-path win (door 2 retired, `1fc6fc9`); 4a–4b brought the operator one-shot onto the one door and made operator produced ledger-derived. ADR-002's practical goal — one door for run-level non-serial FG produce, status as a projection — is met. Serial-minting and per-lot produce remain their own single-home primitives by necessity, not by omission.

**Possible follow-up (quality, not architecture):** the location + lot-key + pick-consume prelude is duplicated between `complete_run`'s one-shot branch and `complete_lot`. Extracting a shared helper would DRY it — a refactor, tracked separately, not part of this ADR.

## Open Questions

1. **`post_key` anchor — table or movement tag?** A `t_production_post_key(run_id, post_key)` unique row is explicit and cheap to query; a tag on the produce `StockMovement` avoids a table but overloads the movement's ref. Lean table for clarity. *Decide in step 2.*
2. ~~**Does door 3 need lot-finalize inside the poster, or beside it?**~~ **RESOLVED 2026-08-10 — beside it.** A `complete_run` adapter owns pick-consumption, serial-minting (ADR-019), and lot-finalize; it calls `post_production` only for the non-serial produce leg. The poster stays single-purpose and never learns serials. See step 4.
3. **`_record_extra` and `_record_wip`** post through the same `_produce_one`; confirm both ride the step-3 migration for free (they should — same leaf) rather than needing their own. — *rides free; WIP lot key preserved as `WIP-RUN{id}`, see step 3.*

### Resolved during step 3 scoping (2026-08-10)

- **Idempotency anchor (was Q1):** a `t_production_post_key(run_id, post_key)` table — shipped in step 2 (`adr027pk01`).
- **Completion predicate:** `on_run_done` gates on the demand seam `order_done` (produced + picks), not runs-only — unifies worker and modal paths, counts satisfy-from-stock. See step 3.
- **WIP lot key:** stays `WIP-RUN{id}`; the uniform `FG-RUN` flip remains deferred to Phase 5. See step 3.

## Related

[[ADR-002 — Worker Work Posts via One Interface; Status Is a Projection]] · [[ADR-001 — Production Run Is the Production Ledger]] · [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]] · [[ADR-013 — One Production Projection; Qty and Status Read Through a Single Batched Service]] · [[ADR-014 — Spawn Cultivation Is a LAB Run; Serial WIP Output Is Lot-Finalized]] · [[ADR-021 — Fulfilment Relocates Stock by Transfer; FG Issues Out at Delivery, Extras Land in the Warehouse]] · [[ADR-024 — FG Assignment and Posting Key on the Run, Not the Order]] · [[Model — Production Ledger]]
