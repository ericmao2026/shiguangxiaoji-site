---
title: "两份剥离报告，什么条件下才有资格比较？"
date: 2027-02-24
draft: true
description: "先对齐几何、材料状态、速度和破坏模式，再比较平均剥离力。"
section_label: "方法库"
tags: ["剥离试验", "可比性", "断口"]
---

两份报告都写N/mm，一份高一些，能否直接说它粘得更牢？单位一致只是比较的起点，几何、时间尺度和破坏路径都可能不同。

## 先对齐接头与载荷

记录被粘物种类、厚度、刚度、胶层厚度和制样历程。再对齐剥离角、夹持方式、速度、温度及调湿状态。

ASTM D903公开范围明确，其比较性剥离结果对应规定预处理、温度和试验速度。[1] 不同结构应选匹配的方法；压敏胶带、T形剥离和刚挠接头不能只因都叫“剥离”，就共用一个结果解释。

归一化为单位宽度力`F/b`，可以处理一定范围内的宽度差异，却不能自动消除角度、背材弯曲和胶层耗能的差别。Kendall的经典工作为剥离臂弹性贡献提供理论背景。[2]

## 再对齐样品状态

同样写“室温固化”，并不保证固化时间、实际温度、膜厚和保存湿度一致。老化后的试样还需注明取出后多久测、是否冷却、是否再调湿，以及这些步骤是否会引起恢复或失水。

比较初始值与老化值时，不仅比较力值，也比较破坏模式。若初始为胶层内聚破坏，老化后变为界面附近脱开，平均力可能接近，但薄弱位置已经转移。

## 平均值从哪一段曲线来

保留原始曲线，并在看结果之前规定有效区间及异常处理方式。起始峰、稳定剥离段、末端释放和被粘物撕裂对应不同过程，不应随意挑取最漂亮的一段。

若存在锯齿或黏滑，应报告波动及其位置。若裂纹暂停、跳跃，机器横梁位移也不一定等于裂纹推进距离，不能直接据此计算局部裂纹速度。

有独立试样时，先在每条有效曲线上计算预定汇总量，再评价试样间变异。曲线上成千上万个采样点不是成千上万个独立接头。

## 断口要与数值同行

记录两侧照片、残胶分布和混合破坏区域，必要时用显微或表面分析确认。基材撕裂、夹持滑移或剥离臂断裂是否形成有效结果，应按目标与所选方法明确处理，不得静默删除。

“内聚破坏”和“界面破坏”的试样即使力值相同，也不代表界面状态相同。前者表明本次裂纹经过胶层，后者提示界面附近区域是所观察的薄弱路径；都不能单凭标签推出所有服役条件下的结论。

## 一张可比性表

| 项目 | 至少保留的信息 |
|---|---|
| 制样 | 批次、表面处理、胶层厚度、固化历程 |
| 试样结构 | 宽度、两侧材料与厚度、夹持及剥离几何 |
| 状态 | 保存、调湿、老化及测试前恢复时间 |
| 加载 | 温度、速度、角度及所用方法版本 |
| 数据 | 原始曲线、有效区间、平均方法、独立试样数与离散程度 |
| 破坏 | 两侧照片、破坏位置、混合模式及无效情况 |

## 报告示例

> 在相同接头结构、温度、速度和取值规则下，处理组单位宽度剥离力高于对照组，并同时报告独立试样变异和破坏模式。结果表明该接头在所测条件下抗剥离表现提高，未将其直接等同于界面热力学粘附功增加。

若条件不齐，最可靠的工作通常是补齐信息或重设可比对照，而不是给两个数乘一个未经验证的换算系数。

概念文章：[剥离强度高，就说明界面结合好吗？](/notes/peel-strength-vs-adhesion/)

## 参考来源

[1] ASTM D903-98(2025). [官方范围](https://store.astm.org/d0903-98r25.html)。已核对比较性剥离及预处理、温度和速度范围；完整程序需查所用标准全文。

[2] Kendall K. Thin-film peeling—the elastic term. 1975. [DOI](https://doi.org/10.1088/0022-3727/8/13/005)。书目核对，用于剥离力学背景，不据未读取的全文指定任何通用修正系数。

来源查阅层级见各条注记，未获取付费全文。

## English Summary

Two peel reports both state newtons per millimetre, but matching units is only the starting point. Record adherend type, thickness, stiffness, adhesive thickness and specimen history, then align peel angle, grip arrangement, speed, temperature and conditioning. ASTM D903 ties comparative peel results to specified preparation, temperature and testing speed; pressure-sensitive tape, T-peel and flexible-to-rigid joints should not share one interpretation merely because all are called peel. Normalizing force by width handles some width differences but cannot remove differences in angle, backing bend or adhesive dissipation. Sample state matters too: room-temperature cure does not fix cure time, actual temperature, film thickness or storage humidity. After aging, record time out of the chamber, cooling and reconditioning. Compare failure mode as well as force — a shift from cohesive to near-interface failure may relocate the weak path while the average force stays similar. Define the valid curve interval and outlier treatment before reading the result; initial peaks, steady peel, end release and adherend tearing are different events. Thousands of data points on one curve are not thousands of independent joints. Keep raw curves, both fracture faces and any invalid specimens in the report.

---

本文只讨论公开文献与标准中的通用原理，不涉及任何具体工程项目的方案、选型与数据。
