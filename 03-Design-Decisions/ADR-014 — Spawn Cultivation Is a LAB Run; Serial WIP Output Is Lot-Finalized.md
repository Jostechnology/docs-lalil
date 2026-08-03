# ADR-014 — Spawn Cultivation Is a LAB Run; Serial WIP Output Is Lot-Finalized

#decision #module/production #status/unverified #techdebt

## Status

Accepted — backend cutover BUILT (2026-07-01); FE repoint + prod-data migration pending. **Orchestration half superseded by [[ADR-018 — LAB Work Is Ordered Through a LabOrder; Gated Stages Cannot Be Opened Directly|ADR-018]]** (2026-07-07): MRP no longer auto-opens LAB runs; LAB runs open only via LabOrder. Ledger mechanics of this ADR stay in force. Supersedes the deferred spawn items in [[ADR-010 Steps 3 & 4 — implementation plan]] and the "known debt" note in [[Spawn Flow]].

> This ADR brings forward the documented-but-deferred `SpawnLot` → `ProductionRun` unification. It is **feature work**, not cleanup: the six document/custody spawn tables survive (they store no running quantity — paperwork, receipts, withdrawals, bottle custody, usage/damage/return logs). Only the parallel **produce** path (`t_spawn_lot` + `t_spawn_lot_item`, the cultivation work-order) is retired.

> **Prerequisite correction (found during build):** the "hard prerequisite" — SERIAL WIP output (`receive_serials`) — **already existed**. `stock_service.receive_serials` is live and a LAB `ProductionRun` already mints serials through it on completion (generic + lot-finalize branches). LAB is already `execution_flow=OPERATOR`. So no serial-mint engine was written; the real work was **reachability** (route the spawn WIP item to the LAB stage) + the model/endpoint mapping + receipt→transfer + the data migration.

> **Locked decisions (2026-07-01):** (1) the LAB run mints serials **parked at the LAB floor** (ADR-006); `SpawnReceipt` survives but becomes a manual **floor→warehouse serial transfer** (`stock_service.move_serials`) and no longer mints. (2) FE is **repointed to the generic run surface**; `/api/spawn-lots` (controller/service/repository) removed, and the superseded `/api/report/spawn-plan-actual` retired (plan-vs-actual now comes from generic run reports).

> **Build status (2026-07-01, backend):** `resolve_spawn_item` routes spawn items to LAB; `create_spawn_receipt` rewritten as a floor→warehouse transfer; `mirror_receipt` retired; goods-receipt spawn branch + spawn-lot report removed; `SpawnLot`/`SpawnLotItem` models dropped + FK columns severed (`SpawnReceiptItem`, `GoodsReceiptItemLine`). Three staged migrations (backfill → sever FKs → drop tables) off head `c5a7e9b1d3f6`. Tests: `test_adr014_spawn_stage.py`, `test_adr014_spawn_receipt_transfer.py`. Suite 91 passing. **Pending:** run the backfill/migration on a prod-data copy and verify; FE cutover of `/mushroom-spawn/lots` to the generic run surface.

## Context

Spawn (mushroom หัวเชื้อ) is a serial-tracked WIP `Item` (`tracking_mode = SERIAL`, `item_category = WIP`). Per [[Spawn Flow]], spawn lives in two layers that must not be confused: a **document/custody layer** (`t_spawn_*` tables — paperwork with no running quantity) and a **stock-truth layer** (StockSerial / StockLot / StockBalance / StockMovement).

Cultivation — "grow batch X of spawn" — is still executed through a **parallel produce path**: `SpawnLot` / `SpawnLotItem`, `POST /api/spawn-lots`, `PATCH /<id>/finish`, executor `SPAWN_LOT` → `/mushroom-spawn/lots`. This is a second produce mechanism sitting beside the unified [[ADR-001 — Production Run Is the Production Ledger|ProductionRun]]. It is the single remaining violation of "the run is the one produce path" for the spawn item.

Two gaps keep it un-unified:

1. **SERIAL WIP output is unbuilt.** `produce_fg` / the run-complete path rejects SERIAL output — a run cannot yet mint `StockSerial`. [[ADR-010 Steps 3 & 4 — implementation plan]] Step 4 explicitly parked this: *"SERIAL WIP output (spawn serials) — `produce_fg` rejects SERIAL; needs `receive_serials`. Out of this cut."* The **consumption** side (Axis-B spore-serial scan-consume) is already built (Step 3); only the **production** side is missing.
2. **The WIP produce mode was undecided.** ADR-010 Step 4 left open: *"WIP produce: scan-derived vs lot-finalize?"* A cultivation batch is operator-run work (a lab technician finishing a grow), not worker self-scan piecework — so scan-derivation (the WORKER flow, [[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity|ADR-011]]) is the wrong model for it.

Retiring `t_spawn_lot` also has FK dependents that block a naive drop: `GoodsReceiptItemLine.spawn_lot_item_id` (SET NULL), and `SpawnReceiptItem` → `SpawnLot` / `SpawnLotItem` (RESTRICT). There is populated production data. The three prior spawn-table removals (`a4d1e9c2b7f0`, `b5e2f0a3c8d1`, `a7f1c0deadb1`) set the precedent: migrate truth to the ledger first, then drop.

