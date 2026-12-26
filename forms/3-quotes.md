---
form: quotes
form_version: "0.4.1"
order_id:
spec_revision:
quantity:
compare_currency:
exchange_rate:
---

# Step 3. Quotes

## 1. Terms

| | A | B | C |
|---|---|---|---|
| Company, and its role: agent, factory or trader | | | |
| Newest quote: date, file | | | |
| Revision and quantity it answers | | | |
| Trade term and place | | | |
| VAT: 含税, 不含税 or export price | | | |
| Valid until | | | |
| Lead time, and the day it starts | | | |
| Payment terms | | | |
| Left out of the price, in its words | | | |
| If the prototype fails | | | |
| Spec lines that are not OK, or not answered | | | |
| `C` lines written back by value. Covered only by naming the revision | | | |

## 2. Cost lines

| Line | Cost | A | B | C |
|---|---|---|---|---|
| L1 | Tooling, molds, setup, programming, fixtures | | | |
| L2 | Prototype, if priced apart | | | |
| L3 | The product: parts, making, finish, assembly | | | |
| L4 | Test and inspection | | | |
| L5 | Packaging | | | |
| L6 | Freight to the door, with insurance | | | |
| L7 | Customs entry | | | |
| L8 | Duty and import tax | | | |
| L9 | Agent or service fee | | | |
| L10 | Payment fee that the supplier adds | | | |
| | **Known total for the order** | | | |
| | Unknown lines | | | |
| | **Landed total**, or `UNKNOWN` | | | |

What this comparison can say, and what it cannot yet:

## 3. Who does the work, for the chosen quote

| Job | Company and city | Source, or refusal in writing |
|---|---|---|
| Responsible for the finished product | | |
| | | |

Full Chinese name and address of the payee:

## 4. Accepted price, and later changes

| Date | Revision | What changed | Old total | New total | Log |
|---|---|---|---|---|---|
| | | first acceptance | | | |

## 5. Leaving this step

| Condition | Met | Evidence |
|---|---|---|
| 3.1 Same revision and quantity | | |
| 3.2 Every cost line has an entry | | |
| 3.3 Lines answered, `C` values written back, no critical point open | | log |
| 3.4 Trade term, importer, entry, higher duty | | form 5, part A |
| 3.5 One responsible company, each job named | | |
| 3.6 Judging and failure terms agreed | | form 4, section 1 |
| 3.7 Buyer chose, supplier confirmed | | log |
| 3.8 Money stops clear | | log |

---

## How to fill in this form

This part is not copied into a filled form.

**One column for each company.** The letters follow the order in which the buyer or the order file first named the companies, and they do not change. A newer quote replaces the values of the old one, in the cell itself and in the total. A later mail with one new price replaces that one cell and the total. The old words stay in `messages/`. Never show one supplier the price or the name of another.

**What a cost cell holds**

| Entry | Meaning |
|---|---|
| `45.00` | The amount for the whole order, in the compare currency. Another currency follows in brackets: `114.29 (RMB 800)` |
| `62.00 + 28.00 = 90.00` | Several amounts of the quote belong to this line |
| `in L3` | Included, and the supplier's words say so. The amount stands in the line named |
| `-` | The order does not have this cost, or the supplier has said that nothing is added |
| `UNKNOWN` | Nobody has said. An empty cell is not allowed |

**Where an amount goes**

1. To the line that its words name. Circuit board, parts, panels, soldering and assembly are all L3.
2. **One amount for several lines** goes whole to the line with the lowest number. The others get `in Lx`. "Customs entry and duty 59.00": L7 is 59.00, L8 is `in L7`. "Firmware loading and USB test": L4. Do not split an amount yourself.
3. **One price for everything**, such as "to your door, duty included", goes to L3. The lines that its words cover get `in L3`. A line that they do not cover is `UNKNOWN`. "To your door" covers L6, "DDP" covers L6, L7 and L8.
4. If the order is only the prototype, its price is in L3 and L2 is `-`.
5. L9 and L10 are `-` when the company gives a price to the door and names no such fee. Otherwise they are `UNKNOWN`.
6. When insurance is not mentioned, write it into the row "Left out of the price". It does not make L6 unknown.
7. A price given for another quantity does not count. Ask.
8. A total does not answer for a cost that the quote never mentions. No word about setup or tooling: L1 is `UNKNOWN`, not `-`.

Fees of the buyer's own bank are not a cost line. They stand in form 5, part C.

If a line is `UNKNOWN`, say how large it would have to be to change the order of the quotes.

**Spec lines.** List only the ones that are not a plain OK. A choice that the sheet allows is a plain OK.

**Section 3.** One row for each job: the bare boards, each kind of made part, assembly, final test. Jobs of the same company share a row. For an agent, add one row: whether it takes a commission from the companies above, and whether the buyer sees their quotes.
