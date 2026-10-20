# Release Test Plan — 2026-07-27

#module/production #module/stock #status/active

Manual test plan for the batch of fixes from [[Extensibility Audit — 2026-07-26]] Track A, [[ADR-024 — FG Assignment and Posting Key on the Run, Not the Order]], and the frontend follow-ups. Written for a **user testing the app**, not for a developer reading code.

> **Nothing on screen has been visually verified.** `lalil-web` has no test runner and CI never runs `tsc`, so every frontend change was checked by compiler and code review only. Layout problems are most likely in the two new/changed screens: the stage form and the plan worksheet.

**Two changed screens carry most of the risk:** the stage create/edit form, and the new plan worksheet at ยืนยันแผน.

---

## Priority — do these five first

| # | Test | Why |
|---|---|---|
| **0** | **Run the migrations first** — `alembic upgrade head` | Without it **every MRP read fails**. Not optional, not last. |
| **35** | A second plan must not take stock the first one reserved | The bug this release exists to fix |
| **29/30** | Packed stock sits in พื้นที่รอจัดส่ง and leaves only at delivery | Stock used to vanish at packing |
| **B5** | Assign an order with several products to one worker | Used to fail outright |
| **E1** | The plan worksheet appears at ยืนยันแผน and your numbers stick | Whole new feature |
| **F20** | Cost report for a past month | Historical numbers move |

---

## A. Production stages (admin)

1. **Create a stage.** You now choose one **"ประเภทขั้นตอน"** instead of two dropdowns. Both options must save. *Previously, creating a stage without touching the dropdowns always failed.*
2. Choose **ฟลอร์รวม** → a floor picker appears. Choose **โซนพนักงาน** → it disappears.
3. **Rename an existing stage** (LAB / PREPARING / PRODUCTION) → saves normally.
4. **Look for an orange "ตั้งค่าไม่รองรับ" badge** on any stage card. If present, open it: expect a warning that saving converts the stage, and that produced stock will land somewhere different afterwards.
   ⚠️ **Do not convert a stage that has jobs in progress.** Finish them first.

## B. Planning and assigning

5. **⭐ Assign an order containing several different products to one worker.** **This used to fail** with *"พบรอบผลิตซ้ำสำหรับรายการนี้"*, and because assignment is a batch, it took the whole batch with it. It must now assign cleanly.
6. **That worker's workload number must be unchanged** from what you'd expect. Splitting an order across products must not inflate or shrink it.
7. **The employee summary strip should show "· N ออเดอร์"** beside the workload. It previously showed nothing at all.
8. **A LAB row in the plan worksheet** must show a lock and *"สั่งผ่าน Lab Order"*, have **no editable produce box**, and be excluded from the "จะสร้าง N รอบ" count. *It was previously editable and counted, then silently skipped when runs were created.*

## C. Worker app — my jobs

9. **⭐ Open MyWork as the worker from test 5.** A multi-product order must appear as **ONE card**, not one per product. Each product line shows its own target and its own progress.
10. **A delivered job must sit in "เสร็จแล้ว"**, not in the pending list. Check the pending count drops accordingly.
11. **Scan the QR of a finished or delivered job** → it must be recognised, not *"ไม่พบงานที่มอบหมายให้คุณ"*.

## D. Materials and picking

12. **On a โซนพนักงาน stage — everything must behave exactly as before.** This is the main regression check for the whole batch.
13. **On a ฟลอร์รวม stage**, the home card's shortage count and the job's material screen must **agree**. They previously contradicted each other for the same materials.
14. **⭐ Raise a material request on a ฟลอร์รวม job, approve it, then reopen the job.** The materials must now show as available. *Previously the stock was delivered to the worker's own zone while the job looked for it on the floor, so it still read "ขาด" after the request was fulfilled.*
15. **If a worker has jobs on both kinds of stage** and taps เบิกทุกงาน, expect a message asking them to request per job. That is intended — one request can only deliver to one place.
16. **The material screen should name where to collect from** when it isn't the worker's own zone.

## E. Planning the quantities (new)

