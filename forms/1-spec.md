---
form: spec
form_version: "0.4.1"
order_id:
revision:
date: YYYY-MM-DD
replaces:
---

# Step 1. Spec sheet

## 1. Lines

| # | Item | Value | Source |
|---|---|---|---|
| 1 | Project name | | |
| 2 | Sheet version and date | | |
| 3 | What it is and how it is used | | |
| 4 | Files and revision | See section 2 | |
| 5 | If files disagree, which one wins | | |
| 6 | Quantity now, and possible later quantity | | |
| 7 | Material and grade | | |
| 8 | Color and surface finish | | |
| 9 | Critical dimensions and tolerances | See section 3 | |
| 10 | Parts supplied by buyer | | |
| 11 | Assembly scope | | |
| 12 | Firmware loading | | |
| 13 | Tests before shipping | | |
| 14 | Substitutions allowed | | |
| 15 | Packaging | | |
| 16 | Delivery country and postal code | | |
| 17 | Needed by | | |
| 18 | Who handles duties and customs | | |
| 19 | If it fails inspection | | |
| 20 | Cables and connectors: pin order, total length, length outside the case | | |
| 21 | Screws and small parts: type, length, quantity | | |

Left out:
Processes this order needs:

## 2. Files

| File | Revision | What it defines | Opened |
|---|---|---|---|
| | | | |

## 3. Critical lines

| ID | From line | Feature, on which parts, how many | Required | Allowed | Tool or method |
|---|---|---|---|---|---|
| C-height | | | | | |

## 4. Checks

| Result | Lines, by number |
|---|---|
| Settled | |
| Partly settled or missing, with the number of the open point | |
| Does not apply, or not yet | |

## 5. Leaving this step

| Condition | Met | Evidence |
|---|---|---|
| 1.1 One revision, files named | | |
| 1.2 Every line has value and source | | |
| 1.3 Lines checked for open points | | |
| 1.4 No contradiction, or it is said which file wins | | |
| 1.5 Critical points settled, or asked the same way of all | | |
| 1.6 Buyer approved, after seeing open points and `C` lines | | log |

---

## How to fill in this form

This part is not copied into a filled form.

**Lines.** The numbers are those of the sheet for suppliers, `references/public-templates/spec-sheet.md` in the kit. Name parts inside the value: "top panel: clear; bottom panel: black". The process goes into the line under the table, and it is a proposal unless the buyer requires it. Open points stand in `order.md`, section 5, not here. For a quote the country and the postal code are enough.

**A later revision** holds only the lines, files and `C` lines that changed, and one sentence: `All other lines: as 1-spec-v1.md`. The revision's name is the one the buyer or the files use, otherwise `v1`, `v2`, `v3`.

**Files.** `Opened` is `yes`, `no` or the reason. When a file goes to several suppliers and you can calculate its SHA-256, add it under the table: it shows later that all of them used the same file.

**Critical lines: which ones.** Go through the lines of section 1 in this order and make one `C` line for each of these. Nothing else becomes a `C` line.

1. Lines 7, 8, 9, 20 and 21, from top to bottom: each value with a limit, that is a tolerance, a lowest or a highest value. Also each dimension in line 9 without a limit, and the thickness of a sheet or panel, whichever line names it. Its `Allowed` is then `UNKNOWN`, and every supplier is asked for its own tolerance. A cable length without a limit is not a `C` line. If a part has to be made and neither line 9 nor a file gives its dimensions, that is one critical open point, marked `C line`, and the list of `C` lines is not finished.
2. Line 13: each thing that can pass or fail by itself. "Each fader sends 0 to 127. No fader rubs. A plug fits every jack" makes three.
3. Each safety or legal requirement that the sheet names, such as a protected mains part.
4. Each further point that the buyer calls critical, or without which the buyer says it does not work.

**Critical lines: how many rows.** One value is one row. The same value on several parts, or on several equal features, is still one row: "screw holes, both panels, 8 each". Whatever can fail by itself has its own row: length and width, size and polarity of a connector, marks on visible faces and marks on hidden ones. Material, color, grade and firmware version without a limit are not `C` lines. They are judged as `A` lines in form 4. On a part that gets a coating, write `before coating` or `after coating` in the feature.

**Critical lines: names.** The ID is `C-` and one of these words, if one fits. Otherwise take one plain word from the sheet.

- Size: `thickness`, `length`, `width`, `height`, `depth`, `hole`, `distance`, `radius`, `angle`, `thread`, `weight`
- Surface: `coating`, `marks-visible`, `marks-hidden`
- Cable and power: `cable`, `connector`, `polarity`, `voltage`, `current`
- Use: `fit`, `stability`, `temperature`, `run-time`, `output`, `noise`

If two lines would get the same name, both also get the part, as the sheet calls it: `C-hole-top-panel`, `C-hole-bottom-panel`. A name does not change in a later revision, and it is never used for another feature: there only the new line gets the part. An order that began with C1, C2, C3 keeps those.

**Checks.** When the lines are filled in, go through all 21 again with the files open, and put each line number in one row of section 4.

- Settled: the value can be used as it stands, and its source is named.
- Partly settled or missing: the value is `UNKNOWN`, it covers only some of the parts, or two files give different values. Write both values down. Do not choose one and do not fill in a usual value.
- Does not apply, or not yet: the line is left out, or it depends on a process that nobody has chosen.

Each partly settled or missing line gets a number in `order.md`, section 5, with the question for the suppliers.
