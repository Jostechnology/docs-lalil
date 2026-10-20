# ADR-034 — Spawn Withdrawal Rides the Picking-Request Spine; the Withdrawal Becomes a Thin Pre-Pick Layer for Resolve, Guard, and Custody

#decision #module/production #status/proposed

## Status

Proposed (2026-09-12). Supersedes this ADR's own first draft, which proposed a net-new `SPAWN_SCAN` `ref_type` on `PickingRequest` **without knowing `SpawnWithdrawalRequest` already existed** — that draft would have been a third parallel spawn-pick path. A `/scrutinize` pass caught the omission; this version re-decides on the true landscape.

**BUILD STATUS (2026-09-12): steps 1–4 BUILT on `dev`, uncommitted (807 green, +8 ADR-034 tests, `tests/test_adr034_spawn_withdrawal_pick.py`). No migration** — no schema change (`ref_type` free string; `serial_ids`/`source_location_id` already existed). `_resolve_destination` is fail-closed + has the `SPAWN_WITHDRAWAL` case; `SELF_APPROVING_REF_TYPES` gained it; `_execute_withdrawal`'s parallel ledger move is deleted and `create_spawn_withdrawal` now resolves→guards→delegates to `picking_request_service.create`→records custody, splitting one PR per source location; `spawn_picking_service.pick_serials` + `/api/spawn/pick` retired (`find_serial`/`consume_serials` kept). **FE needs no change to function** — the `{spawn_name, serial_no, requested_qty}` payload and `SpawnWithdrawalSchema` response are unchanged; spawn now sources from the serial's lab and moves the exact serial. Ledger movements now tag `PICKING_REQUEST` (via `_execute`) not `SPAWN_WITHDRAWAL`; verified no reader keyed on the old value.

**Step 5 (de-dup) BUILT (808 green).** Creating a withdrawal now also writes a `SPAWN_WITHDRAWAL` `PickingRequest`, which would double-show in the `PickOrderList` console (it fetches `/spawn-withdrawals` AND an unfiltered `/picking-requests` and concatenates). Fixed at the source: `picking_request_service.list_requests` **excludes `SPAWN_WITHDRAWAL` when no `ref_type` is given** (self-approved, represented by the spawn-withdrawal stream; an explicit `ref_type=SPAWN_WITHDRAWAL` query still returns them). The only unfiltered caller is that console; the other two pass `ref_type=PRODUCTION_RUN`. FE: `PickingRequest.ref_type` union widened to include `SPAWN_WITHDRAWAL` (wire hygiene). Not done (optional): a batch-scan surface (BE accepts `serial_nos`), removing the orphaned `CreateSpawnWithdrawalModal.tsx`, and retiring the now-obsolete FE `serial_no` localStorage shim (the BE persists `serial_no` again).

## Context

A worker needs to pull **spawn** (หัวเชื้อ, SERIAL-tracked, [[ADR-014 — Spawn Cultivation Is a LAB Run; Serial WIP Output Is Lot-Finalized]]) into their own custody to work. Spawn does **not** live in the main warehouse — it sits at a LAB location, and there may be **more than one** lab location. The pull must be worker-driven by **scanning a serial** (with manual serial entry as fallback), take effect with **no approval**, and — the load-bearing requirement — **reuse the picking spine, not add another pick path.**

### The true landscape: spawn already has its OWN pick, and it bypasses the spine

There are already two spawn-pick mechanisms, neither of which is the [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions|PickingRequest]] spine:

1. **`SpawnWithdrawalRequest`** (`t_spawn_withdrawal_request`, `con_sqlalchemy.py:1337`) — the LIVE worker flow. It has real features the generic pick does not:
   - **Scan creation** — `validate_and_create_qr_withdrawal` (`spawn_withdrawal_service.py:186`) turns a QR/serial scan into a withdrawal.
   - **Guards** — an **active-job** guard (a worker must have started production before withdrawing, `:205-207`) and a **serial-lock** guard (`_assert_serial_available`, `:77` — a bottle already held or claimed by another PENDING cannot be taken).
   - **Custody** — `SpawnEmployeeBottle` (`con_sqlalchemy.py:1364`, HELD/RETURNED/DAMAGED/USED) tracks the physical bottle a worker holds; return/damage flows read it.
   - **Self-service** — `spawn_withdrawal_policy` defaults to `AUTO_APPROVE`, so no approval step.
   - It surfaces in the unified `PickOrderList` alongside picking requests (`PickOrderList.tsx:332`).

   **But its execution owns a parallel ledger move.** `_execute_withdrawal` (`spawn_withdrawal_service.py:116-130`) calls `stock_service.move_serials` **itself**, hardcoded `from = WAREHOUSE_MAIN`. Two costs fall straight out of that:
   - **It cannot source from a lab** — the whole reason this ADR exists is that `WAREHOUSE_MAIN` is wrong for spawn.
   - **It moves the wrong serials** — `move_serials(item, qty, from=warehouse)` FIFO-picks *by quantity*; the scanned `serial_no` is only stamped onto the custody row (`:137`). So "you hold serial X" and "the ledger moved serial X" can disagree. For multi-location lab sourcing this is not cosmetic: you must move the serial that is actually at that lab.