17. **⭐ On a DRAFT production, press ยืนยันแผน.** A worksheet must open **before** anything is saved, listing what will be produced with **editable quantities**. *Previously you got a plain confirmation box and the system decided every quantity itself.*
18. **Change a quantity, then confirm.** The created run must match **your** number, not the suggested one. *This is the part that was silently broken until today — worth checking carefully.*
19. **Open the worksheet, change nothing, confirm** → same result as before this release.
20. **Cancel out of the worksheet** → nothing is created, the production stays DRAFT.
21. **A row that already has a run** must be locked, and must not be counted in the create total.
22. **New:** if a row's remaining quantity is zeroed out, ยืนยันแผน is now **blocked**. It used to always be clickable. Confirm this reads sensibly rather than looking like a stuck button.
23. **After confirming**, the same worksheet is still reachable and still tops up runs as before.

## F. Costs and reports ⚠️

24. **Open a cost report for a past month and compare with a figure you recorded earlier.** Labour costs **will rise** on stages that previously showed zero, and items made from spawn/serial stock now carry real cost.
    **This is intended — the old numbers were wrong** — but it changes history. Tell whoever owns those numbers *before* they notice.

## H. Stock actually moves now ⚠️ NEW — the biggest change in the release

Until this release, a packed order's stock **vanished from the ledger at packing** and reappeared nowhere. It now travels: floor → พื้นที่รอจัดส่ง (TRANSPORT) → out.

29. **Pack an order, then look at stock for that product.** It should now show a quantity sitting in **พื้นที่รอจัดส่ง** — packed, not yet gone. Previously it disappeared entirely at this point.
30. **Deliver it.** Only now should it leave stock, and only from พื้นที่รอจัดส่ง.
31. **Check that staged stock is not offered to a new plan.** Create a production for the same product while an order sits packed-but-undelivered — MRP must not count the staged goods as available.
32. **Store an extra.** Its stock should move into the **main warehouse**, not พื้นที่รอจัดส่ง. Extras are kept, not delivered.
33. **A production with several orders should now reach the final step** when all of them are packed. Previously it never did.

## I. Reserving stock instead of producing it ⚠️ NEW

When MRP sees you already have enough stock, it no longer just declines to plan — it **claims** the stock.

34. **Confirm a plan for a product you already hold enough of.** No production round should be created, and the stock should move into **จองให้ความต้องการผลิต** (COMMITTED).
35. **Then plan a second production for the same product.** It must **not** offer you the reserved units. *This is the bug this release exists to fix: previously the second plan quietly took the first one's stock and the first order was left with nothing to make and no warning.*
36. **Confirm the same plan twice** → no double reservation.
37. **Remove that order line from the plan, or delete the production** → the reserved stock returns to the main warehouse.
38. **Pack the reserved order** → the reservation clears and the goods stage for delivery as normal.
39. **New screen:** reservations for a production are visible at `GET /api/production/<id>/reservations`.
40. **UX change worth noting:** the manual "เบิกจากสต๊อก" button on the demands panel now takes effect **immediately** instead of waiting for approval. Intended — a reservation that waits for approval reserves nothing.

## G. Must look identical (regression)

25. A single-product order end to end: plan → assign → produce → pack → deliver.
26. Extras: create, produce, store.
27. Goods receipt, purchase orders, stock adjust, stock transfer.
28. The LAB order flow.

---

## Known, already understood — not bugs

- **A product showing "มีรอบแล้ว"** means a run genuinely exists for it. ยืนยันแผน creates runs by design ([[ADR-008 — Iterative Planning Runs on a Draft-Phase Production]]).
- **A product with plenty of stock still getting a run.** MRP nets against *available* stock, not physical — stock already promised to other open orders is not available. 26 on the shelf with 26 promised means 0 available.
- **`production_id` 38 has an order line with no run.** Its stock coverage was taken by a later production. Known, understood, and deliberately not backfilled — see [[ADR-025 — Stock Coverage Is a Promise; It Must Be Reserved by a Pick, Not Merely Netted]].

## Related

[[Extensibility Audit — 2026-07-26]] · [[Extensibility Fix Plan]] · [[ADR-024 — FG Assignment and Posting Key on the Run, Not the Order]] · [[ADR-025 — Stock Coverage Is a Promise; It Must Be Reserved by a Pick, Not Merely Netted]]
