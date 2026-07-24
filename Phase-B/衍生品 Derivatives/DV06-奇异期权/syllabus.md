---
status: active
---

# DV06 奇异期权 — Syllabus

> Phase：B · 衍生品谱系
> 前置：DV01、DV02
> 后续：DV07（结构化产品大量使用奇异期权）
> **注意：DV06 是奇异期权（4节）——使用新版编号。**

## 1. 课程定位
不是"奇怪"——是"路径依赖"或"payoff不连续"。这些期权的定价和hedging挑战是衍生品工程的核心课题。

## 2. 课程目标
1. 能推导Barrier期权的BS框架解析解（反射原理）
2. 能解释Digital期权在到期日附近的Delta/Gamma极端行为
3. 能用Monte Carlo+控制变量法定价Asian期权
4. 能理解Cliquet的forward-start Greeks特性

## 3. 章节拆分（4 节）
| # | 标题 | 类型 |
|---|------|------|
| L1 | Barrier期权：敲入/敲出的定价和hedging | 数学推导 |
| L2 | Digital/Binary期权：不连续的payoff | 数学推导 |
| L3 | Asian/Lookback期权：路径依赖的定价技术 | 数学推导 |
| L4 | Cliquet与其他结构化常用奇异期权 | 概念+数学 |

## 4. 交付物
奇异期权定价notebook：Barrier（解析解+MC对照）、Digital（Delta收敛分析）、Asian（MC+控制变量）。
验收：Barrier MC收敛到解析解；Digital Delta在临到期时表现出预期极端行为。

## 5. 参考
- Hull Ch.26
- Haug (2007). *The Complete Guide to Option Pricing Formulas*. McGraw-Hill.
