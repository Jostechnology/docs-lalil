# ADR-031 — Location Access Goes Through One Resolver Keyed by Intent; Locations Are Explicitly Provisioned, Never Silently Created

#decision #module/location #status/built

## Status

**BUILT — all three steps green (2026-08-19/20), uncommitted on `dev`; migration `adr031pv01` PENDING
RDS apply.** The intent catalog, verdict shape, and provisioning/migration plan below resolve every
Open Question the 2026-08-14 context-capture left.

**⚠ Deploy gate: `adr031pv01` MUST be applied on every environment before the Step-3 code serves.**
Step 3 makes an unprovisioned singleton error loudly, so the provisioning rows must exist first.
(Live deployments already hold WH-MAIN/COMMITTED/TRANSPORT from years of lazy create, so the practical
risk is low — but apply the migration first regardless; auto-migrate is off, so it is a manual step.)

**Step 1 shipped — pure indirection, zero behaviour change (775 green, uncommitted on `dev`):**
`app/services/location_resolver.py` is the one door — the 7 non-dock intents registered
(`WAREHOUSE_MAIN`/`RESERVATION_BUCKET`/`STAGING_POOL`/`EMPLOYEE_HOLDING`/`STAGE_FLOOR`/`WORK_INPUT`/`PRODUCE_OUTPUT`),
each delegating to the existing `location_repository` primitive (still silent-creating). All 47
service+controller call sites across 17 files repointed off `ensure_*`/`working_location_for_stage`/
`produce_location_for_run` onto `location_resolver.resolve(intent, **ctx)`; orphaned
`location_repository` imports removed. **Repository-layer (`inventory_lot_repository`) and the
`seed_locations` CLI deliberately stay on the primitives** — a repo calling the resolver service would
invert the Controller→Service→Repository layering, and the CLI is the provisioning surface Step 2
promotes. `tests/test_location_resolver.py` pins the seam. Dock intents (`DELIVERY_DOCK`/
`ROUTE_DOCK_CHOICE`) not registered yet — resolved by `transport_service.dock_for_order`, fold in when
that seam moves.

**Step 2 shipped — provisioning surface + backfill migration (780 green, uncommitted on `dev`):**
`app/services/location_provisioning.py` owns `provision_singletons()` — the explicit, idempotent
onboarding act (WH-MAIN first, hard-required) that constructs WH-MAIN/COMMITTED/TRANSPORT through the
ORM so the before_insert listener derives their roles; it holds the row specs directly (not via
`ensure_*`) so it is the sole constructor Step 3 leans on once the lazy create is gone. `seed_locations`
CLI now calls it (it previously skipped COMMITTED/TRANSPORT). Migration **`adr031pv01`** (revises head
`adr032uq01`) is the same act for live deployments: an idempotent `INSERT … WHERE NOT EXISTS` per
singleton, stamping `location_role` explicitly (raw SQL bypasses the listener — COMMITTED→RESERVATION,
TRANSPORT→STAGING) and `counts_for_planning` (WH-MAIN 1, others 0), matching the getters/`adr028rl01`+
`adr030of03` backfills. Downgrade is a deliberate no-op (load-bearing rows may predate it). `tests/
test_location_provisioning.py` pins idempotency + role/plannability parity. **`adr031pv01` is PENDING
RDS apply** (deploy from current state; auto-migrate is off).

**Step 3 shipped — the behaviour flip (782 green, uncommitted on `dev`):** the three singleton
`ensure_*` creators in `location_repository` are **deleted** and replaced by get-only accessors
(`get_main_warehouse`/`get_committed_location`/`get_transport_location`, returning None on absence)
plus `require_main_warehouse` (get-or-raise) for the fallback-terminus paths
(`produce_location_for_run`/`working_location_for_stage`) and the one repo caller
(`inventory_lot_repository`). The resolver's singleton bodies now return `NONE(<message>)` — the three
Thai "…ยังไม่ได้ตั้งค่า" messages — on absence, and `resolve()` raises it. Keyed shadows
(EMPLOYEE_HOLDING/STAGE_FLOOR) keep auto-deriving (`ensure_employee_location`/`ensure_pool_location`
untouched). The ~30 test files that used the singleton `ensure_*` as a create-helper were renamed to
the getters, and the conftest `app` fixture now calls `provision_singletons()` after `create_all` — so
a test schema models a provisioned deployment; `tests/test_location_resolver.py` adds the
unprovisioned→`NONE`/raise cases. **The only creators of a standalone singleton are now
`provision_singletons` and migration `adr031pv01`.**

