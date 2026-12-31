---
form: factory-card
form_version: "0.3"
order_id:
spec_revision:
company:
website:
made_on: YYYY-MM-DD
read_by:
state: open
---

# Step 1. Spec: factory card

**This card repeats what the company's own website said on the dates shown. It is website text only. Nobody has verified it, and it is not a recommendation.**

**本卡只摘录该公司官网在所示日期的文字。没有人核实过，也不是推荐。**

## 1. Pages read

| No. | URL | Read on | Could it be opened |
|---|---|---|---|
| 1 | | | |

## 2. What the website states

| ID | Field | Value | Quote, word for word | Page |
|---|---|---|---|---|
| F01 | Company name, original language | | | |
| F02 | Company name, English | | | |
| F03 | City or address | | | |
| F04 | Website filing number (ICP) | | | |
| F05 | Year founded | | | |
| F06 | What it calls itself | | | |
| F07 | What it makes | | | |
| F08 | Makes to the customer's drawing | | | |
| F09 | Process | | | |
| F10 | Material | | | |
| F11 | Equipment, or other evidence of work in its own house | | | |
| F12 | Work it gives to others | | | |
| F13 | Minimum order | | | |
| F14 | Prototypes or single pieces | | | |
| F15 | Lead time | | | |
| F16 | Certificate claimed | | | |
| F17 | Inspection or test | | | |
| F18 | What happens with bad pieces | | | |
| F19 | Export or delivery terms | | | |
| F20 | Contact page | | | |

`NOT STATED`, looked for on these pages and not there: 
`NOT CHECKED`, nobody has looked: 

## 3. What this order needs

| Process or requirement | Spec line | Result | Row in section 2 |
|---|---|---|---|
| | | | |

## 4. The 12 points

`STATED`: 
`NOT STATED`: 
`NOT CHECKED`: 

## 5. Questions

Ask now: 
Ask before the quote is accepted: 

| ID | Answer, exact words | Name, date |
|---|---|---|
| | | |

## 6. Factory check

| Condition | Met | Evidence |
|---|---|---|
| 1.7 A card for each company that will be asked | | |
| 1.8 Every field has quote, page and date, or stands in one of the two lists | | |
| 1.9 Each process the spec needs was looked for | | |
| 1.10 Questions chosen from the gaps | | |
| 1.11 Buyer said who may be asked | | log |

---

## How to fill in this card

This part is the definition. It is not copied into a finished card. A person, an assistant or a program can follow it.

**Who gets a card.** Only a company that may be asked in this order, or one for which the buyer wants a card. If the buyer wants it only for later, sections 5 and 6 are left out. One card is one company, made for one order. A company that has already quoted and has no website needs none: form 2 holds what it wrote. Do not turn cards into a list of companies to hand out. 1.7 and 1.11 are about all cards together: write them on the first card and `see first card` on the others.

**No website: the short card.** Set `website: none` if somebody has looked and found none, and `website: NOT CHECKED` if nobody has looked. Correct it when an address turns up. Leave out the two bold lines and sections 1 to 4, and write this instead. Section 5 stays. In section 6, 1.8 and 1.9 are left out.

```text
No website, according to: (the company, or a search, with date). Or: Website NOT CHECKED

| ID | The company's own words, original language | Name, where, date |
|---|---|---|
```

One row for each of the 12 points that it has written about. Ask about the others.

**Front matter**

| Key | Content |
|---|---|
| `order_id`, `spec_revision` | From `order.md`. Empty when the card was made without an order |
| `company` | Value of F01, or of F02 if F01 is not stated |
| `website` | The start page, with https:// or http://, or `none`, or `NOT CHECKED` |
| `made_on` | Date the card was filled in |
| `read_by` | One of: `person`, `AI, checked by a second AI`, `AI, not checked`, `program, not checked` |
| `state` | `open` or `cleared` |

**Rows in section 2**

1. Only a field with a quote has a row, in the order of the IDs. The other IDs stand in one of the two lists under the table, so that all 20 are accounted for. A field with several values has several rows with the same ID, one value in each. For F07, F09, F10, F11 and F16 take only values that this order needs, at most three. A program that cannot judge this takes all.
2. `Value` is short and in English, or in the words of the page when nobody has translated it. Numbers and units are copied, not rounded and not converted. If the page does not say what a number applies to, write that. Names stay in their original language.
3. `Quote` is copied character for character from the page, in its language, at most 200 characters. Cut with ` … ` only. If the exact words cannot be found on the page again, the row is `NOT STATED`.
4. `Page` is the number in section 1 of the page on which the quote stands. A quote whose page or date is not known cannot be used: the field is `NOT CHECKED`.
5. A `|` inside a quote is written as `\|`. A line break becomes a space.
6. If the pages in section 1 were searched for the field and it is not there: `NOT STATED`. It does not mean that the company cannot do it. If nobody looked for it, or no page could be opened: `NOT CHECKED`. These two are never mixed. A program that does not look for a field writes `NOT CHECKED`.
7. Nothing is concluded. "We have 20 CNC machines" is F11. It is not proof of a factory. A picture without words is not a quote.

