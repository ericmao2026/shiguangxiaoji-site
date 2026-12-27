---
title: "阴极保护不是锌越多越好：保护电流到底从哪来"
date: 2027-01-24
draft: false
description: "富锌底漆靠的不是锌含量这个数字，是锌粒之间那条电子通路，以及电解质形成的离子回路。断一条，锌再多也不保护。"
section_label: "笔记"
tags: ["富锌底漆", "阴极保护", "电化学"]
---

规格书写"锌含量 ≥ 80%"，于是有人把它当成唯一指标：含量越高越好。但现场常见的是，80% 的锌粉底漆保护失败，70% 的反而没事。差别不在锌的总量，在锌能不能把电子送到钢面。

## 阴极保护要成立，得同时通两条路

牺牲阳极保护钢，本质是一个短路的原电池。锌比铁活泼，锌失电子（阳极溶解），电子经导电通路流到钢面，钢接收电子成为阴极，表面只发生氧的还原而不溶解铁。

这个回路必须**两条路同时通**：

| 回路 | 靠什么通 | 断了会怎样 |
|---|---|---|
| 电子通路 | 锌粒之间接触、锌粒与钢基材接触 | 电子到不了钢面，锌白牺牲 |
| 离子通路 | 涂层下的电解质水膜（含盐） | 离子回路断，电流无法闭合 |

**两个反直觉的推论**：

其一，完全干燥的环境里，阴极保护其实不工作——没有电解质，离子回路是断的。但这不在意，因为干燥环境本来腐蚀也慢。

其二，锌含量高但分散差、树脂包覆过厚，锌粒彼此不接触，电子通路断。这时锌只是昂贵的填料，不是牺牲阳极。

## 为什么存在临界 PVC

锌粉要导电，粒子之间必须接触。这要求锌的体积分数超过一个临界值——**临界颜料体积浓度（CPVC）**。低于它，锌粒被树脂隔开，涂层是绝缘的；高于它，锌粒连成网络，电子才能流动。

> **富锌底漆是故意设计在 CPVC 附近的体系**——这是它和普通防腐底漆最大的不同。普通底漆要优选低于 CPVC 保证致密，富锌底漆要靠近甚至略超 CPVC 保证导电。

这个"连成网络"不是线性变好的。导电通路在临界点附近才突然形成，之前电阻率高得几乎不导电；跨过临界点后继续加锌，导电性提升很快趋于平缓，而孔隙率和力学强度却持续变差。所以锌含量曲线和防腐效果曲线并不重合，中间存在一个最优区间。

但也不要过头。远超 CPVC 后，树脂不足以包覆颜料，涂层孔隙率上升，力学强度和附着力下降，反而给腐蚀介质开了通道。导电性和屏蔽性在这里是一对矛盾，配方就是在两者之间找平衡。

## 电流从哪来、能撑多久

阴极保护不是"加一次锌管一辈子"。锌作为牺牲阳极，是按电化学当量持续消耗的：保护电流流过多久，就有对应质量的锌被氧化成 Zn²⁺ 溶出。

持续时间取决于三件事：

| 变量 | 影响 |
|---|---|
| 锌的有效电化学容量 | 只有真正接入导电网络的锌才参与放电，孤立锌粒不算 |
| 保护电流密度需求 | 暴露面积越大、电解质盐度与含氧量越高，需求越大 |
| 涂层屏障作用 | 屏障越好、渗入的水和氧越少，电流需求越低、锌消耗越慢 |

这里有个常被误读的关系：**富锌底漆里屏障和牺牲阳极是互相帮衬的**。电阻率适度升高会限制阴极保护电流、减慢锌消耗；但电阻率高到电子通路断，又失去保护。所以追求"电阻率越低越好"同样不对——过低意味着孔隙连通、电解质容易渗到钢面，反而加速消耗。

这也解释了为什么富锌底漆在重防腐体系里几乎总搭配中间漆和面漆：面漆承担屏蔽、减少水氧侵入，底漆只在划伤和缺陷处提供阴极保护。把全部希望压在一层底漆上，锌消耗完就失去后备。

## 怎么判断导电通路通不通

不要只信锌含量数字，要测：

| 方法 | 看什么 | 判据 |
|---|---|---|
| 体积电阻率 | 涂层干膜的导电能力 | 电阻率低说明通路已形成；须注明测试电压与厚度 |
| 开路电位（OCP） | 钢/涂层体系的电位 | 电位负移到钢的阴极保护区间，说明锌在极化钢面；**必须注明参比电极** |
| 划伤浸泡 | 划痕处是否先锈 | 阴极保护有效时，划痕周围应受保护不扩展 |

一个实用判据：**测 OCP**。如果涂了富锌底漆的钢，开路电位仍接近裸钢的自腐蚀电位，说明锌没有把钢阴极极化——不管锌含量写多少。反过来，只报一个"电位 −0.9 V"却不写相对于哪个参比电极，这个数字也无法判定。

## 一个常被忽略的前提

阴极保护不是孤立的。它要求锌与钢**直接接触**（电接触）。如果中间夹了一层绝缘的氧化皮、油污或旧涂层，电子通路断了，锌含量再高也白搭。

这也是为什么表面处理等级（Sa2.5）对富锌底漆比对其他底漆更关键——它不只是"干净"，更是"导电接触面"。喷砂粗糙度同样影响接触面积：太光滑不利于锌粒嵌合与 anchoring，太深则可能留下尖峰处膜厚不足。

## 现场排查清单

- ☐ 先核规格书锌含量的口径：干膜质量分数、总配方质量分数，还是金属锌含量
- ☐ 测干膜体积电阻率，确认电子通路是否真的形成
- ☐ 测 OCP 并注明参比电极，看钢面是否真的被阴极极化
- ☐ 查前处理等级与表面残留，排除绝缘层隔断电接触
- ☐ 查层间配套与面漆屏蔽，评估锌消耗速率是否合理

## 口诀

> **锌多不等于保护，通路通才算数；电子走锌粒，离子走水膜，断一条就白搭。**

## English Summary

A zinc-rich primer does not protect by zinc content alone. Sacrificial protection requires a short-circuited galvanic cell with two paths open at once: an electron path through contacting zinc particles to the steel, and an ion path through the electrolyte film under the coating. High zinc content with poor dispersion or thick resin encapsulation leaves particles isolated, so the zinc is wasted. Zinc particles must exceed the critical pigment volume concentration to touch and conduct; that is why zinc-rich primers are formulated near CPVC, unlike ordinary primers. Conductivity improves sharply near the percolation threshold and then levels off, while porosity keeps rising, so an optimum exists rather than a monotonic benefit. Zinc is consumed electrochemically at a rate set by the current demand, exposure area and electrolyte — only particles wired into the network contribute. Topcoats reduce water and oxygen ingress and slow zinc depletion. Verify conductivity with volume resistivity, open circuit potential (always stating the reference electrode) and scribed-panel exposure. Surface preparation to Sa2.5 matters not just for cleanliness but for electrical contact. All descriptions are generic electrochemical principles.

---

本文只讨论公开文献与标准中的通用原理，不涉及任何具体工程项目的方案、选型与数据。
