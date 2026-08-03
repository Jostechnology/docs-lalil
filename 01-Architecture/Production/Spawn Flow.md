# Spawn Flow

> How mushroom **spawn** (หัวเชื้อ) moves from cultivation → warehouse → worker → production, and
> what every `t_spawn_*` table is for after the WS2 ledger overhaul. Read this when confused about
> "why do spawn tables still exist if stock is the ledger." Companion to [[Production Stage Model]].

## TL;DR

Spawn lives in **two layers** that must not be confused:

```mermaid
flowchart LR
    subgraph DOC["DOCUMENT / RECORD layer"]
        D1["t_spawn_lot"]
        D2["t_spawn_receipt"]
        D3["t_spawn_withdrawal_request"]
        D4["t_spawn_employee_bottle"]
        D5["t_production_spawn_usage"]
    end

    subgraph LED["STOCK TRUTH layer"]
        L1["StockSerial"]
        L2["StockLot"]
        L3["StockBalance"]
        L4["StockMovement"]
    end

    DOC -->|"documents trigger stock changes,\nnever store balances themselves"| LED

    classDef doc fill:#ffe,stroke:#cc6
    classDef led fill:#eef,stroke:#66c
    class D1,D2,D3,D4,D5 doc
    class L1,L2,L3,L4 led
```

The overhaul **dropped every table that stored a *second copy of a balance*** (`SpawnStockLot.balance_qty`, `SpawnEmployeeBalance`, `SpawnWalletTransaction`, `EmployeeBottleInventory.quantity_remaining`). 

The spawn tables that **survive store no running quantity** — they are paperwork, work-orders, and physical-custody records. Spawn itself is just an **Item with `tracking_mode = SERIAL` and `item_category = WIP`**; one physical bottle = one `StockSerial`. So "spawn balance" = *count of in-stock serials at a location*, nothing else.

The one bridge between the old qty-world and the ledger is `spawn_ledger_bridge`.

---

## The lifecycle

```mermaid
flowchart TD

subgraph Cultivate["1 · Cultivate (legacy LAB module)"]
    A["create_spawn_lot — SpawnLot status=PRODUCING + SpawnLotItem (strain, planned_qty) sets Employee.active_spawn_name"]
    A --> B["finish_spawn_lot — status PRODUCING → PRODUCED, set actual_quantity, end_date"]
end

B --> C

subgraph Receive["2 · Receive into warehouse — spawn ENTERS the ledger"]
    C["create_spawn_receipt<br/>SpawnReceipt + SpawnReceiptItem (received_quantity)"]
    C --> D["spawn_ledger_bridge.mirror_receipt<br/>→ 1 StockSerial per unit @ WH-MAIN<br/>StockMovement reason=RECEIPT"]
    D --> E["SpawnLot status → RECEIVED<br/>clear active_spawn_name if no PRODUCING lots left"]
end

E --> F

subgraph Withdraw["3 · Withdraw to a worker"]
    F["create_spawn_withdrawal / qr-request<br/>SpawnWithdrawalRequest (PENDING)"]
    F --> G{spawn_withdrawal_policy}
    G -->|"AUTO_APPROVE (default self-service)"| H["_execute_withdrawal<br/>move_serials WH-MAIN → employee location<br/>StockMovement reason=ISSUE · status APPROVED"]
    G -->|REQUIRE_APPROVAL| I["approve_spawn_withdrawal<br/>→ same _execute_withdrawal"]
    H --> J["if a bottle serial was scanned →<br/>SpawnEmployeeBottle status=HELD (custody)"]
    I --> J
end

J --> K

subgraph Use["4 · Consume in production"]
    K["mywork PUT update → _deduct_spawn_if_provided<br/>(body carries spawn_used / spawn_name / spawn_serial)"]
    K --> L["adjust_spawn_balance (action=PRODUCTION)<br/>consume serials from employee loc<br/>StockMovement reason=CONSUME"]
    L --> M["SpawnEmployeeBottle → USED<br/>ProductionSpawnUsage row (immutable per-order log,<br/>links production_id / order / bottles_produced)"]
end

K -.RETURN / DAMAGE.-> N["resolve_bottle / adjust_spawn_balance<br/>RETURN: serials → WH-MAIN (TRANSFER)<br/>DAMAGE: scrap (SCRAP)<br/>bottle → RETURNED / DAMAGED"]

classDef ledger fill:#eef,stroke:#66c
class D,H,L ledger
```

**The blue nodes are the only places stock actually changes** — always through the ledger (`stock_service.move_serials` / `spawn_ledger_bridge`). Everything else is documents recording *why*.

---

## Role of each table

| Table | Layer | What it holds | Why the ledger can't replace it |
|---|---|---|---|
| `t_spawn_lot` / `t_spawn_lot_item` | Production record | A cultivation work-order: which employee grows which strain, planned vs actual qty, status `PRODUCING→PRODUCED→RECEIVED`, start/end date, link to its goods receipt | The ledger only knows serials that *exist now*. It can't express "employee X is growing 500 of strain Y, started date Z, still in progress." |
| `t_spawn_receipt` / `t_spawn_receipt_item` | Goods-receipt document | The paperwork of accepting finished spawn into the warehouse: receipt no, date, which lot, line `received_quantity` (immutable, **not** a balance) | The receipt is the document that *triggers* the ledger `RECEIPT` movement (via `mirror_receipt`). Same separation as PurchaseOrder/GoodsReceipt vs StockBalance. |
| `t_spawn_withdrawal_request` | Workflow / approval doc | requested_by, approved_by, status `PENDING/APPROVED/REJECTED/CANCELLED`, doc number, reason, optional scanned `serial_no` | Records the *intent + authorization* to move serials. The actual move is the ledger `ISSUE` movement. No qty-on-hand stored. |
| `t_spawn_employee_bottle` | Physical custody | Binds a physical bottle label (`serial_no`) ↔ the employee holding it, status `HELD/USED/RETURNED/DAMAGED` | The ledger tracks *anonymous* serials ("5 units of strain Y at emp location"). Only this table knows *which physical bottle* `SP-00123` a person scanned — that label↔person link is what makes scan-to-resolve work. Implicit qty = 1/row. |
| `t_production_spawn_usage` | Consumption log | Immutable: which spawn (+serial) was consumed, how much, for which `production_id` / `production_order_id` / `extra_item_id`, and `bottles_produced` | Audit trail tying spawn consumption to the order it fed. The ledger's `CONSUME` movement records the stock change; this records the *business linkage*. |

