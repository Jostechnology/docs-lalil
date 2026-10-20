# The Seam Law — how this codebase handles variation

Status: **the load-bearing convention.** Read this before adding any feature that behaves
differently "depending on what kind of X it is." Written 2026-08-13 as the handoff spine;
the worked examples are shipped code you can read.

> **The law.** When behaviour varies by a *kind*, name the kind as a classifier and put the
> per-kind behaviour in **one registry keyed by that classifier**. Never branch on the kind
> inline (`if kind == A … elif kind == B …`) in more than one place. Adding a new kind must be
> **adding a declaration**, not editing N call sites.

This is the one thing to internalise about this project. Everything below explains why, shows it
in three places already built, and gives the recipe.

## Why — the debt this exists to kill

The original design was "too straight": each flow was written concretely, and where behaviour
differed by kind, the difference was spelled out inline at every site that cared. That produces
three failure modes, all of which have actually bitten this codebase:

1. **Silent divergence.** The same "which kind is this?" branch, copied to six readers, drifts —
   one gets a new case, another doesn't. A LAB order used to close its demand on the ledger but
   never advance its own document, because `on_run_done`'s `if order … elif extra …` simply *fell
   off the end* for LAB (see ADR-023).
2. **Silent inversion.** Behaviour inferred from a shared attribute breaks when that attribute is
   repurposed. `MRP_LOCATION_TYPES` inferred "plannable" from `location_type`; widening the tuple
   for one reason silently flipped an unrelated invariant and offered reserved stock to planning
   (see ADR-025 / ADR-028).
3. **Extension by archaeology.** Adding a kind means finding every inline branch. Miss one and you
   get wrong data, not an error. The cost of a new kind grows with the codebase.

The fix is not "be more careful." It is to make the variation point a **single seam** the compiler
and one fail-closed dispatch protect for you.

## The three worked examples (all shipped, all the same shape)

| Domain | The kinds | Before: scattered conditional | After: the seam |
|---|---|---|---|
| **Produce** (ADR-027) | worker post, operator/LOT, manual | 3 produce "doors", each with its own completion + idempotency + stock-in | one `post_production(...)` every path calls |
| **Demand source** (ADR-023) | order, extra, WIP, lab | `if po_id … elif ex_id …` in 6 readers; one nullable FK per kind | `(source_type, source_id)` + `demand_source_registry` |
| **Location** (ADR-028) | warehouse, floor, employee, dock, reservation | `get_by_code("TRANSPORT")`, `type IN (WAREHOUSE, PRODUCTION)`, `is_*` flags | `location_role` + a role→capability table |

Read `app/services/demand_source_registry.py` as the reference implementation — it is the cleanest
instance and the pattern the other two follow.

## The recipe — how to build a seam

When you find yourself about to write the same `if kind == …` in a second place, stop and do this:

1. **Name the classifier on the row.** A short string/enum column that says what kind this is —
   `source_type`, `location_role`. If the kind currently *is* a magic code string or an
   overloaded type enum, that is the smell; promote it to an explicit classifier.
2. **One registry module** keyed by the classifier. It declares, per kind, either:
   - **behaviour** (functions) — `on_source_done`, `is_openable` — when the kinds *do* different
     things; or
   - **capabilities** (data flags) — `is_fulfilment_source`, `counts_for_planning` — when they
     just *are* different. (A pure-data registry is honestly a lookup table; keep the same
     one-accessor shape anyway, so the codebase teaches one pattern.)
3. **One accessor, fail-closed.** Every reader asks the registry through one function. An
   **unregistered kind raises** — never returns a silent default. Today's failure mode is silence;
   the replacement's must be a loud refusal. This is the single most important property.
4. **Dispatch, don't branch.** Replace each inline `if kind …` with a call to the accessor. After
   this, a reader contains no knowledge of the kinds — it asks.
5. **Migrate safely (this project deploys mid-session).** Add the classifier + dual-write it
   alongside the old representation; repoint readers one at a time, each with a test proving an
   unknown kind raises; drop the old columns **only after** the reader commits are deployed. A
   running old instance must never see a dropped column. Schema change = a **new** Alembic
   revision, always — never amend an applied one.

## When NOT to apply it

The seam earns its keep at a **real variation point with multiple readers**. Do not build a
registry for:

- a genuine one-off that only one site will ever branch on;
- a kind set that is truly closed and will never grow (though "never grows" is rarer than it
  looks — the demand sources were "obviously just order and extra" once);
- per-*instance* variation that is not per-*kind* — that is a row property or an override on top of
  the kind's default (see ADR-028 §5's `capability_override`), not a new registry.

Over-applying this is its own debt. The test is: *"will a second reader need this branch, and will
the kind set grow?"* If yes to both, build the seam now.

## The default → override refinement

Sometimes behaviour is *mostly* a function of the kind but a specific row genuinely deviates (a
cold-room warehouse that must not be planned). Do not reach for a per-row boolean — that reopens
the flag-soup this law exists to kill. Instead: **the kind declares the default; a row may override
one capability.** `effective(row, key) = row.override.get(key) if set else kind_default(row.kind,
key)`. The common case stays a clean archetype; deviation is rare and explicit. See ADR-028 §2/§5.

## Where to read more

- **ADRs** live in the Obsidian vault (`03-Design-Decisions/`), which is the design source of
  truth (see the repo `CLAUDE.md`). ADR-023, ADR-027, ADR-028 are this law's charters.
- **Layering** (Controller → Service → Repository) is documented in `CLAUDE.md` and is orthogonal
  to this: the seam lives in the service layer; controllers and repositories stay thin.
- **`demand_source_registry.py`** is the canonical implementation to copy.
