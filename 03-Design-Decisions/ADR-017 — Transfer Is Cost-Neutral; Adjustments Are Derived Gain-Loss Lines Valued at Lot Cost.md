# ADR-017 — Transfer Is Cost-Neutral; Adjustments Are Derived Gain/Loss Lines Valued at Lot Cost

#decision #module/cost #module/stock #status/unverified

## Status

Proposed (2026-07-06) — extends [[ADR-015 — Cost Is Derived From the Ledger; Only Purchase Cost Is Stored, Cache When Proven]] to the two stock mutations it did not cover: **location transfer** and **quantity adjustment**. ADR-015 defined where cost is born (GR) and how it flows through production (CONSUME → PRODUCE genealogy); this ADR defines what happens to cost when stock *moves* or is *corrected* outside production.

## Context

Under ADR-015 the only stored cost is a purchased lot's `unit_cost` stamped at GR; everything else derives on read from ledger facts, keyed to the **lot**. That keying already answers transfer — and exposes three real holes around adjustment:

- **Transfer is accidentally safe, not safe by rule.** `stock_service.transfer` / `transfer_lot` preserve lot identity (the same `lot_id` is credited at the destination), and cost derivation only reads PRODUCE/CONSUME/SCRAP origins plus the stored receipt fact — TRANSFER legs are invisible to cost, so cost follows the lot for free. But nothing *states* this invariant. A future transfer path that "re-receives" at the destination (new lot, `unit_cost = 0`) would silently destroy the cost chain. There is also no warehouse-facing transfer endpoint yet — today only picking/production/MyWork call transfer internally.
- **Adjust-down loses value silently.** `stock_service.adjust` writes an ADJUST OUT leg. `scrap_loss` (ADR-015 Decision 9) counts SCRAP legs only — stock-count shrink appears in no cost figure anywhere. Value vanishes with no loss line.
- **Adjust-up conjures value silently.** Adjusted-up qty sits in an existing lot, so when consumed downstream it is valued at that lot's per-unit cost. For a produced lot the divisor `run_total_good_qty` counts PRODUCE legs only, so total value drawn from the lot can exceed the producing run's actual spend — with no offsetting gain line, the books don't balance.
- **Cost-less lot births are indistinguishable from free stock.** `stock_service.receive` defaults `unit_cost = 0`; the manual-GR path defaults `cost_per_unit = 0`. A forgotten cost yields a purchased-base lot at 0, silently under-valuing every produced cost downstream. Nothing distinguishes "free" from "forgot".

The vault philosophy stands: **derive from the ledger; never stamp a running total; the only stored cost is a receipt fact.** Adjustment gain/loss obeys it the same way scrap loss does — a derived line, not absorbed, nothing stored.

## Decision

**Transfer is cost-neutral by invariant: it must preserve lot identity and never carries or creates cost. Adjustments never store cost; adjustment gain and loss are derived lines — `Σ ADJUST-leg qty × lot_unit_cost` split by direction — exactly the scrap-loss pattern. Cost-less receipts must be explicit: a manual receipt requires a cost or a deliberate zero-cost flag, missing-cost lots are reportable, and a purchased lot's stored receipt cost may be corrected after the fact (downstream derived costs self-heal on next read).**

### 1. Transfer preserves lot identity — the cost-neutrality invariant

A transfer moves qty of an **existing lot** between locations (`transfer` drains FIFO and credits *the same lots* at the destination; `transfer_lot` moves one chosen lot). It writes TRANSFER OUT + IN legs for audit, and those legs are **excluded from every cost derivation** — cost is keyed to the lot, the lot did not change, so no cost event occurred.

The invariant, now stated rather than accidental: **no transfer path may re-receive stock at the destination.** Creating a new lot on transfer (which would be born with `unit_cost = 0` and no producing run) breaks the genealogy and is a bug by definition. Enforced by regression test: `lot_unit_cost` is identical before and after any transfer, and TRANSFER legs never enter `material_in`.

A warehouse-facing transfer endpoint (`POST /api/stock/transfer`) wraps `transfer` (item FIFO) / `transfer_lot` (specific lot) for the FE stock-management screen — thin controller, existing service, nothing new in the cost layer.

### 2. Adjustment gain/loss are derived lines, valued at the lot's unit cost

`adjust` sets a lot's balance at a location; the delta becomes an ADJUST IN (gain) or OUT (loss) leg. **No cost is ever stored on the movement.** The value of the adjustment derives on read:

```
adjustment_loss(scope) = Σ over ADJUST OUT legs in scope ( leg.qty × lot_unit_cost(leg.lot) )
adjustment_gain(scope) = Σ over ADJUST IN  legs in scope ( leg.qty × lot_unit_cost(leg.lot) )
```

