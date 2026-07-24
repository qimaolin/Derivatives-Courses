---
status: active
---

# DV02 Greeks 体系 — Syllabus

> 课程体系：衍生品与金融工程（Derivatives-Courses）
> Phase：A · 期权地基
> 学习者画像：已完成 DV01，能独立实现 BS 定价，理解 d1/d2/N(d1)/N(d2) 的金融含义

---

## 1. 课程编号与名称

**DV02 — Greeks 体系**（The Greeks: Risk Language of Options）

定位：Phase A 第二门课。Greeks 不是"希腊字母表"——是期权风险的语言。每个 Greek 回答一个问题："什么变了，我的仓位会怎样。"

---

## 2. 课程定位

一句话：**掌握期权风险的语言——用 Delta/Gamma/Vega/Theta/Rho 描述任意期权组合的风险暴露，并设计 delta-gamma hedge。**

DV01 教会了你"期权值多少钱"。DV02 教你"这个价格在什么情况下会变、变多少"。定价是静态的——Greeks 是动态的。交易员 90% 的时间不是在算价格——是在看 Greeks。

---

## 3. 前置 / 后续课程

- **前置：** [[DV01]] BS 公式、d1/d2/N(d1)/N(d2)
- **后续：** [[DV03]] 波动率——Vega 是理解 IV 的入口
- **后续：** [[DV06]] 奇异期权——Barrier 的 Greeks 不连续性
- **后续：** [[DV07]] 结构化产品——Greeks 是卖方对冲的核心

---

## 4. 课程目标

学完本课，你应当能够：
1. **能算**：对任意期权组合计算 Delta/Gamma/Vega/Theta/Rho 暴露矩阵
2. **能对冲**：用标的做 Delta hedge、用另一个期权做 Gamma hedge
3. **能模拟**：Monte Carlo 模拟对冲后组合的 1 天 PnL 分布
4. **能解释**：Gamma-Theta 跷跷板关系及其对 PnL 的含义
5. **能选择**：根据组合的 Greeks 特征选择合适的对冲工具和频率

---

## 5. 核心问题

- Delta hedge 能消除方向风险——但为什么对冲后的组合仍然有风险？
- 为什么 option trader 最关注 Gamma 而不是 Delta？
- Vega 最大在哪里？为什么这对波动率交易很重要？
- Gamma 和 Theta 的跷跷板：long gamma 的人每天在亏什么？short gamma 的人在赌什么？

---

## 6. 必学概念清单

| 概念 | 定义 | 数学符号 |
|------|------|---------|
| Delta | 期权价格对标的的一阶偏导——等效股票仓位 | Δ = ∂V/∂S |
| Gamma | Delta 对标的一阶偏导——Delta 的变化速度 | Γ = ∂²V/∂S² |
| Vega | 期权价格对波动率的偏导——波动率敏感度 | ν = ∂V/∂σ |
| Theta | 期权价格对时间的偏导——时间衰减 | Θ = ∂V/∂t |
| Rho | 期权价格对利率的偏导——利率敏感度 | ρ = ∂V/∂r |
| Delta Hedge | 用 Δ 份标的消除组合的方向风险 | Π = V - Δ·S |
| Delta-Gamma Hedge | 用标的+另一期权同时消除 Delta 和 Gamma | Π = V - Δ·S - γ·V₂ |
| BS PDE | Greeks 之间的无套利关系 | Θ + ½σ²S²Γ + rSΔ - rV = 0 |
| Dollar Gamma | Gamma × S² ——现金化的 Gamma 暴露 | $Γ = Γ × S² × 1% |

---

## 7. 章节拆分

| # | 标题 | 学习要点 | 类型 | 预计课时 |
|---|------|---------|------|---------|
| L1 | Delta：方向性风险 | Delta = payoff 图的斜率；离散 vs 连续 hedging 的 PnL 差距 | 数学推导 | 2h |
| L2 | Gamma：Delta 的变化速度 | Gamma 是 payoff 曲线的曲率；为什么 high Gamma 意味着频繁调仓 | 数学推导 | 2h |
| L3 | Vega：波动率敏感度 | 为什么 Vega 最大在 ATM；Vega 与期限的关系 | 数学推导 | 1.5h |
| L4 | Theta：时间衰减 | Gamma-Theta 跷跷板的 BS PDE 推导；long gamma = short theta | 数学推导 | 1.5h |
| L5 | 动手：组合 Greeks 与 delta-gamma hedge | 多期权组合的 Greeks 矩阵；对冲工具选择；Monte Carlo PnL 模拟（1000条路径，1天 horizon） | 代码 | 2.5h |

---

## 8. 实操内容

| Notebook | 内容 |
|----------|------|
| `notebooks/greeks-hedging.ipynb` | 组合 Greeks 计算 + delta-gamma hedge + Monte Carlo PnL 模拟（1000路径，1天horizon） |

---

## 9. 产出物与验收标准

| 产出物 | 验收标准 |
|--------|---------|
| Greeks 分析 notebook + 对冲方案 | ①组合 Greeks 矩阵（Delta/Gamma/Vega/Theta/Rho 各自来源）②对冲前后 PnL 分布对比（直方图）③Delta-gamma hedge 后 1 天 PnL 标准差显著小于未对冲组合 |

---

## 10. 考核标准

- [ ] 能写出 BS 框架下 Call/Put 的 Delta/Gamma/Vega/Theta/Rho 公式
- [ ] 能从 BS PDE 推导 Gamma-Theta 跷跷板关系
- [ ] 能计算多期权组合的净 Greeks 暴露
- [ ] 能设计并实现 delta-gamma hedge
- [ ] 能解释对冲后残余风险的来源和量级

---

## 11. 推荐资源

- Hull, J.C. (2022). *Options, Futures, and Other Derivatives* (11th ed.). Ch.19
- Sinclair, E. (2010). *Option Trading: Pricing and Volatility Strategies and Techniques*. Wiley. Ch.4-6
- Taleb, N.N. (1997). *Dynamic Hedging: Managing Vanilla and Exotic Options*. Wiley.

---

## 12. 来源 / 核验状态

| 事实 | 来源类型 | 核验日期 | 失效条件 |
|------|---------|---------|---------|
| Greeks 公式（BS 框架） | Hull 第 11 版 §19 | 无需核验（经典教材） | 教材新版修订 |
| Gamma-Theta 关系（BS PDE） | Hull §15.6 | 无需核验 | — |
| 对冲后 PnL 模拟方法 | 教学构造 | 2026-07 | — |
