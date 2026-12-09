---
title: "判断固化程度，DSC、FTIR和凝胶含量各能说明什么？"
date: 2027-01-20
draft: true
description: "热流、官能团和不溶部分是三类信号；先定义所需的固化指标。"
section_label: "方法库"
tags: ["DSC", "FTIR", "固化评价"]
---

一份报告给出"固化度"，另一份给出"凝胶含量"，数值接近，能否互相替代？先把测量对象放在前面。

DSC 测热流，FTIR 测红外吸收，萃取称量测不溶残留。三类信号都可能与固化有关，但对应关系需要分别建立。

## DSC：剩余反应热占多少

对可由反应热追踪、参照反应路径一致的体系，可估算：

> `α_DSC = 1 − ΔH_res / ΔH_tot`

`ΔH_res` 为样品残余反应热，`ΔH_tot` 为同配方未固化参照可释放的总反应热，采用一致的质量归一化基准。填料、挥发物或配方差异不能直接混入同一分母。

先确认基线和积分范围，再检查放热是否与挥发、结晶、分解或玻璃化转变重叠。已有 DSC 研究直接指出固化反应可能在升温过程中发生，且放热可与玻璃化转变重叠。[1]

残余热接近检测下限时，应报告"在本扫描窗口内未检出显著残余放热"，不要凭此单独宣布化学转化率精确等于 100%。配比不当或存在无法通过所选扫描继续的反应时，简单比值也可能失去代表性。

## FTIR：指定官能团消耗了多少

若反应峰与稳定参照峰可分辨，且吸光度与浓度的对应关系在比较条件下可用，可写：

> `α_FTIR = 1 − (A_r/A_ref)_t / (A_r/A_ref)_0`

`A_r` 为反应峰的吸光度指标，`A_ref` 为验证稳定的参照峰指标，0 与 t 表示初始和待测状态。峰面积或峰高的选择、基线及重叠峰处理须一致。

ATR 接触状态和采样深度会影响结果；表面测量不能未经验证就代表厚胶层内部。环氧—胺同步 DSC/FTIR 研究提供了交叉跟踪反应的实例，但其摘要结论只对研究体系成立。[2]

## 凝胶含量：留下了多少不溶聚合物

对无填料、萃取后干燥充分且无其他不溶物干扰的简化情形：

> `g = m_dry,res / m_initial,polymer × 100%`

有填料或不溶添加物时，需单独识别并修正，不能把灰分都算成网络。可溶低聚物的移除、萃取完整性和干燥终点同样影响结果。

ASTM D2765 的公开范围针对交联乙烯类塑料，并说明填料修正及不同程序的差别。[3] 对环氧、聚氨酯等其他体系，需验证溶剂与程序适用性，不可直接把它写成通用合规依据。

## 怎样组织一组有解释力的比较

同配方设置清晰的固化历程，记录混合、温度、时间、厚度和取样位置。优先选择一个直接对应目标反应的主指标，再用另一种信号检查解释是否一致；并非每个问题都必须同时做三项测试。

若 DSC 残余热下降、FTIR 目标峰减少，却仍有性能不足，应继续检查反应均匀性、网络结构或残留物。若三项指标矛盾，先排查基准、取样和方法干扰，不能投票决定"哪个是真的"。

## 报告怎么写

> 以同配方未固化样品的总反应热为参照，按残余热比值估算量热转化程度，并注明积分范围与质量基准。该结果表征所选热反应过程；胶层内部均匀性及目标性能另行验证。

"固化充分"应与工艺目标关联，不能由一个无条件的百分数包办。

概念文章：[表面不粘手，里面就固化了吗？](/notes/surface-dry-vs-cured/)

## 参考来源

[1] Bilyeu B, Brostow W, Menard K P. Characterization Of Epoxy Curing Using High Heating Rate DSC. 2005. [DOI](https://doi.org/10.1520/JAI12797)。已读摘要，支持反应与转变重叠的限制。

[2] Wang L W, Fernando G F. Cure Monitoring of Epoxy Resin by Simultaneous DSC/FTIR. 2014. [DOI](https://doi.org/10.4028/www.scientific.net/AMR.881-883.905)。已读摘要，支持双信号跟踪的实例。

[3] ASTM D2765-16(2024). [官方范围](https://store.astm.org/d2765-16r24.html)。已读公开范围；未读取付费操作全文。

公式为附条件的通用归一化表达，未宣称摘自上述摘要；来源查阅层级见各条注记，未获取付费全文。

## English Summary

Three measurements are often reported as "degree of cure", but they answer different questions. DSC tracks the heat still available from a reaction; FTIR tracks the loss of a specific functional group; gel content tracks the insoluble polymer left after extraction. For a system whose cure path can be followed by reaction heat, the calorimetric conversion is one minus the ratio of residual heat to the total heat of an uncured reference, both on the same mass basis. Fillers and volatiles must not enter that denominator. For FTIR, a reacting peak is normalized against a stable reference peak and compared between the initial and the aged state; sampling depth in ATR mode must not be mistaken for the interior of a thick film. Gel content is the dry insoluble residue divided by the initial polymer mass, with filler corrected separately. ASTM D2765 addresses crosslinked ethylene plastics, not every adhesive system. When the three signals disagree, check baselines, sampling and method interference before voting on which one is true.

---

本文只讨论公开文献与标准中的通用原理，不涉及任何具体工程项目的方案、选型与数据。
