# ADR-003 — MRP Uses Low-Level-Code Aggregation; Planner Is a Flat Per-Item Worksheet

#decision #module/production #status/active

## Status

Accepted

## Context

The MRP planner ([[Production — Overview]]) exploded each FG's BoM as an independent **tree** and keyed the produce override by `item_id`. When the same component (e.g. WIP X) appears under two FGs, two defects follow:

1. **FE:** editing X under Product A also sets X under Product B (both read `overrides[X]`).
2. **BE (silent, worse):** `_explode_req` applies `overrides[X]` at *every* node where X occurs and `_summarize` *sums* `to_produce` across branches — so overriding a shared item double-counts the item **and its whole subtree**, creating an aggregate run for the wrong quantity.

This is the limitation the original `mrp_service` docstring flagged: per-node explosion with no cross-branch aggregation.

## Decision

**MRP computes requirements by low-level-code (LLC) aggregation; the planner shows one editable row per producible item.**

- Build the BoM **DAG** from demand; process items in dependency order (FG → WIP → raw). Each item is computed **once**: `gross` is summed from all parents, netted once, `to_produce = override ?? suggested`, and its children are exploded once. No item appears twice; an override is a per-item total.
- The **same LLC algorithm runs in BE and FE** (FE for live editing, BE for run creation) so preview == create. The `generate-runs` payload is unchanged (`overrides` keyed by `item_id`, `extra_overrides` by `extra_item_id`); only its interpretation becomes LLC.
- The planner becomes a **flat per-item list grouped by stage** (PRODUCTION → PREPARING → LAB → raw), replacing the nested tree (an item with two parents can't nest in one place).
- **Extras** fold into the same DAG as separate FG nodes keyed by `extra_item_id` (so a product that is both an order FG and an extra stays distinct, and multiple extras of one product stay distinct). Extra FG nodes **ignore on-hand** and net only their own DRAFT runs; their BoM components aggregate into the shared component nodes alongside order demand.

### Contract — `GET /api/mrp/plan-formula/<production_id>` → `data`

```
nodes: [{
  key:              "item:<id>" | "extra:<extra_item_id>"
  kind:             "order_fg" | "extra_fg" | "intermediate" | "raw"
  item_id:          int
  item_code, item_name, base_unit_code, production_stage, tracking_mode
  has_bom:          bool
  output_qty:       float            # BoM batch size (1 if no BoM)
  on_hand:          float
  committed:        float            # order pool for order_fg/intermediate; this extra's runs for extra_fg
  inflight:         float            # ADR-022: the open-DRAFT-run half of `committed` (cascade basis)
  planned_total:    float            # ADR-022: to_produce + inflight — what children explode from
  nets_on_hand:     bool             # false for extra_fg, true otherwise
  demand:           float            # external demand (order qty / extra qty), else 0
  extra_item_id:    int | null
  order_sources:    [{production_order_id:int, qty:float}]   # order_fg only, for per-order run split
}]
edges: [{ parent_key, component_key:"item:<id>", qty_per:float(base unit), scrap_pct:float,
          qty_per_input:float, input_unit_code:str }]
warnings: [str]
```

### LLC algorithm (BE and FE identical)

```
topologically order node keys (parents before components; FG/extra roots first)
gross[node] = node.demand
for node in topo order:
    avail   = node.nets_on_hand ? min(on_hand, gross) : 0
    suggest = max(0, gross[node] - avail - committed)
    tp      = override(node) ?? suggest          # override: overrides[item_id] or extra_overrides[extra_item_id]
    tp      = min(tp, gross[node]) if node is order_fg   # order demand is the ceiling; surplus via Extra
    node.to_produce = tp
    node.planned_total = tp + node.inflight              # ADR-022 — see note below
    if has_bom and node.planned_total>0:
        batches = node.planned_total / output_qty
        for edge(node → comp): gross["item:comp"] += qty_per * batches * (1+scrap_pct)
```

> **Amended by [[ADR-022 — Component Demand Explodes From Planned Production, Not From the Netted Remainder]].**
> This block originally exploded from `tp` alone. Because `committed` includes open DRAFT runs'
> unproduced remainder, a parent fully covered by an existing run produced `tp = 0` and therefore
> emitted **no component demand at all** — the components of a run that had not yet started read as
> "ต้องการ 0". The basis is now `planned_total = to_produce + inflight`, where `inflight` is the
> open-run remainder alone (the fulfilment half of `committed` still does not cascade). Nothing else
> in this ADR changes.

### Run creation (`generate_runs`, same LLC)

- `order_fg`, tp>0 → per-order PRODUCTION runs split by `order_sources`.
- `intermediate` (has_bom, LAB/PREP), tp>0 → one aggregate run per item.
- `extra_fg`, tp>0 → one PRODUCTION run per `extra_item_id`.
- `raw` (no BoM) → procurement shortage, not a run.

## Consequences

- **Good:** editing a shared item is unambiguous (one row); the override double-count is gone.
- **Good:** preview == create (one algorithm, both sides).
- **Good:** shared WIP/raw aggregate across orders *and* extras — correct net requirements.
- **Tradeoff:** the nested BoM tree view is replaced by a flat per-item worksheet.
- **Tradeoff:** the explode is reimplemented in both BE and FE; they must stay in lock-step on the contract.

## Related

- [[Production — Overview]]
- [[Model — Production Ledger]]
- [[ADR-001 — Production Run Is the Production Ledger]]
