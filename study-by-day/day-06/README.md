# Day 6：信用衍生品+奇异期权开篇

> [课程日历](../../CALENDAR.md) | [蓝图](../../BLUEPRINT.md) | [内容标准](../../可读性/STANDARDS.md)

---

## 📋 课表

| 概念 | 概念+数学 | 数学推导 | 代码 | 其他 |
|------|----------|---------|------|------|
| 0 | 0 | 2 | 1 | 1 |

**工作量估算：** ~8h（含阅读+代码+自测）

---

## ✅ 课程

### #1 DV05 L3 — CDO分层与信用相关性——Gaussian Copula

📖 [打开课程文件](DV05-L3-CDO分层.md) · ``

- [ ] 能画出 CDO 的 waterfall 结构图：标的池 → SPV → Equity/Mezzanine/Senior 三层，标出各层的 attachment/detachment point。
- [ ] 能解释信用相关性是 CDO 分层的"核心定价参数"——为什么高相关性下 equity 层风险降低、senior 层风险上升。
- [ ] 能写出 Gaussian Copula 的完整公式和推导步骤：从边际违约概率到联合违约概率。

### #2 DV05 L4 — 2008年信用危机复盘——模型假设的系统性失效

📖 [打开课程文件](DV05-L4-2008危机复盘.md) · ``

- [ ] 能按时间线叙述 2007-2008 年信用市场的关键事件：CDO 和 CDS 在危机传导中的具体角色。
- [ ] 能列举 Gaussian Copula 在压力下失效的机制——不是"模型错了"，而是假设（相关性不变、流动性无限、房价永远涨）在压力下同时破裂。
- [ ] 能解释"当市场最需要定价和避险的时候，模型告诉你的数字最没有意义"——模型的 procyclicality（顺周期性）。

### #3 DV05 L5 — 动手：分析CDO瀑布结构与相关性敏感性

📖 [打开课程文件](DV05-L5-动手CDO瀑布.md) · ``

- [ ] 能用 Python 实现一个完整的 CDO waterfall 模型：输入违约数量 → 输出各层损失。
- [ ] 能用 Gaussian Copula（单因子）模拟违约相关结构，计算各层的期望损失和 breakeven spread。
- [ ] 能画出"各层期望损失 vs 相关性 ρ"的变化曲线，验证 L3 的理论结论：高相关性下 equity 风险降低、senior 风险上升。

### #4 DV06 L1 — Barrier期权：敲入/敲出的定价和hedging

📖 [打开课程文件](DV06-L1-Barrier期权.md) · ``

- [ ] 能画出全部 8 种 Barrier 期权的 payoff 图（Up/Down × In/Out × Call/Put），并在图上标注障碍价格 H 和行权价 K——不需要任何公式，仅凭 payoff 的定义。
- [ ] 能从 In-Out Parity 出发，将一个 Knock-In 期权的定价问题转化为 Knock-Out + Vanilla 的组合，解释为什么"定价一个 Knock-In 等价于定价一个 Knock-Out"。
- [ ] 能用手算推导 Down-and-Out Call 的 BS 框架解析解——包括反射原理的数学逻辑、镜像项的来源、以及 (S/H)^(2λ) 调整因子的含义。推导不跳步。