**Non-blocking and already unblocked:** the dock-seam closure (ADR-029 a+b / ADR-028 4-6) is
**BUILT + CLOSED** on `dev` (`74a4765`), using the existing `ensure_*` + role registry — this refactor
consolidates those *afterwards*, exactly as planned. It was never folded into the dock build.

**Prior-state finding that reshaped the dig:** `ensure_main_warehouse` has **22 non-test callers**,
and roughly half use it not as "the warehouse" but as a *terminal fallback* — `working_location_for_stage`'s
employee-mode-with-no-employee branch, `produce_location_for_run`'s stage-less branch, `picking_request_service`'s
default source. WH-MAIN is therefore **overloaded**: it is both the `WAREHOUSE_MAIN` structural intent
*and* the universal fallback every policy chain terminates at. That makes WH-MAIN the **linchpin** of
"retire silent create" — the one location whose absence breaks the most callers — and forces the
provisioning order below (WH-MAIN provisioned first, hard-required, loudest `NONE(error)`).

Completes the unfinished piece of
[[ADR-028 — Location Behaviour Is a Role Classifier Backed by a Capability Registry; Code Is Identity, Not Behaviour]]
— ADR-028 §Context named four overlapping location mechanisms and folded *behaviour* onto the role;
it left *access/resolution* (`get_by_code("TRANSPORT")`, the `ensure_*` singletons) scattered. This is
that cleanup. Analogy: the number-series engine of
[[ADR-019 — Lot and Serial Names Come From the One Number-Series Engine; Supplier Batches Are Kept, Not Renamed]]
(DocGenNumber) — one resolver, per-purpose policy, fail-closed — applied to locations.

## Context

Locations are fetched today by four+ mechanisms, each reinventing the 0/1/many decision:
- **Silent singleton create:** `ensure_main_warehouse` (WH-MAIN), `ensure_committed_location`
  (COMMITTED), `ensure_transport_location` (STAGING) — each is a lazy `get-or-create` that **invents
  the location on first use**.
- **Keyed create:** `ensure_employee_location(id)` → `EMP-<id>`, `ensure_pool_location(stage)` →
  `FLOOR-<code>` — 1:1 shadows of an employee/stage.
- **Role-set query:** `location_role_registry.fulfilment_source_location_ids()`.
- **Context lookup:** the new (dock-seam) `transport_service.dock_for_order` → a sheet's chosen dock.

Two problems: (1) every caller re-decides what "none / one / many" means for its location, and (2)
the singletons are **silently conjured** — a fresh or misconfigured system invents `WH-MAIN` rather
than saying "you have not set up a warehouse." The multi-dock work makes the 0/1/many decision
first-class for one role (DISPATCH_DOCK); this ADR generalises that decision into one seam.

## Decision

**All location access goes through one `location_resolver`. A caller names an *intent*, not a raw
code; the resolver looks up that intent's policy in one fail-closed registry (same shape as
`demand_source_registry` / `location_role_registry`) and returns a *verdict*. Locations are
explicitly provisioned — the resolver never silently creates a standalone location.**

### 1. Intent-keyed, not role-keyed
The 0/many behaviour depends on *why* you are asking, not just the role. The proof case is the
dispatch dock: an order on no sheet means **fall back to staging** when the caller is issuing the
delivery OUT, but means **error / offer-to-create** when the caller is an explicit route action.
Same role (`DISPATCH_DOCK`), two zero-cases — so keying on role cannot express it. The registry is
keyed by **named intent** (DocGen-purpose style), each declaring `{role, kind, zero_policy,
many_policy}`.

### 2. Three resolution kinds
- **Singleton** — `WAREHOUSE_MAIN` (WH-MAIN), `RESERVATION_BUCKET` (COMMITTED), `STAGING_POOL`
  (TRANSPORT). Exactly one expected; >1 is a misconfiguration, not a choice.
- **Keyed** — `EMPLOYEE_HOLDING`(by `employee_id`), `STAGE_FLOOR`(by `stage`). 1:1 shadow of a
  parent entity.
- **User-set** — `DISPATCH_DOCK`. 0..N, chosen by context (bound at transport-sheet build).

Plus a fourth, derived layer: **Policy intents** — the two composite resolvers
(`working_location_for_stage`, `produce_location_for_run`) that today re-decide the 0/1/many
dispatch inline. They become named intents whose body dispatches to the leaf intents above and whose
`zero_policy` is `FALLBACK(WAREHOUSE_MAIN)`. They are where the WH-MAIN-as-fallback overload lives,
so they are the callers most affected by retiring silent create.

