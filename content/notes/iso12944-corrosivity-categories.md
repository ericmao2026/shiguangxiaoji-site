---
title: "ISO 12944 的 C1–CX 怎么读，以及它不告诉你的事"
date: 2027-01-10
draft: false
description: "C5 和 CX 差一个字母，差的是环境等级。但这个分级只告诉你环境多凶，不告诉你哪套涂层能扛住。"
section_label: "笔记"
tags: ["标准", "环境分级", "ISO 12944"]
---

规格书上写"C5-M 环境、耐久性 H"，很多人把它读成"这个环境要用 C5 涂料"。这是把环境的尺子和涂层的尺子混成了一把，还可能是拿旧版标准在读新版图纸。

ISO 12944 里其实有**两把独立的尺子**：环境腐蚀性等级（C1–CX）和耐久性等级（L/M/H/VH）。前者描述环境多凶，后者描述要求涂层保多久。把它们分清楚，标准才读得懂。

## 第一把尺子：环境腐蚀性 C1–CX

这个等级按**裸露碳钢和锌在第一年的腐蚀失重**划分，用标准试片在目标环境实测得到：

| 等级 | 环境描述 | 典型场景 |
|---|---|---|
| C1 | 很低 | 室内、干燥、无污染 |
| C2 | 低 | 室内潮湿、室外清洁大气 |
| C3 | 中 | 城市/工业大气、中等二氧化硫污染 |
| C4 | 高 | 工业区、中等盐度沿海 |
| C5 | 很高 | 高盐度沿海、重污染工业 |
| CX | 极端 | 海上平台、离岸结构、极端盐雾高湿 |

> **版本坑**：1998 版把 C5 拆成 C5-I（工业型）和 C5-M（海洋型），后缀 I/M 指 **Industrial / Marine**，不是"湿度中/高"。2017 版已把两者合并为 C5，并新增 CX 专指海上平台与离岸结构（体系要求见 ISO 12944-9）。所以老规格书上的 C5-M，在新版里就是 C5。**看到 C5-M 先问一句：这份文件按哪一版写的？**

**关键**：这个等级描述的是**环境对裸钢的攻击性**，不是"你需要几道漆"。它回答"这里有多凶"。

## 第二把尺子：耐久性 L/M/H/VH

| 等级 | 到首次计划维修 | 含义 |
|---|---|---|
| L（Low） | ≤ 7 年 | 短周期维护 |
| M（Medium） | 7–15 年 | 中等 |
| H（High） | 15–25 年 | 长周期 |
| VH（Very High） | > 25 年 | 超长周期 |

> **第二个版本坑**：以上是 **ISO 12944-1:2017** 的数字。旧版（1998）是 L 3–5 年 / M 5–10 年 / H 10–15 年，没有 VH。很多在用的规格书还写着旧数字——同一句"耐久性 H"，1998 版读到 10–15 年，2017 版读到 15–25 年，差了整整十年。**不核版本，谈判桌上就会差出一个量级。**

注意这是**到首次计划维修**的时间，不是涂层寿命终点，也不是质保期。2017 版对维修判定更严：约 10% 表面达到 Ri3 锈蚀等级即视为需要首次维修。H 不等于"保证 25 年不锈"。

## 两把尺子怎么一起用

ISO 12944-5 给出的是一张**对照表**：横轴是环境等级，纵轴是耐久性，表格单元格里是推荐的涂层体系（道数、类型、干膜总厚度）。

> **环境等级 × 耐久性 = 推荐体系**。C5 + VH 对应的体系，和 C5 + M 完全不同。

所以只读"C5"就选涂料是错的——同一个 C5 环境，要求 7 年还是 25 年，体系差得很远。规格书如果只写环境不写耐久性，信息是不完整的。

## 它不告诉你的事

ISO 12944 是一套**分类和推荐框架**，不是万能公式：

| 它不告诉你 | 为什么 |
|---|---|
| 具体配方 | 标准只规定体系类型和膜厚，不管你怎么配 |
| 实际服役寿命 | 表格基于实验室 + 大气暴露数据，不等于你的工况 |
| 实验室与现场的对应 | 盐雾 1000 h 与 C5 环境没有换算关系 |
| 失效判据的现场尺度 | "生锈面积百分比"在实验室试板上和几十米结构上不是一个概念 |
| 浪溅区的细节 | 干湿交替 + 供氧充分，比全浸更凶，需专门验证 |

**尤其注意**：C5 体系的实验室验证（ISO 12944-6）和真实海上平台的表现之间存在系统性差距。标准自己也强调结果是"体系在该环境下的相对表现"，不是绝对寿命承诺。

## 一个常被忽略的分区

ISO 12944 的大气分级（C1–CX）**不覆盖浸渍环境**。水下和土埋是另一套 Im1–Im4 分级（ISO 12944-2），2017 版新增 Im4（有阴极保护的海水或咸水环境）。而浪溅区（splash zone）兼受大气盐雾、干湿交替、充足供氧和机械冲击，往往比全浸区更苛刻——它跨在 C5/CX 和 Im 之间，哪一套单独分级都低估了它。

遇到浪溅区工况，不能只按 C5 选体系就完事，要在标准推荐之上做专门的验证。

## 怎么读一份规格书

拿到"C5 / H / 环氧富锌 + 环氧云铁 + 聚氨酯 / 总膜厚 320 μm"，逐项翻译：

1. **版本**：先确认依据 1998 版还是 2017 版——这一条决定后面所有数字
2. **C5** → 环境：高盐度沿海或重污染工业（旧称 C5-I / C5-M）
3. **H** → 要求：2017 版 15–25 年到首次维修（旧版 10–15 年）
4. **三道体系** → 标准为该组合推荐的构型
5. **320 μm** → 总干膜厚度，需分配到各道

然后问三个标准不回答的问题：这个体系在同类现场有没有实绩？表面处理等级（Sa2.5）能否达到？施工窗口（温湿度、复涂间隔）现场能不能守住？

## 口诀

> **C 看环境，D 看年限；先问版本，再查体系；标准给框架，不给寿命。**

## English Summary

ISO 12944 uses two independent scales plus a version trap. The corrosivity categories C1 to CX describe how aggressive the environment is, based on first-year mass loss of bare steel and zinc. The 1998 edition split C5 into C5-I (industrial) and C5-M (marine) — the suffix means Industrial or Marine, not a wetness level. The 2017 edition merged them into C5 and added CX for offshore structures. The durability categories L/M/H/VH describe time to first planned maintenance: in the 2017 edition, 7 years or less, 7–15, 15–25, and over 25; the 1998 edition used 3–5, 5–10, 10–15 with no VH. The same "durability H" therefore differs by a decade between editions. ISO 12944-5 combines environment and durability into a recommended system table. What the standard does not give: formulations, absolute service life, a salt-spray-to-field conversion, or detailed splash-zone rules. Atmospheric C1–CX excludes immersion, which uses Im1–Im4. Always confirm the edition, the durability target, field track record, achievable surface preparation and the application window. All descriptions are generic standard principles.

---

本文只讨论公开文献与标准中的通用原理，不涉及任何具体工程项目的方案、选型与数据。
