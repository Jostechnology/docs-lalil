# Comment Standard — What a Comment Must Earn

The rule for comments in this codebase, and the guide for the one-time **comment sweep** that strips
the accumulated process-scaffolding. Written 2026-08-15.

## The one test

> **Would this comment earn its place to a new engineer reading this file cold, a year from now, with
> no memory of how it was built?**

If it explains the **design** (why this exists, why this way) or a **non-obvious what** → keep it. If
it's about the **journey** (which phase/step/session/agent produced it, what the old code did, a bug
that was fixed) → it's scaffolding; delete or rewrite it.

A comment describes the code **as it is now**, timelessly. It is not a changelog, a conversation, a
victory lap over a killed bug, or a note to whoever was in the room.

## Three classes (this is a REWRITE, not a delete-everything)

### KEEP — load-bearing WHY and non-obvious WHAT
- Invariants + their reason: *"the issue happens once per order by construction, not by two call
  sites remembering to."*
- Fail-closed / guard rationale: *"an unregistered kind raises so a new source can't silently fall
  through to a default."*
- Cross-module contracts: *"customer order → รอแพ็ค; reports filter this in SQL."*
- Why-this-not-that / traps: *"rank comparison, never equality — an order does not rest at PACKED."*
- Real domain shorthand — but stated plainly, not assumed.

### REWRITE — real WHY dressed as process → make it timeless
Keep the design content, drop the process framing:
- `# ADR-011 step 3: fulfilment_stage on the order is authoritative` → `# the order's stored stage is
  the source of truth, not the scan (ADR-011)`
- `# Phase 1: dual-write the legacy column` → `# the legacy column is dual-written so readers not yet
  repointed keep working`
- `# scrutiny N7 same-location guard` → `# skip a same-location transfer — it would write a garbage
  IN/OUT ledger pair`
- `# A14: the one vocabulary` → `# the single stage vocabulary (every reader asks these helpers, never
  the raw column)`

### DELETE — pure scaffolding / chatter
- Phase/step tags with no design content: `Phase 2B`, `step 4d`, `1A/1B/1C`.
- Session/worktree/build talk: `builds on the Phase-1 worktree`, `as-built`, `merged fresh`.
- Narration of superseded code: `the old _PACKED_OR_LATER promised X, its value was Y`, `used to sit
  here`, `was a no-op`, `FALSE-GREEN`, `the first cut fired X by hand`.
- Debugging war-stories and decision minutes: `we decided…`, `TODO(me)`, asides to the reader.
- Dates, commit hashes, PR numbers inside code comments.
- Restating the code: `# increment i`.

## ADR references — the nuance
**ADR citations are welcome** — they anchor a design decision to its full rationale. The rule:
- ✓ As a **footnote** to a comment that already explains the code: `… never out of a worker's custody
  (ADR-006).`
- ✗ As the **whole** comment: a bare `# ADR-011 step 3` that forces a trip to the ADR to understand
  the line.
- **Litmus:** delete the ADR ref in your head — does the comment still explain the code? It must. The
  ADR is the footnote, not the sentence. Drop `step N` / `§N` sub-references; cite the ADR, not the
  step.

## Sweep protocol (for the fresh session + its per-module agents)

- **Comments only. Do NOT change code/logic.** A comment sweep that edits behaviour is a bug factory.
  Diffs should touch comment lines and docstring prose only.
- **One directory per agent**, small diffs, run the test suite after each (catches stray code edits —
  comments alone can't fail tests).
- **Bias to KEEP when unsure.** If you can't tell whether a comment is load-bearing, keep it (and flag
  it) — do not guess it away. Losing a real WHY is worse than leaving one scaffolding line.
- **Don't strip a file bare.** The goal is signal-up/noise-down, not comments→0. A well-commented file
  after the sweep still explains its design; it just no longer narrates its own history.
- **Docstrings:** keep the contract (what it does, args, the invariant it upholds); trim the process
  narration inside them.
- Module suggestions: `app/services/` (the worst offenders — progress_service, production_*,
  transport_service, demand_source_registry, location_role_registry), `app/con_sqlalchemy.py`,
  `app/repositories/`, `tests/` (test docstrings narrate phases heavily).

## Related
`01-Architecture/The Seam Law — How This Codebase Handles Variation` · `CLAUDE.md` (Comment Standard —
the durable rule)
