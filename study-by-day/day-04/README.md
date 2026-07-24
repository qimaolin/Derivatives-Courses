# Day 4：波动率后半+利率衍生品开篇

> [课程日历](../../CALENDAR.md) | [蓝图](../../BLUEPRINT.md) | [内容标准](../../可读性/STANDARDS.md)

---

## 📋 课表

| 概念 | 概念+数学 | 数学推导 | 代码 | 其他 |
|------|----------|---------|------|------|
| 0 | 2 | 1 | 1 | 0 |

**工作量估算：** ~8h（含阅读+代码+自测）

---

## ✅ 课程

### #1 DV03 L5 — 方差互换与波动率交易

📖 [打开课程文件](DV03-L5-方差互换与波动率交易.md) · ``

- [ ] 能解释方差互换（Variance Swap）的 payoff 结构：实现方差 - 行权方差。
- [ ] 能推导为什么方差互换可以用一篮子不同 strike 的期权静态复制——log contract 的逻辑。
- [ ] 能理解 1/K² 加权的数学来源（与 L4 的 VIX 公式形成闭环）。

### #2 DV03 L6 — 动手：从期权价格提取波动率曲面

📖 [打开课程文件](DV03-L6-提取波动率曲面.md) · ``

- [ ] 能用 Newton-Raphson 方法从期权市场价格反推隐含波动率（IV）。
- [ ] 能绘制波动率微笑曲线、期限结构图、和三维曲面图。
- [ ] 能检查曲面上的静态套利条件（butterfly spread 非负、calendar spread 合理）。

### #3 DV04 L1 — IRS：固定 vs 浮动，定价与使用

📖 [打开课程文件](DV04-L1-IRS利率互换.md) · ``

- [ ] 能从一组离散的零息利率出发，bootstrap 出任意期限的 discount factor，并解释为什么必须用 bootstrap 而不能直接对利率平均。
- [ ] 能推导 par swap rate 公式：从"固定端 PV = 浮动端 PV"出发，显式写出两端的现金流并化简浮动端为 \(1 - \text{DF}(T_N)\) 的 telescoping sum。
- [ ] 能计算任意期限的 par swap rate，并解释该利率的金融含义——它不是"市场对未来利率的平均预期"，而是"使 IRS 在期初价值为零的那个固定利率"。

### #4 DV04 L2 — Swaption——期权上的IRS

📖 [打开课程文件](DV04-L2-Swaption.md) · ``

- [ ] 能区分 Payer Swaption 和 Receiver Swaption 的 payoff 方向——不是靠背诵，而是能从"担心利率涨还是跌"这个需求推导出来。
- [ ] 能从 Black's model 出发，写出 Swaption 价格的完整表达式，并解释每一项的金融含义（forward swap rate S、annuity factor A、d1、d2）。
- [ ] 能推导为什么 Swaption 的定价公式在结构上和股票 Call Option 的 BS 公式高度相似——并准确指出"相似"背后的关键差异（A 取代了 S 的位置）。