2. **`spawn_picking_service.pick_serials`** (`/api/spawn/pick`) — a lower-level serial mover with **no FE caller** (a FE grep for `spawn/pick` finds none). Near-dead legacy.

Meanwhile the **`PickingRequest` spine already does the hard part correctly**: `PickingRequestLine.serial_ids` carries exact serials; `_execute`'s SERIAL branch (`picking_request_service.py:265-299`) moves **each named serial** via `stock_service.transfer_serial`, which moves the serial **from wherever it currently sits** and validates `s.location_id == req.source_location_id` before doing so (`:273`). Source is a first-class field (`source_location_id`), and auto-execution is already a policy registry (`picking_request_policy.SELF_APPROVING_REF_TYPES`).

So the spine can already source-from-anywhere and move-the-exact-serial. Spawn re-implemented a worse version of both.

## Decision

**A spawn withdrawal is a `PickingRequest`. `SpawnWithdrawalRequest` stops moving stock and becomes a thin pre-pick layer that resolves the scanned serial, runs the spawn-specific guards, delegates creation to the spine, and records custody. The spine owns the ledger move; spawn owns only what is spawn-specific.**

### 1. The spine does the stock move — spawn stops owning one

`_execute_withdrawal`'s `move_serials` call is deleted. The withdrawal no longer touches the ledger directly. All stock movement goes through `picking_request_service.create` → `_execute`, exactly as every other pick does.

### 2. A pre-pick layer: resolve → guard → delegate → record custody

The worker scan/entry lands in a spawn service (the demoted `spawn_withdrawal_service`) that, in order:

1. **Resolves** the scanned/typed serial to its `StockSerial` and thus its current `location_id` — reusing `spawn_picking_service.find_serial(serial_no, item_id)` (a serial is in exactly one place, so its location *is* the source; nothing is "selected"). `find_serial` is the one piece of `spawn_picking_service` kept.
2. **Guards** — the active-job and serial-lock checks stay here, above the spine. They are spawn's business rules, not the generic pick's.
3. **Delegates** — calls `picking_request_service.create` with `ref_type = "SPAWN_WITHDRAWAL"`, `source_location_id = <the serial's location>` (passed **explicitly** — never allowed to default to the warehouse), `destination = the worker's EMPLOYEE_HOLDING`, and a line carrying the exact `serial_ids`.
4. **Records custody** — on success, opens/updates the `SpawnEmployeeBottle` row (HELD). This is spawn-specific state the spine neither has nor should grow.

The withdrawal record itself may remain as this layer's own audit row (its `withdrawal_no`, requester, custody link) pointing at the created `PickingRequest`, OR be dropped in favour of the PR — see Open Questions #1. Either way it no longer executes a stock move.

### 3. Auto-approve is a registry entry, and creation is atomic

`"SPAWN_WITHDRAWAL"` is added to `picking_request_policy.SELF_APPROVING_REF_TYPES`. `create` then auto-executes the move **inside the same transaction** — there is no second "approve" call and no PENDING window in which a withdrawal has claimed stock but reserved nothing (the half-built shape [[ADR-025 — Stock Coverage Is a Promise; It Must Be Reserved by a Pick, Not Merely Netted]] exists to forbid). One door, one commit.

### 4. Source is the serial's location; a multi-location scan splits per source

Because source is derived from each serial, a batch scan spanning two lab rooms cannot ride one document (`_execute` raises on any serial not at `source_location_id`). The pre-pick layer **groups the scanned serials by `location_id` and raises one auto-approved `PickingRequest` per source location.** This mirrors `_mywork_destination`'s one-document-one-location invariant, but **splits** rather than raising, because spawn drawn from several rooms in one motion is normal, not an error.

### 5. The destination resolver becomes fail-closed

Adding the `SPAWN_WITHDRAWAL` case to `picking_request_service._resolve_destination` is paired with fixing its terminal `else`: today an unrecognised `ref_type` **silently** returns the requester's employee holding (`:121-123`) — the exact fail-open the [[The Seam Law — How This Codebase Handles Variation|Seam Law]] forbids. An unregistered `ref_type` must raise. `SPAWN_WITHDRAWAL`'s registered destination is the worker's `EMPLOYEE_HOLDING`.

### 6. The dead primitive is retired

`spawn_picking_service.pick_serials` and its `/api/spawn/pick` route are deleted (no FE caller). `find_serial` (used by §2.1) and `consume_serials` (CONSUME is a separate act) are kept.

## What does NOT change

