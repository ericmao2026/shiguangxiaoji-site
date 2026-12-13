---
title: "同一层胶膜，为什么冬天脆、夏天软？"
date: 2027-01-31
draft: true
description: "胶膜的力学表现同时取决于温度与受力时间，Tg只描述其中一段转变。"
section_label: "笔记"
tags: ["玻璃化转变", "黏弹性", "温度"]
---

同一条胶带，慢慢揭能拉长，猛地一拽却可能断；同一层胶膜，冬天弯折开裂，夏天受力后缓慢变形。材料配方未必变了，链段能否来得及运动却变了。

## 温度改变了运动的时间尺度

聚合物受到载荷后，一部分变形能立即恢复，另一部分需要时间发展或恢复。这类兼具弹性与黏性特征的行为称为黏弹性。

温度低、加载快时，某些链段运动来不及响应；温度升高或观察时间延长后，它们可以参与变形。经典WLF工作讨论了无定形聚合物及玻璃形成液体中松弛过程的温度依赖。[1]

这为温度与时间之间的联系提供了理论背景，但不能把“升温等于放慢加载”无限推广。多相材料、吸水、结晶、继续固化或降解，都可能改变可叠加的条件。

## Tg不是熔点

玻璃化转变涉及无定形部分链段运动能力的显著变化。它通常表现为一个温度区间，而不是所有分子在同一温度突然启动。

熔融则涉及晶体结构的消失。交联网络越过Tg后可以变软、发生蠕变，却不一定像线性热塑性材料那样熔融流动。半结晶聚合物还可能同时具有无定形部分的玻璃化转变和晶体熔融。

因此，看见模量下降，不应直接称为“熔化”；看见材料仍保持外形，也不证明其承载能力保持不变。

## 同一个Tg，为什么出现多个数

DSC观察热流和热容台阶，DMA观察振动载荷下的储能、损耗及其变化。两种方法观察的信号不同，各自还有不同取值定义。[2,3]

即使都采用DMA，储能模量下降起始点、损耗模量峰和损耗因子峰也不能不加说明地混用。频率、升温速率、含水状态和热历史同样影响结果。

所以“这个材料Tg是多少”至少还需要一句：用什么方法、按哪个定义、测的是什么状态？

## 高于Tg能不能用

有些弹性体本来就在高于Tg的条件下工作；有些接头即使低于Tg，也可能因持续载荷、缺陷或环境作用而出现问题。使用温度上限必须结合允许变形、载荷持续时间和化学稳定性判断。

胶膜夏天变软，先看温度下的模量和蠕变；冬天发脆，还要结合加载速度与破坏模式。一个Tg数字不能替这些问题作答。

**温度决定哪些运动更容易发生，时间决定这些运动能否在测试中表现出来。**

配套方法：[一个Tg为什么会有几个数？](/methods/tg-values-dsc-dma/)

## 参考来源

[1] Williams M L, Landel R F, Ferry J D. The Temperature Dependence of Relaxation Mechanisms in Amorphous Polymers and Other Glass-forming Liquids. 1955. [DOI](https://doi.org/10.1021/ja01619a008)。已核对书目，作为温度—时间依赖的经典理论背景，未逐页核读原文。

[2] ASTM E1356-25. [官方范围页](https://store.astm.org/e1356-25.html)。DSC/DTA确定玻璃化转变温度的适用范围。

[3] ASTM E1640-23. [官方范围页](https://store.astm.org/e1640-23.html)。DMA确定玻璃化转变温度的适用范围。

来源查阅层级见各条注记，未获取付费全文。

## English Summary

The same tape can stretch when pulled slowly and snap when jerked; the same film can crack in winter and creep in summer. The formulation may be unchanged, but the time available for segmental motion is not. Polymers are viscoelastic: part of the deformation recovers at once and part develops over time. At low temperature or high loading rate, some segments cannot respond; warming the film or observing it longer lets them join the deformation. Classical WLF work describes the temperature dependence of relaxation in amorphous polymers, but superposition has limits in multiphase, absorbing or still-curing systems. Tg is not a melting point. It is a temperature range over which segmental mobility changes in the amorphous fraction, while melting removes crystalline order. A crosslinked network may soften above Tg without flowing like a thermoplastic. DSC follows heat flow and heat-capacity steps; DMA follows storage and loss response under oscillation, and each method has several conventions for assigning a single Tg value. Frequency, heating rate, moisture and thermal history all matter. Whether a film can be used above its Tg depends on allowed deformation, load duration and chemical stability, not on one number.

---

本文只讨论公开文献与标准中的通用原理，不涉及任何具体工程项目的方案、选型与数据。
