---
title: "吸水率与水蒸气透过率，分别回答什么问题？"
date: 2027-02-10
draft: true
description: "区分净增重、透过通量和材料参数，并把条件带入比较。"
section_label: "方法库"
tags: ["吸水率", "WVTR", "扩散"]
---

两份报告，一份写质量百分数，另一份写g/(m²·d)，都被拿来评价“阻水”。先看单位，就知道它们没有直接测同一个量。

## 吸水称量：先认清净质量变化

干态质量为`m_0`，浸泡后按一致方法去除表面水并称量，质量为`m_t`。表观质量变化率为：

> `w_t = (m_t − m_0) / m_0 × 100%`

若同时有增塑剂、低聚物或其他成分溶出，`m_t-m_0`是吸入与流失的净结果。数值小，未必意味着进入的水少。必要时通过再干燥称量或溶出分析区分两者，并说明再干燥可能引起的进一步变化。

固定干燥基准、浸泡温度、时长、尺寸、边缘暴露与称量间隔。ASTM D570公开范围为塑料浸水吸收测量，并列出片材厚度适用范围，不能对任意超薄胶膜直接宣称符合。[1]

若报告平衡吸水量，需预先规定接近平衡的判据。若只测某个时点，就如实报告该时点，不能把它改名为饱和吸水率。

## 透湿称量：看稳态斜率

以质量法为例，在膜两侧保持规定温湿度条件，确认有效传质阶段质量随时间近似线性，计算：

> `WVTR = |dm/dt| / A`

`A`为有效透过面积。报告质量变化方向、取值区间、重复试样及密封空白。边缘泄漏、装置本身的漂移或气相传质阻力，都可能影响表观结果。

ASTM E96/E96M公开范围包括干燥剂法与水法，强调温度和两侧湿度条件需随结果报告。[2] 不同条件下的WVTR不能直接当成材料排名。

## 厚度与驱动力怎样归一化

区分三个量：

| 量 | 定义 | 典型SI单位 |
|---|---|---|
| 通量或WVTR | 单位面积质量通过速率 | kg/(m²·s) |
| 透过度（permeance） | `J/Δ p` | kg/(m²·s·Pa) |
| 渗透系数（permeability） | `Jl/Δ p` | kg/(m·s·Pa) |

这里按质量通量定义，若改用摩尔通量须同步改单位。渗透系数归一化需要满足适当的均匀膜、稳态和驱动力假设。多层结构、缺陷、浓度相关扩散或明显表面阻力下，得到的更适合称为规定条件下的表观参数，不能保证与厚度无关。[3]

## 能不能用吸水曲线求扩散系数

只有在扩散模型、几何与边界条件适用时才可以。均匀平板两面吸收与单面涂层的边界不同，不能套同一时间系数；若体积变化、反应或溶出明显，应先判断简单Fick模型是否仍合适。

优先检查厚度改变后特征时间是否与模型预期相容，以及拟合残差是否呈系统性偏差。得到一个拟合D，不等于证明全部传输机理已被解释。

## 报告示例

> 本组结果为规定温度、浸泡时长和厚度下的表观质量变化率，未认定已达平衡。另一组透湿结果按有效面积与稳态质量斜率计算，附两侧湿度与膜厚。两类指标分别解释，不作直接换算。

概念文章：[吸水率低，就一定阻水好吗？](/notes/water-absorption-vs-barrier/)

## 参考来源

[1] ASTM D570-22. [官方范围](https://store.astm.org/d0570-22.html)。已核对浸水吸收及适用试样范围。

[2] ASTM E96/E96M-24a. [官方范围](https://store.astm.org/e0096_e0096m-24a.html)。已核对质量法WVTR范围与条件报告要求。

[3] Wijmans J G, Baker R W. The solution-diffusion model: a review. 1995. [DOI](https://doi.org/10.1016/0376-7388(95)00102-I)。书目核对，作为模型背景；公式和单位为通用定义整理。

来源查阅层级见各条注记，未获取付费全文。

## English Summary

One report gives a mass percentage; another gives grams per square metre per day. Both are used to judge moisture resistance, but the units already show they measure different things. In gravimetric absorption, a dried coupon of mass m0 is immersed, surface water is removed consistently, and the gain is (mt minus m0) divided by m0. If plasticizer, oligomer or other species leach out, that difference is net uptake, not water alone; a small value need not mean little water entered. Fix the drying basis, temperature, duration, dimensions, edge exposure and weighing intervals. ASTM D570 covers plastics immersion with a stated sheet-thickness scope, so it should not be claimed for arbitrary ultrathin films. For vapor transmission, hold defined humidity on each side, confirm a linear mass-loss region, and divide the steady slope by effective area. Edge leakage, device drift and gas-phase resistance all affect the apparent result; ASTM E96/E96M requires the temperature and humidity conditions to be reported. Flux, permeance and permeability are three different quantities, and normalization to permeability assumes a homogeneous dense film at steady state. Multilayers, defects and concentration-dependent diffusion break that assumption. A fitted diffusion coefficient is not proof that the whole transport mechanism is understood.

---

本文只讨论公开文献与标准中的通用原理，不涉及任何具体工程项目的方案、选型与数据。
