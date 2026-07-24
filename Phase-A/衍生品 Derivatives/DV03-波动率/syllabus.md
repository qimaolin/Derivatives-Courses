---
status: active
---

# DV03 波动率 — Syllabus

> Phase：A · 期权地基（第三门）
> 前置：DV01（BS公式）、DV02（Vega概念）
> 后续：DV04（利率模型中的波动率）、DV07（结构化产品对冲中的Vega hedge）、CD（Vega对冲工具选择）

---

## 1. 课程编号与名称

**DV03 — 波动率**（Volatility: From History to Surface）

定位：波动率不是 BS 公式里的一个参数——它是一个市场。

---

## 2. 课程定位

一句话：**从历史波动率到隐含波动率、从微笑到曲面、从 VIX 到方差互换——理解波动率是理解期权市场的钥匙。**

---

## 3. 课程目标

学完本课，你应当能够：
1. **能区分**：HV 和 IV——一个向后看、一个向前看，它们的差就是 VRP
2. **能解释**：波动率微笑的成因——Crashophobia、杠杆效应
3. **能读取**：波动率曲面的三个维度——strike（微笑）、tenor（期限结构）、IV 水平
4. **能计算**：从 CBOE 公式推导 VIX、理解 VIX futures contango
5. **能交易**：方差互换的静态复制逻辑、波动率风险溢价的系统性交易
6. **能提取**：从期权市场报价反推 IV 曲面，用 Newton-Raphson

---

## 4. 章节拆分（6 节）

| # | 标题 | 类型 | 核心 |
|---|------|------|------|
| L1 | 历史波动率 vs 隐含波动率 | 概念 | HV 是统计量、IV 是市场出清价格；VRP 是交易信号 |
| L2 | 波动率微笑 | 概念+数学 | 1987后 OTM Put IV > ATM/OTM Call；Crashophobia + 杠杆效应 |
| L3 | 波动率曲面 | 概念 | 三维：strike × tenor × IV；短期陡、长期平 |
| L4 | VIX：构造、交易、VIX futures 升水 | 概念+数学 | CBOE公式推导；contango对VIX ETF的侵蚀 |
| L5 | 方差互换与波动率交易 | 概念+数学 | 静态复制（1/K²加权）、VRP交易、Dispersion trading |
| L6 | 动手：从期权价格提取波动率曲面 | 代码 | Newton-Raphson反推IV + 曲面绘制 + 套利检查 + 方差互换复制 |

---

## 5. 交付物

- **波动率曲面提取 notebook**：IV反推算法、微笑曲线图、期限结构图、三维曲面图、butterfly/calendar套利检查、30天方差互换静态复制
- **验收标准**：曲面无静态套利（butterfly arbitrage和calendar arbitrage检查通过）；方差互换复制权重与1/K²加权理论形态一致

---

## 6. 考核标准

- [ ] 能解释 IV > HV 不代表"期权被高估"——需要分解 VRP、事件风险、定价偏差
- [ ] 能画出波动率微笑并标注 OTM Put 的 IV 溢价
- [ ] 能从 VIX 公式推导其与 variance swap 的关系
- [ ] 能解释 variance swap 为什么可以用一篮子期权静态复制
- [ ] 能用 Python 从期权价格提取 IV 曲面并检查套利条件

---

## 7. 推荐资源

- Hull Ch.20（波动率微笑）、Ch.26（VIX和方差互换）
- CBOE VIX White Paper (2019)
- Derman, E. & Miller, M. (2016). *The Volatility Smile*. Wiley.
- Sinclair, E. (2010). *Option Trading*. Ch.8-9（波动率交易实务）

---

## 8. 来源 / 核验状态

| 事实 | 来源 | 核验日期 |
|------|------|---------|
| VIX计算方法 | CBOE VIX White Paper 2019 | 2026-07 |
| 波动率微笑成因 | Hull §20; Derman & Miller | 无需核验 |
| 方差互换复制 | Demeterfi et al. (1999) | 无需核验 |
