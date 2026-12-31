---
form: delivery
form_version: "0.5"
order_id:
spec_revision:
shipment: 1
contents: prototype
---

# Step 5. Delivery

## Part A. Before the order is placed

| # | Item | Answer | Source |
|---|---|---|---|
| A1 | Trade term and named place, who books freight, method | | |
| A2 | Importer of record, full legal name | | |
| A3 | Who makes the customs entry, by name: licensed customs broker, or the courier's clearance service for a small parcel | | |
| A4 | Who pays if the duty is higher, and for storage or return | | |
| A5 | Insurance: who buys it, for how much | | |
| A6 | Special papers: battery, radio, mains power, metal origin, magnets, children | | |
| A7 | Official customs pages opened, with date | | |

## Part B. Papers of this shipment

| Paper | File, date | What it says |
|---|---|---|
| Commercial invoice | | |
| Packing list | | |
| Photos of goods, labels, origin mark | | |
| Value typed into the courier's label or booking | | |
| Tracking number | | |
| Copy of the customs entry | | |

## Part C. Arrival and cost

| Point | Result |
|---|---|
| Boxes and units, received of expected. Damage | |
| `C` lines checked | |
| Faults reported on, last day to report | |
| First accepted landed total | |
| Last accepted landed total | |
| Final cost, and the reason for a difference | |
| Fees of the buyer's own bank | |

## Leaving this step

| Condition | Met | Evidence |
|---|---|---|
| 5.1 What ships is what was approved. For a batch, the inspection in 4.2 matches this shipment | | |
| 5.2 Packing list, invoice and boxes agree, photos exist | | |
| 5.3 True invoice, same value on the label, importer and entry named, origin mark, special papers | | |
| 5.4 Balance only after the buyer accepts the prototype (3.5) in writing and, for a batch, also accepts the inspection (4.2) in writing. Money stops clear again | | log |
| 5.5 Buyer released the goods, after seeing 5.1 to 5.3 | | log |
| 5.6 Dates and tracking number | | `order.md`, section 7 |
| 5.7 Arrival checked, faults reported in time | | |
| 5.8 Final cost next to the landed totals | | |
| 5.9 Buyer confirmed receipt and condition | | log |

---

## How to fill in this form

This part is not copied into a filled form.

One form for each shipment, `contents`: `prototype` or `batch`. The dates stand in `order.md`, section 7.

**A3.** For a small parcel the courier's own clearance service may make the entry. For other goods going to the US, a licensed US customs broker makes it. This is Ruan's rule for this process, not a statement of US law. Write which of the two it is, and the name. The buyer is told who makes the entry. Ruan has set no size limit for a small parcel.

**A7.** Customs rules change. The pages are listed in `references/factory-order-checklist/references/customs.md` in the kit. A tariff code from the supplier is a hint. The broker, or the courier that makes the entry, files it.

**Part B, what it says.** Write what you compared: goods, revision, pieces, value, boxes. For 5.1 to 5.3 look at these points and write down only what is wrong or missing, with its number on the open list:

- The revision and the parts named on both papers are those that were approved.
- The invoice shows the real product, material, quantity, price and currency.
- Before pickup the supplier has sent the value that it typed into the courier's label or booking. It equals the value of the goods on the invoice.
- All money paid to the supplier for these goods is listed, also tooling and setup.
- A free or replacement piece carries a real value and a reason.
- The country of origin is on the goods or the box, or an exception was confirmed.
- Battery, radio or mains power was declared to the carrier, and to the broker if there is one.

If someone offers to write a lower value, "gift", or "sample" for goods that were paid for: refuse in writing and tell the buyer.

A paper that was refused and replaced gets no row. The refusal stands in the log.
