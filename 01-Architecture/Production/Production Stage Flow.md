# Production Stage Flow

> How the stage concepts and modules connect. Companion to [[Production Stage Model]].

---

## 1. Concept map — what each stage field controls

```mermaid
flowchart TD
    Stage["t_production_stage (a row)"]

    Stage --> EF["execution_flow<br/><b>CODE</b> — DISPATCH (who works the run)"]
    Stage --> LM["location_mode<br/>data — 1 of 3 resolvers"]
    Stage --> RI["required_input<br/>data — MACHINE / EMPLOYEE / none"]
    Stage --> PF["produce-form (what's captured)<br/>DERIVED data — output + material tracking_mode"]
    Stage --> DISP["executor_key / route / name / icon<br/>pure display data"]

    EF --> OPERATOR["OPERATOR = SHARED_FLOOR → worked at console by anyone, lots, finalize<br/>(production_lot_service)"]
    EF --> WORKER["WORKER = ASSIGNED → run assigned to a worker, self-scan via mywork, produced derived"]
    EF --> FUTURE["new dispatch… (future = new code)"]:::future

    LM --> POOL["POOL → shared floor (FLOOR-code)"]
    LM --> EMP["EMPLOYEE → worker's location"]
    LM --> WH["WAREHOUSE → WH-MAIN"]

    RI --> ENF["enforced on produce<br/>(stage_catalog.required_input_fields)"]
    DISP --> FE["FE label / link only<br/>(production_executors echoes row)"]

    classDef future fill:#fee,stroke:#c66,stroke-dasharray:5 5
```

**Only `execution_flow` decides behavior in code.** The rest is data (with bounded, code-backed menus for location_mode and required_input).

---

## 2. Run lifecycle — create → resolve → flow → ledger

```mermaid
flowchart TD
    A["Item.production_stage_id"] --> B["create_run(stage? | item's stage)"]
    B --> C["stage_catalog.resolve() → stage row"]
    C --> D["working_location_for_stage(stage, employee)"]

    D --> D1{location_mode}
    D1 -->|POOL| P1["ensure_pool_location → FLOOR-code"]
    D1 -->|EMPLOYEE| P2["employee location (else WH-MAIN)"]
    D1 -->|WAREHOUSE| P3["WH-MAIN"]
    P1 & P2 & P3 --> WL["run.working_location_id = the pool"]

    WL --> PICK["PickingRequest → pool<br/>(production_pick_service)"]
    PICK --> FLOW{execution_flow}

    FLOW -->|OPERATOR = SHARED_FLOOR| L1["operator adds lots → start (issue inputs)<br/>→ complete (produce slice)<br/>→ complete_run FINALIZES (produced stored)"]
    FLOW -->|WORKER = ASSIGNED| L2["assigned worker scans via mywork<br/>→ produced DERIVED from the ledger"]

    L1 & L2 --> CAP["produce-form (Axis B): capture consumed material lot/serial<br/>(per material tracking_mode) on the CONSUME leg"]
    CAP --> TM{item.tracking_mode}
    TM -->|SERIAL| S1["receive_serials → StockSerial"]
    TM -->|LOT / BULK| S2["produce → StockLot"]

    S1 & S2 --> LED["Unified ledger<br/>(movements ref PRODUCTION_RUN/_LOT; CONSUME legs carry material lot/serial)"]
    LED --> COST["ProductionRunCost snapshot<br/>(material + machine + labor)"]
```

Note: **serial vs lot output = `item.tracking_mode`, not the stage.** The stage's `execution_flow` decides *dispatch* (who works the run) and `location_mode` the *pool*; the **produce-form** (output shape + which consumed material lot/serial to capture) is **derived from `tracking_mode`** — the dispatch and produce-form axes are independent ([[ADR-010 — Dispatch and Produce-Form Are Orthogonal; the Worker Surface Is Run-Centric and Data-Driven]]).

---

## 3. Module integration — who calls whom

```mermaid
flowchart LR
    subgraph Data
      TPS[("t_production_stage")]
      ITEM[("m_item.production_stage_id")]
      RUN[("t_production_run.stage_id")]
    end

    subgraph Resolve
      SC["stage_catalog<br/>get_by_code / resolve / required_input_fields / is_lot_flow"]
    end

    subgraph Behavior
      LOC["location_repository<br/>working_location_for_stage"]
      PRS["production_run_service<br/>create_run / complete_run"]
      PLS["production_lot_service<br/>(OPERATOR/lots executor)"]
      PEX["production_executors<br/>(display label/route)"]
    end

    subgraph CRUD/UI
      PSS["production_stage_service<br/>list / create / update"]
      CTRL["/api/production-stage"]
      FE["StagesPage + StageFormModal<br/>CreateRunModal / ItemModal dropdowns"]
    end

    TPS --> SC
    ITEM --> SC
    RUN --> SC
    SC --> LOC
    SC --> PRS
    SC --> PLS
    SC --> PEX
    PRS --> PLS
    PRS --> LOC
    PSS --> TPS
    CTRL --> PSS
    FE --> CTRL
    FE -->|GET list| PSS
```

---

## 4. "Do I need code to add this stage?" — decision

```mermaid
flowchart TD
    Q1{"Needs a brand-new<br/>production CYCLE?"}
    Q1 -->|Yes| CODE1["CODE: new execution_flow + executor + dispatch"]
    Q1 -->|No| Q2{"Needs a new location<br/>strategy (not WH/POOL/EMP)?"}
    Q2 -->|Yes| CODE2["CODE: new location_mode resolver"]
    Q2 -->|No| Q3{"Needs a new required_input<br/>kind (not MACHINE/EMPLOYEE)?"}
    Q3 -->|Yes| CODE3["CODE: new required_input handling"]
    Q3 -->|No| DATA["✅ DATA ONLY — create in StagesPage, no deploy"]

    classDef ok fill:#efe,stroke:#393
    classDef code fill:#fee,stroke:#c66
    class DATA ok
    class CODE1,CODE2,CODE3 code
```

Most stages (assembly zone, another pool, warehouse-direct) reuse an existing flow → **data only**. Only a genuinely new cycle (the future lab service) hits the CODE path.

---

See [[Production Stage Model]] for the field-by-field detail and code-file map.
