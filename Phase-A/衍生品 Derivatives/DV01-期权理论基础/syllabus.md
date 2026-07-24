---
status: active
---

# DV01 期权理论基础 — Syllabus

> 课程体系：衍生品与金融工程（Derivatives-Courses）
> Phase：A · 期权地基
> 学习者画像：已完成 QC MQ01/MQ02 或具备等价数学基础，能熟练使用 Python（NumPy/SciPy/Matplotlib），有概率论与统计推断基础

---

## 1. 课程编号与名称

**DV01 — 期权理论基础**（Option Pricing Foundations）

定位：Phase A 第一门课。从 payoff 图出发，逐步建立期权定价的完整直觉。不要求随机微积分前置——用二叉树建立离散直觉，再过渡到 Black-Scholes 的连续极限。

---

## 2. 课程定位

一句话：**从 payoff 图开始，建立期权定价的完整直觉——不只是会用 BS 公式，是理解公式里每一项从哪来、代表什么、什么时候不能用。**

期权不是"金融产品目录里的一个条目"。期权是 payoff 的形状——买入 Call 是"我看涨，亏有限赚无限"，卖出 Put 是"我看不跌，赚有限亏有限"。这四个基本位置是所有衍生品分析的起点。

DV01 是整个 Derivatives-Courses 的地基。学完这门课，你画得出任何一个期权组合的 payoff 图，推得出 BS 公式的每一步，写得出手写的 BS 定价器。后面的 Greeks（DV02）、波动率（DV03）、奇异期权（DV06）和结构化产品（DV07）都建立在这个地基之上。

---

## 3. 前置 / 后续课程

- **前置：** [[MQ01]] 概率统计直觉（概率分布、期望、方差、正态分布）
- **前置：** [[MQ02]] 量化建模数学（线性代数、随机过程入门）
- **后续：** [[DV02]] Greeks 体系——BS 公式是 Greeks 计算的起点
- **后续：** [[DV03]] 波动率——隐含波动率需要从 BS 公式反推
- **后续：** [[DV06]] 奇异期权——BS 框架的扩展和突破
- **后续：** [[DV07]] 结构化产品构造——期权组合的实际应用

> 依赖链：**MQ01/MQ02 → DV01 → DV02 → DV03 | DV06 | DV07**

---

## 4. 课程目标

学完本课，你应当能够：

1. **能画**：画出任意 Call/Put 组合的 payoff 图，标出盈亏平衡点、最大盈亏、四个基本位置的风险结构。
2. **能推**：从一阶段二叉树出发，完整推导 BS 公式——每一步标注用了什么假设、做了什么等价变换。
3. **能解释**：用自己的话向有数学基础但不做衍生品的人解释——N(d1) 为什么是 Delta、N(d2) 为什么是行权概率、为什么定价公式里没有 μ。
4. **能写**：用 Python 从零实现 BS 定价器——不是调包，是手写 d1、d2、N()，并输出每一个中间变量的金融含义。
5. **能区分**：说清楚风险中性定价和真实世界定价的区别——不是"假设投资者不关心风险"，是数学等价。
6. **能判断**：知道 BS 公式的每一个假设在真实市场中不成立时的后果——连续交易、无交易成本、波动率恒定、利率恒定。

---

## 5. 核心问题（贯穿全课）

- BS 公式里为什么没有 μ（标的的真实预期收益率）？这是整门课最重要的一个"为什么"。
- N(d1) 和 N(d2) 看起来只差一个 σ√T——它们各自代表什么？为什么一个叫 Delta、一个叫行权概率？
- 二叉树取了极限变成 BS——这个极限过程中，哪些东西保留了、哪些东西消失了？
- 如果我告诉你"BS 假设波动率恒定"，你应该怎么用 BS 公式？是不用了吗？

---

## 6. 必学概念清单

| 概念 | 一句话定义 | 数学符号 |
|------|-----------|---------|
| Payoff 图 | 到期时衍生品价值随标的价格变化的函数图像 | Payoff(S_T) |
| 期权的四个基本位置 | 买入Call / 卖出Call / 买入Put / 卖出Put | Long Call, Short Call, Long Put, Short Put |
| 一阶段二叉树 | 标的两状态模型——无套利定价的逻辑起点 | S_u, S_d, p* |
| 风险中性概率 | 使衍生品价格 = 折现后期望 payoff 的概率测度 | p* = (e^(rΔt) - d)/(u - d) |
| Delta Hedge | 用 Δ 份标的消除期权的方向性风险 | Δ = (C_u - C_d)/(S_u - S_d) |
| 复制组合 | 用标的+债券精确复制期权的 payoff | Replicating Portfolio |
| Black-Scholes 公式 | 欧式期权在几何布朗运动假设下的解析定价公式 | C = S·N(d1) - K·e^(-rT)·N(d2) |
| d1 / d2 | BS 公式的核心中间变量——d1 决定 Delta，d2 决定行权概率 | d1 = [ln(S/K) + (r+σ²/2)T] / (σ√T) |
| N(·) | 标准正态分布的累积分布函数 | Φ(·) |
| 风险中性定价 | 在等价鞅测度下，衍生品价格 = 折现后期望 payoff | V_t = e^(-r(T-t)) · E^Q[Payoff] |
| 鞅 | 未来期望值等于当前值的随机过程——公平游戏 | E[X_{t+1} | F_t] = X_t |
| Girsanov 定理 | 改变概率测度时漂移改变、波动率不变 | dW^Q = dW^P + λ dt |
| 几何布朗运动 | BS 框架下标的价格的随机过程假设 | dS/S = μdt + σdW |
| Put-Call Parity | Call 和 Put 价格之间的无套利关系 | C - P = S - K·e^(-rT) |

