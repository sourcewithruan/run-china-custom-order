---
form: order
form_version: "0.5"
order_id:
product:
size: small
revision_in_force: none
current_step: 1
updated: YYYY-MM-DD
newest_message_read: YYYY-MM-DD
---

# Order file

## 1. Now

| Field | Value |
|---|---|
| Next action | |
| Who has to act, since when | |

## 2. People

| Role | Name, company | Contact on file, since |
|---|---|---|
| Buyer, the only one who approves | | |
| Supplier, responsible for the product | | |

## 3. Steps

| Step | State | Revision | Cleared on | Approval | Still open, or gap |
|---|---|---|---|---|---|
| 1 Spec | open | | | log | |
| 2 Quote | not started | | | log | |
| 3 Prototype approval | not started | | | log | |
| 4 Production | not started | | | | |
| 5 Delivery | not started | | | log | |

## 4. Revisions

| Revision | Date | Old value, new value | Steps reopened | Buyer approved | Supplier confirmed |
|---|---|---|---|---|---|
| | | | | log | log |

## 5. Open points

| No. | Where | What is open, and what suppliers are asked to assume | Critical | Who, by when | Settled |
|---|---|---|---|---|---|
| 1 | | | | | |

## 6. Money

| For what | Amount and currency | Due when | Payee, last four digits | Stops clear | Paid on |
|---|---|---|---|---|---|
| | | | | log | |

## 7. Dates

| Event | Promised, on which day | Actual |
|---|---|---|
| Prototype ready | | |
| Goods picked up | | |
| Arrived | | |

## 8. Log

| No. | Date | Who | Exact words, or act | Had been shown | Changes |
|---|---|---|---|---|---|
| 1 | | | | | |

---

## How to fill in this form

This part is not copied into a filled form.

Read the order file first, update it last. It is private.

**Front matter.** `order_id`: the date of the buyer's first message and the short name the buyer uses for the product, in lower case, such as `2027-01-31-desk-lamp`. `size`: `small` for 1 to 20 finished units, otherwise `full`. `revision_in_force`: `none` until the buyer has approved one. `current_step`: the lowest step that is `open` or `reopened`, and `finished` when there is none.

**States.** `not started`, `open`, `cleared`, `cleared with gap`, `reopened`, `not needed`. A gap is written with its condition: `3.4: C-weight not shown before the approval, open point 7`. If the prototype is the whole order, mark step 4 `not needed`.

**Open points.** One list for all steps. Numbers are never used twice. `Critical` is `no`, or `yes` with one word: `C line`, `payee`, `law`, `safety`, `cost`. A settled point stays in the list with `log` and the number, or the date. Do not list what was asked and answered on the same day.

**Money.** One row for each payment to be made. A request that was refused stands in the log. Never write a full account number.

**Contact on file, since.** The phone number you had before any change. The money stops need it.

**Log.** Only added to, never rewritten. One row for each of these, and nothing else:

- a yes, a no or a confirmation, also a yes that does not count, with the reason in the last column
- a promise that the order rests on
- a payment, a pickup, an arrival
- a stop, and what ended it

A message that only brings a file, a price or a reading gets no row: the file is in `messages/`, and the values are in the form. Quote the sentence that decides, not the whole message, in the original language. Two messages that belong together, such as a price and its acceptance on one day, are still two rows, because two people said them.