## Decision

**Spawn cultivation becomes a LAB-stage `ProductionRun` that mints spawn serials into the ledger on completion. The parallel `SpawnLot` produce path is retired. Serial WIP output is produced via OPERATOR-flow lot-finalize — the operator finalizes the run's output lots and the run mints one `StockSerial` per bottle; it is NOT scan-derived.**

### 1. SERIAL WIP output (`receive_serials`) — already exists; wire reachability

The run-complete path **already** mints SERIAL output alongside LOT/BULK: on `complete_run`/`complete_lot` for a SERIAL-tracked `output_item_id`, the run mints N `StockSerial` via `stock_service.receive_serials` with a `PRODUCE`/`IN` `StockMovement` per serial, `ref=(PRODUCTION_RUN, run_id)` (or `PRODUCTION_RUN_LOT`). The only gap was **reachability**: a spawn WIP item had no stage, so the OPERATOR lot path (`add_lot`'s `is_operator_driven` guard) rejected it. Fixed by routing the spawn item to the LAB stage in `resolve_spawn_item`.

### 2. WIP produce = lot-finalize (OPERATOR flow), not scan-derived

The LAB cultivation stage runs **OPERATOR** `execution_flow`: the technician logs/finalizes the run's output lots at the runs console; produced qty is the finalized serial count, and run status is **stored** (DRAFT → DONE at finalize) — not derived from a worker scan. This resolves the ADR-010 Step 4 open question. Consistent with [[ADR-002 — Worker Work Posts via One Interface; Status Is a Projection|ADR-002]]: OPERATOR runs carry stored completion; WORKER runs derive it. Spawn cultivation is OPERATOR work.

### 3. Model cultivation as a LAB run

A cultivation batch = a `ProductionRun` at the `LAB` stage whose `output_item_id` is the spawn `Item`. `planned_qty` = bottles planned; the finalized serials are the actual output. `/api/spawn-lots` create/finish becomes a thin alias over run create / `complete_run` (or the FE repoints to the generic run surface). Receipt / withdrawal / consume paths are **untouched** — they already read the ledger via `spawn_ledger_bridge`.

### 4. Migrate and retire (staged, truth-first)

- Repoint FK dependents (`GoodsReceiptItemLine.spawn_lot_item_id`, `SpawnReceiptItem` links) onto the run / serial refs **before** dropping.
- Backfill existing `t_spawn_lot` / `t_spawn_lot_item` rows → equivalent LAB runs + minted serials, so historical cultivation reads through the ledger.
- Once no live reads remain, drop `t_spawn_lot` and `t_spawn_lot_item` in a final migration.

## Consequences

- **Good:** one produce path — spawn cultivation is a `ProductionRun` like everything else; MRP, genealogy, cost, the projection ([[ADR-013 — One Production Projection; Qty and Status Read Through a Single Batched Service]]) all see spawn produce natively. No second produce truth to drift.
- **Good:** SERIAL WIP output (`receive_serials`) is a general capability — any serial-tracked WIP (future spawner-like items) can be produced by a run, not just spawn.
- **Good:** the document/custody layer is untouched and stays legitimate — this narrows spawn's surface to exactly the 2 produce tables, not the whole subsystem.
- **Tradeoff:** a real, risky data migration (FK repoint + backfill of populated cultivation history). Must be staged truth-first, mirroring the prior spawn-table drops.
- **Tradeoff:** FE work — `/mushroom-spawn/lots` either repoints to the run surface or `/api/spawn-lots` stays as a compatibility shim over runs.
- **Sequencing:** Step 1 (`receive_serials`) is the hard prerequisite and ships/tests alone; Steps 2–4 follow only after a run can mint serials. Nothing downstream is safe to start before Step 1.
- **Scope guard:** only `t_spawn_lot` + `t_spawn_lot_item` are retired. `SpawnReceipt`, `SpawnReceiptItem`, `SpawnWithdrawalRequest`, `SpawnEmployeeBottle`, `ProductionSpawnUsage`, `SpawnDamageLog`, `SpawnReturnLog` survive — deleting them would contradict [[Spawn Flow]].

## Related

- [[ADR-010 Steps 3 & 4 — implementation plan]] — the deferred SERIAL-WIP-output item + the "scan-derived vs lot-finalize" open question this ADR resolves
- [[ADR-010 — Dispatch and Produce-Form Are Orthogonal; the Worker Surface Is Run-Centric and Data-Driven]]
- [[ADR-001 — Production Run Is the Production Ledger]] — spawn produce joins the one ledger
- [[ADR-002 — Worker Work Posts via One Interface; Status Is a Projection]] — OPERATOR vs WORKER completion
- [[ADR-011 — The Scan Is a QR Handle; Produce Status Is Derived, Fulfilment Status Is Stored on the Entity]]
- [[ADR-013 — One Production Projection; Qty and Status Read Through a Single Batched Service]]
- [[Spawn Flow]] — the two-layer model; document/custody tables survive
