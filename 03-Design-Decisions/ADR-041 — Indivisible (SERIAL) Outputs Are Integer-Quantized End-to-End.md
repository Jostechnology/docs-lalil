# ADR-041 — Indivisible (SERIAL) Outputs Are Integer-Quantized End-to-End

#decision #module/production #status/proposed

## Status

**PROPOSED — scaffold only, not built.** A minimal stopgap ships now (a clear produce-time error, below); the invariant itself is deferred. Related future work: a per-item **minimum/step batch-size attribute** (this ADR is the batch-size = 1 special case).

## Context

A SERIAL-tracked item is indivisible: each serial is one whole unit (a spawn bottle). ADR-036 already encodes this on the consume side ("serials are whole bottles — round up"). The produce side does not.

A LAB run producing a SERIAL spawn output was created with `planned_qty = 0.16` — the run was capped at its demand's *remaining* (0.16), and that remaining is fractional because the **demand target itself is fractional**: BoM explosion computed a spawn requirement of `parent_qty × ratio = 0.16`. At produce, `int(0.16) = 0` serial names are generated, and `receive_serials` rejects the empty list with the baffling `"ต้องระบุ serial อย่างน้อย 1 รายการ"`.

The naive fixes each fail:
- **Ceil at the run** conflicts with ADR-012 — `create_run` rejects `planned (1) > remaining (0.16)` as over-commit of the demand.
- **Guard only at produce** strands the operator — they can neither make 0.16 nor 1.

The fractional quantity is really born at the **demand/MRP layer**. A demand for 0.16 of a bottle is the actual nonsense; everything downstream inherits it.

## Decision (proposed)

**An indivisible (SERIAL) output is integer-quantized along its whole chain — demand target, run plan, and produced quantity are all whole units — and the quantization happens where the quantity is first set (BoM explosion / demand creation), not patched downstream.**

Sketch (to be detailed when built):
1. **Demand explosion / creation** rounds a SERIAL-output requirement **up** to a whole unit. A 0.16 spawn need becomes a demand target of 1 (lumpy production; the surplus is real stock, consistent with how spawn is made in whole bottles).
2. **Run plan + lot plan** for a SERIAL output are whole integers; the ADR-012 remaining cap is then also whole, so `planned ≤ remaining` holds without fractional friction.
3. **Produce** mints exactly `qty` serials with `qty` already integral — no `int()` truncation surprise.
4. Reconcile with ADR-012: because the demand target is quantized up front, the cap and the whole-unit run agree; no over-commit exception is needed for the indivisible case.

Open questions for the build: where exactly explosion sets the target (which service), whether existing fractional demands need a data migration/backfill, and how surplus (produced > ordered) attributes to stock vs the order.

## Stopgap shipped now (not the full decision)

At both SERIAL produce doors (`production_lot_service.complete_lot`, `production_run_service`'s one-shot), a fractional qty below one whole unit now raises a **clear** message —
`"ผลผลิตแบบ serial ต้องเป็นจำนวนเต็มอย่างน้อย 1 หน่วย … ปรับจำนวนผลิต/ความต้องการให้เป็นจำนวนเต็มก่อน"` —
instead of the empty-serial error. This makes the failure legible; it does **not** yet let the 0.16 run be produced (that needs the demand-layer quantization above).

## Consequences

- Indivisible items behave like real lumpy production: you make whole bottles, surplus is stock.
- The per-item min/step batch-size attribute generalizes this (SERIAL ⇒ step 1); tracked as separate future work.
- Until built, a fractional SERIAL demand is a clear error at produce, not a silent 500-shaped confusion.
