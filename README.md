# run-china-custom-order: a five-step process for custom manufacturing orders in China

One instruction file, six forms and a checklist that take a custom order from spec to delivery. An AI assistant reads the instructions, fills in the forms, and names what is missing before the next step. The forms also work without an assistant.

**For:** people who order about 1 to 1,000 custom parts or products from China, sourcing agents, and the AI assistants of both. Not for buying finished consumer goods.

中文说明：[README.zh-CN.md](README.zh-CN.md)

## Status

Version 0.4.2, December 25, 2026. **This is a target standard, not a proven one.**

- No real order has gone through it.
- No sourcing agent has agreed to follow it.
- It has been tried only on invented orders. Assistants without it found the same planted problems, so nothing shows yet that it prevents mistakes. [Trial results and limits](references/about-this-standard.md#status)
- The Chinese in the forms has not been reviewed by someone who works in manufacturing.
- [Ruan](https://sourcewithruan.com/) publishes this process and is responsible for the process, not for product quality, dates or compensation. This repository is not an offer of service.

## Start

Download this repository, give the folder to an assistant that can read files, and paste this sentence. Replace the second half with what you have.

```text
Read SKILL.md in this folder and follow it. What I have: a quote from a factory, at (file location).
```

An idea, a drawing, a factory website, prototype readings, a payment request or a delivered box also works. The instructions say at which step each one begins.

**To install it as a skill,** copy the whole folder into your skills folder: `.claude/skills/` for Claude Code, `.agents/skills/` for Codex. The folder has to be named `run-china-custom-order`. A ZIP from GitHub adds the branch name, so rename it. Then describe your order. If the assistant does not pick up the skill, name it: `run-china-custom-order`.

## What each step hands over

| Step | Hands over | The buyer decides | Form |
|---|---|---|---|
| 1 Spec | One spec sheet, one revision, with the open points listed | Whether this revision may be sent | [1-spec](forms/1-spec.md) |
| 2 Factory check | One card for each company: what its website states, what it does not, what to ask | Who may be asked | [2-factory-card](forms/2-factory-card.md) |
| 3 Quotes | Quotes itemized to one landed total, unknown costs on their own lines | Which quote to accept | [3-quotes](forms/3-quotes.md) |
| 4 Prototype acceptance | Every line judged pass, fail or open, with the reading and the tool | Whether the prototype is accepted, in writing | [4-prototype](forms/4-prototype.md) |
| 5 Delivery | Shipping papers, dates and the final cost | Whether the goods may leave, and that they were received | [5-delivery](forms/5-delivery.md) |

[order.md](forms/order.md) records the state of all five steps, the revision in force and every approval.

Each step guards an act that cannot be undone: sending the request, ordering, paying, starting a batch, pickup. The act waits until the numbered conditions in [SKILL.md](SKILL.md) are met. An assistant cannot approve for the buyer.

Step 1 goes through [13 questions that a factory may ask before it quotes](references/oam/checks/), each in English and Chinese with its source. An assistant follows [this instruction](references/oam/HOW-TO-CHECK.md) to run them. They [do not certify a design](references/about-this-standard.md#where-the-13-checks-come-from).

The [checklist](references/factory-order-checklist/CHECKLIST.md) covers payments, replies, inspection and shipping, with its [sources](references/factory-order-checklist/references/sources.md). Customs rules were read on December 25, 2026. Open the [official pages](references/factory-order-checklist/references/customs.md) again before you use one. This is not legal, customs or tax advice.

The instructions, the checklist and its sources are in English. The spec sheet and the factory questions for suppliers are in English and Chinese.

For blank templates and a guide without the process, see the [China Factory RFQ Kit](https://github.com/sourcewithruan/china-factory-rfq-kit).

## Report a problem

[Open an issue](../../issues/new/choose) if a step is unclear, a rule is wrong, or a form does not fit your order, in English or Chinese. Use the same form to add a question that a factory asked you. Issues are public: leave out prices, names and confidential files. Filled-in forms contain all three, so do not attach them.

## License

[CC BY 4.0](LICENSE). You can use, change and share this, including for commercial work, if you give credit and note your changes. The [credit line](references/about-this-standard.md#licenses) is in the notes. No warranty.

[Changes by version](CHANGELOG.md)