> **Note — spawn = a WIP/SERIAL Item.** There is no separate "spawn stock" table. `spawn_ledger_bridge.resolve_spawn_item`
> get-or-creates one `m_item` row per spawn name with `tracking_mode=SERIAL`, `item_category=WIP`. Its stock is plain
> `StockSerial` rows, identical to any other serial-tracked item.

---

## Integration with the main production system

```mermaid
flowchart LR
    subgraph Spawn["Spawn subsystem (documents)"]
        SL["SpawnLot"]
        SR["SpawnReceipt"]
        SW["SpawnWithdrawalRequest"]
        SB["SpawnEmployeeBottle"]
        SU["ProductionSpawnUsage"]
    end

    subgraph Ledger["Unified ledger (shared with ALL production)"]
        SS["StockSerial"]
        SM["StockMovement"]
        BAL["on-hand = count(StockSerial<br/>@ location, IN_STOCK)"]
    end

    subgraph Prod["Main production"]
        EMP["Employee location<br/>(same one used for picking)"]
        MW["mywork PUT update<br/>(worker records output)"]
        PO["ProductionOrder / Production"]
    end

    SR -->|mirror_receipt| SS
    SW -->|_execute_withdrawal: move_serials| SS
    SS --> BAL
    EMP --- BAL
    MW -->|_deduct_spawn_if_provided| SM
    MW --> SU
    SU -.links.-> PO
    SB -.custody of.- SS
    SW -. issues bottle .-> SB

    classDef doc fill:#ffe,stroke:#cc6
    classDef led fill:#eef,stroke:#66c
    class SL,SR,SW,SB,SU doc
    class SS,SM,BAL led
```

Integration points that matter:

1. **Same locations, same ledger.** A withdrawal moves spawn serials into the **employee's location** — the *exact* location model production uses for picking-to-personal-site. A worker's "my stock" (`_my_stock`) is just their ledger holdings, spawn included. No spawn-specific inventory store.
2. **Consumption ties to the order.** When a worker records output in `mywork`, `_deduct_spawn_if_provided` consumes spawn from their location *and* writes a `ProductionSpawnUsage` row keyed to the production / order / extra-item — so cost & traceability flow into the normal production reporting.
3. **One bridge, one direction.** `spawn_ledger_bridge` is the only translation layer: `resolve_spawn_item` (name → WIP/SERIAL Item) and `mirror_receipt` (receipt qty → serials). Withdrawal, consume, return now go straight through `stock_service.move_serials`.

---

## ⚠️ Known debt — `SpawnLot` is still the legacy LAB module

**RESOLVED (2026-07):** cultivation IS now a `LAB`-stage `ProductionRun` — `SpawnLot`/`SpawnLotItem` and `/api/spawn-lots` are retired, serials mint at the LAB floor via lot-finalize ([[ADR-014 — Spawn Cultivation Is a LAB Run; Serial WIP Output Is Lot-Finalized|ADR-014]], built). The receipt / withdrawal / bottle / usage tables remain the legitimate document & custody layer. Orchestration on top: LAB work is ordered through a **LabOrder** (demand ref), runs open only at the LAB module's console — [[ADR-018 — LAB Work Is Ordered Through a LabOrder; Gated Stages Cannot Be Opened Directly|ADR-018]].

---

## Code map

- **Models:** `app/con_sqlalchemy.py` → `SpawnLot`, `SpawnLotItem`, `SpawnReceipt`, `SpawnReceiptItem`, `SpawnWithdrawalRequest`, `SpawnEmployeeBottle`, `ProductionSpawnUsage`
- **Bridge:** `app/services/spawn_ledger_bridge.py` (`resolve_spawn_item`, `mirror_receipt` only — withdrawal/return/damage go straight through `stock_service.move_serials`)
- **Cultivation:** `app/services/spawn_lot_service.py` + `app/controllers/spawn_lot_controller.py` (`/api/spawn-lots`)
- **Receipt:** `app/services/spawn_receipt_service.py` + `spawn_receipt_controller.py` (`/api/spawn-receipts`)
- **Withdrawal + balance + bottles:** `app/services/spawn_withdrawal_service.py` + `spawn_withdrawal_controller.py` (`/api/spawn-withdrawals/*`, incl. `qr-request`, `my-bottles`, `bottle/<serial>/resolve`)
- **Consumption in production:** `app/controllers/mywork_controller.py::_deduct_spawn_if_provided` → `spawn_withdrawal_service.adjust_spawn_balance(action="PRODUCTION")`
- **Ledger:** `app/services/stock_service.py` (`move_serials`, `on_hand`), models `StockSerial` / `StockMovement`

See [[Production Stage Flow]] for how stages/runs/ledger connect in the wider production system.
