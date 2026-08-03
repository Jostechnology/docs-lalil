# ADR-020 — Stage Work Is Gated by a Per-Stage Qualification List; Empty Means Open

#decision #module/production #module/employee #status/unverified

## Status

Accepted — BUILT incl. same-day tri-state revision (2026-07-08, uncommitted on dev, suite 221 green): `t_stage_qualification` + `ProductionStage.worker_gate` (one migration `e8a0c2d4f6b8`), gate in `stage_catalog.ensure_employee_qualified` enforced at `add_lot` / lot `_apply_inputs` / run `_apply_produce_inputs`; `GET/PUT /api/production-stage/<id>/qualified-employees` carries `{mode, employees}` (wholesale replace). FE: mode radio + roster modal on the Stages page (badge: เปิดให้ทุกคน / เฉพาะ N คน / ห้ามทุกคน in red), LotExecution picker: OPEN → all employees, QUALIFIED → the list (possibly empty). Tests: `test_adr020_stage_qualification.py`.

## Context

Some stages are qualified work: LAB (sterile technique) cannot be worked by an arbitrary floor employee, while the reverse direction (a lab tech doing site work) is acceptable. The stage model already carries `required_input = EMPLOYEE` (who must be NAMED at produce time) but nothing constrains WHICH employee. The failure of the status quo is silent: an unqualified name on a LAB lot corrupts genealogy and labor-cost attribution, discovered only when contamination questions arrive.

Options considered:

- **Department enum on Employee** — one-dimensional and exclusive; encodes "what you ARE" when the need is "what you MAY DO". A cross-trained employee doesn't fit; the next specialized stage forces a schema change. Rejected.
- **Certificate system** (issue/expiry, renewal workflow) — the GMP/HACCP-audit answer, but there is no auditor asking; expiry monitoring and lapse-blocking are dead weight today. Rejected FOR NOW, but the chosen shape must grow into it.
- **Leave it to the operator** — today's behavior; contradicts the ADR-018 discipline for the exact stage that needs it most. Rejected as the default, kept as the unconfigured state.

## Decision

**A stage may carry a qualification list — `t_stage_qualification (stage_id, employee_id)`, "who may work this stage" — governed by an explicit `worker_gate` mode on the stage.**

> **Revised same day (user):** the original "empty list = open" conflated *"anyone may work"* with *"nobody may work"*. The gate is now an explicit tri-state via `ProductionStage.worker_gate`:
>
> | worker_gate | list | meaning |
> |---|---|---|
> | `OPEN` (default) | ignored (kept dormant) | **ALL** — anyone works; today's behavior everywhere |
> | `QUALIFIED` | non-empty | only the listed employees |
> | `QUALIFIED` | empty | **NONE** — nobody may work the stage (fail-closed, deliberate; e.g. list not staffed yet, stage temporarily locked) |
>
> The dormant list under `OPEN` means toggling to `QUALIFIED` and back doesn't lose the roster.

- **Qualification is stage data, not employee identity** — consistent with stages-as-rows: managed on the stage settings surface, many-to-many (a cross-trained employee appears under several stages).
- **Opt-in gate, zero-migration rollout** — nothing changes at any stage until someone adds the first name to its list. PRODUCTION/PREPARING stay open; LAB becomes gated the moment the lab team is listed.
- **Enforced at the input seams** — the produce-time employee capture (`_apply_produce_inputs` for runs, the lot service's input capture for add/start), not at assignment or login. One-directional by construction: nothing stops a qualified lab tech taking WORKER-flow site work, which matches reality.
- **FE folds the gate into UX** — employee pickers at a gated stage's console offer only the qualified list, so the error path is rarely seen.
- **Growth path to certificates**: `expires_at` / `certificate_ref` columns on the same table when an audit demands them — the relation is already the certificate registry minus the dates.

## Consequences

- **Good:** silent mis-attribution becomes impossible on gated stages; the gate is one membership check.
- **Good:** no employee-model surgery, no enum to outgrow, no workflow machinery.
- **Tradeoff:** one more list for an admin to maintain; an empty-by-accident list silently means "open" (chosen deliberately — fail-open on config absence, like ADR-019 naming fallback).
- **Deferred:** expiry/certificates; gating WORKER-flow assignment (site work) — explicitly out, the direction is allowed.

## Related

- [[ADR-018 — LAB Work Is Ordered Through a LabOrder; Gated Stages Cannot Be Opened Directly]] — the stage this exists for; open_mode gates WHO OPENS runs, this gates WHO WORKS them
- [[ADR-002 — Worker Work Posts via One Interface; Status Is a Projection]] — OPERATOR-flow employee capture, the enforcement seam
- [[Production Stage Model]] — stages as data rows; this is one more stage-owned relation
