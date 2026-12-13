---
title: "吸水率低，就一定阻水好吗？"
date: 2027-02-07
draft: true
description: "能存多少水、进水有多快，以及水能否持续穿过，是三个不同的问题。"
section_label: "笔记"
tags: ["吸水", "扩散", "透湿"]
---

拿到一张材料表，吸水率一栏很低，便把它列入高阻水材料。这个推断少了一个问题：吸水率量的是留在材料里的水，还是穿过材料的水？

## 存量与通量分开看

把干燥试样放入水中，一段时间后称重，得到的是净质量变化。达到平衡之前，这个数同时受吸水能力与迁移速度影响。

透湿试验则在膜两侧建立水蒸气驱动力，观察水持续通过的速率。一个问“试样增重多少”，另一个问“单位时间、单位面积通过多少”。ASTM的吸水与水蒸气透过方法分别对应这两类问题。[1,2]

较小的短时吸水量，可能意味着材料平衡吸水量低，也可能只是水暂时尚未到达内部。单个时点不能把两种解释分开。

## 水要先进入，再迁移

对适合用溶解—扩散模型描述的致密膜，渗透可分为进入材料、在其中扩散、从另一侧离开的过程。[3]

在一维、均匀、稳态、参数可视为常数且两侧存在适当溶解平衡的近似下：

> `J = P·Δp / l；P = D·S`

`J`为质量或摩尔通量，`l`为厚度，`Δ p`为水蒸气分压差，`D`为扩散系数，`S`为按同一单位体系定义的溶解度系数，`P`为渗透系数。

于是，能进入多少与进入后走多快共同决定透过。低溶解度并不自动等于低渗透系数，因为扩散系数也在起作用。

## 水还可能改变胶膜

若水使聚合物增塑、溶胀或改变微观结构，扩散系数可能随浓度和时间变化。多层膜、微孔和缺陷通道也可能偏离简单的均匀致密膜模型。

因此，不能一边看到明显非线性或持续结构变化，一边仍把所有曲线强行拟合为单一常数D。模型是否适用，要让数据来检验。

## 厚度不能漏掉

在上述稳态模型成立时，同种材料加厚，通量会下降。但吸水达到相近平衡程度所需的特征时间，常按厚度平方增长，即`t~ l^2/D`。

这说明薄试样和厚试样在同一浸泡时间的吸水结果可能不同，即使材料本身没有变化。厚度既影响通过速度，也影响测量是否接近平衡。

## 回到材料表

读到吸水率，先问温度、时间、厚度、干燥基准，以及是否有溶出物。读到透湿率，再问两侧湿度、有效面积、密封、厚度和稳态。

**吸水率告诉你特定条件下材料留住了多少净质量；阻水评价还需要穿透过程的证据。**

配套方法：[吸水率与水蒸气透过率，分别回答什么问题？](/methods/water-absorption-vs-wvtr/)

## 参考来源

[1] ASTM D570-22. [官方范围页](https://store.astm.org/d0570-22.html)。塑料浸水吸收行为的测量范围。

[2] ASTM E96/E96M-24a. [官方范围页](https://store.astm.org/e0096_e0096m-24a.html)。水蒸气透过率的测量范围及报告条件。

[3] Wijmans J G, Baker R W. The solution-diffusion model: a review. 1995. [DOI](https://doi.org/10.1016/0376-7388(95)00102-I)。已核对书目，作为模型背景；本文公式为注明假设的一维通用推导，未引用该文实测数据。

来源查阅层级见各条注记，未获取付费全文。

## English Summary

A low water-absorption figure on a data sheet does not by itself qualify a film as a good moisture barrier. Absorption measures how much water the material holds; permeation measures how much passes through. Before equilibrium, a short-term weight gain reflects both capacity and transport rate, so one time point cannot distinguish them. For a dense membrane described by the solution–diffusion model, flux equals permeability times the partial-pressure difference divided by thickness, with permeability the product of diffusivity and solubility. Low solubility therefore does not guarantee low permeability, because diffusivity also acts. If water plasticizes, swells or restructures the polymer, the diffusion coefficient stops being constant, and multilayer films, pores and defects depart from the homogeneous dense-film model. Thickness matters twice: at steady state it lowers flux, while the characteristic time to approach absorption equilibrium grows with thickness squared. A thin coupon and a thick film can show different uptake at the same immersion time even for identical material. Read absorption with its temperature, time, thickness and drying basis; read transmission with its humidity gradient, effective area, sealing and steady state.

---

本文只讨论公开文献与标准中的通用原理，不涉及任何具体工程项目的方案、选型与数据。