| ID | What counts | What does not |
|---|---|---|
| F01, F02 | The name in the footer, on the contact page or on the "about" page | The brand or the page title alone |
| F03 | City, or full address as printed | A place guessed from the phone number |
| F04 | The ICP number in the footer | |
| F06 | Its own words: factory, manufacturer, trading company, service | Your view of what it is |
| F07 | Products or product groups it says it makes | Pictures of other brands' products |
| F08 | Words such as 来图定制, 来图来样加工, "made to your drawing" | "Professional service" |
| F09 | One process in each row, as named on the page | A process that a product would need |
| F11 | Machine names or counts, floor area, own workshop, number of workers | |
| F13 | A number with its unit, or words such as 单件可做, and what it applies to: boards, parts or finished products | "Small orders welcome" goes to F14 |
| F14 | Words about prototypes or single pieces, and what they apply to | |
| F15 | A time, with what it applies to: which product, prototype or batch | The time for a quote or a reply |
| F16 | The certificate named, with its number if shown. It is always a claim. Never write "certified" | "Following ISO 9001" or 按 ISO 9001 管理, without saying that it has the certificate |
| F20 | The address of the contact page as the value. The quote is the page heading | Names and private phone numbers of people |

**Section 3.** One row for each process that `1-spec.md` names. The result is `STATED`, `NOT STATED` or `NOT CHECKED`.

**Section 4.** Each of the 12 points stands in one of the three lists, by its ID. `STATED` needs a filled row in section 2 that answers the whole point, as in the table. If the row answers only a part, the result is `NOT STATED`. If a field behind the point is `NOT CHECKED` and nothing else answers it, the result is `NOT CHECKED`.

G05, G06, G07 and G09 are `STATED` only when the row is about the kind of product in this order. A minimum for bare boards says nothing about finished units: `NOT STATED`, and it is asked. A program cannot judge this, so it never writes `STATED` here.

| ID | Point | Fields | `STATED` only when |
|---|---|---|---|
| G01 | Every process this order needs | section 3 | Section 3 has rows and all are `STATED`. If section 3 is empty: `NOT CHECKED` |
| G02 | Full legal name in Chinese | F01 | F01 is a full Chinese company name, such as one ending in 公司 or 厂 |
| G03 | Address where the work is done | F03 | F03 is a street address and the page calls it the factory, workshop or production site. A city or an office is not enough |
| G04 | Which work it does itself and which it gives to others | F11, F12 | F11 names its own equipment or workshop and F12 names what goes out, or says that nothing does |
| G05 | Minimum order | F13 | F13 gives a minimum for this kind of product |
| G06 | Whether it makes prototypes first | F14 | F14 says so for this kind of product |
| G07 | Lead time, and when it starts | F15 | F15 gives days for this kind of product, and the day from which they count |
| G08 | Certificate with number and holder | F16 | F16 has the certificate number and the holder |
| G09 | How finished pieces are checked | F17 | F17 names a tool or a method for this kind of product |
| G10 | What happens with bad pieces, and who pays | F18 | F18 says who repairs, remakes or refunds |
| G11 | Export and delivery terms | F19 | F19 names a trade term or says to which place it delivers |
| G12 | Who is responsible for the complete product | any row that says so | A quote says that the company answers for the finished, tested product |

If it is not clear, for a program or a person, write `NOT STATED`. The question is then asked, which costs little.

**Never on the card:** prices from private quotes, the names of other suppliers, scores, stars, "recommended" or "verified".

**Section 5.** For whoever quotes. Take each `G` point that is not `STATED`, in this order. Priority: G01, G12, G04, G10, G05, G07, G06, G11, G02, G03, G09, G08. Ask at most eight at once. Leave out a question that the spec makes pointless or that the spec sheet already asks. The card holds only the IDs. The wording comes from this list and goes into the text to the supplier. The table gets a row when an answer comes in.

**Question list**

"The factory" means the company that does the work, also when an agent answers.

| ID | Question in English | 中文 |
|---|---|---|
| G01 | Can the factory do [process] for this part itself? If not, who does it? | 这个零件的【工艺】，工厂自己能做吗？如果不能，由谁做？ |
| G02 | What is the factory's full Chinese name, as on its business license? | 工厂营业执照上的公司全称是什么？ |
| G03 | At what address will the work be done? | 实际生产的地址在哪里？ |
| G04 | Which steps does the factory do itself, and which go to another company? | 哪些工序由工厂自己完成，哪些外发给其他公司？ |
| G05 | What is the smallest quantity for this job? What changes if we order only [quantity]? | 这一单最少做多少？如果只做【数量】，条件有什么不同？ |
| G06 | Will you make one finished prototype for approval before the rest? | 能否先做一件完整的样机，确认后再做其余的？ |
| G07 | How many days for the prototype and for the batch, and from which day are they counted? | 样机和批量各需要多少天？从哪一天开始算？ |
| G08 | Please send the certificate with its number and holder, if this order needs it. | 如果这一单需要认证，请提供证书，写明证书编号和持有人。 |
| G09 | How are finished pieces checked, with which tools, and can we have the readings? | 成品怎么检验？用什么量具？能否提供实测数据？ |
| G10 | If a piece does not match the approved spec, who repairs or remakes it, and who pays? | 如果产品不符合已确认的规格，由谁返修或重做？费用由谁承担？ |
| G11 | On which trade term and to which place do you quote, and who is the importer? | 按什么贸易术语、送到哪里报价？进口商是谁？ |
| G12 | Which one company is responsible for the complete, tested product? | 整机装配和测试，由哪一家公司负责？ |
