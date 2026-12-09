---
title: "看见裂纹之后，怎样区分收缩、热失配与其他原因？"
date: 2027-02-17
draft: true
description: "先记录裂纹出现的过程，再用约束、温度和取样对照检验解释。"
section_label: "方法库"
tags: ["开裂", "残余应力", "对照设计"]
---

一张裂纹照片能说明已经发生破坏，却不总能说明应力从哪里来。固化收缩、降温失配、溶剂损失和局部弱层，可以留下相似的终点形貌。

## 第一步：先补时间轴

记录施胶、挥发、升温、恒温、冷却和放置过程，注明裂纹首次出现的阶段。条件允许时，连续观察同一位置，并同步记录试样实际温度。

“冷却后看见裂纹”和“裂纹在冷却中产生”不是同一句话。前者可能只是检查时间，后者才是过程证据。

同时记录裂纹位于膜内还是界面，是否集中在边角、厚膜区或夹具附近。终点照片配截面与两侧断口，比只拍表面更能约束解释。

## 第二步：改变一个可解释的因素

| 对照 | 想检查什么 | 同时需要警惕什么 |
|---|---|---|
| 自由膜与粘附膜 | 外部约束是否重要 | 两者成膜、挥发与传热历程可能不同 |
| 不同热膨胀基材 | 热失配贡献 | 表面化学和粘接也随基材改变 |
| 不同冷却历程 | 温差与松弛的影响 | 冷却时间也可能改变继续反应 |
| 不同膜厚 | 几何和裂纹驱动力 | 厚度也改变挥发与固化均匀性 |

这些对照提供检验方向，不是单一因素已被完美隔离的保证。更换基材后裂纹消失，不能只凭这一点锁定热膨胀系数。

## 第三步：需要应力证据时再测曲率

在膜远薄于基材、基材各向同性且线弹性、膜内应力近似均匀、曲率较小等条件下，常见Stoney形式为：

> `σ_f ≈ E_s·t_s² / [6(1−ν_s)·t_f] · Δκ`

`E_s`、`ν_s`是基材弹性参数，`t_s`、`t_f`为基材与膜厚，`Δκ`为扣除初始状态后的曲率变化。正负号需与所选曲率和拉压约定一致。

这不是所有悬臂梁几何都能直接套用的统一公式。有限宽梁、膜厚不可忽略、基材柔软、多层结构或大变形时，需采用匹配模型。Stoney原始研究为沉积金属膜，不能直接代替聚合物全过程模型。[1]

ASTM D6991公开范围也要求基材模量与厚度显著大于涂层，并提示测量受粘附与膜强度限制。[2] 若膜已开裂或脱开，曲率反映的是释放之后的状态，不能据此复原峰值应力。

## 第四步：把测量放回过程

结合温度下的模量、固化反应和挥发证据，判断应力出现的阶段。自由收缩率提供尺寸变化线索，曲率提供受约束响应线索，断口提供破坏路径线索，三者不能互相替代。

如果裂纹集中在污染区或异常界面，还需检查清洁和表面层。应力存在，并不意味着薄弱层不重要；破坏通常取决于驱动力与局部阻力共同作用。

## 报告示例

> 裂纹在冷却过程中首先出现，并伴随可重复的基材曲率变化；改变冷却历程后裂纹发生情况改变。结果支持温度历程参与应力形成，但由于基材与固化状态的影响尚未完全分离，未将热失配认定为唯一原因。

概念文章：[没有外力，胶膜为什么也会开裂？](/notes/film-cracking-causes/)

## 参考来源

[1] Stoney G G. The tension of metallic films deposited by electrolysis. 1909. [DOI](https://doi.org/10.1098/rspa.1909.0021)。书目及摘要核对；上式为常见现代薄膜形式，未宣称逐式引自原文。

[2] ASTM D6991-17(2022). [官方范围](https://store.astm.org/d6991-17r22.html)。已核对基材/涂层模量与厚度条件，以及破坏对测量的限制。

[3] Francis L F, McCormick A V, Vaessen D M, Payne J A. Development and measurement of stress in polymer coatings. 2002. [DOI](https://doi.org/10.1023/A:1020886802632)。仅书目核对，供延伸阅读。

来源查阅层级见各条注记，未获取付费全文。

## English Summary

A crack photograph proves that failure occurred but not where the stress came from. Cure shrinkage, thermal mismatch, solvent loss and a local weak layer can leave similar end-state appearances. Begin with a time axis: record application, evaporation, heating, dwell, cooling and storage, and note when the crack first appeared. Seeing a crack after cooling is not the same as observing that it formed during cooling. Note whether the path runs in the film or at the interface and whether it concentrates at edges, thick regions or clamps; pair the surface image with a cross-section and both fracture faces. Next change one interpretable factor: free versus bonded film, substrates with different expansion coefficients, different cooling histories, or different film thickness. Each control also moves other variables, so a disappearing crack does not isolate one cause by itself. Use curvature only when the film is much thinner than a linearly elastic isotropic substrate and the stress is uniform; the Stoney relation derives film stress from the change in substrate curvature. ASTM D6991 also requires the substrate to be appreciably stiffer and thicker than the coating. Once a film has cracked or debonded, curvature reflects the relaxed state and cannot recover the peak stress. Report the process, the controls and the measurement together.

---

本文只讨论公开文献与标准中的通用原理，不涉及任何具体工程项目的方案、选型与数据。
