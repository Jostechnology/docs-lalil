# ADR-040 — Floor Access Is a User→Floor-Location Relation, Fail-Closed with a Rollout Backfill; the Console Shows Only Assigned Floors and Gates EDIT

#decision #module/production #status/proposed

## Status

**PROPOSED / BUILDING (2026-09-25).** Extends [[ADR-020 — Stage Work Is Gated by a Per-Stage Qualification List; Empty Means Open]] (the assignment-table precedent) and sits on the location-role seam of [[ADR-028 — A Location's Behaviour Is Its Role]] and [[ADR-031 — One Location Resolver, Intent-Keyed]]. One migration: `flooracc01` — creates `t_user_floor_access` and backfills current operators.

## Context

The floor console (`StageConsolePage`, `stage_console_service.build`) shows a stage's shared floor plus every open run parked there. Today it is **ungated**: the read endpoint carries only `@verify_required`, the stage picker lists *every* OPERATOR stage, and any operator can open any floor and act on its runs.

The customer wants an operator to see **only the floors they work**, and a per-console **VIEW/EDIT** split: VIEW opens the board; EDIT permits recording production and creating pick requests (ใบเบิก). The permission module already exists — `PRODUCTION_STAGE_CONSOLE` (view/edit/create/delete) is in `seeds/permissions.yml`, and the bootstrap `EMPLOYEE` role already carries `view` but not `edit` — so the operator default is already a read-only viewer. What is missing is (a) *which floors* a user sees, an axis the vault never modelled, and (b) the wiring that enforces it.

Floor visibility is a **new relation**, not a location capability: it says nothing about how a location behaves (ADR-028's `capability_override` is per-role behaviour), only about who may look at it. It is the ADR-020 shape — an association table with fail-closed empty semantics — applied to floors instead of stages.

Two documented patterns are in tension with the request and are resolved deliberately below: ADR-038/039 mandate that a control the user may not use is **hidden**, but this console is a shared floor terminal where a greyed control with a reason teaches the operator *why* they cannot act; and the produce/pick endpoints are **shared** with the Production detail page, so a console-specific EDIT gate cannot live on them without wrongly affecting the other caller.

## Decision

**Floor access is a `UserFloorAccess` relation keyed on FLOOR-role locations, fail-closed (empty = no floors) with an admin bypass and a one-time rollout backfill. The console read enforces floor scope server-side; VIEW/EDIT are gated on the FE against the existing `PRODUCTION_STAGE_CONSOLE` permission, and EDIT-less viewers see disabled controls with a reason.**

### 1. The relation — `t_user_floor_access`, keyed on FLOOR locations

A new table `(user_id, location_id)` UNIQUE, `ondelete=CASCADE` both sides. `location_id` is restricted to **FLOOR-role** locations (validated fail-closed via `location_role_registry.resolve_role(loc) == FLOOR`), because ADR-028 makes a floor a `FLOOR`-role `Location` and the console maps a stage → its floor via `ProductionStage.location_id`. Keying on the location (not the stage) honours the location-role seam and generalises past the current 1:1 stage↔floor. Modelled beside `StageQualification`; a two-variant repository per the repo convention.

### 2. Fail-closed, with admin bypass and a rollout backfill

For a non-admin, **empty assignment = no floors** (the ADR-020 empty-QUALIFIED=nobody precedent). Full-access roles (`FULL_ACCESS_ROLE_KEYS` / `is_admin`) bypass and see every floor. Because the console is live and every operator currently sees every floor, a fail-closed flip would lock them all out — so the migration **backfills**: every existing operator is assigned to the floor of every OPERATOR stage, preserving today's access. Post-rollout, admins narrow assignments.

### 3. Server enforces floor SCOPE; the FE gates VIEW/EDIT

- **Scope (BE, security-critical):** `stage_console_service.build` raises `AuthorizationError` when the requested stage's floor is not in the caller's visible set — so a hand-typed `?stage=` cannot bypass the picker. LAB (`open_mode == 'MODULE'`) is **exempt**: it is governed by its own `LAB_CONSOLE` module gate (ADR-018), not by floor access. A scoped picker feed (`visible_stage_codes`) lists only the OPERATOR, non-MODULE stages whose floor the user may see.
- **VIEW/EDIT (FE):** the console route is guarded on `PRODUCTION_STAGE_CONSOLE.view`; the produce surface and ใบเบิก actions are gated on `.edit`. EDIT is **not** threaded into the shared produce/pick endpoints — those keep their own module gate — because they also serve the Production detail page (§Context). A user who has `PRODUCTION.edit` could still act via raw API; that is an accepted limit of FE-only console-EDIT, recorded here rather than paid for with a console-context signal on shared endpoints.

### 4. Disabled, not hidden — a deliberate divergence

Read-only viewers (VIEW without EDIT) see the produce/ใบเบิก controls **disabled with a reason**, not hidden. This diverges from ADR-038/039's hidden-control rule, on purpose: the console is a shared floor terminal, and a visible-but-disabled action tells the operator their account lacks EDIT rather than silently omitting the work they came to do.

### 5. Settings assigns the relation

A user→floor assignment surface in the Settings/User-management area (multiselect of FLOOR-role locations per user), backed by get/replace endpoints on the relation. Reuses the existing user-management permission.

## Consequences

- A floor a user is not assigned to is invisible in the picker and 403 on direct access; a single assigned floor opens with no picker.
- Rollout is non-disruptive (backfill), then tightenable.
- The FE-only EDIT gate is a known, bounded gap on shared endpoints; revisit with a console-context signal only if raw-API misuse proves real.
- LAB stays on its own module gate; floor access never touches it.
