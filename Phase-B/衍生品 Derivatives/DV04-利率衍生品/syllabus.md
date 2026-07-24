---
status: active
---

# DV04 利率衍生品 — Syllabus

> Phase：B · 衍生品谱系（第一门）
> 前置：DV01（BS框架）、DV03（波动率概念）
> 后续：XA01（CVA计算需要IRS）

## 1. 课程编号与名称
**DV04 — 利率衍生品**（Interest Rate Derivatives）

## 2. 课程定位
利率是最大的资产类别。IRS、Swaption、Cap/Floor 是利率市场的核心工具。

## 3. 课程目标
1. 能从零息曲线 bootstrap discount factor 并计算 par swap rate
2. 能用 Black's model 定价 Swaption 和 Cap/Floor
3. 能理解 Hull-White 和 SABR 模型的直觉和适用场景
4. 能构建零息曲线并用 Hull-White 校准定价组合

## 4. 章节拆分（5 节）
| # | 标题 | 类型 | 核心 |
|---|------|------|------|
| L1 | IRS：固定 vs 浮动，定价与使用 | 概念+数学 | 零息曲线bootstrap、discount factor、par swap rate |
| L2 | Swaption：期权上的IRS | 数学推导 | Black's model在利率上的应用与局限 |
| L3 | Cap/Floor：利率的上下限保险 | 数学推导 | Caplet定价、Cap/Floor平价 |
| L4 | 利率模型：Hull-White、SABR | 概念+数学 | 均值回复、波动率微笑、模型trade-off |
| L5 | 动手：定价利率衍生品组合 | 代码 | 零息曲线+Hull-White校准+组合定价+PV01报告 |

## 5. 交付物
利率衍生品定价 notebook：零息曲线bootstrap、Hull-White校准、组合定价+PV01。
验收：零息曲线复现市场discount factor；Hull-White校准pricing error在合理范围。

## 6. 参考
- Hull Ch.4（利率）、Ch.29（利率衍生品）、Ch.32（Hull-White）
- Brigo & Mercurio (2006). *Interest Rate Models*. Springer.
