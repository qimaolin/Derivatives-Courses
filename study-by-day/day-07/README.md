# Day 7：奇异期权全员

> [课程日历](../../CALENDAR.md) | [蓝图](../../BLUEPRINT.md) | [内容标准](../../可读性/STANDARDS.md)

---

## 📋 课表

| 概念 | 概念+数学 | 数学推导 | 代码 | 其他 |
|------|----------|---------|------|------|
| 0 | 1 | 2 | 0 | 0 |

**工作量估算：** ~7h（含阅读+代码+自测）

---

## ✅ 课程

### #1 DV06 L2 — Digital/Binary期权：不连续的payoff

📖 [打开课程文件](DV06-L2-Digital期权.md) · ``

- [ ] 能从 payoff 图出发，画出 Cash-or-Nothing Digital Call 和 Put 的到期 payoff 形态，并解释"在 K 处跳跃"的含义。
- [ ] 能推导 Digital Call 在 BS 框架下的定价公式：C_digital = e^(-rT) * N(d2)，解释为什么它和普通 Call 的 Delta 形式相似但含义完全不同。
- [ ] 能推导 Digital Call 的 Delta 公式：Δ_digital = e^(-rT) * N'(d2) / (S * σ * √T)，并与普通 Call 的 Delta 做对比。

### #2 DV06 L3 — Asian/Lookback期权：路径依赖的定价技术

📖 [打开课程文件](DV06-L3-AsianLookback.md) · ``

- [ ] 能从 payoff 图出发，分别画出 Asian（算术平均）和 Lookback（固定 strike/浮动 strike）的到期 payoff 形态。
- [ ] 能解释为什么 Asian 期权的定价不能直接用 BS 公式——"均值的分布"不再是简单的对数正态分布。
- [ ] 能用 Monte Carlo 方法为 Asian 期权定价，并实现控制变量法（用 Geometric Asian 的解析解作为控制变量）来大幅降低方差。

### #3 DV06 L4 — Cliquet（棘轮期权）与结构化常用奇异期权

📖 [打开课程文件](DV06-L4-Cliquet.md) · ``

- [ ] 能从 payoff 图出发，画出 Cliquet（棘轮期权）的收益锁定机制——"每年保底 3%，收益锁定，开启下一段"。
- [ ] 能将 Cliquet 分解为一系列 forward-start option 的串联，理解每一段的独立性。
- [ ] 能解释 forward-start option 的定价逻辑：它为什么比标准期权的 Vega 更高、Theta 衰减模式不同。

