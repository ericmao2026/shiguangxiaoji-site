---
title: "一个Tg为什么会有几个数？DSC与DMA的口径怎么对齐？"
date: 2027-02-03
draft: true
description: "对齐样品状态、信号定义和测量条件，才能解释不同方法得到的Tg。"
section_label: "方法库"
tags: ["Tg", "DSC", "DMA"]
---

同一胶膜，DSC给出一个Tg，DMA又给出另一个。先不要平均，也不急着判定某台仪器不准。两份结果可能从一开始就采用不同定义。

## 仪器看见的是什么

DSC观察热流随温度的变化，玻璃化转变常体现为热容台阶。DMA在振动载荷下获得储能模量、损耗模量和损耗因子等量，玻璃化转变可表现为模量下降与损耗变化。

ASTM E1356公开范围针对DSC/DTA赋值Tg；ASTM E1640则针对DMA，并分别列明样品应在转变区间保持热稳定等条件。[1,2] 它们不是把同一条曲线换一个仪器读数。

## 第一步，对齐样品状态

从同一批膜中取具有代表性的独立试样，记录厚度、固化历程、保存时间、含水或调湿状态。有意研究吸水效应时，干态和湿态应分组保留，不能把干燥造成的变化当成仪器差异。

首次升温可能同时发生后固化、失水或应力释放。二次扫描虽然热历史更统一，却未必代表原始样品的状态。因此应注明扫描次数、冷却过程及是否存在残余放热。

## 第二步，把定义写进结果

| 信息 | DSC应说明 | DMA应说明 |
|---|---|---|
| 信号 | 热流、热容台阶及基线处理 | `E'`或`G'`、损耗模量、`tanδ`等 |
| Tg取值 | 所选起始点、中点或其他定义 | 模量下降起始、指定损耗峰等 |
| 时间尺度 | 升温速率、程序 | 频率、升温速率及测试模式 |
| 状态稳定性 | 挥发、重叠热事件、继续固化 | 线性响应范围、夹持、滑移及继续反应 |

表格列的是必须解释的信息，不是宣称所有取值方式都等同于某一标准规定。若报告写“按某标准测定”，还须逐项遵守所用版本全文的取值程序。

## 第三步，检查转变是否可辨

热容台阶可能较弱，或与残余固化、焓松弛重叠。DMA的多峰可能涉及不同相或不同松弛过程，不能见到每个峰都叫Tg。

先保留完整曲线与所用基线，再判断一个温度值能否稳定提取。不能为了输出单一数字而强行指定一个不存在的清晰转变。

## 不建立通用换算差值

时间尺度会影响松弛过程的表现，WLF经典工作提供了温度依赖的背景。[3] 但两种方法间的差值还受定义、材料和程序影响，不存在对所有胶膜都成立的固定修正。

若目的只是比较同一工艺的批次一致性，可以优先选定一种清晰定义并保持条件一致；若研究材料转变，则同时报告不同信号比取平均值更有用。

## 报告示例

> 本文分别报告规定热历史下的DSC台阶中点温度与规定频率下的DMA损耗因子峰温度。两者为不同操作定义，未求平均或作固定差值换算；使用温度评价另结合目标温度下的模量与蠕变。

概念文章：[同一层胶膜，为什么冬天脆、夏天软？](/notes/temperature-mechanics/)

## 参考来源

[1] ASTM E1356-25. [官方范围](https://store.astm.org/e1356-25.html)。已读公开范围。

[2] ASTM E1640-23. [官方范围](https://store.astm.org/e1640-23.html)。已读公开范围。

[3] Williams M L, Landel R F, Ferry J D. The Temperature Dependence of Relaxation Mechanisms in Amorphous Polymers and Other Glass-forming Liquids. 1955. [DOI](https://doi.org/10.1021/ja01619a008)。书目核对，用作理论背景，未据原文指定任何拟合常数。

来源查阅层级见各条注记，未获取付费全文。

## English Summary

The same film can give one Tg by DSC and another by DMA. Averaging them or declaring one instrument wrong skips the real issue: the two results may use different definitions from the start. DSC follows heat flow and the heat-capacity step; DMA follows storage modulus, loss modulus and tan delta under oscillation. ASTM E1356 addresses Tg assignment by DSC/DTA, while ASTM E1640 addresses DMA, each with its own specimen-stability conditions. Align the specimen state first: representative coupons from one batch, with thickness, cure history, storage time and moisture condition recorded. Dry and conditioned groups must stay separate when moisture is the subject. A first heating scan may include post-cure, water loss or stress release; a second scan is more uniform in history but may not represent the original state, so the scan number and cooling path belong in the report. Then write the definition into the result: for DSC, the signal, baseline treatment and chosen onset or midpoint; for DMA, the modulus or loss peak used and the frequency or heating rate. Weak steps, overlapping events and multiple DMA peaks require the full curve, not a forced single number. No universal offset between the two methods exists.

---

本文只讨论公开文献与标准中的通用原理，不涉及任何具体工程项目的方案、选型与数据。
