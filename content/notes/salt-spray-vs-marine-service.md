---
title: "盐雾 1000 小时，不等于海里 1 年"
date: 2027-01-17
draft: false
description: "盐雾箱是筛选工具，不是寿命时钟。把小时数直接换算成服役年限，是防腐领域最普遍的误读之一。"
section_label: "笔记"
tags: ["盐雾试验", "加速老化", "户外实证"]
---

"这个体系盐雾 1000 小时无锈，能用多少年？"——这个问题本身没有答案，因为盐雾小时数和服役年限之间**不存在换算关系**。

盐雾试验（ISO 9227）是一个高度简化的加速筛选工具，它把复杂的海洋环境压缩成几个可控变量。压缩得越狠，和真实工况的差距就越大。

## 盐雾箱里到底发生了什么

中性盐雾（NSS）的标准条件：5% NaCl 溶液、35℃、pH 6.5–7.2、连续喷雾。试样表面始终覆盖一层盐膜，恒温、恒湿、无紫外、无干湿交替、无温差。

真实海洋环境里同时作用的因素：

| 因素 | 盐雾箱 | 真实海洋 |
|---|---|---|
| 盐浓度 | 恒定 5% | 飞溅蒸发可浓缩至数倍，雨水又稀释 |
| 温度 | 恒定 35℃ | 昼夜/季节波动，有冻融 |
| 干湿交替 | 无（始终湿润） | 浪溅区反复干湿，供氧剧烈变化 |
| 紫外 | 无 | 面漆光老化、粉化 |
| 机械作用 | 无 | 波浪冲击、磨蚀、漂浮物撞击 |
| 生物污损 | 无 | 藤壶、藻类改变局部pH与供氧 |

**最关键的差异是干湿交替。** 浪溅区的金属表面反复经历"湿润—干燥"：湿润时电解质导电、腐蚀进行；干燥时氧充分补给、盐浓缩。这个循环对涂层的破坏力远大于连续浸泡或连续湿润。盐雾箱恰恰没有这个循环。

## 为什么"1000 小时"是个相对数

盐雾结果的价值在于**横向比较**：同一批试板、同一箱体、同一条件，A 体系 500 h 起泡、B 体系 1500 h 起泡，可以说 B 更耐盐雾。这是它的正当用途——配方筛选、批次一致性检查。

它不能做的是**纵向换算**：从 1000 h 推出"3 年"或"5 年"。原因有三：

1. **加速倍率不是常数。** 不同失效机理的加速倍率不同，同一个倍率套不到所有体系上。
2. **机理可能不同。** 盐雾箱里的失效路径和现场的失效路径未必一致——箱里是均匀腐蚀蔓延，现场可能是涂层缺陷处的局部电偶。箱子测出来的"好"，可能只是对箱子这种失效模式好。
3. **缺失关键应力。** 紫外、温差、机械冲击一个都没有，而这些恰恰是现场涂层失效的主要推手。

## 正确用法：把盐雾放进证据链

盐雾不是没用，是要摆对位置。一笔完整的耐候证据链应该长这样：

| 层级 | 手段 | 回答什么 |
|---|---|---|
| 1 筛选 | 盐雾 / 湿热 | 配方之间相对优劣，快速排除明显差的 |
| 2 机理 | EIS / 极化 / 划伤浸泡 | 失效是怎么发生的，有没有电偶、界面问题 |
| 3 验证 | 户外大气暴露（C1–CX 分级试片） | 在真实环境里的表现 |
| 4 确认 | 实船/实结构挂片，长期跟踪 | 目标工况的最终答案 |

盐雾在第 1 层。用它做第 4 层的事，就是误用。

## 一个判断线索

如果一份材料只报盐雾小时数，没有户外暴露数据，也没有电化学机理解释，那么它对"能用在海上多久"这个问题**没有提供证据**。这不是说材料不好，是说证据不足。

反过来，如果一份材料给出了盐雾 + 户外暴露 + 划伤后 EIS 的组合数据，且三者指向一致，可信度就高得多——不同手段互相印证，排除了单一方法的适用边界。

## 和 ISO 12944 的关系

接着上一篇：ISO 12944-6 里的实验室验证方法包括盐雾，但标准明确把它定位为**体系在受控条件下的相对表现**，并配套了大气暴露验证。标准从没说过"盐雾 1000 h 等于 C5 环境多少年"。

把标准的这句话和现场经验放在一起：**盐雾是筛子，筛掉差的；它不是时钟，量不出寿命。**

## 口诀

> **盐雾比高低，不比年限；筛子是筛子，时钟是时钟；要寿命，去户外。**

## English Summary

Salt spray (ISO 9227 NSS) is a screening tool, not a lifetime clock. It holds conditions constant — 5% NaCl, 35°C, continuous wetness — while the real marine environment adds concentration cycles, temperature swings, UV, wet-dry alternation and mechanical impact. The biggest missing factor is wet-dry cycling in the splash zone, where oxygen replenishment and salt concentration alternate and drive far more damage than continuous moisture. Salt spray is valid for side-by-side comparison between formulations under identical conditions; it cannot be converted into service years because acceleration factors are mechanism-dependent and the degradation path may differ from the field. A sound evidence chain has four levels: screening (salt spray, humidity), mechanism (EIS, polarization, scribed exposure), validation (outdoor atmospheric exposure), and confirmation (long-term field panels). A datasheet reporting only salt-spray hours provides no evidence for service life. ISO 12944-6 itself treats salt spray as relative performance under controlled conditions, paired with atmospheric exposure. All descriptions are generic principles from open standards.

---

本文只讨论公开文献与标准中的通用原理，不涉及任何具体工程项目的方案、选型与数据。
