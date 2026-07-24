---
status: active
---

# XA01 估值调整 — Syllabus

> Phase：C · 工程与收口
> 前置：DV04（IRS）、DV05（CDS曲线）、FN01（Monte Carlo）
> 后续：CD（对冲方案中的CVA hedge）

## 1. 课程定位
2008年之后，衍生品估值不再只是BS公式——对手方可能违约、你的融资有成本、你的资本占用有机会成本。XVA是"衍生品交易的真实价格"。

## 2. 章节（4节）
| # | 标题 | 类型 |
|---|------|------|
| L1 | CVA：对手方信用风险的定价 | 数学推导 |
| L2 | DVA：自身信用风险的争议 | 概念+讨论 |
| L3 | FVA/KVA/MVA：资金、资本、保证金的成本 | 概念 |
| L4 | 动手：计算IRS组合的CVA | 代码 |

## 3. 交付物
CVA计算notebook + XVA总览表。验收：CVA量级在notional的0.1-1%；EE profile形状正确（先增后减）；Wrong-Way Risk方向正确。

## 4. 参考
- Gregory (2010). *Counterparty Credit Risk*. Wiley.
- Hull Ch.24 (CVA/DVA); Basel III documents
