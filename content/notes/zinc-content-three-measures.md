---
title: "「锌含量 85%」这句话，还差三个限定词"
date: 2026-11-29
draft: false
description: "「锌越多越保护」这句话之所以没法讨论，是因为「多」有三个不同的量法：报告上的质量分数、决定颗粒接触的体积分数、决定保护效果的有效连通量。三个数走向并不一致。"
section_label: "笔记"
tags: ["富锌底漆", "判据", "配方"]
---

一份检测报告写着「锌含量 85%，符合要求」。

这句话是真的，但它没说清 85% 是**哪个** 85%——在这件事上，「多」至少有三种量法，走向并不一致。

（这套体系「上半场导电、下半场堵孔」的完整机理，写在[富锌底漆那篇](/notes/zinc-rich-primer/)里。这里只盯住一个问题：多不多。）

## 三个「多」，不是一个数

| 量法 | 谁决定它 | 回答什么问题 |
|---|---|---|
| **质量分数** | 配方投料 | 采购合不合规 |
| **体积分数** | 锌与树脂的密度差（约六倍） | 颗粒能不能彼此顶住 |
| **有效连通量** | 粒径分布、分散、施工状态 | 有多少锌真的在电路里 |

第一行是报告上那个数；第二行要换算才出现；第三行，**没有任何检测报告会给你**——而决定一块划伤板子会不会返锈的，偏偏是第三行。

## 第二个数：换算之后会缩水

锌的密度 7.14 g/cm³，环氧树脂大约 1.15 g/cm³。同样的质量，锌占的体积只有树脂的六分之一左右。

按 100 g 不挥发分估算，体积单位 cm³：「其余」是锌粉之外的不挥发分，「体积 %」是锌体积占总体积的分数。树脂密度取常见值，实际配方有出入。

| 锌含量 | 锌体积 | 其余 | 体积 % |
|---|---|---|---|
| 90% | 12.6 | 8.7 | 59 |
| 85% | 11.9 | 13.0 | 48 |
| 75% | 10.5 | 21.7 | 33 |
| 65% | 9.1 | 30.4 | 23 |

质量分数从 90% 降到 65%，掉了 25 个点；体积分数从 59% 掉到 23%，掉了 36 个点。**放大了约 1.4 倍。**

更值得注意的是变化速率不是常数：85%–90% 这一段，质量分数每降 1 个点，体积分数降约 **2.3** 个点；到了 70% 附近，每降 1 个点只降约 1 个点。树脂占比越小，同样比例的增减对总体积的影响越剧烈。

反读这个规律：**越往高锌区走，容差越小。** 一个在 80% 上稳稳连通的产品，投料偏 3 个点就可能掉到临界线以下；而在 70% 附近、靠别的手段保证导电的体系，同样的偏差没那么致命。

## 第三个数：断掉的支路不贡献电流

把膜里的锌粒网络想成一堆并联的电阻支路：某条支路断了，它的贡献就是零，其余支路要分担更多。

所以「膜里有多少锌」和「膜里有多少锌还在导电」是两个数，差额来自三种情况：

- **被树脂完全包住的颗粒**——孤岛，自己氧化完就结束；
- **颗粒之间只有点接触**——接触电阻大，等效于一条高阻支路；
- **膜在固化或服役中收缩、微裂**——原本相切的颗粒被拉开。

第三种最容易被忽略：它不发生在配方阶段，发生在成膜之后。同一桶漆，喷得薄一点、固化快一点、基材温度低一点，成膜后的连通状态就可能不一样。所以**同样标 85% 的两个产品，性能可以差很远**——投料相同，不等于成膜后的网络相同。

## 过量的代价分两层

「越多越好」不成立，不只是「多花的钱没换来性能」——过量本身会破坏别的东西，而且分两层：

| 层面 | 过量的后果 | 为什么 |
|---|---|---|
| **配方层** | 树脂不足以包裹和粘结颗粒，附着力下降、柔韧性变差、抗冲击变差 | 树脂在这个体系里的角色是胶水，胶水不够，骨架就散 |
| **施工层** | 厚膜开裂（尤其无机富锌，单道干膜 90 μm 以上风险明显上升） | 树脂少，膜承受收缩应力的能力低 |

第二层是施工经验值，不是条文，方向却一致：**树脂少了，膜撑不住自己的收缩应力。**

所以取舍不是「锌多一点还是少一点」，而是：**在保证连通的前提下，把树脂留到够用为止。** 连通是下限（配方的 CPVC，也就是树脂刚好填满颗粒间隙的那一点），树脂够用是上限，窗口在中间。

![图 1 · 锌含量与保护能力的关系示意](/images/zinc-content-window.svg)

*图 1 · 示意关系，非实测数据。左侧孤岛区加锌有效；中段最平，再加也不更保护；右侧过量区，附着力与抗开裂性下降。CPVC（物定的线）与标准 80%（人划的线）位置接近但并不重合。*

## 反过来问：低于那条线，就一定不行吗

标准里的线（比如 80%）是**采购与验收的线**：让「富锌」这个词有可核对的下限，不是一条性能分界。

低于它的体系在某些场合仍然够用，条件是这几条同时成立：

- 服役环境温和（不长期浸水、氯离子不高），锌耗得慢；
- 有面漆或中间漆挡住水和氧，离子通路受限，对导电网络的依赖下降；
- 膜厚足够，即使局部不连通，屏障仍能兜住。

反过来也成立：**高于那条线，也不保证保护**——网络不连通时，85% 和 65% 的表现可能一样差。

「锌多就保护得好」之所以流传，是它在窄条件下确实成立（配方稳定、施工规范、环境中等）；推广到所有情况就不对了。

## 该问的问题

「锌含量多少」没法直接回答。要换成这一句才能答：

> **这层膜里，有多少锌是并联在电路里的？**

这个数没有标准答案，只能靠三件事逼近：测干膜电阻、做划伤盐雾或实海暴露看保护半径、切开看截面里颗粒的接触状态。都不便宜，但比在一个错的数字上反复讨论便宜。

口诀：

> **质量看合规，体积看接触，连通看保护。三个「多」不同步，只有一个说了算。**

## English Summary

A test report saying "85% zinc, compliant" is true but incomplete: "how much" has three different measures, and they do not move together. Mass fraction is set by the charge and answers a procurement question. Volume fraction follows from the density gap between zinc at 7.14 g/cm3 and epoxy resin at roughly 1.15 g/cm3, and governs whether particles can touch. Effective connectivity depends on particle size distribution, dispersion and application, and no report supplies it — yet it decides whether a scribed panel rusts. Convert 100 g of non-volatile solids: 90 percent zinc by mass is about 59 percent by volume, 85 percent about 48 percent, and 65 percent about 23 percent. A 25-point mass drop becomes a 36-point volume drop, amplified about 1.4 times. The rate is not constant. Between 85 and 90 percent each mass point costs roughly 2.3 volume points; near 70 percent it costs about one. Tolerance therefore tightens as zinc loading rises. Particles fully encapsulated by resin, high-resistance point contacts, and shrinkage or microcracking after film formation all remove branches from the conductive network, so two coatings both labelled 85 percent can perform very differently. Excess zinc carries two costs: too little binder to hold the particle skeleton together, and cracking in thick films, especially above 90 micrometres dry film for inorganic zinc. The line in the standard is a procurement floor, not a performance boundary. The question worth asking is: how much zinc in this film is actually in the circuit?

---

本文只讨论公开标准与文献中的通用原理，不涉及任何具体工程项目的方案、选型与数据。
