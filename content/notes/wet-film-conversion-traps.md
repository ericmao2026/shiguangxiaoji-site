---
title: "湿膜乘个系数就完事？膜厚换算的三个坑"
date: 2027-01-31
draft: true
description: "从湿膜到干膜只差一个体积固体分，但现场把质量固含代进去、把损耗算进去、把单位搞混，三样错都常见。"
section_label: "笔记"
tags: ["膜厚", "换算", "施工"]
---

"湿膜 200 μm，固体分 60%，干膜就是 120 μm。"——这个算式对，但只在一个前提下对：那个 60% 是**体积**固体分，而且损耗不参与换算。现场多数错误都出在这两个前提上。

## 换算只做一件事

> **干膜厚度 DFT = 湿膜厚度 WFT × 体积固体分（VS%）**

反过来 WFT = DFT / VS%。一个乘，一个除，没有第三个变量。

这个式子之所以成立，是因为膜厚是几何量：湿膜里的固体体积，干燥后溶剂挥发，剩下的就是干膜。体积守恒，所以只用体积口径。

## 坑一：把质量固含当成体积固含

规格书只给"质量固含 60%"时，不能直接代入。质量固体分和体积固体分只有在各组分密度相同时才相等——而颜料（如钛白粉密度约 4）和树脂（约 1）差好几倍。

换算要按各组分的体积加和：

> **1/VS = Σ(wᵢ/ρᵢ)**　（wᵢ 为各不挥发分质量分数，ρᵢ 为密度）

跳过这一步，涂布率和膜厚都会系统性偏错。质量固含 60% 的体系，体积固含可能只有 40% 左右，差距很大。

## 坑二：把损耗塞进膜厚换算

这是最隐蔽的错。有人算出湿膜后，再"考虑 30% 损耗"除以 0.7，得到更厚的湿膜要求——这是错的。

**湿膜是几何量，损耗是施工量，两者不在同一个式子里。** 损耗只影响"要买多少升涂料"，不影响"这一道该刮多厚"。刮涂时测到的湿膜就是湿膜，跟损耗无关。把损耗算进湿膜，等于让施工队多刮一遍厚度。

## 坑三：单位与"理论值"

| 错法 | 后果 |
|---|---|
| μm 与 mil 混用（1 mil = 25.4 μm） | 厚度差 25 倍 |
| 用理论涂布率当实际用量 | 现场损耗 25–40%，用量低估 |
| 拿规格书中值当实测值 | 固体分有批次波动，需以检测报告为准 |

## 一个完整算例

已知：体积固体分 63%，要求干膜 75 μm，喷涂损耗 30%。

| 步骤 | 计算 | 结果 |
|---|---|---|
| 湿膜厚度 | 75 / 0.63 | 119 μm |
| 损耗是否进湿膜 | 不进 | 仍是 119 μm |
| 理论涂布率 | 63 × 10 / 75 | 8.4 m²/L |
| 实际涂布率 | 8.4 × 0.7 | 5.9 m²/L |

注意损耗只在最后两步出现，湿膜那一步从头到尾没有它。

## 现场怎么少犯错

1. **先问口径**：规格书的固体分是质量还是体积？只给质量就先换算。
2. **湿膜用湿膜规当场测**：不要靠"倒了多少漆"反推厚度。
3. **损耗写进用量单，不写进膜厚单**：两个数字分开报，各归各。
4. **单位写在数字后面**：μm 还是 mil，写清楚再算。

## 口诀

> **湿膜换干膜只乘体积固体分；损耗管买漆，不管刮多厚；单位先写清，再按计算器。**

## English Summary

Converting wet film to dry film is a single operation: DFT = WFT × volume solids. Three errors recur on site. First, substituting mass solids for volume solids — the two coincide only when all components have equal density, while pigments and resins differ several-fold, so a 60% mass solids coating may be only about 40% by volume. Second, folding application loss into the film-thickness calculation — loss is a quantity issue, not a geometric one, and belongs in the purchase estimate, not the wet-film gauge reading. Third, mixing units (mil versus micrometre) or treating theoretical spreading rate as actual consumption. Worked example: at 63% volume solids, 75 micrometres dry film needs 119 micrometres wet film; a 30% loss changes the spreading rate, not the wet film. All figures are generic calculation principles.

---

本文只讨论公开文献与标准中的通用原理，不涉及任何具体工程项目的方案、选型与数据。
