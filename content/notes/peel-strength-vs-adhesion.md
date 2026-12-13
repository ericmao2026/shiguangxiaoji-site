---
title: "剥离强度高，就说明界面结合好吗？"
date: 2027-02-21
draft: true
description: "剥离力包含界面分离与接头变形等贡献，数值必须和条件、断口一起解释。"
section_label: "笔记"
tags: ["剥离", "破坏模式", "判据"]
---

同一种胶，换了更厚的背材，剥离力变了；加载速度加快，曲线也变了。若只说“附着力提高”，就把接头其他部分的变化都记到了界面头上。

## 剥离过程中，哪些地方在做功

夹具前进，除了使裂纹扩展，还会拉伸或弯曲被粘物，使胶层发生黏弹和塑性变形。测得的力维持的是整个剥离过程。

在忽略剥离臂伸长、塑性及其他复杂耗能的理想柔性剥离近似中，单位新增裂纹面积的能量释放率为：

> `G ≈ (F/b)·(1 − cosθ)`

`F`为稳态剥离力，`b`为宽度，`θ`为剥离角。角度已经进入公式，足以说明同一个力值不能脱离几何比较。更一般的薄膜剥离分析还需考虑剥离臂弹性等项，Kendall工作就是经典背景之一。[1]

这个近似也不意味着180°试验可以把所有结果乘二后，就得到分子尺度的界面粘附功。它描述接头的宏观能量平衡，实际耗能机制仍需解释。

## 裂纹走在哪里，比数字更先要问

裂纹沿胶与基材间的薄弱区域走，和在胶层内部撕裂，问到的材料部分不同。若被粘物先断，试验没有测出界面最终分离所需的载荷。

内聚破坏可以说明在该次条件下，观察到的破坏路径位于胶层；它不能单独证明所有位置的界面都优良，也不能为界面强度给出一个普适数值。

肉眼看到干净表面同样不够。极薄残胶或弱边界层，可能需要显微观察或表面分析才能识别。

## 高力值可能来自更强的耗能

胶层被拉长、形成纤维或发生较大的黏弹变形时，可以吸收更多能量。对一些用途，这正是需要的性能；但解释应写成接头在特定条件下的抗剥离表现提高，而不是直接宣布界面化学结合增强。

速度和温度改变松弛时间与加载时间的关系，破坏模式也可能随之转移。对不同速度测得的力值作排名，必须先确认这些条件。

## 报告应该保留什么

ASTM D903的公开范围将比较性剥离与规定的预处理、温度和试验速度联系起来。[2] 这说明试验条件构成结果的一部分。

一份能解释的报告应同时保留：剥离几何、试样结构、温度与速度、力—位移曲线、取值区间和两侧破坏照片。只写一个平均值，会丢失起始峰、稳定段与撕裂跳变之间的区别。

**剥离力告诉你整个接头如何抵抗剥离；界面到底贡献了多少，需要力学条件和断口证据一起回答。**

配套方法：[两份剥离报告，什么条件下才有资格比较？](/methods/peel-report-comparison/)

## 参考来源

[1] Kendall K. Thin-film peeling—the elastic term. 1975. [DOI](https://doi.org/10.1088/0022-3727/8/13/005)。已核对书目，作为剥离力学背景；本篇公式为明确假设后的通用能量平衡表达。

[2] ASTM D903-98(2025). [官方范围页](https://store.astm.org/d0903-98r25.html)。比较性剥离与试验条件；未将所有剥离几何归入同一个标准。

来源查阅层级见各条注记，未获取付费全文。

## English Summary

A thicker backing or a faster pull changes the peel force of the same adhesive, yet reporting this as improved adhesion assigns every change in the joint to the interface. During peeling, the clamp also stretches or bends the adherend and deforms the adhesive layer. In the ideal flexible-peel approximation, the energy release rate per new crack area is proportional to the steady force divided by width, times one minus the cosine of the peel angle. The angle is in the expression, so the same force cannot be compared across geometries. Kendall's analysis adds the elasticity of the peel arm; the approximation does not license converting a 180-degree result into molecular work of adhesion by a simple factor. More fundamental than the number is the crack path: along a weak boundary, through the adhesive, or through the adherend. Cohesive failure locates the observed path in the layer under those conditions; it does not prove every part of the interface is sound. A clean-looking face may hide a thin residue. Higher force can also come from greater viscoelastic dissipation, which may be useful but should be described as better joint resistance under specified conditions. ASTM D903 ties comparative peel results to preparation, temperature and speed. A report should keep the geometry, specimen structure, conditions, force–displacement curve and photographs of both failure faces.

---

本文只讨论公开文献与标准中的通用原理，不涉及任何具体工程项目的方案、选型与数据。
