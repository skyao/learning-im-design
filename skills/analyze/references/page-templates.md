# 分析页模板

## 产品总览 `docs/<product>/analysis/_index.md`

已有的占位页改写为产品总览，frontmatter 保留 `title`、`linkTitle`、`weight: 20`，补 `description` 与 `analyzedAt`。

```markdown
---
title: "<产品名> 资料分析和总结"
linkTitle: "分析总结"
weight: 20
analyzedAt: YYYY-MM-DD          # 本页最后一次依据资料更新的日期
sourcesUntil: YYYY-MM-DD        # 本次分析覆盖到的最晚 collectedAt
description: >
  <一句话：这个产品是什么、分析覆盖到何时>
---

## 概要

（5–8 条要点，每条是一个结论，句末链接到展开它的主题页。）

## 定位

（产品是什么、面向谁、由谁做、与厂商其他产品的关系、和其他跟踪产品相比的主要差异。）

## 时间线

| 日期 | 事件 | 资料 |
| --- | --- | --- |
| YYYY-MM-DD | 发布 | [官方发布]({{< relref "/docs/<product>/sources/official/..." >}}) |

## 整体架构

（把各主题串起来的一段描述：会话怎么组织、消息怎么存储与同步、账号与关系怎么建立、怎么开放给第三方、怎么收费。可配一张示意图。）

## 主题分析

| 主题 | 要点 |
| --- | --- |
| [会话与消息](messaging/) | 一句话结论 |

资料较少、没有单独成页的主题，在这里各写一两句，并说明资料不足。

## 发展方向

（先一句话说出方向，商业策略是核心；再列三到五条方向判断，每条写成「从……（事实，带 relref）看，方向是……」，依据取自本产品各主题页已核对的事实；官方、负责人、第三方对方向的说法注明是谁说的，与本页的归纳分开写。只归纳已发生的做法指向哪里，不写「必将」「注定」，不评价好坏；安全、可靠性上的限制作为约束一并写出；最后列出决定方向的未知数。写好后交用户确认。）

## 资料缺口

（这个产品整体上还缺哪些资料，供下一轮收集参考。）
```

## 产品的主题页 `docs/<product>/analysis/<slug>/_index.md`

```markdown
---
title: "<产品名>：<主题>"
linkTitle: "<主题>"
weight: <topics.md 中的 weight>
analyzedAt: YYYY-MM-DD
sourcesUntil: YYYY-MM-DD
description: >
  <一句话结论>
---

## 概要

（3–5 条结论。）

## <按 topics.md 的问题组织的小节，小节名写成具体内容，不写「问题一」>

（事实 + 出处；分析与推断单独成段，写明是推断及依据。）

## 资料缺口

## 主要资料

（本页引用的资料按类型列出：官方 / 媒体 / 社区 / 实测，每条一行链接加一句用途。）
```

主题内容多、需要拆分时，在主题目录下再建子页面（例如 `security/e2ee.md`），`_index.md` 保留概要和导航。

## 主题维度的目录页 `analysis/_index.md`

`content/zh-cn/analysis/` 与 `docs/` 平级，还没有建立；写第一个主题页时按下面的内容新建，之后不要覆盖。正文是一张主题索引表，每完成一个主题加一行，按 weight 排序。

```markdown
---
title: "IM 设计分析"
linkTitle: "分析"
weight: 1
menu:
  main:
    weight: 30
    pre: <i class='fas fa-book'></i>
date: YYYY-MM-DD
cascade:
- type: "docs"
description: >
  按主题横向分析主流 IM 产品的设计
---

| 主题 | 一句话结论 |
| --- | --- |
```

## 主题页 `analysis/<slug>/_index.md`

```markdown
---
title: "<主题>"
linkTitle: "<主题>"
weight: <topics.md 中的 weight>
analyzedAt: YYYY-MM-DD
products: [slack, telegram, ...]     # 本页覆盖的产品
description: >
  <一句话结论>
---

## 概要

（5–8 条跨产品的结论。）

## 各家做法对照

| 产品 | 做法 | 关键限制 | 详见 |
| --- | --- | --- | --- |
| Slack | … | … | [Slack：会话与消息]({{< relref "/docs/slack/analysis/messaging" >}}) |

## <分歧点、共性、演变趋势等小节>

## 资料缺口

## 主要资料

（主要列 industry 资料和本页直接引用的原始资料；各产品的资料通过产品主题页查看，不在这里重复列出。）
```
