---
title: "附着力合格为什么还起泡：阴极剥离的判据边界"
date: 2027-02-07
draft: false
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

碱化的强弱与电流密度直接相关：供氧越充分、电解质导电性越好，氧还原电流越大，界面 pH 升得越快。这也是为什么阴极剥离试验要在恒温电解液里施加规定电位，而不是泡在纯水里看结果。

## 过保护会引出另一条剥离路径

阴极极化不是越负越好。电位过负时，除了氧还原，还会发生水的还原析氢：

> **2H₂O + 2e⁻ → H₂↑ + 2OH⁻**

氢气在界面聚集形成气泡，既提供机械顶托，又进一步推高局部 pH；对高强钢还需考虑氢渗入带来的氢脆风险。所以现场看到"起泡而非整齐一圈剥离"，除了渗透压，也要查是不是阴极保护电位设得过于负。

这给出了一个平衡：电位不够负，钢得不到充分保护；电位过负，界面被碱和氢双重攻击。保护水平有窗口，不是单调越负越安全。

## 判据怎么看

阴极剥离试验（如 ASTM G8、ISO 15711）通常在划痕/孔径处施加阴极极化，恒温电解液浸泡规定时间，测剥离半径：

| 结果 | 意味着 |
|---|---|
| 剥离半径小 | 界面耐碱化、耐渗透，配套性好 |
| 剥离半径大 | 界面在碱性条件下不稳定，需查前处理、底漆类型、固化 |
| 起泡而非均匀剥离 | 可能有氢气泡或渗透压问题，不只是碱化 |

**注意**：不同标准、不同电位、不同温度下的剥离半径不能直接比较。看到"阴极剥离 3 mm"要同时问清下面五项，缺一项这个数字就没有可比性：

| 必须同时报出的条件 | 为什么影响结果 |
|---|---|
| 标准编号 | 试样构型、划痕规格、评价方法不同 |
| 施加电位与参比电极 | 决定碱化速率与是否析氢 |
| 电解液组成与温度 | 决定导电性与氧扩散速率 |
| 试验时长 | 剥离随时间是扩展过程，不是终点常数 |
| 底材与前处理 | 界面化学本身是变量 |

## 怎么把两个判据一起用

| 阶段 | 用哪个 | 目的 |
|---|---|---|
| 配方筛选 | 拉拔 + 划格 | 快速排除初始附着力差的 |
| 体系验证 | 阴极剥离 | 验证老化后界面的稳定性 |
| 失效归因 | 两个都要 + 断口分析 | 区分"初始就弱"还是"老化后劣化" |

如果拉拔合格但阴极剥离差，问题通常不在"粘不牢"，而在界面**化学成分**——前处理残留、底漆固化不足、或层间在碱性条件下水解。改配方时要动的是界面化学，不是简单提高树脂的初始粘性。

## 一个判断线索

剥离面如果是干净的、沿界面整齐扩展，指向界面化学被碱破坏；如果剥离面带涂层碎屑、参差不齐，指向涂层自身耐水性不足或内应力过大。断口形态比剥离半径数字更能说明机理。

**归因排查顺序**：☐ 先核两种测试的条件是否齐备可比 → ☐ 看断口是界面剥离还是内聚破坏 → ☐ 查前处理残留与表面盐分 → ☐ 查底漆固化度与层间配套 → ☐ 最后核阴极保护电位是否过负。

## 口诀

> **拉拔看起点，剥离看终点；起点合格终点掉，问题在界面化学，不在粘不牢；报半径必报条件。**

## English Summary

A coating system can pass pull-off and cross-cut tests yet blister after salt spray, because those tests measure the initial interface while cathodic disbondment measures the aged interface. Pull-off gives MPa or a rating; cathodic disbondment gives a disbondment radius in millimetres after polarisation in electrolyte. At a scratch, oxygen reduction generates hydroxide — local pH rises above 10, attacking interfacial bonds, while cation migration and osmotic pressure draw water in. Over-protection adds hydrogen evolution, which lifts the film and can pose an embrittlement risk on high-strength steel; protection potential therefore has a window rather than being "more negative is better". Use pull-off and cross-cut for screening, cathodic disbondment for system validation, and both plus fracture analysis for failure attribution. A disbondment radius is only comparable when the standard, potential and reference electrode, electrolyte and temperature, duration, and substrate preparation are all stated. A clean interfacial peel points to alkaline attack; a ragged, coating-covered peel points to poor water resistance or internal stress. All descriptions are generic electrochemical principles.

---

本文只讨论公开文献与标准中的通用原理，不涉及任何具体工程项目的方案、选型与数据。
