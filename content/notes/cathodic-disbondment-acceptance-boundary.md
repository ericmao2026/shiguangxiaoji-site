---
title: "附着力合格为什么还起泡：阴极剥离的判据边界"
date: 2027-02-07
draft: true
description: "拉拔 5 MPa 达标，盐雾后却沿划痕起泡。因为拉拔测的是初始强度，阴极剥离测的是失效后的界面——两个完全不同的时间点。"
section_label: "笔记"
tags: ["阴极剥离", "附着力", "失效判据"]
---

一套体系拉拔合格、划格 0 级，盐雾 1000 小时后却沿划痕起了一圈泡，剥离半径有几毫米。检测数据都是真的，冲突出在**测的是两个不同时间点**。

## 拉拔测"开始时"，阴极剥离测"失效后"

拉拔和划格测的是涂装完成、未老化的初始界面强度。阴极剥离（cathodic disbondment）测的是：在电解液和阴极极化条件下，涂层从缺陷边缘向外剥落多少。

| 维度 | 拉拔 / 划格 | 阴极剥离 |
|---|---|---|
| 时间点 | 初始状态 | 老化/极化后 |
| 应力来源 | 外力拉/切 | 界面碱化、渗透压、氢气泡 |
| 判据 | MPa 或级别 | 剥离半径（mm） |
| 回答什么 | 现在粘得牢不牢 | 缺陷处会不会自己扩散 |

**一个体系可以同时通过拉拔、却在阴极剥离上失败**——这不是数据矛盾，是两个指标本就不互相覆盖。

## 剥离是怎么发生的

涂层有划痕或针孔时，钢在这里暴露。如果钢被阴极保护（富锌底漆或外加电流），缺陷处的氧还原反应产生氢氧根：

> **O₂ + 2H₂O + 4e⁻ → 4OH⁻**

局部 pH 升到 10 以上，强碱环境破坏涂层-钢界面的化学键，同时 Na⁺ 向阴极区迁移维持电中性，渗透压把水吸入界面。三者叠加，涂层从缺陷边缘一圈圈剥离。

> **关键点**：阴极保护本身是好的（抑制钢的溶解），但它的副产物 OH⁻ 会攻击界面。这就是防腐体系里"保护"和"附着力"之间的内在矛盾。

## 判据怎么看

阴极剥离试验（如 ASTM G8、ISO 15711）通常在划痕/孔径处施加阴极极化，恒温电解液浸泡规定时间，测剥离半径：

| 结果 | 意味着 |
|---|---|
| 剥离半径小 | 界面耐碱化、耐渗透，配套性好 |
| 剥离半径大 | 界面在碱性条件下不稳定，需查前处理、底漆类型、固化 |
| 起泡而非均匀剥离 | 可能有氢气泡或渗透压问题，不只是碱化 |

**注意**：不同标准、不同电位、不同温度下的剥离半径不能直接比较。看到"阴极剥离 3 mm"要同时问：按哪个标准、什么电位、多少天、多少度。

## 怎么把两个判据一起用

| 阶段 | 用哪个 | 目的 |
|---|---|---|
| 配方筛选 | 拉拔 + 划格 | 快速排除初始附着力差的 |
| 体系验证 | 阴极剥离 | 验证老化后界面的稳定性 |
| 失效归因 | 两个都要 + 断口分析 | 区分"初始就弱"还是"老化后劣化" |

如果拉拔合格但阴极剥离差，问题通常不在"粘不牢"，而在界面**化学成分**——前处理残留、底漆固化不足、或层间在碱性条件下水解。改配方时要动的是界面化学，不是简单提高树脂的初始粘性。

## 一个判断线索

剥离面如果是干净的、沿界面整齐扩展，指向界面化学被碱破坏；如果剥离面带涂层碎屑、参差不齐，指向涂层自身耐水性不足或内应力过大。断口形态比剥离半径数字更能说明机理。

## 口诀

> **拉拔看起点，剥离看终点；起点合格终点掉，问题在界面化学，不在粘不牢。**

## English Summary

A coating system can pass pull-off and cross-cut tests yet blister after salt spray, because those tests measure the initial interface while cathodic disbondment measures the aged interface. Pull-off gives MPa or a rating; cathodic disbondment gives a disbondment radius in millimetres after polarisation in electrolyte. At a scratch, oxygen reduction generates hydroxide — the local pH rises above 10, attacking interfacial bonds, while cation migration and osmotic pressure draw water in. The coating peels outward from the defect. Cathodic protection suppresses steel dissolution but its by-product attacks adhesion: an inherent tension in protective systems. Use pull-off and cross-cut for screening, cathodic disbondment for system validation, and both plus fracture analysis for failure attribution. Always state the standard, potential, temperature and duration when quoting a radius. A clean interfacial peel points to alkaline attack; a ragged, coating-covered peel points to poor water resistance or internal stress. All descriptions are generic electrochemical principles.

---

本文只讨论公开文献与标准中的通用原理，不涉及任何具体工程项目的方案、选型与数据。
