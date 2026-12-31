---
form: production
form_version: "0.5"
order_id:
applies_to: batch
---

# Step 4. Production

## 1. Start of production

| Point | Value |
|---|---|
| Batch ID and quantity | |
| Spec revision | |
| Written prototype approval (3.5), pieces or round | log |
| Company, method and material covered (3.6) | |
| Start date | |

## 2. Batch inspection, round 1

| Point | Value |
|---|---|
| Batch ID | |
| Pieces inspected out of total | |
| Piece marks | |
| Report: file, date, who measured | |

| ID / 编号 | Reading / 实测 | Tool / 量具 | Result / 结果 |
|---|---|---|---|
| C-height | | | |
| A1 to A5 | | | |

| Buyer's decision on the batch inspection (5.4) | Value |
|---|---|
| `ACCEPTED`, `ACCEPTED WITH NAMED FAULTS`, `REJECTED` or `NONE` | log |
| Failed and open lines, shown to the buyer on | |
| Faults accepted by name, and how far | |
| Covers: company, method, material, revision, pieces | |

## 3. Leaving this step

| Condition | Met | Evidence |
|---|---|---|
| 4.1 Production starts only after 3.1 to 3.6, including the buyer's written approval in 3.5 | | log |
| 4.2 Batch inspected on the `C` lines | | report |

---

## How to fill in this form

This part is not copied into a filled form.

For a prototype-only order, mark step 4 `not needed` in `order.md`. For each batch, record the start and inspection rounds together. Use the inspection method agreed for the order. For a small order, measure every piece on every `C` line.

Follow the instructions in `forms/3-prototype.md` for rounds, piece marks, readings, tools, results, failed and open lines, and decisions. Keep the individual readings in the batch report.

Use the inspection record for the shipment check in 5.1. Link the decision to the buyer's written acceptance in the log for 5.4. Release for pickup remains a separate decision under 5.5.
