# ADR-035 — A Spawn Recipe Is an N-Phase Chain of Independent WIP Items; a Setup Wizard Generates the Items and BoMs, the Spine Runs Them

#decision #module/production #status/proposed

## Status

Proposed (2026-09-13). Not built. Setup-side only — the operation-side gap (running the phases, and consuming a serial WIP phase as another phase's input) is explicitly deferred to its own ADR; see **Out of scope**. A `/scrutinize` pass (2026-09-13) confirmed the MRP cascade genuinely explodes serial phases and corrected the item-creation path: phase items are minted through `resolve_spawn_item` (canonical spawn path + `production_stage_id = LAB`), **not** raw `item_service`, or they would not route to LAB.

## Context

Spawn (หัวเชื้อ) is cultivated in **phases**. A customer's spawn grows through a sequence of intermediate cultures: an early phase seeds the next, which seeds the next. Concretely they described three, but the count is **not fixed** — some spawns have more phases, some fewer. Two facts shape everything:

1. **Each phase is independently usable.** A run may **stop at any phase** — produce Phase-1 and stop, or go to Phase-2, or all the way. There is no obligation to complete a chain.
2. **The counts multiply.** One earlier-phase unit seeds several later-phase units (a real recipe ratio, `N in → M out`). Every phase is serial-tracked (bottle-level genealogy). All phases run at the one LAB stage ([[ADR-014 — Spawn Cultivation Is a LAB Run; Serial WIP Output Is Lot-Finalized]]).

### The spine already models this — natively

None of the above is a new capability. A phase chain is just a **multi-level BoM**, which the spine supports by design:

- `BomLine` is explicit: *"component_item may itself be a WIP with its own BoM (recursion)."* `ItemCategory.WIP` exists; `build_llc_plan`'s low-level-code cascade explodes recursive BoMs to any depth. **Verified it does not skip serial phases:** `build_llc_plan` (`mrp_service.py:232-248`) and `bom_service.direct_components` make a node / explode for *every* BoM line regardless of `tracking_mode`. The SERIAL exclusion that exists lives only in the pick/consume helpers (`production_pick_service.py`) — i.e. operation, not planning — so the cascade over serial phases is real.
- ADR-014: a spawn WIP is produced by a LAB-stage `ProductionRun` (OPERATOR lot-finalize → mints serials parked at the LAB floor). Each phase item is produced the same way. The item→stage routing is `Item.production_stage_id` — a spawn WIP carries `production_stage_id = LAB`, which is exactly what `resolve_spawn_item` stamps (and backfills) so the OPERATOR lot path accepts it.
- **"Stop at any phase" is free.** Because each phase is its own stock `Item`, producing it is a normal run and stopping is simply *not creating the next phase's run*. The chain is a **BoM dependency, not a workflow lock** — MRP only cascades demand *downstream* when someone actually asks for a later phase. Nothing gates 1→2→3.
- **"Variable N" is free.** N WIP items with N chained BoMs is not a special case; it is the ordinary shape.

So the recipe chain needs **no spine change**. What is missing is only the **friction of building it**: defining a spawn today means hand-creating N WIP items, N BoMs, and wiring each phase-(k) BoM to consume phase-(k−1) plus its ingredients — for a 3-phase spawn, nine forms and a chain that is easy to mis-link. That is the whole problem this ADR addresses.

## Decision

**A spawn recipe is an ordered chain of N independent SERIAL WIP items, each with a BoM of `[the previous phase (from phase 2 on) + that phase's ingredients]`. A setup wizard generates those items and BoMs through the existing item/BoM services; the run/MRP/withdrawal spine executes them unchanged. Phases are never workflow-gated — the chain is a BoM dependency, and any phase may be produced and sold/consumed on its own.**

### 1. The recipe is N standalone WIP items, chained by BoM only

For a recipe with phases `P₁ … Pₙ`:
- Each `Pₖ` is a SERIAL WIP `Item` **minted through the canonical spawn-item path** (`resolve_spawn_item`), so it is created as `WIP` + `SERIAL` at a canonical `item_code` **with `production_stage_id = LAB`** — the routing that makes it produceable as cultivation and recognisable to the rest of the spawn subsystem. It is thereby a genuine stock item — withdrawable ([[ADR-034 — Spawn Withdrawal Rides the Picking-Request Spine]]), consumable, sellable in its own right.
- `BoM(Pₖ)` = `[ Pₖ₋₁ × ratio ]` (for k ≥ 2) `+ [ ingredient lines ]`. `BoM(P₁)` is ingredients only (or may itself reference an existing spawn/material — not forced).
- The ratio on the `Pₖ₋₁` line is the multiplication (`N in → M out`) expressed the normal BoM way: `output_qty` on `BoM(Pₖ)` and `qty_per` on the previous-phase line. Because serials are whole bottles, the exploded demand `qty_per × batches × (1 + scrap)` (`bom_service.py:99-101`) can be fractional; the policy is **round up to whole bottles** for a serial phase, so a plan never asks for a fraction of a bottle.

There is **no "phase" column, no chain state machine, no gating flag** anywhere in the produce path. A later phase's run is optional; MRP explodes an earlier phase's demand only when a later phase (or a direct order for it) requires it.

### 2. The wizard generates standard artifacts — it is not a produce path

The interface is one screen: name the spawn and add an **ordered, variable-length list of phases**, each carrying its output-qty-per-batch, unit, and ingredient lines (the previous phase is offered as an auto-added component from phase 2 on). There is **no stage/floor to wire** — every phase routes to the LAB stage by carrying `production_stage_id = LAB`, and the floor derives from the stage (`location_resolver` STAGE_FLOOR); the screen does not ask for a location. **Save** mints the N phase items through **`resolve_spawn_item`** (the canonical spawn-item path — SERIAL + WIP + canonical code + LAB routing, per Decision 1), then creates the N chained BoMs through `bom_service`. Nothing downstream knows the wizard exists; it emits the same rows a careful user would create by hand. This keeps it Seam-Law-clean — a convenience layer, never a second produce mechanism.

Because `resolve_spawn_item` is **get-or-create** keyed by name/canonical code, the wizard must guarantee phase-name uniqueness (e.g. namespace each phase as `"<recipe> · P<k>"`); otherwise a name collision silently returns an existing item and chains the wrong one instead of minting a new phase.

### 3. Persistence: a thin recipe pointer; the BoMs remain the sole recipe data

A minimal `SpawnRecipe` header + ordered `SpawnRecipePhase` rows (recipe name, LAB stage, and phase-ordinal → `item_id`) is stored **as an index only** — enough to list spawn recipes and re-open one for editing. It stores **no ingredients, ratios, or quantities**; those live exclusively in the BoMs, which stay the single source of truth. If the pointer and the BoM graph ever disagree (a BoM edited directly outside the wizard), **the BoMs win** and the wizard re-derives/warns.

*Alternative considered — a purely transient wizard with no pointer, reconstructing the chain from the BoM graph.* Rejected for a **variable-length, named, editable** recipe: the generic BoM graph cannot reliably answer "which items are the ordered phases of spawn X," and the customer will manage and edit recipes. The pointer is the smallest stable identity that answers that without duplicating recipe data.

### 4. Editing

Appending a phase and editing a phase's ingredients/ratio are free (create/patch items and BoMs). **Removing or reordering a phase mid-chain** is guarded — a phase item may already hold stock or be referenced by another BoM/run — so v1 allows append + edit only; destructive edits raise and are handled explicitly later.

## What does NOT change

- **The spine.** Run, BoM, WIP, MRP/LLC cascade, cost, genealogy, and the ADR-034 withdrawal flow are untouched; each phase item flows through them like any WIP.
- **ADR-014.** Each phase is still a LAB-stage run minting serials at the LAB floor.
- **No gating.** There is no new state machine or chain lock; "stop anywhere" is the absence of a next run, not a feature.

## Out of scope (its own ADR)

Making the **operation** easy — running `P₁ → P₂ → …` as a cultivation batch — is deliberately excluded, and it carries a real spine-execution gap that must not be hidden inside a setup wizard:

- A run's automatic consume **skips SERIAL components** (`production_pick_service.py:100,124,200,226`). So a `Pₖ` run consuming `Pₖ₋₁` **bottles** cannot backflush them; it needs an explicit serial **scan-consume-into-run** step. `spawn_picking_service.consume_serials(ref_type, ref_id)` exists but is wired for `ORDER_LINE` / mywork consume, not "consume the previous phase's bottles into this phase's run."
- LAB runs open via LabOrder ([[ADR-018 — LAB Work Is Ordered Through a LabOrder; Gated Stages Cannot Be Opened Directly]]), not auto-MRP.

A future ADR covers a cultivation-pipeline view + wiring the serial-WIP-consume-into-a-run step. This ADR ships setup only; operation stays on the existing run/LabOrder surface until then.

## Consequences

**Gained.** Defining an N-phase spawn drops from nine-plus hand-built forms to one screen, with the chain wired correctly by construction. Because the output is ordinary items + BoMs, everything downstream (MRP cascade, withdrawal, cost, genealogy, "stop at any phase") works with zero bespoke logic. Variable N and independent phases cost nothing — they are the plain model.

**Cost.** One thin pointer entity (`SpawnRecipe` + phases) and a wizard. The pointer introduces a drift surface against the BoMs, bounded by "BoMs win, pointer is advisory."

**Tradeoff accepted.** A named/editable recipe needs *some* stored identity; the pointer is the minimum. The alternative (no entity) makes management and editing of a variable chain unreliable, which the customer needs.

**Boundary.** Setup is genuinely low-risk (pure orchestration of existing create services). Operation is not part of this ADR precisely because it is not low-risk — it changes run execution.

## Open Questions

1. **May Phase-1 consume an existing spawn/material rather than only raw ingredients?** The model allows it (P₁'s BoM is unconstrained); confirm whether the wizard should offer a prior spawn as P₁ input or restrict P₁ to raws.
2. **Remove / reorder semantics.** When a phase already has stock or downstream references, what is the safe edit — soft-deprecate the item, block, or fork a new recipe version? (v1 defers destructive edits.)
3. **Per-phase unit.** Each phase is its own item with its own stock unit; confirm whether phases can differ in unit (plate vs jar vs bag) and whether the ratio math needs unit conversion ([[ADR-033 — Unit Conversions Are Snapshotted on the Document, Not Read From the Live Catalog]]) or stays within one base unit per phase.
4. **Recipe versioning.** BoMs already carry a `version`; should `SpawnRecipe` track a version so a recipe change does not rewrite the history of batches grown under the old ratios?

## Related

[[ADR-014 — Spawn Cultivation Is a LAB Run; Serial WIP Output Is Lot-Finalized]] · [[ADR-034 — Spawn Withdrawal Rides the Picking-Request Spine]] · [[ADR-018 — LAB Work Is Ordered Through a LabOrder; Gated Stages Cannot Be Opened Directly]] · [[ADR-022 — Component Demand Explodes From Planned Production, Not From the Netted Remainder]] · [[The Seam Law — How This Codebase Handles Variation]] · [[Model — Production Ledger]]
