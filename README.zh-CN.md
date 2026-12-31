# run-china-custom-order：在中国做定制订单的五步流程

一份规程、七张表和一份检查清单，把一单定制从需求确认做到交付。AI 助手读规程、填表，并在进入下一步之前指出还缺什么。不用 AI，也可以自己填表。

**适合谁：** 在中国定做大约 1 到 1,000 件零件或产品的人、采购代理，以及他们使用的 AI 助手。购买现成的消费品不适用。

English: [README.md](README.md)

## 现状

0.5 版，2026 年 12 月 31 日。**这是一份目标标准，还没有得到验证。**

- 还没有一单真实订单走过这套流程。
- 还没有采购代理答应照做。
- 0.5 版首次把量产单列为第 4 步，尚未用任何订单试过。旧版只在编出来的订单上试过。不用它的 AI 助手，也找出了同样的、故意埋进去的错，所以还看不出它能防止出错。[试验结果和局限（英文）](references/about-this-standard.md#status)
- 表里的中文，还没有请做制造的人看过。
- 流程由 [Ruan](https://sourcewithruan.com/) 发布。Ruan 对流程负责，不对产品质量、交期和赔付负责。这个仓库不是服务承诺。

## 怎么开始

下载这个仓库，把文件夹交给能读文件的 AI 助手，再发下面这句话。后半句请换成您的情况。

```text
请先读这个文件夹里的 SKILL.md，按它来做。我手上有：一份工厂发来的报价，在（文件位置）。
```

您手上是一个想法、一张图纸、一个工厂网站、样机的实测数据、一份付款要求，或者刚到的一箱货，也可以开始。规程写明了每种情况从哪一步做起。

**想装成技能，** 请把整个文件夹复制到技能文件夹：Claude Code 是 `.claude/skills/`，Codex 是 `.agents/skills/`。文件夹必须叫 `run-china-custom-order`。从 GitHub 下载的 ZIP，解压后名字会多出分支名，请改回来。装好以后，直接说您的订单情况。如果助手没有用上这个技能，请说出它的名字：`run-china-custom-order`。

## 每一步交出什么

| 步骤 | 交出什么 | 买家决定什么 | 表 |
|---|---|---|---|
| 1 需求确认 | 一份规格书，一个版本，没定的事列清楚；每家公司一张卡 | 这一版能不能发出去，可以去问谁 | [1-spec](forms/1-spec.md)、[1-factory-card](forms/1-factory-card.md) |
| 2 报价 | 分项列到到门总价，不知道的费用单独写 | 接受哪一份报价 | [2-quotes](forms/2-quotes.md) |
| 3 样品验收 | 逐条写合格、不合格或没定，附读数和量具 | 是否书面接受样品 | [3-prototype](forms/3-prototype.md) |
| 4 量产 | 开工依据和批量验货结果 | 是否书面接受批量验货结果 | [4-production](forms/4-production.md) |
| 5 交付 | 发货文件、日期和最后的费用 | 货能不能发出，以及确认收到 | [5-delivery](forms/5-delivery.md) |

[order.md](forms/order.md) 是订单档案，记录五步的状态、现行版本和每一次同意。

每一步都管着一件收不回来的事：发询价、下单、付款、开始量产、取货。[SKILL.md](SKILL.md) 里编了号的条件满足以后，才做这件事。AI 助手不能替买家同意。

第 1 步会对照[工厂报价前可能问的 13 个问题](references/oam/checks/)，每个问题都有中英文，并附来源。AI 助手怎么查，写在[这份说明（英文）](references/oam/HOW-TO-CHECK.md)里。查完[不等于设计合格（英文）](references/about-this-standard.md#where-the-13-checks-come-from)。

[检查清单](references/factory-order-checklist/CHECKLIST.md)讲付款、回复、检验和发货，并附[来源](references/factory-order-checklist/references/sources.md)。报关规则是 2026 年 12 月 25 日读的，使用前请重新打开[官方网页](references/factory-order-checklist/references/customs.md)。本仓库不构成法律、报关或税务意见。

规程、清单和来源是英文的。发给供应商的规格单和问工厂的问题有中英文。

只需要空白模板和教程，请看[中国工厂询价模板包](https://github.com/sourcewithruan/china-factory-rfq-kit)。

## 报告问题

哪一步不清楚、哪条规则不对、哪张表不合用，请[提交 issue](../../issues/new/choose)，中英文都可以。工厂问过您别的问题，想补充进来，也用这张表。issue 是公开的，请不要写价格、姓名，也不要放保密文件。填好的表里这些都有，请不要上传。

## 许可

[CC BY 4.0](LICENSE)。您可以使用、修改和分享，也可以商用，但要署名并注明改动。[署名写法（英文）](references/about-this-standard.md#licenses)在说明里。不提供任何担保。

[各版本的改动（英文）](CHANGELOG.md)