### 3. The intent catalog

The registry's rows. `kind` picks the resolution machinery; `zero`/`many` are the declared policies
the resolver runs when it finds 0 or >1 matches.

| Intent | Role | Kind | Zero-case policy | Many-case policy |
|---|---|---|---|---|
| `WAREHOUSE_MAIN` | WAREHOUSE | Singleton | **ERROR** "คลังกลางยังไม่ได้ตั้งค่า" (linchpin — see Status) | ERROR (dup singleton) |
| `RESERVATION_BUCKET` | RESERVATION | Singleton | **ERROR** "ตำแหน่งจองยังไม่ได้ตั้งค่า" | ERROR |
| `STAGING_POOL` | STAGING | Singleton | **ERROR** "พื้นที่รอจัดส่งยังไม่ได้ตั้งค่า" | ERROR *(singleton today; user-set-ready — see OQ multiple-staging)* |
| `EMPLOYEE_HOLDING(employee_id)` | EMPLOYEE | Keyed | **AUTO_DERIVE** (mint EMP-`<id>`; parent employee is the explicit act) | n/a (unique by employee_id) |
| `STAGE_FLOOR(stage)` | FLOOR | Keyed | **AUTO_DERIVE** (mint FLOOR-`<code>`, backfill `stage.location_id`) | n/a (unique by stage) |
| `WORK_INPUT(stage, employee)` | — (policy) | Policy | dispatch on `stage.location_mode` → `STAGE_FLOOR` / `EMPLOYEE_HOLDING` / **FALLBACK(WAREHOUSE_MAIN)** | — |
| `PRODUCE_OUTPUT(run)` | — (policy) | Policy | parked-off-WH → working → floor, else **FALLBACK(WAREHOUSE_MAIN)** (ADR-006: never born at WH unless stage-less) | — |
| `DELIVERY_DOCK(order)` | DISPATCH_DOCK | User-set | **FALLBACK(STAGING_POOL)** — deliver OUT from where goods sit (the no-dock invariant, ADR-029) | AUTO_PICK: the sheet's bound dock (already 0-or-1 per order via `dock_for_order`) |
| `ROUTE_DOCK_CHOICE()` | DISPATCH_DOCK | User-set | **ERROR / offer-create** (no dock configured) | **REQUIRE_CHOICE** (picker at sheet-build) |

`DELIVERY_DOCK` and `ROUTE_DOCK_CHOICE` are the two intents on the one `DISPATCH_DOCK` role that §1
promised — same role, opposite zero-cases. `dock_for_order` folds in as the resolution body of
`DELIVERY_DOCK`.

### 4. The verdict type — and what the resolver settles internally

```
Verdict = ONE(location)
        | NONE(policy)              # policy explains why & what to do
        | MANY(options, policy)
Policy  = FALLBACK(intent) | ERROR(message) | REQUIRE_CHOICE | AUTO_PICK(rule)
```

**The key refinement: the resolver executes every *deterministic* policy itself and only surfaces a
verdict that genuinely needs a human.** `FALLBACK`, `AUTO_DERIVE`, and `AUTO_PICK` need no UX, so the
resolver chases them and returns `ONE(loc)`. Only two situations escape:
- `NONE(ERROR)` — a required standalone location is unprovisioned. Raises an `AppException` at the
  service boundary (loud "not set up"), exactly where an invented row is silently returned today.
- `MANY(REQUIRE_CHOICE)` — arises only for `ROUTE_DOCK_CHOICE`, and only at **sheet-build**, which is
  already an upstream UX moment. No mid-transaction BE service ever meets it.

So the ~38 backend callers keep today's ergonomics — `resolve(intent, **ctx)` returns a `Location`
or raises — with **one** behaviour change: absence is now a raise, not a conjured row. The verdict
object is the type, but each intent's declared policy statically bounds which verdicts it can yield,
so no caller learns a 3-way match it doesn't need. UX stays upstream — the dock is chosen at
sheet-build and merely read at transition, precisely as ADR-029/030 already arranged.

### 5. Explicit provisioning — no silent create for standalone locations
The `ensure_*` silent-create is **retired for the three singletons**. An unprovisioned standalone
location yields `NONE(ERROR)`, never an invented row — surfacing "not set up" beats silently shipping
from a phantom WH-MAIN. **Keyed shadows (EMP/FLOOR) keep auto-deriving** (`AUTO_DERIVE` above):
creating the parent employee/stage *is* the explicit provisioning act, so their 1:1 location may be
minted on demand. Only the standalone singletons require an explicit provisioning act.

