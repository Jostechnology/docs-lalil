# ADR-042 — Aborting a Started Lot Returns Its Consumed Inputs to the Pool

#decision #module/production #status/proposed

## Status

**PROPOSED — intro/scaffold, not built.** Captures the requirement and the shape; no code yet.

## Context

A lot has three exits today: `cancel_lot` (before start), `complete_lot` (finish → produce), and nothing in between. Once a lot is **started**, `start_lot` consumes its BoM inputs from the working pool (`inputs_consumed = True`), and `cancel_lot` (`production_lot_service.py:285`) then refuses:

> `"ล็อตที่เริ่มงานแล้ว (เบิกวัตถุดิบเข้าแล้ว) ยกเลิกไม่ได้ — ให้ปิดงานแทน"`

So an operator who started a lot by mistake — wrong machine, wrong quantity, a batch that failed before producing — is stuck: they can only *finish* it (minting output that didn't really happen) or leave it running forever. On the floor console this reads as "nothing can be done except finish it."

The block is deliberate and correct as far as it goes: cancelling a started lot without returning its consumed materials would silently lose stock from the pool. What's missing is the **compensating path** — give the materials back, then cancel.

## Decision (proposed)

**Introduce an "abort lot" that reverses the lot's consumed inputs back into the working pool, then cancels the lot** — the symmetric inverse of `start_lot`'s consume, so the pool is whole again and the lot ends in CANCELLED without having produced.

Sketch (to detail when built):
1. **Reverse the consume.** For each input `start_lot`/`consume_for_qty` took: QTY/LOT components move back into the working location (a compensating IN leg, ref'd to the abort); SERIAL inputs (ADR-036) are reactivated to the pool (the inverse of the FIFO/chosen consume — mirrors `resolve_found_spawn`'s reactivate leg). Track enough at consume time to reverse exactly (per-lot consumption record), rather than guessing.
2. **Then cancel** the lot (status CANCELLED, `inputs_consumed` cleared) — never produce.
3. **Guardrails.** Only a started-but-not-DONE lot aborts; a DONE lot stays un-cancelable (its produce is already ledgered — that's a separate reversal). Fail-closed if the consumed inputs can't be cleanly reversed (e.g. a consumed serial already re-consumed elsewhere).
4. **FE.** The running lot card gains an abort action beside finish (distinct, destructive styling), gated by console EDIT (ADR-040) like the other mutating controls.

Open questions for the build: whether to store an explicit per-lot consumed-inputs record (cleanest reversal) or re-derive from movements; how abort interacts with picks already approved into the pool; and whether abort is audit-logged like the found-spawn/return paths.

## Consequences

- A mis-started lot has a real exit that keeps pool stock honest, instead of forcing a fake finish.
- Needs a consumed-inputs record (or a reliable movement-based reversal) — the main design cost.
- Pairs with the floor-console redesign (the console is where operators hit this dead-end).
