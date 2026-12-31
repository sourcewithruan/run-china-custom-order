# About this standard

The other folders in `references/` hold the order checklist with its sources, the 13 checks for step 1, and the templates that Ruan has already published.

## Status

- Version 0.5, 2026-12-31, public edition. A target standard. No real order has gone through it, and no supplier or sourcing agent has agreed to it.
- All trials below used invented orders and Ruan's working copy. This public edition has not been taken through a whole order.
- **Nothing shows yet that the kit prevents mistakes.** What it gives is one set of forms, one order file and one record of approvals.
- Trial 1, version 0.1, one invented order: two assistants with the kit and one without found every planted problem, the one without handling one of them only in part. One of the two with the kit had read all the files beforehand, so its result does not count.
- With version 0.2 one assistant took an invented order through all five steps. It knew the planted problems beforehand. So this shows only that the steps can be followed to the end.
- Trials 2 and 3, versions 0.3 and 0.4, the same invented order in 10 stages: two assistants with each version and one without the kit all found every planted problem.
- **What 0.4 improved is that two assistants agree more.** Same decision in 10 of 10 stages, before 9. 17 critical lines have the same name in both, and one assistant had one more; with 0.3 none of the 16 numbers matched. Amounts to pay were the same both times.
- **What it costs:** one needless stop for each assistant, before one and two, and none without the kit. What counts as needless was the reviewer's judgment: both waited for the buyer's yes before a corrected spec went out. Records of 73.3 and 47.0 kB, before 46.1 and 27.0, and 15.7 without the kit. The growth is the drafts, which are now all kept. With the same model, about 7 minutes instead of 4.
- **Limits of trial 3:** 0.4 was written from the results of trial 2 and then tried on the same order, twice. One of the two assistants had read in this file that an order with planted problems had been used, but not which problems. Nothing is known yet about another order.
- Version 0.4.1 changed only the rule on who makes the customs entry for a small parcel. It was not tried again.
- Version 0.4.2 put the 13 checks for step 1 into the public edition, with the passages that use them. Ruan's working copy had them already. It was not tried again on an order.
- Version 0.5 introduces Production as a separate step. No order, real or simulated, has been run through this version.
- The form fields come from Ruan's published templates and from the sources in the checklist. The Chinese in the forms has not been reviewed by someone who works in manufacturing.
- Two parts are targets that no sourcing agent has agreed to in writing: that batch production starts only after the buyer's written approval, and that the agent arranges freight, customs and duty inside the landed total.
- **Who makes the customs entry:** for a small parcel the courier's own clearance service may make the entry. For other goods going to the US, a licensed US customs broker makes it. This is Ruan's own rule for this process, not a statement of US law. No size limit has been set for a small parcel. The name stands in form 5, A3, and the buyer is told.
- **Our own numbers, not tested:** 20 units for a small order, 10% of the total for a critical cost, 50 kB for the filled forms of a small order.

## Public edition

The steps, the condition numbers, the forms and the numbers of the 13 checks are those of Ruan's working copy of the same version. The text differs in these places:

- **Step 1, factory check:** one sentence on who gets the questions is worded for any sourcing agent.
- **Responsibility:** the paragraph at the top of `SKILL.md` is worded for readers who use the kit without Ruan.
- **Checklist and sources:** the example identifies people by role. The wording also differs for the aim, order size and two observations of our own.
- **Checks for step 1:** in 005 the English question now asks the same as the Chinese one, in 011 and 013 the description of the public files is more exact, and `HOW-TO-CHECK.md` says that a factory "may ask" these questions, not that it "will ask".
- **This page:** the comparison of step names is shorter, and the notes on status, templates and licenses fit this edition.

## Why a missed condition can be closed with a gap

A condition guards an act. When the act is past, holding the order back protects nobody, and hiding the gap would be false. So the step is closed with the gap named, an owner and a date.

