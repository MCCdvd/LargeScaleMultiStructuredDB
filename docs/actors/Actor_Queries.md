# Actor Queries (Natural Language)

Based on `uml_farhan.mmd` and the four actors.  
MongoDB / JS versions come later.

---

## 1. Customer

**Main action:** Create order

### C1 — Create order
**Query:** Create a new order for a given customer, date, quantity, and standard product.  
**What it does:** Inserts an `Order` with `orderNumber`, `customer`, `date`, `quantity`, `expectedPallets`, `okProductsPallets` (start at 0), `status`, and `minimumPallets`. Links the order to the chosen `Standard_Product` via `Actual_Product` / `Request` as needed.

### C2 — Create request for an order
**Query:** Create the request linked to that order (requested quantity of a standard product).  
**What it does:** Inserts a `Request` with `quantity` for one `Standard_Product`, and connects it to the `Order` (`Request 0..* — 1 Order`, `Standard_Product 1 — 1 Request`).

### C3 — Get order by number
**Query:** Get my order by order number (status, quantity, expected pallets, OK pallets).  
**What it does:** Finds one `Order` by `orderNumber` and returns its current fulfillment fields so the customer can see progress.

### C4 — List my orders
**Query:** List all my orders, optionally filtered by status or date range.  
**What it does:** Returns all `Order` documents for that `customer`, with optional filters on `status` and `date`.

### C5 — Check order pallet progress
**Query:** Check how many OK pallets vs expected / minimum pallets my order already has.  
**What it does:** Reads `okProductsPallets`, `expectedPallets`, and `minimumPallets` on the order (and can recompute OK count from linked `Pallet` where `decision`/`status` is OK).

### C6 — List pallets of my order
**Query:** List the pallets that belong to my order and their status / decision.  
**What it does:** Returns every `Pallet` linked to the order (`Order comprises Pallet`), showing `palletId`, `date`, `canCount`, `status`, `decision`, and `decisionDate`.

---

## 2. Production Machine

**Main action:** Create product

### P1 — Create actual product
**Query:** Create an actual product as an instance of a standard product.  
**What it does:** Inserts an `Actual_Product` with `id` and links it to a `Standard_Product` (`Instance`).

### P2 — Link material to actual product
**Query:** Link the actual product to the material used (supplier, batch, arrival date).  
**What it does:** Creates or attaches a `Material` (`supplier`, `batch`, `arrivalDate`) to the `Actual_Product` (`MadeOf`).

### P3 — Assign product to batch
**Query:** Assign the actual product to a production batch.  
**What it does:** Links `Actual_Product` to a `Batch` (`Part of`) using the batch `number`.

### P4 — Create pallet
**Query:** Create a pallet for an actual product (date, can count, initial status).  
**What it does:** Inserts a `Pallet` with `palletId`, `date`, `canCount`, initial `status` (e.g. PENDING), empty `decision` / `decisionDate`, linked to the `Actual_Product` (`packagedIn`).

### P5 — Link pallet to order and batches
**Query:** Link a pallet to its order and to one or two batches.  
**What it does:** Connects the pallet to its `Order` (`comprises`) and to 1..2 `Batch` records, as in the UML.

### P6 — List pallets by product or batch
**Query:** List all pallets produced for a given actual product or batch.  
**What it does:** Finds all `Pallet` documents for one `Actual_Product` id or one `Batch` number.

### P7 — Material used for a product / pallet
**Query:** Get which material (supplier / material batch) was used for a given actual product or pallet.  
**What it does:** From `Pallet` → `Actual_Product` → `Material`, returns supplier, material batch, and arrival date (traceability).

---

## 3. Quality Control Machine

**Main action:** Create measurement

### Q1 — Register measurement limits
**Query:** Register the measurement limits for an actual product (machine id, UOM, acceptable and internal limits).  
**What it does:** Inserts a `Measurement` for an `Actual_Product` with `machineId`, `UOM`, `lowerAcceptable`, `upperAcceptable`, `lowerInternal`, `upperInternal` (`requires`).

### Q2 — Create sample on pallet
**Query:** Create a sample on a pallet (date and measured value).  
**What it does:** Inserts a `Sample` (`date`, `value`) linked to a `Pallet` (`checkedVia`).

### Q3 — Attach measurements to sample
**Query:** Attach one or more measurements to a sample.  
**What it does:** Links existing `Measurement` definitions/results to the `Sample` (`Sample contains Measurement`).