---

## 7. 章节拆分（Lessons）

| # | 标题 | 学习要点 | 类型 | 预计课时 |
|---|------|---------|------|---------|
| L1 | 期权的 payoff 图：Call/Put 的四个基本位置 | 四张 payoff 图、四种对市场的看法、盈亏平衡点、最大盈亏、有限损失 vs 无限损失 | 概念 | 1.5h |
| L2 | 期权定价的直觉：一阶段二叉树 | 无套利定价的逻辑起点、复制组合、风险中性概率的第一次出现、Delta hedge 的起源 | 数学推导 | 2h |
| L3 | Black-Scholes 推导：从二叉树到连续时间 | 多阶段二叉树取极限、中央极限定理→正态分布、BS 公式每一项的来源 | 数学推导 | 2.5h |
| L4 | 风险中性定价：改变概率测度的直觉 | 为什么可以用无风险利率折现、测度变换的直觉、μ 为什么消失了 | 概念+数学 | 2h |
| L5 | 鞅与 Girsanov 定理（直觉层面） | 鞅=公平游戏、Girsanov=改变漂移保持波动、从 P 到 Q 的完整图景 | 概念 | 1.5h |
| L6 | 动手：用 Python 实现 BS 定价 | 逐行实现 BS 公式、理解每个中间变量、与市场数据对照 | 代码 | 2h |

---

## 8. 实操内容

### Python Notebook

| Notebook | 内容 | 路径 |
|----------|------|------|
| BS 定价器 | 逐行实现 BS Call/Put 定价；可调参数 S/K/T/r/σ；输出 price + d1 + d2 + N(d1) + N(d2) + 各 Greek；含 payoff 图绘制 | `notebooks/bs-pricing.ipynb` |

### 动手任务

每节 lesson 的 §5 包含具体动手任务。L6 是集中的 notebook 实现课。

---

## 9. 产出物

| 产出物 | 验收标准 |
|--------|---------|
| Python BS 定价器 notebook | ①支持 Call/Put ②可调参数（S, K, T, r, σ）③输出 price + d1 + d2 + N(d1) + N(d2) + Delta/Gamma/Vega/Theta/Rho ④含 payoff 图绘制 ⑤所有 cell 可一次运行无报错 |
| 推导笔记（可选，建议手写或 LaTeX） | 能从二叉树出发，完整推导 BS 公式的每一步 |
| Payoff 图集 | 四张基本位置 + Put-Call Parity 的图形验证 |

**定量验收标准：** BS 定价器输出与 Bloomberg/公开数据源的期权价格对照（允许 BS 假设与市场的系统偏差——BS 价格和市场价格的差本身就是波动率微笑的来源）。

---

## 10. 考核标准

学完本课，逐条自检：

- [ ] 能画出任意 Call/Put 组合的 payoff 图，标出盈亏平衡点和最大盈亏
- [ ] 能手算一阶段二叉树的期权价格（给定 S, K, u, d, r）
- [ ] 能解释风险中性概率和真实概率的区别——不许用"投资者风险中性"这种错误说法
- [ ] 能从二叉树取极限的直觉出发，解释 BS 公式中正态分布从哪来
- [ ] 能写出 BS 公式并解释每一项的金融含义：S·N(d1) 和 K·e^(-rT)·N(d2) 分别代表什么
- [ ] 能用自己的话解释：为什么 BS 公式里没有 μ
- [ ] 能用 Python 从零实现 BS 定价器——不是调 `py_vollib`，是手写 d1、d2、N()
- [ ] 能列出 BS 模型的全部假设，并说出每个假设在真实市场中不成立时的后果
- [ ] 能通过 Put-Call Parity 验证定价器的正确性

---

## 11. 推荐资源

**核心教材：**
- Hull, J.C. (2022). *Options, Futures, and Other Derivatives* (11th ed.). Pearson. Chapter 13, 15.
- Shreve, S.E. (2004). *Stochastic Calculus for Finance I: The Binomial Asset Pricing Model*. Springer. Chapter 1.

**补充阅读：**
- Black, F. & Scholes, M. (1973). "The Pricing of Options and Corporate Liabilities." *Journal of Political Economy*, 81(3), 637-654.
- Merton, R.C. (1973). "Theory of Rational Option Pricing." *Bell Journal of Economics and Management Science*, 4(1), 141-183.
- Cox, J.C., Ross, S.A. & Rubinstein, M. (1979). "Option Pricing: A Simplified Approach." *Journal of Financial Economics*, 7(3), 229-263.

**在线资源：**
- CBOE Options Institute: https://www.cboe.com/education/

---

## 12. 来源 / 核验状态

| 事实 | 来源类型 | 核验日期 | 失效条件 |
|------|---------|---------|---------|
| BS 公式推导 | Hull 第 11 版 §15 | 无需核验（经典教材） | 教材新版修订 |
| BS 公式解析解 | Black & Scholes (1973) | 无需核验（原始论文） | — |
| 二叉树模型 | Cox, Ross & Rubinstein (1979) | 无需核验（经典论文） | — |
| 风险中性定价原理 | Harrison & Kreps (1979); Harrison & Pliska (1981) | 无需核验（基础理论） | — |
| Girsanov 定理（直觉层面） | Shreve (2004) Vol. I §1.6, Vol. II §5.2 | 无需核验（经典教材） | — |
| 期权市场数据对照 | 教学构造 | 2026-07 | 市场结构变化 |
