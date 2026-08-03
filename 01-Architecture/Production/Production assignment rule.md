# Production assignment rule

#module/production

The rule both [[ADR-005 — Demand Is the Fulfilment Account; Runs and Picks Are Contributions]] and [[ADR-007 — Planning Is Iterative Until a Line Is Exercised; the Exercised Lock]] cite — finally written, and updated by [[ADR-009 — Assignment Targets the Run, the Production-Layer Unit of Work]].

## The rule

**A worker is assigned to a run — the production-layer unit of producible work — not to the order/extra.** ([[ADR-009 — Assignment Targets the Run, the Production-Layer Unit of Work]].)

- The run is the unit of work ([[ADR-001 — Production Run Is the Production Ledger]]: "one run = one unit of producible work — per-order FG, per-extra FG, or per-stage WIP"). Assignment names *who does this unit*: `ProductionAssignment.run_id`.
- **FG runs** resolve their order via `run → demand → order/extra`, so the order-centric layer (MyWork, scan token, job ticket, packing, delivery) keeps working — it reads the order *through* the run.
- **WIP runs** are assigned directly; their (aggregate) demand carries no order ref, so there is nothing else to key on.

## Why not the order/extra (the prior premise)

The original design keyed assignment on `production_order_id` / `extra_item_id`. That held only while the assignable set was PRODUCTION-stage FG, where MRP emits **one run per order-line / per extra** (1:1, so order-keying and run-keying were isomorphic). WIP runs — `FLOW_OPERATOR`, aggregate, order-less — were never assigned, so the 1:1 was never tested.

**Worker-assigned WIP breaks that.** A WIP run cannot be named by an order key (no order ref exists on its demand), so order-keying is not merely the wrong end — it is *inexpressible* for WIP. Assignment therefore targets the run. See [[ADR-009 — Assignment Targets the Run, the Production-Layer Unit of Work]] for the full decision + migration phasing.

## Workload split (unchanged)

Within the produce stage, work is split **per run, by workload** (difficulty-weighted qty), not batched — and runs/assignments display per their order for FG. Moving the key from order to run does not change how workload is distributed.
