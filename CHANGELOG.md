# Changelog

0.4.1 is the first version published here. Versions 0.1 to 0.4 were working versions and were not published. All six are dated December 25, 2026.

## 0.5

2026-12-31

- Spec now includes the factory check. Quote and Prototype approval move to steps 2 and 3. Delivery stays at step 5.
- Version 0.5 introduces Production as a separate step. No order, real or simulated, has been run through this version. The new [production form](forms/4-production.md) records the existing start condition (4.1) and batch inspection (4.2), bringing the total to seven forms.
- Conditions have been renumbered. Buyer approvals and release conditions are unchanged. Written acceptance of the batch inspection still falls under 5.4, and release for pickup under 5.5.

## 0.4.2

- **Step 1 uses 13 checks.** They are questions that a factory may ask before it quotes, in English and Chinese, each with its source. New files: `references/oam/HOW-TO-CHECK.md` and `references/oam/checks/`. Ruan's working copy had them already.
- **Changed with them:** step 1 and condition 1.3 in `SKILL.md`, and section 4 of `forms/1-spec.md`. That section now lists the numbers of the checks. In 0.4.1 it listed the numbers of the 21 lines. If a version had to be picked to run the checks, the line stays `UNKNOWN`.
- [About this standard](references/about-this-standard.md#where-the-13-checks-come-from) says where the checks come from. Six of the 13 rest on one published account. They do not certify a design.
- The list of differences from the working copy no longer names missing dimensions, the first payment and the targets. The two texts are the same there.
- The problem form has a choice for the 13 questions.
- This version was not tried again on an order.

## 0.4.1

- **Customs entry:** for a small parcel the courier's own clearance service may make the entry. For other goods going to the US, a licensed US customs broker makes it. This is Ruan's rule for this process, not a statement of US law. The name is still written down and the buyer is still told. No size limit has been set for a small parcel.
- **Exception:** a foreign importer of record must use a customs broker from January 5, 2027.
- This version was not tried again after the change.
- **Public edition:** some passages differed from the working copy, mainly in step 1 and before the first payment. Those that still differ are listed in [About this standard](references/about-this-standard.md#public-edition).

## 0.4

- **Start of a batch:** one rule. Missing readings are shown to the buyer with a date. After that, the buyer's written approval that names the piece or the round is enough. The missing readings go on the open list with an owner and a date. A failed critical line still needs the buyer's acceptance by name.
- **Critical lines have names instead of numbers,** such as `C-height`.
- **Drafts are kept.** If it is not known whether a draft was sent, the file says so.
- **Values written back:** a proforma invoice that repeats the values is enough. The names of the critical lines are not needed.
- **Factory card:** if the companies to ask were already named, the request goes out first and the card follows. If nobody has looked for a website, the card says `NOT CHECKED`, not `none`. Its form version stays 0.3, because its tables have not changed since.
- The state of each step stands only in the order file. The factory card is the exception.
- **Before pickup:** the value that the supplier typed into the courier's label is compared with the invoice.
- A point that somebody else is already handling is named once, and again only before the act that it blocks.

## 0.3

- **Missed conditions:** when the act is already past, the step is closed as `cleared with gap`, with what is missing. What can still be settled goes on the open list with an owner and a date.
- **Values written back:** a short confirmation is enough if it names the revision and the numbers. A bare "OK" is not.
- **"Shown to the buyer" is defined:** the words were sent or said to the buyer, or stand in the reply that goes out now, with the date.
- **Shorter forms:** rows that do not apply are left out, each fact stands once, all prototype rounds share one form, and all quotes stand side by side.
- A shorter path for orders of up to 20 units.
- Fixed rules for which lines are critical, how they are numbered, and where a combined amount goes. Cost lines reduced from 16 to 10.

## 0.2

- Two conditions added to step 5: the balance is paid only after written acceptance, and the goods leave only after the buyer's written release.
- The buyer sees the list of critical lines before approving a spec. Afterwards only the buyer can take a line off, in writing.
- A short factory card for companies without a website.
- Fees of the buyer's own bank are kept out of the landed total. A section records price changes after acceptance.
- Fixed file names in the order folder.

## 0.1

- First version: five steps with numbered conditions, one form for each step, an order file, and the checklist with its sources.
