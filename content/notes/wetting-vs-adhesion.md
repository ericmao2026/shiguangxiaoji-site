---
title: "胶铺开了，为什么还是粘不牢？"
date: 2027-01-10
draft: true
description: "润湿让胶有机会接触表面，粘接还要经过结合、固化和环境作用的考验。"
section_label: "笔记"
tags: ["润湿", "粘接", "界面"]
---

胶液摊开，覆盖均匀，固化后却能从边缘整片揭起。另一层胶刚做完时牢固，遇水后才脱开。这两种现象都可能被写成“附着力不好”，但追查方向并不相同。

要拆开三个问题：胶有没有接触表面，接触后形成了什么结合，这层结合能保持多久？润湿主要回答第一个。

## 接触角描述哪一步

胶液要与基材结合，首先需要排开空气，形成实际接触。液滴是缩成一团还是向周围铺展，可以用接触角描述。

在光滑、均匀、不发生反应且达到平衡的理想表面上，Young方程写作：

> `γ_SV = γ_SL + γ_LV·cosθ`

其中，三个γ分别表示固—气、固—液和液—气界面张力，θ从液体一侧测量。[1] 实际表面的粗糙、污染和接触线钉扎会使测量偏离这个理想状态，读到的往往是表观接触角。

对相同液体、可比较的表面与测量条件，较小的接触角通常意味着更有利的润湿。但水和胶液不是同一种液体。水容易铺开，不能直接证明实际胶液也容易铺开。

## 粘附功为什么换不成一个强度值

理想界面的Young–Dupré关系为：

> `W_A = γ_LV·(1 + cosθ)`

粘附功`W_A`的单位是J/m²，表示可逆地分开单位面积界面所需的功。粘接强度则常用MPa表示；剥离结果又常用N/mm表示。

实际破坏中，能量还可能消耗在胶层的黏弹变形、塑性变形和被粘物弯曲上。即使剥离力除以宽度后在量纲上等价于J/m²，也不能不经力学分析，就把它当作热力学粘附功。[2]

## 胶铺开的三种后续

第一种，胶铺在了污染层上。油、脱模剂、疏松氧化物或低分子析出层都可能构成薄弱区域。胶层本身完好，却随着薄弱层离开基材。看到整齐的脱开面，还需检查两侧残留，不能只凭肉眼认定它断在分子尺度的界面上。

第二种，接触形成了，胶层没有获得足够的承载能力。固化不足、混合不均或残留溶剂可能使裂纹在胶层内部通过。两侧有残胶是线索，但“内聚破坏”本身并不等于“固化不足”，仍需结合固化证据解释。

第三种，初始结合良好，环境改变了胶层或界面。水可能引起增塑、膨胀或水解；对于金属基材，还需考虑界面腐蚀。温度变化则可能引入热失配应力。初始接触角不能代替这些耐久性证据。

## 粗化和降黏度，都有前提

粗化增加了可利用的表面，但胶必须真正进入凹处。残留空气、磨削碎屑和过快固化，都可能使几何面积增加而实际接触不足。

黏度影响流动速度，界面相互作用影响润湿倾向。判断施工表现，还要问：在失去流动能力之前，胶能否完成铺展、排气和填充？只盯着“流得快”或“表面粗”，都少了一段过程。

## 判断要分层

| 观察 | 首先回答什么 | 还不能证明什么 |
|---|---|---|
| 胶液铺展、回缩减少 | 实际接触形成是否更有利 | 固化后强度提高 |
| 接头强度与断口 | 在规定载荷下从哪里破坏 | 环境中的长期保持 |
| 老化前后强度与断口 | 指定环境作用后的变化 | 所有环境下的服役寿命 |

润湿让结合有机会发生。接下来，要检查接触对象、胶层状态和环境中的保持能力。

配套方法：[接触角变小了，能说明表面处理有效吗？](/methods/contact-angle-surface-treatment/)

## 参考来源

[1] Young T. An essay on the cohesion of fluids. 1805. [DOI](https://doi.org/10.1098/rstl.1805.0005)。用于接触角与界面力平衡的历史来源；现代符号表达为通用理论整理。

[2] Kendall K. Thin-film peeling—the elastic term. 1975. [DOI](https://doi.org/10.1088/0022-3727/8/13/005)。用于剥离还需考虑力学贡献的理论背景；本篇未引用该文实验数值。

来源查阅层级见各条注记，未获取付费全文。本文场景为说明性情景，不是真实试验记录。

## English Summary

A coating can spread evenly and still peel off as a film, or bond well at first and release only after water exposure. Both may be reported as poor adhesion, yet they call for different investigations. Wetting answers only the first question: did the liquid make real contact with the substrate? On an ideal surface, Young's equation relates the contact angle to the three interfacial tensions, and Young–Dupré gives the reversible work of adhesion in J/m. Real surfaces are rough and contaminated, so the measured angle is an apparent one. A smaller angle with water does not prove that the coating itself will wet. Work of adhesion is also not a strength: peel results in N/mm include viscoelastic and plastic deformation in the film and bending of the substrate. A clean-looking failure face must be checked on both sides before it is called interfacial. Three outcomes follow wetting — bonding to a weak layer, a cohesive film without enough load-bearing capacity, or an initially sound bond changed by water, corrosion or thermal mismatch. Roughening and lowering viscosity help only if the coating can still fill, degas and contact before it loses flow.

---

本文只讨论公开文献与标准中的通用原理，不涉及任何具体工程项目的方案、选型与数据。
