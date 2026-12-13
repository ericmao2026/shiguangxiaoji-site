---
title: "玻璃鳞片的长径比：为什么不是越薄越好"
date: 2026-12-13
draft: false
description: "「片越薄，长径比越大，屏蔽越好」这句话对了一半。长径比是比值，磨细的时候片径和厚度往往一起变小——比值可能原地不动，而代价已经付了。"
section_label: "笔记"
tags: ["玻璃鳞片", "配方", "判据"]
---

玻璃鳞片的资料里常见一句话：**片越薄，长径比越大，屏蔽越好。**

这句话是对的。它错在让人以为「更薄」是一个可以单独调节的旋钮。

（迷宫效应的完整机理、三个前提和适用边界，写在[玻璃鳞片那篇](/notes/glass-flake-maze/)里。这里只讲长径比这一个参数。）

## 长径比是比值，不是厚度

τ = 1 + (L / 2W)·Vf 这个式子里，进公式的是 **L/W**——一个比值，不是一个绝对尺寸。

这意味着：**厚度减半，只有片径不变时，长径比才翻倍。**

![图 1 · 片径与厚度同时减半时长径比不变](/images/flake-aspect-ratio.svg)

*图 1 · 三组片按实际长宽比例绘制。左：原片；中：片径与厚度一起减半，L/W 不变；右：只减厚度，L/W 翻倍。示意图自绘。*

而现实中，「变薄」这个动作很少单独发生。

## 磨细的时候，两个维度一起动

玻璃鳞片是磨出来的：把玻璃薄片或玻璃纤维破碎、筛分，得到片状颗粒。这个工艺决定了——**破碎会同时作用于片径和厚度**。

原因不复杂。片状颗粒最脆弱的尺寸方向就是厚度方向，磨到一定阶段，继续输入能量，优先发生的是「碎成更小的片」，而不是「把已有的片削得更薄」。想得到更薄的片，需要更精细的工艺控制，成本随之上去了。

所以「换一个更薄的牌号」这件事，实际拿到的往往是：**厚度降了，片径也降了。**

如果两者按同样比例降，L/W 一点没变，τ 也一点没变——而你已经付了三笔代价。

## 三笔代价

| 代价 | 机制 | 后果 |
|---|---|---|
| **比表面积翻倍** | 片状颗粒的表面积主要由两个大面贡献，近似与厚度成反比 | 润湿所需的树脂更多，黏度上升，配方要让出体积 |
| **取向变差** | 片越薄，在剪切场里越容易弯曲、折叠 | 折起来的片，有效片径减半，L/W 跟着减半 |
| **破碎与断口** | 薄片在膜内受应力时更易断裂 | 断口是新的缺陷起点，也可能是界面渗水的入口 |

第一条可以算。片状颗粒的比表面积近似为：

```
S ≈ 2 / (ρ · W)
```

取玻璃密度 2.5 g/cm³：厚度 5 μm 时约 0.16 m²/g，厚度 2.5 μm 时约 0.32 m²/g。

**厚度减半，比表面积翻倍。** 多出来的这部分表面全都要树脂去润湿——而玻璃鳞片体系的树脂本来就不宽裕（它工作在临界颜料体积浓度附近，见[富锌那篇](/notes/zinc-rich-primer/)里同一个逻辑）。

第二笔代价更隐蔽：折叠。薄片在喷涂的剪切流里会卷起来，卷起来之后，它在扩散路径上的投影长度只剩一半，等于把你的 L/W 打了个对折。**你以为买到了 200:1，实际在膜里跑的是 100:1。**

## 那这句话为什么会流传

因为它来自一次真实的工艺进步。

早期的玻璃鳞片用吹泡法：把玻璃吹成薄泡再破碎，片厚通常在 3–18 μm。后来出现的旋转工艺能把厚度做到 3 μm 以下，而片径不必等比缩小，长径比因此大幅提升。

所以「越薄越好」这句话在它被说出来的那个语境里，描述的是一件真事：**新工艺的片又薄又大，性能确实更好。**

但它是**工艺代际的差别**，不是配方层面的旋钮。看到「现在能做到 2 μm」，正确的读法是「这一代工艺比上一代强」，而不是「下次把片磨薄点就行」。

## 所以该问什么

不问「有多薄」，问这三个：

- **L/W 是多少？** 而且要问清这个数是 D50 算的还是按上限算的——同一批料，两个算法能差一倍。
- **厚度是标称还是实测？** 「5±2 μm」取上限还是取下限，L/W 能差一倍以上。
- **磨细之后片径掉了多少？** 如果供应商只给你厚度，没给片径，这个数就没法算。

如果只能记住一句：**薄不是目的，比值才是。只压厚度不保片径，等于花钱买了个更大的比表面积。**

口诀：

> **片薄要看片多大。只薄不大，白花；又薄又大，才算。**

## English Summary

The claim that thinner flakes give a higher aspect ratio and better barrier performance is only half true. Aspect ratio is L/W — a ratio, not a thickness. In practice, reducing thickness usually reduces flake diameter as well, so L/W may not improve at all. Thinner flakes also carry costs: a doubled specific surface area and higher resin demand, poorer orientation as flakes fold in shear flow, and increased susceptibility to fracture. What the claim really describes is a genuine generational advance in process technology — thinner flakes with diameter maintained — not a simple formulation knob. So instead of asking how thin the flakes are, ask for the measured L/W, the actual rather than nominal thickness, and the diameter loss after milling. Thickness is not the goal; the ratio is.

---

本文只讨论公开文献与标准中的通用原理，不涉及任何具体工程项目的方案、选型与数据。
