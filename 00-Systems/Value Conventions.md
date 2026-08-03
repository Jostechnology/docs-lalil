# Conventions

Two kinds: **Value Conventions** (cross-cutting domain rules, platform-wide) and **Vault Conventions** (how notes are organised). Each value rule is locked by an ADR; the rule lives here for quick reference.

---

## Value Conventions

### Documents vs Ledger (the core separation)

The real truth of stock is the **movement ledger** (`StockMovement` + derived on-hand). Everything a human does — a goods receipt, a spawn receipt, a worker scan, a production run — is a **document** that *triggers* ledger movements; documents never store a running balance. This is already how stock and spawn work (see [[Spawn Flow]] — "documents trigger stock changes, never store balances themselves") and is the model production now follows too. See [[ADR-001 — Production Run Is the Production Ledger]].

### Derive, don't store

Status and produced quantities are **computed on read**, not stamped onto a row, when the underlying facts can move (work reassigned between workers/floors, partial production). Cache only when a read-perf problem is proven. See [[Production Status (derived)]], [[ADR-001 — Production Run Is the Production Ledger]].

### Output is derived, never stamped

A run's produced quantity is `Σ` of its `PRODUCE` movements (`ref = PRODUCTION_RUN`), never written directly from a worker action. Moving work between workers/floors cannot corrupt the run. See [[Production — Architecture]], [[ADR-001 — Production Run Is the Production Ledger]].

### MRP gates assignment; `planned_qty` is the plan

Workers cannot be assigned until MRP has created the `ProductionRun`s. The run's `planned_qty` (already netted against stock + in-flight runs at MRP time) is the locked produce target. Surplus beyond the plan goes through the **Extra** path, never a fatter run. Completion is therefore simply `produced ≥ planned_qty` — no second netting at scan time. See [[Production Status (derived)]].

### One posting interface; status is a projection

All produce documents (worker scan / mywork, manual progress, lot completion) post through a single interface into the run ledger. Order/extra/production status is a **projection** of run state; logistics (packing→delivery, extra storage) are separate downstream documents triggered by run completion. See [[ADR-002 — Worker Work Posts via One Interface; Status Is a Projection]].

---

## Vault Conventions

### Note Naming
- Module overviews: `<Module> — Overview`
- Design decisions: `ADR-<NNN> — <Short Title>` (LALIL sequence starts at ADR-001)
- Domain concepts: `<Concept>` (singular)
- Data models: `Model — <Name>`
- Integrations: `Integration — <Module A> × <Module B>`

### Linking
- Link a concept/ADR on first mention with `[[wikilinks]]` (Obsidian resolves by basename, so files can live in any folder).
- Reference the governing ADR whenever explaining _why_ something works.

### Structure
- Tags inline (`#decision #module/production #status/active`); no YAML frontmatter.
- One-sentence summary as a `> blockquote` under the title.
- End every note with a **Related** section.

### For AI assistants
- This vault is authority for design. Before implementing anything non-trivial, read the relevant overview + ADRs here.
- The LALIL platform design is the foundation: if an older note contradicts a newer ADR, the ADR wins — shift the note into the ADR's model or mark it `#status/superseded`.