Provisioning becomes a real surface, not the dev-only `seed_locations` CLI it is today:
- **Onboarding/bootstrap** — an idempotent setup step provisions `WH-MAIN`, `COMMITTED`, `TRANSPORT`
  explicitly (promote `app/cli/seed_locations.py` from a dev seed to the real onboarding path; **WH-MAIN
  first and hard-required**, since it is every fallback chain's terminus).
- **Presence *is* provisioned** — no new `provisioned` flag. The resolver reads row presence; the
  onboarding step guarantees presence for new deployments; the backfill migration (below) guarantees
  it for existing ones. A flag would just be a second source of truth for "does the row exist."

## Consequences

- **Behaviour change: fresh/misconfigured systems now error instead of self-healing.** This is the
  point, but it needs the onboarding surface to exist first *and* a backfill so live deployments keep
  their singletons. **Sequencing is the entire risk** — the build order is fixed:
  **(1)** land `location_resolver` + the intent registry, all `ensure_*` still callable, readers
  repointed onto `resolve()` (which still silent-creates internally — pure indirection, zero
  behaviour change, fully green); **(2)** land the provisioning surface + a backfill migration that
  guarantees WH-MAIN/COMMITTED/TRANSPORT exist on every live deployment (they already do on RDS — the
  migration is a safety net + the explicit-provisioning marker of record); **(3)** only then flip the
  singleton zero-policies from silent-create to `NONE(ERROR)` and delete the `ensure_*` create paths.
  Never collapse (1)+(3) — that ships the loud-error before provisioning can satisfy it.
- **Kills the `get_by_code`/`ensure_*` scatter** — one place owns the 0/1/many policy per intent;
  adding an intent is one registry row, never a new call site (the Seam Law).
- `dock_for_order` (dock seam) folds into `DELIVERY_DOCK` as its resolution body.
- **FE gains verdict-handling only at the one UX seam:** `ROUTE_DOCK_CHOICE` → `NONE`→onboarding
  prompt, `MANY`→picker at sheet-build. No other surface changes.
- **WH-MAIN's overload is now explicit, not implicit** — the `FALLBACK(WAREHOUSE_MAIN)` edges in the
  catalog name every place that leaned on the phantom warehouse, so retiring silent create is a
  reviewable set, not a scavenger hunt.

## Resolved Questions (from the dig)

- **Intent catalog** — resolved: the 9-row table in §3.
- **Verdict type** — resolved: `ONE / NONE(policy) / MANY(options, policy)` (§4), with the refinement
  that the resolver settles `FALLBACK`/`AUTO_DERIVE`/`AUTO_PICK` internally, so only `NONE(ERROR)` and
  the single `ROUTE_DOCK_CHOICE` `MANY` ever reach a caller.
- **Provisioning/onboarding + migration** — resolved: promote `seed_locations` to an idempotent
  onboarding step (WH-MAIN first, hard-required); a backfill migration guarantees the three singletons
  on live deployments; **presence is provisioned** (no new flag). Build order fixed in §Consequences —
  indirection → provisioning+backfill → flip zero-policy to error. This is the risk-bearing part.
- **Keyed shadows (EMP/FLOOR)** — resolved: **auto-derive**. Creating the parent employee/stage is the
  explicit act; only standalone singletons need explicit provisioning.
- **Multiple STAGING?** — deferred, not blocking. Singleton today; if per-line/per-warehouse staging
  ever arrives, `STAGING_POOL` promotes to the same **user-set** kind as the dock intents (0..N, chosen
  by context) and `on_order_packed` gains a choice — an ADR-029 follow-up, tracked, not built here.
  `STAGING_POOL` is written singleton-but-user-set-ready so that promotion is a kind change, not a
  reshape.

## Related

`00-Systems/Fulfilment Reshape — Ownership + Transport Plan` ·
[[ADR-028 — Location Behaviour Is a Role Classifier Backed by a Capability Registry; Code Is Identity, Not Behaviour]] ·
[[ADR-019 — Lot and Serial Names Come From the One Number-Series Engine; Supplier Batches Are Kept, Not Renamed]] ·
[[ADR-029 — Fulfilment Is a Staging→Dock→Ship Seam; the Transport Sheet Carries the Dispatch Dock]] · `01-Architecture/The Seam Law`
