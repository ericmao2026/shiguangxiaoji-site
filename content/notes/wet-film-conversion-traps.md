---
title: "湿膜乘个系数就完事？膜厚换算的三个坑"
date: 2027-01-31
draft: false
description: "从湿膜到干膜只差一个体积固体分，但现场把质量固含代进去、把损耗算进去、把单位搞混，三样错都常见。"
section_label: "笔记"
tags: ["膜厚", "换算", "施工"]
---

"湿膜 200 μm，固体分 60%，干膜就是 120 μm。"——这个算式对，但只在一个前提下对：那个 60% 是**体积**固体分，而且损耗不参与换算。现场多数错误都出在这两个前提上。

## 换算只做一件事

> **干膜厚度 DFT = 湿膜厚度 WFT × 体积固体分（VS%）**

反过来 WFT = DFT / VS%。一个乘，一个除，没有第三个变量。

这个式子之所以成立，是因为膜厚是几何量：湿膜里的固体体积，干燥后溶剂挥发，剩下的就是干膜。体积守恒，所以只用体积口径。它与本系列方法文《涂布率分母上的厚度，是干膜不是湿膜》是同一套体积口径的两种用法——一个管施工时的湿膜规读数，一个管采购时的涂布率。

## 坑一：把质量固含当成体积固含

规格书只给"质量固含 60%"时，不能直接代入。质量固体分和体积固体分只有在各组分密度相同时才相等——而颜料（如钛白粉密度约 4 g/cm³）和树脂（约 1 g/cm³）差好几倍。

严谨的换算按各组分体积加和。以 1 kg 涂料为基准：

> **VS = Σ(mᵢ/ρᵢ) / Σ(mⱼ/ρⱼ)**　（i 遍历不挥发分，j 遍历全部组分，含挥发分；m 为质量，ρ 为密度）

举个可核算的例子：某涂料质量固含 60%，不挥发分 600 g 中树脂 350 g（ρ≈1.1）、钛白粉 200 g（ρ≈4.0）、填料 50 g（ρ≈2.6）；挥发分 400 g（ρ≈0.8）。

| 组分 | 质量 | 密度 | 体积 |
|---|---|---|---|
| 树脂 | 350 g | 1.1 g/cm³ | 318 mL |
| 钛白粉 | 200 g | 4.0 g/cm³ | 50 mL |
| 填料 | 50 g | 2.6 g/cm³ | 19 mL |
| 挥发分 | 400 g | 0.8 g/cm³ | 500 mL |
| **合计** | **1000 g** | — | **887 mL** |

不挥发分体积 387 mL，占总体积 887 mL 的 **43.7%**。若把 60% 质量固含直接当体积固含代进 DFT = WFT × VS，湿膜 200 μm 会算成干膜 120 μm；按正确体积固含只有 **87 μm**，凭空多出 33 μm，相对高估近四成。

## 坑二：把损耗塞进膜厚换算

这是最隐蔽的错。有人算出湿膜后，再"考虑 30% 损耗"除以 0.7，得到更厚的湿膜要求——这是错的。

**湿膜是几何量，损耗是施工量，两者不在同一个式子里。** 损耗只影响"要买多少升涂料"，不影响"这一道该刮多厚"。刮涂时测到的湿膜就是湿膜，跟损耗无关。把损耗算进湿膜，等于让施工队多刮一遍厚度，反而带来流挂、溶剂滞留和层间问题。

## 坑三：单位与"理论值"

| 错法 | 后果 |
|---|---|
| μm 与 mil 混用（1 mil = 25.4 μm） | 厚度差 25 倍 |
| 用理论涂布率当实际用量 | 现场损耗 25–40%，用量低估 |
| 拿规格书中值当实测值 | 固体分有批次波动，需以检测报告为准 |
| 湿膜规读数当干膜验收 | 不同体系体积收缩不同，湿膜只控施工不验收 |

## 一个完整算例

已知：体积固体分 63%，要求干膜 75 μm，喷涂损耗 30%。

| 步骤 | 计算 | 结果 |
|---|---|---|
| 湿膜厚度 | 75 / 0.63 | 119 μm |
| 损耗是否进湿膜 | 不进 | 仍是 119 μm |
| 理论涂布率 | 63 × 10 / 75 | 8.4 m²/L |
| 实际涂布率 | 8.4 × 0.7 | 5.9 m²/L |

注意损耗只在最后两步出现，湿膜那一步从头到尾没有它。

## 湿膜规怎么用才不白测

湿膜规（wet-film gauge）测的是即刻厚度，操作窗口很窄：

- **涂完立刻测**，溶剂开始挥发后读数会偏低，拖几分钟就不是湿膜了
- **选在平整区域**，避开流挂、刷痕、边缘和底材起伏，否则齿针压入深度失真
- **多个点取范围而非单点**，报告"110–130 μm"比"120 μm"更真实
- **按湿膜规量程选档**，超出上下限要换规，不要靠估
- **高固体分体系尤其要当场测**，因为 WFT 与 DFT 差距小，读数误差会被直接带进干膜

## 现场怎么少犯错

1. **先问口径**：规格书的固体分是质量还是体积？只给质量就先按体积加和换算。
2. **湿膜用湿膜规当场测**：不要靠"倒了多少漆"反推厚度。
3. **损耗写进用量单，不写进膜厚单**：两个数字分开报，各归各。
4. **单位写在数字后面**：μm 还是 mil，写清楚再算。
5. **干膜以固化后实测验收**：湿膜只用于施工过程控制，最终判定看干膜。

## 口诀

> **湿膜换干膜只乘体积固体分；损耗管买漆，不管刮多厚；单位先写清，验收看干膜。**

## English Summary

Converting wet film to dry film is a single operation: DFT = WFT × volume solids. Three errors recur on site. First, substituting mass solids for volume solids — the two coincide only when all components have equal density, while pigments and resins differ several-fold. Using volume additivity on a 1 kg basis, a 60% mass-solids coating with resin, titanium dioxide, filler and solvent works out to about 44% volume solids; assuming 60% would overestimate dry film by nearly 40%. Second, folding application loss into the film-thickness calculation — loss is a quantity issue, not a geometric one, and belongs in the purchase estimate, not the wet-film gauge reading. Third, mixing units (mil versus micrometre), using theoretical spreading rate as actual consumption, or treating a wet-film reading as final acceptance. A wet-film gauge must be read immediately after application on a flat area at several points. Worked example: at 63% volume solids, 75 micrometres dry film needs 119 micrometres wet film; a 30% loss changes the spreading rate from 8.4 to 5.9 square metres per litre, not the wet film. All figures are generic calculation principles.

---

本文只讨论公开文献与标准中的通用原理，不涉及任何具体工程项目的方案、选型与数据。