- **The ledger and genealogy.** A `SPAWN_WITHDRAWAL` pick writes the same `StockMovement` rows any `PickingRequest` writes.
- **ADR-014.** Spawn is still LAB-run serial WIP; this ADR only moves an existing serial into a worker's hands.
- **ADR-025 reservation semantics.** A withdrawal is a real pull to a worker, not a reservation — it does not touch `RESERVATION_BUCKET` or demand capacity, and carries no `demand_id`.
- **The CONSUME seam.** `spawn_picking_service.consume_serials` (serial → CONSUMED) is unchanged; pick and consume stay separate.
- **The spawn guards and custody model.** Active-job + serial-lock + `SpawnEmployeeBottle` all persist — they relocate above the spine, they are not dropped.
- **`PickingRequest.serial_ids` / `source_location_id`.** Already exist; **no schema migration on the pick tables.**

## Consequences

**Gained.** One pick spine, one ledger-move implementation. Spawn sources from the lab (or one of several) by construction. The scanned serial is the serial that moves — the FIFO/custody divergence is fixed. The resolver's silent fail-open is closed. The dead `pick_serials` path is gone.

**Correctness fix, not just cleanup.** The exact-serial move (§1–2) repairs a live discrepancy between custody and ledger; this is worth the change on its own.

**Cost.** A batch scan across rooms yields several documents (§4), and the demoted withdrawal layer plus its FE (`spawnWithdrawalService.ts`, the withdrawal pages, and `PickOrderList`'s `spawnRequests` stream) must be repointed to the PR shape. Existing `t_spawn_withdrawal_request` rows and the `SPAWN_WITHDRAWAL` number series need a keep-as-audit-or-migrate decision (Open Questions #1).

**Tradeoff accepted.** A `SPAWN_WITHDRAWAL` pick still has no approval gate — the audit is "who scanned what, when," through the ledger + custody row. That is exactly the trust posture the AUTO_APPROVE withdrawal policy already had; this ADR does not loosen it, it just routes the act through the spine.

## Sequencing

1. **Fail-closed resolver + `SPAWN_WITHDRAWAL` destination case.** Ships and tests alone (a test proving an unknown `ref_type` raises). The Seam-Law fix stands on its own merit.
2. **Add `"SPAWN_WITHDRAWAL"` to `SELF_APPROVING_REF_TYPES`** + a test that such a document auto-executes in one transaction.
3. **Gut `_execute_withdrawal`; build the pre-pick layer** — resolve serial(s), run guards, group by `location_id`, one `create` per bucket with explicit `source_location_id`, then record custody. Tests: source is the serial's lab (never warehouse); the exact scanned serial moves; serials across two locations produce two auto-approved documents; a held/claimed serial is refused; a worker with no active job is refused.
4. **Retire `spawn_picking_service.pick_serials` + `/api/spawn/pick`.**
5. **FE cutover** — repoint the withdrawal pages and `PickOrderList`'s spawn stream onto the PR shape; the scan surface posts serials to the pre-pick layer. `getItemSourceOptions(itemId, locationId)` and the `createPickingRequest` payload already accept a location and `serial_ids`, so no FE-contract widening is forced.
6. **Data decision** — keep `t_spawn_withdrawal_request` as the audit/custody layer (recommended) or migrate its history and drop it (Open Questions #1).

Steps 1–3 are the whole behavioural change; 4–6 are cleanup and cutover.

## Open Questions

1. **Does the `SpawnWithdrawalRequest` row survive as the pre-pick layer, or is it dropped for the `PickingRequest`?** Keeping it (recommended) preserves `withdrawal_no`, the custody FK (`SpawnEmployeeBottle.withdrawal_id`), and existing history, with the row now pointing at the PR that did the move. Dropping it is cleaner but forces a history migration and a custody re-parent onto the PR.
2. **One scan or a batch?** If workers scan one bottle at a time, §4's grouping is trivial (one serial → one PR). If they accumulate a tray then submit, the group-by-location split is the real path — confirm the UX so the layer is built for the right shape.
3. **Return / damage.** Custody return (`SpawnEmployeeBottle` → RETURNED) and `SpawnDamageLog` are the reverse move. This ADR covers the withdrawal (pick) direction only; whether returns also ride the spine (a reverse `PickingRequest`, worker → lab/warehouse) is a follow-up, but should be decided before the withdrawal side hardens so the pair stays symmetric.

## Related

[[ADR-014 — Spawn Cultivation Is a LAB Run; Serial WIP Output Is Lot-Finalized]] · [[ADR-025 — Stock Coverage Is a Promise; It Must Be Reserved by a Pick, Not Merely Netted]] · [[ADR-023 — The Demand Names Its Commissioning Document Polymorphically; Readers Dispatch on a Registry]] · [[ADR-028 — Location Behaviour Is a Role Classifier Backed by a Capability Registry; Code Is Identity, Not Behaviour]] · [[ADR-031 — Location Access Goes Through One Resolver Keyed by Intent; Locations Are Explicitly Provisioned, Never Silently Created]] · [[The Seam Law — How This Codebase Handles Variation]] · [[Model — Production Ledger]]
