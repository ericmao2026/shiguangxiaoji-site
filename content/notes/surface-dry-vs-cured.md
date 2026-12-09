---
title: "表面不粘手，里面就固化了吗？"
date: 2027-01-17
draft: true
description: "表面状态、溶剂挥发与反应转化率，不能用一个“干了”概括。"
section_label: "笔记"
tags: ["固化", "成膜", "环氧"]
---

一层胶已经不粘手，切开却仍偏软。也可能表面和内部都没有明显黏性，耐溶剂表现仍达不到预期。说它“没干透”很方便，却把几种过程混在了一起。

## “干”至少有三层意思

溶剂挥发，使体系中可流动的小分子减少；物理成膜，使聚合物逐渐形成连续层；化学固化，则通过反应改变分子结构。三者可以同时发生，也可以只发生其中一部分。

热塑性聚合物可以不经化学交联而成膜；无溶剂反应型胶也可以不靠溶剂挥发而固化。因此，不能把所有胶膜都理解为“溶剂走了，胶就好了”。

表干或不粘手，只描述特定操作条件下的表面表现。它既没有逐层检查膜内的残留挥发物，也没有数出反应基团消耗了多少。

## 配比正确，还差一个反应过程

对环氧—胺体系，当量配平提供反应物用量的依据。混合之后，温度、时间、扩散和混合均匀性决定反应如何推进。

随着网络形成，体系黏度上升，分子运动受限。若固化过程中玻璃化转变温度逐渐接近或超过反应温度，反应可能明显减慢。停止观察到流动，不代表所有反应基团已经消耗。

反过来，升温后反应继续，也不能脱离材料体系，直接指定一套通用后固化制度。过热可能引起挥发、变形或分解。

## 固化度要说明怎么算

差示扫描量热法（DSC）观察热流，红外光谱（FTIR）观察官能团的吸收变化。两者可以互相补充，但并非在所有条件下给出完全相同的“固化度”。已有环氧—胺研究用同步DSC/FTIR跟踪固化，说明两种信号可用于同一反应过程的比较。[1]

这不意味着任何一次测量都能直接读出绝对转化率。DSC可能遇到残余反应与玻璃化转变重叠；FTIR需要明确跟踪哪个峰、如何归一化、取样是否有代表性。DSC研究也直接讨论了扫描过程中反应与转变重叠的问题。[2]

凝胶含量又是另一种口径：规定萃取条件下，有多少聚合物留在不溶部分。形成了不溶网络，仍可能存在未反应基团。因此，凝胶含量不是所有化学基团的转化率。

## 没有残余放热，也要继续解释

残余放热很小，可能说明在所选扫描窗口内可检测的剩余反应很少。也可能是配比偏离、反应通道改变、信号低于检测能力，或者样品已发生其他变化。

把“未检测到”写成“绝对不存在”，会把方法边界抹掉。判定工艺是否足够，还要结合预定性能与用途。

## 该问哪几个问题

先确认这层膜靠什么成膜，再确认化学反应、挥发和温度历程是否存在厚度方向差异。最后选取能对应目标过程的信号，而不是在表干、硬度或凝胶含量中任选一个作为全部性能的替身。

**不粘手可以作为过程观察，固化是否充分需要明确的反应口径和性能证据。**

配套方法：[判断固化程度，DSC、FTIR和凝胶含量各能说明什么？](/methods/cure-degree-dsc-ftir-gel/)

## 参考来源

[1] Wang L W, Fernando G F. Cure Monitoring of Epoxy Resin by Simultaneous DSC/FTIR. 2014. [DOI](https://doi.org/10.4028/www.scientific.net/AMR.881-883.905)。摘要核对了研究对象与同步测量结论，不将其推广为所有胶黏剂的统一结果。

[2] Bilyeu B, Brostow W, Menard K P. Characterization Of Epoxy Curing Using High Heating Rate DSC. 2005. [DOI](https://doi.org/10.1520/JAI12797)。摘要支持固化放热与玻璃化转变可能重叠；文中具体升温速率不作为本系列通用条件。

来源查阅层级见各条注记，未获取付费全文。

## English Summary

A film that is no longer tacky may still be soft inside, and a film that is dry throughout may fail a solvent-rub test. Calling both under-cured mixes several distinct processes. Solvent evaporation reduces mobile small molecules; physical film formation builds a continuous polymer layer; chemical curing changes molecular structure through reaction. A thermoplastic can form a film without crosslinking, and a solvent-free reactive system can cure without evaporation. Touch dryness describes only the surface under a specific set of conditions. For epoxy–amine systems, equivalent balance sets the reactant ratio, but temperature, time, diffusion and mixing quality decide how far the reaction actually proceeds. As the network forms, viscosity rises and molecular motion slows; if the glass transition approaches the cure temperature, the reaction can stall before all groups are consumed. DSC follows heat flow and FTIR follows functional-group absorption, but neither reads an absolute conversion in every case. Gel content measures insoluble polymer after extraction, not the fraction of reacted groups. A small residual exotherm means little detectable reaction in the chosen scan window, not a proven 100 percent conversion.

---

本文只讨论公开文献与标准中的通用原理，不涉及任何具体工程项目的方案、选型与数据。
