# ADR-036 — The Operator Produce Path Consumes a Run's Serial WIP Inputs; Cultivation Phases Chain Through the Ledger

#decision #module/production #status/proposed

## Status

**Increment 1 BUILT (2026-09-13, uncommitted dev, 816 green, +3 tests).** `production_pick_service.consume_for_qty` now consumes a run's SERIAL BoM components FIFO from the working location (whole-bottle round-up; strict raises on true shortage, best-effort caps to on-hand) — the OPERATOR path (`start_lot`/`complete_lot`) no longer skips serials. BE-only, no migration, no FE. Tests `tests/test_adr036_serial_wip_consume.py`. Increment 2 (FE serial picker for physically-accurate genealogy) NOT built. — Proposed (2026-09-13). The **operation** half of the spawn-phase work — companion to [[ADR-035 — A Spawn Recipe Is an N-Phase Chain of Independent WIP Items; a Setup Wizard Generates the Items and BoMs, the Spine Runs Them]] (setup), which explicitly deferred this. Grounded in a trace of the LAB cultivation execution path. A `/scrutinize` pass (2026-09-13) corrected two things: the gap is **OPERATOR-only** (the WORKER path already consumes serial BoM inputs), and the fix should **reuse the proven WORKER mechanic** and split into a BE-only bug-closer + an optional FE genealogy layer — not a fail-closed scan-required consume up front.

## Context

ADR-035 makes defining an N-phase spawn easy: it generates the phase items and chained BoMs. Running them is the normal LAB-run flow ([[ADR-014 — Spawn Cultivation Is a LAB Run; Serial WIP Output Is Lot-Finalized]]): open a LAB run (via LabOrder, ADR-018), get its BoM inputs into the run's working location, consume them at finalize, and mint the output serials.

