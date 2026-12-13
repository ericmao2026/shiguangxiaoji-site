---
title: "没有外力，胶膜为什么也会开裂？"
date: 2027-02-14
draft: true
description: "膜想收缩、基材限制它收缩，载荷就可以在成膜过程中形成。"
section_label: "笔记"
tags: ["残余应力", "固化收缩", "热失配"]
---

胶膜在固化后出现细裂纹，或者降温后边缘翘起。没有人拉它，裂纹却已经长出来。外部没有施加载荷，并不意味着膜内没有应力。

## 自由收缩与受约束收缩

自由膜失去溶剂、发生反应或降温，可以通过尺寸变化释放一部分变形。粘在基材上的膜则受到约束：它想变短，基材却不允许它按自己的幅度变短。

这种变形不协调可以转化为应力。Stoney的早期工作就以沉积膜引起的基材弯曲讨论膜内应力。[1] 聚合物膜还会随固化过程改变模量，并通过黏弹运动松弛应力，情形比常弹性薄膜复杂。

## 不能只凭收缩率算应力

同样的收缩，发生在可流动阶段与坚硬网络形成之后，保留下来的应力可能不同。胶能流动或松弛时，一部分约束变形可以被释放；模量升高、松弛变慢后，后续收缩更可能保留下来。

所以，收缩总量、收缩发生的时机，以及材料当时的模量和松弛能力，需要放在同一条时间线上。把最终模量乘以全部收缩率，往往会省略这些过程。

## 温度又加了一层失配

胶膜和基材的热膨胀系数不同，降温时它们想改变的长度也不同。在均匀温度、薄膜受厚而刚的基材约束、线弹性且不考虑松弛的近似下，可用下式理解膜面内应力：

> `σ_f ≈ E_f / (1 − ν_f) · (α_s − α_f) · ΔT`

`E_f`、`ν_f`为膜的弹性模量和泊松比，`α_s`、`α_f`分别为基材与膜的热膨胀系数，`Δ T`相对于假定无应力参考温度。

若膜的膨胀系数更大，冷却时受到基材限制，可能形成拉应力。但参考温度、温度相关模量和松弛都会改变实际结果，式子只适合解释趋势，不能直接替代全过程计算。

## 有应力，是否一定开裂

裂纹还需要足够的驱动力和可扩展路径。膜厚、缺陷、几何边缘和材料断裂阻力都会影响结果。界面薄弱时，可能先脱开；膜自身更容易破坏时，则可能先开裂。

裂纹或脱开又会释放一部分应力。因此，开裂后测得的低应力，不代表开裂前应力也低。ASTM悬臂梁法的公开范围也提醒，测得的应力受膜的粘附与拉伸强度限制。[2]

## 追查要沿着时间走

先记裂纹是在挥发、恒温固化、冷却，还是放置过程中出现；再看位置与约束。用自由膜、不同基材或不同温度历程作对照，比只看一张终点照片更有解释力。

**没有外力，仍可能有受约束的尺寸变化；应力是在过程里积累，也会在破坏后释放。**

配套方法：[看见裂纹之后，怎样区分收缩、热失配与其他原因？](/methods/crack-cause-analysis/)

## 参考来源

[1] Stoney G G. The tension of metallic films deposited by electrolysis. 1909. [DOI](https://doi.org/10.1098/rspa.1909.0021)。摘要核对支持沉积膜应力与弯曲、脱开的历史背景，不作为聚合物固化全过程模型。

[2] ASTM D6991-17(2022). [官方范围页](https://store.astm.org/d6991-17r22.html)。悬臂梁法的适用条件与应力测量限制。

[3] Francis L F, McCormick A V, Vaessen D M, Payne J A. Development and measurement of stress in polymer coatings. 2002. [DOI](https://doi.org/10.1023/A:1020886802632)。已核对书目，列为延伸阅读，未据未读取的全文摘录具体结论。

来源查阅层级见各条注记，未获取付费全文。

## English Summary

A coating can develop fine cracks or lift at the edges after cooling with no external load applied. A bonded film, however, is not free: when it loses solvent, reacts or cools, it wants to shrink, and the substrate refuses to let it shrink by that amount. The incompatibility becomes stress. Early work by Stoney related substrate curvature to the stress in a deposited film; a polymer film is more complex because its modulus changes during cure and viscoelastic flow can relax part of the stress. The same total shrinkage therefore leaves different stress depending on when it occurs — while the film can still flow, or after a rigid network has formed. Thermal mismatch adds another layer. Under uniform temperature, a thin elastic film on a thick rigid substrate, the in-plane stress scales with film modulus divided by one minus Poisson's ratio, times the difference in thermal expansion coefficients and the temperature change from a stress-free reference. That expression explains a trend, not a full history. Stress alone does not cause a crack: driving force, defects, thickness, geometry and fracture resistance decide. A crack or debond then releases stress, so a low post-failure value does not mean the film was lightly stressed beforehand.

---

本文只讨论公开文献与标准中的通用原理，不涉及任何具体工程项目的方案、选型与数据。
