---
title: "拉拔、划格、划痕：三个附着力测试，各答什么问题"
date: 2027-01-03
draft: false
description: "三个方法都叫『附着力测试』，但一个数以 MPa 计、一个数以等级计、一个数以牛顿计。它们测的不是同一件事。"
section_label: "笔记"
tags: ["附着力", "测试方法", "判据"]
---

现场最常听到的一句争执是："拉拔都 5 MPa 了，怎么还掉？"——因为拉拔和掉漆之间，隔着一个方法适用范围的问题。

三个方法都挂着"附着力"的名字，但给出的数不同量纲、对应不同失效模式，不能互相换算，更不能互相替代。

## 三个方法各答什么

| 方法 | 输出 | 答的问题 | 对应标准 |
|---|---|---|---|
| 拉拔（pull-off） | MPa，破坏强度 | 把涂层从基材正面"拽开"要多大力 | ISO 16276-1 / ASTM D4541 |
| 划格（cross-cut） | 0–5 级 | 网格切割后，涂层抵抗剥离的能力 | ISO 2409 / ISO 16276-2 / ASTM D3359 |
| 划痕（scratch） | 临界载荷 N | 划针渐进加载下，涂层失效的临界点 | ASTM D2197 / ISO 12137 |

> **名称辨析**：现场常说的"划圈法"是另一个方法（GB/T 1720，划圈仪按圈数评级），和国际上说的划痕法（scratch，渐进载荷测临界力）不是一回事。两者名字像，输出形式也不同——别把"划圈几级"当成"划痕多少牛"。

一句话区分：**拉拔测强度，划格测结合完整性，划痕测抗划剥离**。

## 为什么数字不能互比

**拉拔的力是垂直于表面的。** 它测的是正拉强度，对涂层-基材界面的法向结合敏感。但它对层间剪切、边缘剥离不敏感——体系在实际服役中更多是受剪、受弯、受冲击，这些拉拔测不到。5 MPa 的拉拔值很高，但涂层可能在划格下 2 级就掉。

**划格是网格切割 + 胶带剥离。** 它测的是切割边缘抗剥离扩展的能力，本质上引入了刻痕应力和胶带粘附力。它给出的是等级不是强度，优点是快、现场可做、对表面处理质量敏感；缺点是主观性较强，胶带粘性、切割刀具、划格间距都会影响结果。

**划痕是渐进加载。** 划针以递增载荷划过涂层，记录涂层失效的临界载荷。它同时包含正压和剪切，更接近"被硬物刮"的工况，对韧性、附着力、硬度都敏感——所以它其实不是纯附着力测试，是一个复合指标。

结论：**三个方法之间不存在换算公式**。看到"拉拔换算成划格几级"的说法，基本可以判定是不懂方法边界。

## 断口位置比数字更重要

三个方法给出的数字都只是表象，真正有诊断价值的是**断口在哪一层**：

| 断口位置 | 名称 | 说明什么 |
|---|---|---|
| 涂层内部 | 内聚破坏（cohesive） | 涂层自身强度不足，或固化不良 |
| 涂层-底材界面 | 界面破坏（adhesive） | 附着力问题：表面处理、底材状态、配套性 |
| 底材内部 | 底材破坏 | 附着力已超过底材强度，结果"顶格" |

一个反直觉的点：拉拔结果"底材破坏"不是好事也不是坏事——它说明附着力大于底材强度，测不到真实上限了。这时换更强的胶水也测不出更高值。

## 怎么选方法

| 场景 | 首选 | 理由 |
|---|---|---|
| 实验室配方筛选、定量对比 | 拉拔 | 给数字，重复性好，能算统计 |
| 现场快速普查、大面积筛查 | 划格 | 快、无需设备、对表面处理敏感 |
| 抗刮擦、耐磨工况（如搬运、装配） | 划痕 | 载荷渐进，接近真实机械作用 |
| 老化前后配套性衰减 | 拉拔 + 划格组合 | 一个看强度、一个看界面完整性 |

**不要只用一个方法下结论**。配方开发阶段建议拉拔 + 划格双测：拉拔看有没有量化提升，划格看边缘会不会先掉。两者背离时，往往说明界面和本体强度一个改善、一个恶化，值得深挖。

## 一个常见误判

把三个方法测出的结果排成"好/中/差"的顺序，比如"拉拔 5 MPa = 优秀、划格 1 级 = 优秀"。这是错的——三个方法的合格线来自不同标准、不同应用场景，没有统一换算表。判断合格与否，必须回到具体规格书要求用哪个方法、合格线是多少。

## 口诀

> **拉拔拽开看强度，划格切网看掉漆，划痕加压看临界；三个数不同量纲，谁也换不成谁。**

## English Summary

Pull-off, cross-cut and scratch tests are all called adhesion tests, but they answer different questions. Pull-off measures tensile strength normal to the surface in MPa, sensitive to the substrate interface but blind to shear and edge lifting. Cross-cut gives a 0–5 rating after tape pull, sensitive to surface preparation but operator-dependent. Scratch testing yields a critical load under progressive loading, closer to mechanical damage but actually a composite of adhesion, hardness and toughness. There is no conversion between them. Note that the Chinese term "划圈法" (GB/T 1720, rotating scribe) is a different method from the scratch test. What matters diagnostically is the fracture location: cohesive failure inside the coating points to weak or under-cured film, adhesive failure at the interface points to preparation or compatibility, and substrate failure means adhesion exceeded the substrate strength. Choose by scenario: pull-off for quantitative screening, cross-cut for rapid site surveys, scratch for abrasion-prone service. Use pull-off and cross-cut together in development — when they disagree, bulk strength and interfacial integrity are moving in opposite directions. Test methods and standards cited are from open literature.

---

本文只讨论公开文献与标准中的通用原理，不涉及任何具体工程项目的方案、选型与数据。