A trace of that path found a real hole — **not mere friction, a stock-truth defect** for any run whose BoM has a SERIAL component (which every phase past the first has: it consumes the previous phase's bottles):

- Getting **qty** inputs in works (`pick_for_run` / `PickingRequest`), but `pick_for_run` **refuses SERIAL** (`production_pick_service.py:124`) — serials do not enter the pool this way.
- The OPERATOR finalize paths consume **only qty** and skip serials:
  - `complete_lot` → `consume_for_qty` (skips SERIAL, `production_pick_service.py:226`) + `receive_serials` (mints SERIAL output).
  - `complete_run` → `consume_run_picks` (qty picks only) + `receive_serials`.

So producing Phase-2 **mints Phase-2 bottles without ever consuming Phase-1**. Two consequences:

1. **Phantom stock** — Phase-1 bottles never decrement; the pool keeps offering them to the next plan.
2. **No genealogy** — nothing records that these Phase-2 bottles came from those Phase-1 bottles.

**The WORKER path already solves this — the gap is OPERATOR-only.** `mywork_inventory_service.consume_bom_for_produced` (`:362-391`) walks `direct_components` and, for a SERIAL component, consumes the operator/worker-chosen serials **or falls back to FIFO** `move_serials(status=CONSUMED)` from the run's working location. So a WORKER-stage run with serial inputs consumes them correctly today; only the OPERATOR finalize (`complete_lot`/`complete_run`) skips them. The fix is therefore a **port of a proven mechanic**, not a new consume — and the underlying primitive (`stock_service.consume_serial` / `move_serials`) is unchanged.

**The chosen shape makes it small.** Because ADR-035 runs all phases at *one* LAB stage, Phase-1 output parks at the LAB floor (`PRODUCE_OUTPUT`), which **is** the Phase-2 run's working location. Verified: for a POOL stage both `WORK_INPUT` (`_resolve_work_input` → `working_location_for_stage`) and `PRODUCE_OUTPUT` (`_resolve_produce_output` → `produce_location_for_run`) resolve to the stage's **shared floor** (`STAGE_FLOOR`/`ensure_pool_location`, one pool per stage). So the Phase-1 bottles are already where the Phase-2 run looks — **no inter-location transfer is needed**; finalize only has to consume the SERIAL components *from the working location*. (Corollary: all phases share the one LAB floor; the consume disambiguates by `item_id`, unambiguous since serials are per-item.)

Because the FIFO fallback needs no operator input, **closing the phantom-stock defect is a BE-only change** (Increment 1); per-bottle genealogy — knowing *which* Phase-1 bottle became *which* Phase-2 bottle — is the distinct value that requires an explicit serial scan (Increment 2), and does not come for free from FIFO consume.

## Decision

**The OPERATOR produce path consumes a run's SERIAL BoM components from the run's working location at finalize, by porting the WORKER path's proven chosen-else-FIFO mechanic. Increment 1 (BE only) closes the phantom-stock defect with no operator input; Increment 2 (optional, FE) adds a serial scan for per-bottle genealogy.**

### 1. Port the WORKER consume mechanic into the OPERATOR finalize

`complete_lot` (the lot is where inputs are consumed) gains a serial leg alongside `consume_for_qty`, reusing `consume_bom_for_produced`'s logic (`mywork_inventory_service.py:372-382`) — extract a shared BoM-consume helper both call, rather than a second hand-rolled loop. For each SERIAL component of the run's BoM, consume the needed count of that item's serials **from the run's working location**, recorded `ref_type="PRODUCTION_RUN_LOT", ref_id=lot_id`: the operator-selected serials when provided, otherwise **FIFO** (`move_serials(status=CONSUMED)`). `consume_for_qty` keeps handling qty components unchanged; this is its serial sibling.

### 2. Consume the need; FIFO when unspecified — not fail-closed on a missing scan

The defect is the silent *skip*, not the absence of a scan. So finalize consumes the BoM's serial need from the working floor whether or not the operator picked specific bottles (FIFO fallback), exactly as the WORKER path already does. It raises only when the floor is genuinely **short** of the needed serials — the real error — mirroring `consume`'s shortage raise, not "you didn't scan." A phase with no serial component (e.g. Phase-1, ingredients only) is unaffected. This is what makes Increment 1 a BE-only fix: no FE, no operator step required to stop the phantom stock.

### 3. Genealogy: per-bottle link either way; the scan makes it physically accurate

Consuming against `PRODUCTION_RUN_LOT / lot_id` — the same ref the output mint (`receive_serials`) carries — records, per consumed serial, which lot produced from it, so the ledger holds a per-bottle chain in **both** increments (FIFO still consumes specific `serial_id`s, just system-chosen). What Increment 2's scan adds is *accuracy*: the recorded bottles are the ones physically used, not a FIFO-plausible set. If the lab needs the genealogy to reflect reality (likely, for spawn traceability), Increment 2 matters; if "some N Phase-1 bottles were consumed" suffices, Increment 1 alone is correct.

### 4. Source location: no transfer for the one-LAB-floor model

The previous phase's serials sit at the shared LAB floor = this run's working location, so §1 consumes them in place. **If** a future recipe splits phases across different floors, the previous phase's bottles must first be moved into the working location (a serial transfer, or the ADR-034 withdrawal spine) before finalize — out of scope here, flagged for whoever builds multi-floor cultivation.

### 5. FE (Increment 2, optional): a serial picker on lot-finalize

For physically-accurate genealogy, the runs / stage console's finalize form lists the BoM's SERIAL components and lets the operator scan/select the input bottles (the same interaction the MYWORK scan uses), passing `serial_ids` to `complete_lot`. This is **not required to fix the bug** — Increment 1 already consumes via FIFO — so it ships only when accurate per-bottle traceability is wanted. Opening runs stays on the existing LabOrder path.

## What does NOT change

- **Qty consumption** (`consume_for_qty`) and **serial minting** (`receive_serials`) are untouched; this adds the missing third leg (serial consumption).
- **The serial-consume primitive** (`stock_service.consume_serial`) is reused, not reinvented — same call the MYWORK and generic paths use.
- **ADR-035 setup**, **ADR-014 lot-finalize/mint**, **ADR-034 withdrawal**, and **`pick_for_run`'s refusal of serials** all stand (serials enter and leave a run via the scan/consume seam, never `pick_for_run`).
- **No new produce path** — this closes a hole in the existing OPERATOR path.

## Consequences

**Gained.** Producing a later phase consumes the earlier one — no phantom stock, and a real per-bottle genealogy across the chain. Multi-phase spawn produce becomes correct, not just plannable. The fix is general: every serial-tracked BoM component is now consumed, not silently dropped.

**Cost.** Increment 1: a serial leg in the shared BoM-consume helper — small, and reuses the WORKER mechanic. Increment 2 (only if accurate genealogy is wanted): a serial picker on the finalize form + the operator step of scanning input bottles.

**Tradeoff accepted.** Increment 1 alone consumes FIFO, so the recorded input bottles may not be the exact physical ones until Increment 2. That is a deliberate, correct-on-quantity first step — it stops the phantom stock now and leaves per-bottle accuracy as an opt-in — rather than blocking the fix behind an FE build.

## Open Questions

1. **`complete_lot` vs `complete_run` ownership.** Inputs are per-lot, so the consume belongs in `complete_lot`; `complete_run` only sums finalized lots. Confirm no path finalizes output without going through a lot (if one does, it needs the same serial leg).
2. **Shortage handling.** Increment 1 raises when the floor is genuinely short of the needed serials (matching `consume`). Confirm that is the wanted behaviour vs. an under-consume with a flagged variance.
3. **Does the lab need physically-accurate genealogy?** This decides whether Increment 2 (scan) is required or the FIFO consume of Increment 1 is enough. (Decided the scan-vs-FIFO question: consume chosen-else-FIFO, per the WORKER mechanic — the open part is only whether accuracy is worth the FE.)
4. **Cultivation-pipeline view.** A view showing a recipe's phase runs + their dependency (open the next phase when the prior has stock) is a genuine convenience but pure UI; deferrable to after the consume gap is closed.

## Related

[[ADR-035 — A Spawn Recipe Is an N-Phase Chain of Independent WIP Items; a Setup Wizard Generates the Items and BoMs, the Spine Runs Them]] · [[ADR-014 — Spawn Cultivation Is a LAB Run; Serial WIP Output Is Lot-Finalized]] · [[ADR-034 — Spawn Withdrawal Rides the Picking-Request Spine]] · [[ADR-018 — LAB Work Is Ordered Through a LabOrder; Gated Stages Cannot Be Opened Directly]] · [[ADR-027 — Every Produce Path Posts Through post_production; the Poster Joins the Caller's Transaction]] · [[Model — Production Ledger]]