### Q4 — Check value against limits
**Query:** Check whether a sample value is inside the acceptable limits (and optionally inside internal limits).  
**What it does:** Compares `Sample.value` to the linked `Measurement` limits and returns pass/fail for acceptable and/or internal ranges.

### Q5 — Decide pallet OK / KO
**Query:** Set the pallet decision (OK / KO), decision date, and update pallet status.  
**What it does:** Updates `Pallet.decision`, `decisionDate`, and `status`. If OK, the order’s `okProductsPallets` can be increased.

### Q6 — List samples and measurements of a pallet
**Query:** List all samples and measurements for a given pallet.  
**What it does:** Returns every `Sample` on that pallet and each linked `Measurement` (machine, UOM, limits, values).

### Q7 — List KO pallets to recheck
**Query:** List all KO pallets that still need recheck.  
**What it does:** Finds pallets where `decision`/`status` is KO so QC can sample again and decide again.

---

## 4. Manager

**Main action:** Queries (read / analytics)

### M1 — Order progress overview
**Query:** List all orders with progress: expected pallets vs OK pallets vs minimum pallets.  
**What it does:** Returns every order with `expectedPallets`, `okProductsPallets`, and `minimumPallets` for a production dashboard.

### M2 — Orders below minimum
**Query:** Find orders that are below the minimum OK pallets.  
**What it does:** Filters orders where `okProductsPallets < minimumPallets` (at risk / incomplete).

### M3 — Pallet counts by status
**Query:** Count pallets by status (PENDING / OK / KO) for a date range or for one order.  
**What it does:** Aggregates pallets grouped by `status`/`decision`, optionally filtered by `date` or `orderNumber`.

### M4 — Full pallet traceability
**Query:** Trace a pallet end-to-end: order → actual product → material → batch → samples → measurements → decision.  
**What it does:** Follows UML links from one `palletId` and returns the full chain for audits / certificates.

### M5 — Out-of-limits results
**Query:** Show measurement results that fall outside acceptable limits (or outside internal limits).  
**What it does:** Finds samples/measurements where `value` is outside `lowerAcceptable`/`upperAcceptable` (or internal limits).

### M6 — Standard product performance
**Query:** For a standard product, list actual products, related orders, and OK/KO pallet counts.  
**What it does:** From one `Standard_Product`, lists its `Actual_Product` instances, linked orders, and pallet OK/KO totals.

### M7 — Material / supplier impact
**Query:** For a material supplier or material batch, list the actual products and pallets made from it.  
**What it does:** From `Material.supplier` or `Material.batch`, finds related `Actual_Product` and `Pallet` records (supplier quality tracking).

### M8 — Daily production summary
**Query:** Daily production summary: pallets created, cans produced, OK vs KO decisions.  
**What it does:** Aggregates by day: number of pallets, sum of `canCount`, and counts of OK vs KO decisions.

### M9 — Machines with out-of-limits measures
**Query:** Find which machine recorded measurements that went out of limits.  
**What it does:** Groups failing measurements by `machineId` to spot problematic machines.

### M10 — Order fulfillment view
**Query:** Order fulfillment view: request quantity vs order quantity vs cans already packed in OK pallets.  
**What it does:** Compares `Request.quantity`, `Order.quantity`, and the sum of `canCount` on OK pallets for that order.

### M11 — History of % OK pallets per customer
**Query:** History of the percentage of pallets sent that were within limits for a specific customer.  
**What it does:** For one `Order.customer`, over a time window (day / week / month): takes all pallets linked to that customer’s orders, counts how many were decided OK (within limits) vs total sent, and returns the OK percentage trend plus expected vs OK pallet progress over time. Uses `Order` → `Pallet` (`status` / `decision` / `decisionDate`) and optionally `Sample` / `Measurement` to confirm within-limits.

---

## Mapping to UML (quick)

| Actor | Main classes touched |
|--------|----------------------|
| Customer | `Order`, `Request`, `Standard_Product`, `Pallet` (read) |
| Production Machine | `Actual_Product`, `Material`, `Batch`, `Pallet`, `Standard_Product` |
| Quality Control Machine | `Measurement`, `Sample`, `Pallet` |
| Manager | All classes (mostly read / aggregate) |

---

## Suggested next step

Turn each natural-language query into a MongoDB / JavaScript query, with collection shape justified by this UML.