The same idea stands in the US federal purchasing rules: conditional acceptance is the acceptance of goods that do not conform or are incomplete, which the contractor has to correct or complete by a stated date ([FAR 46.101](https://www.acquisition.gov/far/46.101)), and goods with a critical or major fault are ordinarily rejected ([FAR 46.407](https://www.acquisition.gov/far/46.407)). Read on 2026-12-25. Those rules are for government contracts and do not apply to these orders. We took only the idea.

What would show that the rule is wrong: orders in which an open gap was forgotten and caused a loss.

## One process, several names

This kit groups the work differently from the published Open Agent Manufacturing (OAM) process. Step 1 covers both the spec sheet and the factory check. Production has its own step.

| This kit | OAM as published |
|---|---|
| 1 Spec (spec sheet) | 1 Spec |
| 1 Spec (factory check) | 2 Factories |
| 2 Quote | 3 Quotes |
| 3 Prototype approval | 4 Sample |
| 4 Production | Not a separate step |
| 5 Delivery | 5 Delivery |

Published page: [What is Open Agent Manufacturing?](https://github.com/sourcewithruan/china-factory-rfq-kit/blob/main/guides/open-agent-manufacturing.md)

Differences in wording:

- The published pages say "sample". This kit says "prototype". The meaning is the same.
- The published acceptance list says `HOLD` where this kit says `OPEN`.
- The published step 2 uses the factory record: who does each job and who gets paid. That is usually known only with the quote. So this kit puts the factory card, website text only, in step 1, and asks who does each job in step 2 before the buyer accepts. Orders above 20 units use the factory record for it.

## Which form continues which template

| Form | Continues | Added |
|---|---|---|
| `forms/1-spec.md` | The 21 lines of the public spec sheet, same numbers | Source, critical lines with fixed names, check results |
| `forms/1-factory-card.md` | Ruan's own list of fields, not published separately | Word-for-word quote with page and date for each value, gaps, questions |
| `forms/2-quotes.md` | The cost columns of the public quote comparison | One column for each company, a rule for combined amounts, customs entry, payment fee, who does each job, later price changes |
| `forms/3-prototype.md` | The public acceptance list | Rounds in one form, piece marks, who measured, `C` lines as the critical ones, what the approval covers |
| `forms/4-production.md` | The batch inspection fields previously shared with the prototype form | Basis for starting production, start date, batch ID, batch size and number inspected |
| `forms/5-delivery.md` | The public delivery record, shortened and numbered A1 to A7 | Papers, special papers, balance and release, final cost next to the accepted total |
| `forms/order.md` | The working table of the checklist | The state of all five steps |

## What we took from AgentRFQ, and what not

[AgentRFQ 1.0.0](https://fpl.dev/post/announcing-agentrfq/) is an open JSON format with which an AI agent asks for a manufacturing quote. It was published by Future Present Labs on 2026-02-02 under the MIT license. Read on 2026-12-25: the announcement, the [repository](https://github.com/FuturePresentLabs/AgentRFQ) and its [specification](https://github.com/FuturePresentLabs/AgentRFQ/blob/HEAD/SPEC.md).

Ideas taken, in our own words, no text or code copied:

- A file that goes to several suppliers can be named together with its SHA-256, so that both sides can prove they mean the same file.
- Country and postal code are enough for a quote. The full address follows after acceptance.
- A missing tolerance is said aloud, because the maker would otherwise use its own default.

Not taken:

- The JSON format itself. Our readers are people, agents and assistants who exchange text and drawings, in English and Chinese. We have not checked whether any supplier in China reads this format.
- Its scope ends with the request. The specification has no format for the supplier's reply, for unknown costs, for judging a prototype or for the state of an order. Those are the parts this kit exists for.
- Its shipping part has a speed, but no trade term, importer or duty.

This kit is not AgentRFQ compatible. If a supplier ever asks for that format, most values can be taken from `forms/1-spec.md`. Its rows for each part, the web addresses of the files and the agent's own contact would have to be added.

What would show that this choice was wrong: a supplier or agent who asks for AgentRFQ files.

## Where the 13 checks come from

Step 1 uses the 13 questions in `references/oam/checks/`. Each one names its source, and the kind of evidence, in its own fields.

| Checks | Evidence | Source |
|---|---|---|
| 001 to 006 | `went wrong` | One published account: [a first batch of 500 lamps](https://www.simonberens.com/p/lessons-learned-shipping-500-units) |
| 007, 008 | `found in files` | The public files of [16nx](https://github.com/16n-faderbank/16nx), a MIDI controller |
| 009, 010 | `supplier requirement` | [A help page of PCBWay](https://www.pcbway.com/helpcenter/placingorders/How_to_Place_an_OEM_Order_.html) on the files it needs to quote a complete product |
| 011 to 013 | `found in files` | The public files of [crkbd](https://github.com/foostan/crkbd), a keyboard |

- **Six of the 13 rest on that one account.** The list therefore leans toward electronics with an enclosure.
- The five marked `found in files` are gaps or conflicts that we saw in public files. The checks do not name any loss caused by them.
- None came from an order run by Ruan, because no order has gone through the full process yet.
- **The checks do not certify a design.** A design that passes all 13 can still fail, and a factory can still refuse the job or ask something else.

## Why the kit is text and not a program

Reading a reply, a quote or a report is judgment, so the assistant does it and shows the words it rests on. No program judges for you.

## Licenses

Everything here is under CC BY 4.0. The license text is `LICENSE`. Credit "Run a custom order in China by Ruan", link to the license and say what you changed. For the files in `references/public-templates/` alone, credit "China Factory RFQ Kit by Ruan".

The filled example describes 16nx, an open-source project by other people, whose hardware is under CC BY-SA 4.0. Ruan is not affiliated with it.
