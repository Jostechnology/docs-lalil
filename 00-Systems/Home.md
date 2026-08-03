# LALIL — Production Knowledge Base

This vault is the design source of truth for the LALIL platform (Orders + Production + Stock). The platform's centre of gravity is **Production**: an Order (or an Extra) becomes a produce plan that is tracked through every stage to finished, stored, and delivered goods.

## How This Vault Is Organized

| Folder | Purpose |
|--------|---------|
| `00-Systems` | Vault conventions, cross-cutting value rules, this index |
| `01-Architecture` | Per-module design (subfolder per module) |
| `02-Domain-Concepts` | Shared domain terms — one file per concept |
| `03-Design-Decisions` | ADRs — the _why_ behind choices |
| `04-Data-Models` | Entity/relationship spines |
| `05-Module-Integrations` | How modules connect |

Structure mirrors the TMS vault. Tags only, no YAML frontmatter. Link concepts/ADRs with `[[wikilinks]]`.

## Start Here

- **[[Model — Production Ledger]]** — the central spine: `ProductionRun` is the ledger; produce/consume are stock-movement facts; documents post into it; status is a projection. **Read this first.**
- **[[Production — Overview]]** — the production module end-to-end.

## Foundation Decisions

- [[ADR-001 — Production Run Is the Production Ledger]]
- [[ADR-002 — Worker Work Posts via One Interface; Status Is a Projection]]
- [[ADR-003 — MRP Uses Low-Level-Code Aggregation; Planner Is a Flat Per-Item Worksheet]]
- [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]] (supersedes ADR-004)
- [[ADR-006 — Produced Output Parks at the Stage Floor; Transfer Is Manual]]

## Architecture — Production

- **[[Production — Architecture]]** — the full current-state architecture (demand, extra, BoM, runs, MRP, picks, stages). **Read this.**
- [[Production — Overview]] — the one-screen intro
- [[Production Stage Model]] · [[Production Stage Flow]]
- [[Production Status (derived)]]
- [[Spawn Flow]]
- **[[Extensibility Audit — 2026-07-26]]** — what breaks when a new floor/process/product is added: four root causes, two ADR contradictions, two build-order constraints. **Read before planning new ADR work.**
- [[Extensibility Fix Plan]] — the audit triaged into three tracks, with current build state
- [[Fulfilment Relocation Build Plan (ADR-011 step 3 → 021 → 025)]] — the pack → transport → deliver → reserve arc (complete; ADR-025 step 4 blocked)
- [[Release Test Plan — 2026-07-27]] — manual test plan for the 2026-07-27 release. **Migrations must be applied first.**

## Tags Convention

- `#decision` — an ADR (design decision + reasoning)
- `#concept` — a domain concept definition
- `#model` — a data-model spine
- `#integration` — a cross-module interaction
- `#module/production` `#module/stock` `#module/order` — ownership
- `#status/active` `#status/superseded` `#status/placeholder`

### Status Is Carried by the Tag — Not by the Body

**The `#status/` tag is the single carrier of build state.** The prose status block inside an ADR holds *detail* (migration revision ids, test counts, named pending items, "not yet applied to RDS") — never the authoritative state.

| Tag | Means |
|---|---|
| `#status/proposed` | designed, not built |
| `#status/partial` | built in part; the body names what is missing |
| `#status/built` | built and verified against code |
| `#status/active` | a standing decision with nothing to build |
| `#status/unverified` | the body claims a build state that **has not been checked against code** — verify before planning on it |
| `#status/superseded` · `#status/placeholder` | as before |

**Why this rule exists:** before 2026-07-26 the tag and the body disagreed in **7 of 22 ADRs** — all tagged `#status/proposed` while their bodies said BUILT with test counts. That mis-briefed an audit on three ADRs, and in two cases (011, 013) the *body* also overstated completeness. See [[Extensibility Audit — 2026-07-26]] §6.

Reconciled on 2026-07-26: **011 and 013 → `#status/partial`** (code-verified — the body's "COMPLETE" is wrong in both). **014, 015, 017, 018, 019, 020 → `#status/unverified`** — their bodies self-report BUILT, but that was deliberately *not* promoted to `#status/built` without checking the code, since doing so would launder an unverified claim into the authoritative carrier. Verify one, then re-tag it.