`lot_unit_cost` is the ADR-015 derived cost (stored receipt fact for purchased lots, run-derived for produced lots) — so an adjustment is valued at exactly what that stock is worth in every other cost figure. Scope is item / location / date-range (adjustments are stock-count events, not production events — they have no run to hang off, unlike scrap).

This closes both adjustment holes at once:

- **Shrink** becomes a visible derived loss line, the mirror of `scrap_loss` (ADR-015 Decision 9).
- **Gain** becomes a visible derived gain line that **balances the books** for adjusted-up produced lots: the extra downstream consumption value is offset by an explicit gain, rather than silently exceeding the run's spend. The run's own cost and the `run_total_good_qty` divisor are deliberately untouched — the run spent what it spent; found stock is a gain event, not retroactive production.

Exposed as `GET /api/stock/adjustment-cost` (gain, loss, net, and the underlying legs), the first cost endpoint of the loss family — `scrap_loss` (currently computed but unexposed) joins it later.

### 3. Missing cost must be explicit, visible, and correctable

The purchased lot's `unit_cost` is the one stored fact the whole model derives from (ADR-015 Decision 3). Three guards keep it honest:

- **Explicit at birth** — the manual-GR path (no PO) rejects a missing `cost_per_unit` unless the caller passes an explicit zero-cost flag (`is_free = true`, for genuinely free stock: samples, transfers-in from outside the system). "Forgot" is no longer representable as 0.
- **Visible after birth** — a missing-cost report: purchased-base lots (no PRODUCE legs) with `unit_cost` NULL/0 that have movement activity. These are exactly the lots silently under-valuing downstream derived costs.
- **Correctable** — a receipt-cost correction endpoint sets a purchased lot's stored `unit_cost` after the fact. This is legitimate *because* of ADR-015: the stored number is a receipt fact, not a rolled-up total, and every dependent derived cost self-heals on the next read — no re-stamping, no reconciliation. Produced lots are rejected (their cost is derived; there is nothing to correct at the lot).

### 4. Serial and mirror paths already conform (scope note)

MyWork bottle RETURN is `transfer_lot` (lot preserved — Decision 1); DAMAGE is SCRAP (counted by `scrap_loss`). `mirror_restock_lot`'s ADJUST IN legs fall under Decision 2 automatically. Spawn-balance adjustment is the spawn document/custody layer ([[ADR-014 — Spawn Cultivation Is a LAB Run; Serial WIP Output Is Lot-Finalized]]), not the value ledger — out of scope.

## Consequences

- **Good:** transfer's cost-safety is now a stated, tested invariant instead of an accident of implementation — the one failure mode (re-receive on transfer) is named and guarded.
- **Good:** stock-count shrink and gain become explicit derived cost lines; inventory value can no longer appear or vanish without a figure. Together with `scrap_loss`, every non-production stock exit is valued.
- **Good:** nothing new is stored — no cost on ADJUST/TRANSFER movements, no new tables. Both aggregates are `Σ`-on-read over existing ledger facts, fully consistent with ADR-015's cure for drift.
- **Good:** a corrected receipt cost flows through every dependent derived figure on next read — the exact payoff ADR-015 promised, now operationalized.
- **Tradeoff:** adjustment gain at a produced lot's derived unit cost means a gain line moves when the run's derived cost moves (e.g. a rate correction). Accepted: point-in-time consistency with every other read (ADR-015 Decision 7) beats a stamped gain value.
- **Tradeoff:** the zero-cost flag adds one field of friction to manual GR. Accepted: it is the only way to distinguish free from forgot.
- **Sequencing:** Decision 2 (the gain/loss aggregate) first — it makes the existing holes visible; Decision 3's guards prevent new ones; Decision 1's endpoint ships when the FE transfer screen needs it (the invariant test ships immediately).

## Open Questions

1. Should the receipt-cost correction be audit-logged beyond `updated_by`/`updated_date` (a correction note field)? v1 relies on AuditMixin.
2. Does the FE stock-count screen want the gain/loss valuation shown at entry time (a preview read) or only in the report? v1: report only.

## Related

- [[ADR-015 — Cost Is Derived From the Ledger; Only Purchase Cost Is Stored, Cache When Proven]] — the cost model this extends; Decision 9 (scrap loss) is the pattern Decision 2 mirrors
- [[ADR-001 — Production Run Is the Production Ledger]] — derive-from-ledger; adjustment gain/loss are more derived lines over the same ledger
- [[ADR-006 — Produced Output Parks at the Stage Floor; Transfer Is Manual]] — the manual transfers Decision 1 makes cost-neutral by rule
- [[Model — Cost]] — derivations; gains this ADR's `adjustment_gain`/`adjustment_loss` lines
- [[Cost Build Plan (ADR-015 016)]] — the build plan this ADR's phases append to
