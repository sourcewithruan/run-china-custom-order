---
form: prototype
form_version: "0.5"
order_id:
applies_to: prototype
---

# Step 3. Prototype approval

What is required stands in `1-spec.md`, section 3.

## 1. Agreed before it is made

| Point | Agreed | Source |
|---|---|---|
| Who measures, with which tools | | |
| Pieces made, pieces measured | | |
| If it fails: what happens, who pays | | |
| Days to report faults after arrival | | |

## 2. Round 1

| Point | Value |
|---|---|
| Piece, made by, method and material | |
| Spec revision | |
| Report: file, date, who measured | |

| ID / 编号 | Reading / 实测 | Tool / 量具 | Result / 结果 |
|---|---|---|---|
| C-height | | | |
| A1 to A5 | | | |

| Decision | Value |
|---|---|
| `ACCEPTED`, `ACCEPTED WITH NAMED FAULTS`, `REJECTED` or `NONE` | log |
| Failed and open lines, shown to the buyer on | |
| Faults accepted by name, and how far | |
| Covers: company, method, material, revision, pieces | |

## 3. Leaving this step

| Condition | Met | Evidence |
|---|---|---|
| 3.1 Pieces marked, with maker, method, revision | | |
| 3.2 Every line judged | | |
| 3.3 No `C` line failed, or the fault accepted by name | | |
| 3.4 Other failed and all open lines shown before 3.5 | | |
| 3.5 Buyer confirmed in writing | | log |
| 3.6 What the approval covers is written | | |

---

## How to fill in this form

This part is not copied into a filled form.

**One form for all rounds.** For a new round, copy section 2 below the last one and change the number. Never change an older round. A round begins when a piece was made, repaired or altered. Only the lines that were measured again get a row. For the rest write one row: `all others: as round 1`. This is allowed only for a line that the repair or the change cannot have touched. Fit, assembly and function are always judged again.

Use `forms/4-production.md` to record the start of production and the inspection of each batch.

**Rows.** One row for each `C` line and round. Pieces, parts and equal features share it: how many were measured out of how many, then the lowest and the highest reading: `16 of 16: 6.12 to 6.17 mm`. **Only a feature that is `FAIL` or `OPEN` gets a row of its own,** named by its place: `C-hole, J7`. The shared row then covers the others. The single readings stay in the report.

**Results.** `PASS`, `FAIL` or `OPEN`. No reading, or no usable tool, means `OPEN`. A reading exactly at the limit passes. A reading that is closer to the limit than the error of the tool is `OPEN`: measure again with a better one. Judge from the readings, not from the words "all pass" in a report.

**The `A` lines** are not critical. Lines that pass share one row, such as `A1 to A5 | PASS, as in report 1`. A line that fails or is open gets its own row.

| ID | Line | 检查项 |
|---|---|---|
| A1 | Quantity and parts | 数量与零件 |
| A2 | Material | 材料 |
| A3 | Color and finish | 颜色与表面 |
| A4 | Fit and assembly | 配合与装配 |
| A5 | Function and firmware | 功能与固件 |

Damage of the packaging is checked on arrival, in form 5.

**Marks.** Pieces are 1, 2, 3. A repaired piece gets a new mark, such as 1R, and starts without readings.

**The decision.** Show the buyer the failed and the open lines first. A later approval that names the piece or the round then covers the open lines too. They stay `OPEN` here and go on the open list. A `C` line that is `FAIL` needs a yes of its own. A general "looks good" does not accept a fault that was not mentioned.
