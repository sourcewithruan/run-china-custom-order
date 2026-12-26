# Changelog

0.4.1 is the first version published here. Versions 0.1 to 0.4 were working versions and were not published. All five are dated December 25, 2026.

## 0.4.1

- **Customs entry:** for a small parcel the courier's own clearance service may make the entry. For other goods going to the US, a licensed US customs broker makes it. This is Ruan's rule for this process, not a statement of US law. The name is still written down and the buyer is still told. No size limit has been set for a small parcel.
- **Exception:** a foreign importer of record must use a customs broker from January 5, 2027.
- This version was not tried again after the change.
- **Public edition:** some passages differ from the working copy, mainly in step 1 and before the first payment. They are listed in [About this standard](references/about-this-standard.md#public-edition).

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
