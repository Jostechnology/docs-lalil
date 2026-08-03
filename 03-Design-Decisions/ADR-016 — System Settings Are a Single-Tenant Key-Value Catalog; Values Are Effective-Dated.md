# ADR-016 — System Settings Are a Single-Tenant Key-Value Catalog; Values Are Effective-Dated

#decision #module/platform #module/cost #status/proposed

## Status

Proposed (2026-07-02). Introduced because [[ADR-015 — Cost Is Derived From the Ledger; Only Purchase Cost Is Stored, Cache When Proven]] needs an editable, point-in-time home for cost rates and config, and lalil has none. Broader than cost — the first system-wide configuration primitive.

## Context

lalil has **no settings system**. The only configuration-shaped table is `GenNumberConfig` (document-number formats). Every other tunable is a hardcoded constant or a magic number in code. [[ADR-015 — Cost Is Derived From the Ledger; Only Purchase Cost Is Stored, Cache When Proven]] forces the issue: it needs `GLOBAL_LABOR_RATE`, `OVERHEAD_BASIS`, per-pool-stage labor rates/standards, and similar knobs to be **admin-editable** and — because cost is computed on read — **effective-dated**, so editing a rate does not silently re-cost history (ADR-015 Decision 7). Non-cost modules have the same latent need (`MINIMUM_ORDER_PROD` and the like).

The sibling TMS (tms-2) solved this with `SystemSetting` (a catalog of `key` / `default_value` / `value_type` / `description`) + `TenantSetting` (per-`group_id` value, seeded from the catalog default) — see tms-2 ADR-060. Two properties of that design do **not** fit lalil:

1. **Multi-tenant split.** tms-2 is group-scoped (`GroupScopedMixin`); lalil is single-tenant. A `TenantSetting` layer would be dead structure here.
2. **No value history.** tms-2 stores only the current value; a rate change overwrites. That is exactly what ADR-015 cannot tolerate for cost keys — it would re-cost closed periods.

## Decision

**System settings are a single-tenant key/value catalog whose values are effective-dated. A setting is a typed `key`; its value lives in a value-history table, and every read resolves the value as-of a date (default: now). There is no per-tenant layer.**

### 1. Catalog: `SystemSetting`

`{ key (unique), value_type (INT | STR | BOOL | ENUM), description, enum_options? }`. The catalog defines *what* settings exist and their type — not the value. Modelled on tms-2's `SystemSetting` minus `default_value` (the seed becomes the first value-history row) and minus any tenant coupling.

### 2. Value is effective-dated: `SystemSettingValue`

`{ system_setting_id, value (string, cast per value_type), valid_from (datetime) }`. Changing a setting **appends** a row; it never overwrites. This is one uniform mechanism for all settings — a config key that never changes simply has one row. No split between "historied" and "plain" settings; effective-dating is free because it is the only storage.

### 3. Resolution: `settings_service.get(key, as_of=None)`

Returns the typed value whose `valid_from` is the latest `≤ as_of` (default `as_of = now`, i.e. the current value). Cost reads pass `as_of = production_date` (ADR-015 Decision 7); everything else takes the default. The service casts to the declared `value_type` and **validates/bounds per key** (as tms-2 bounds its WAC window to 1–24) — invalid edits are rejected at the service, not stored.

### 4. Admin CRUD + seeding

A controller/service exposes list + edit (append-a-value) for admins, following the standard Controller → Service → Repository layering. Known keys are **seeded** via migration (their first value-history row) so code never reads a missing key; a read for an unseeded key raises rather than returning a silent default.

### 5. Structure is not configurable

Settings hold **config** (numbers, flags, enum choices), never **structure**. Valuation method (ADR-015 Decision 1), which entities exist, or how the ledger is shaped are architecture, not settings — they change by migration + ADR, not by an admin edit. This line is the guard against the catalog becoming a dumping ground.

## Consequences

- **Good:** one editable, typed home for every tunable; cost rates and config stop being hardcoded constants.
- **Good:** point-in-time correctness for free — cost-on-read resolves rates as-of the production date, so editing a rate never re-costs closed periods (satisfies ADR-015 Decision 7).
- **Good:** single mechanism — one catalog + one value-history table; no historied-vs-plain special-casing, no dead multi-tenant layer.
- **Good:** simpler than tms-2 (no `TenantSetting`, no `group_id` filtering) because lalil is single-tenant.
- **Tradeoff:** settings are read on hot paths (every cost derivation resolves several rates). Resolution must be **batched/cached per request** — mirror the batched-read discipline of [[ADR-013 — One Production Projection; Qty and Status Read Through a Single Batched Service]] rather than issuing a query per key per lot.
- **Tradeoff:** effective-dated reads need an index on `(system_setting_id, valid_from)` and a "latest ≤ as_of" query; slightly more than a flat key/value get.
- **Tradeoff:** a mis-seeded or mis-typed key fails loudly at read (by design) — provisioning must seed all known keys before the consuming code ships.

## Related

- [[ADR-015 — Cost Is Derived From the Ledger; Only Purchase Cost Is Stored, Cache When Proven]] — the first consumer; needs effective-dated rates (Decision 7) and the cost-key set (Decision 8)
- [[ADR-013 — One Production Projection; Qty and Status Read Through a Single Batched Service]] — the batched-read pattern setting resolution should follow on hot paths
- tms-2 ADR-060 — the `SystemSetting` / `TenantSetting` catalog this adapts (single-tenant, plus value history)
