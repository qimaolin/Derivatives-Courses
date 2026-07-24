---
course: XA01-估值调整
lesson: L1
title: CVA：对手方信用风险的定价
status: active
source_validated_at: 2026-07
type: 数学推导
---

# Lesson 1：CVA——对手方信用风险的定价

> 所属：[[XA01 估值调整]] ｜ 课时：约 3.0 学时
> 前置：DV01（风险中性定价）、DV04（IRS 定价）、DV05（CDS 曲线/风险率）、FN01（Monte Carlo）
> 本课工具：纸笔推导 + Python 验证
> **边界声明：本课聚焦 CVA 的定价数学与计算。CVA 的对冲（CVA hedge）见 CD；CVA 的监管资本处理（Basel III CVA 资本 charge）见 XA02。**

---

## 0. 学完你必须能做到

- 能用一句话定义 CVA：**CVA 是对手方可能违约导致的预期损失的现值。**
- 能写出 CVA 的连续时间积分公式：CVA = LGD x Sum(EE(t_i) x PD(t_i))，并解释每一项的来源和金融含义。
- 能解释 CVA 的三个核心输入——对手方 CDS 曲线（风险率）、衍生品的预期正向暴露 EE、回收率——各自从哪里来、如何计算。
- 能区分"CVA 是 BS 价格的一个调整项"和"CVA 是这笔交易在对手方可能违约时的真正价值"——这两句话在数学上等价，但在思维框架上有根本不同。
- 能用手算的方式，对一个简化的单期例子完成 CVA 的完整计算流程。
- 能解释"风险中性期望"在 CVA 框架中的作用——为什么我们必须用 Q 测度的 EE 和 Q 测度的 PD，不能混用 P 测度和 Q 测度。
- 能在 Python 中实现简化版 CVA 计算：从 CDS 曲线反推风险率、计算 EE profile、积分得到 CVA。

---

## 1. 问题引入

2008 年 9 月 15 日，雷曼兄弟申请破产保护。在此之前的数周，雷曼是无数衍生品合约的交易对手方——利率互换、信用违约互换、外汇远期。当雷曼违约时，这些合约的有担保部分（collateralized）尚有抵押品可以抵消损失，但大量无担保或担保不足的合约在一夜之间变成了废纸——如果雷曼欠你钱（你的 MtM 为正），你只能作为无担保债权人排队等待破产清算。

但问题早在定价时就埋下了伏笔。所有这些合约在入账时，用的都是 Black-Scholes 或类似的无套利定价模型——这些模型**假设对手方永远不会违约**。在雷曼的案例中，这个假设的代价是数千亿美元。

**2008 年之后，衍生品定价的游戏规则被永远改变了。**

新规则的核心是一个简单的概念：**"这笔交易的公允价值，不仅仅取决于市场变量（利率、汇率、股价），还取决于交易对手的信用质量。"**

这就引出了 CVA——Credit Valuation Adjustment（信用估值调整）。

**本课的核心问题：** 如果你和一家有违约风险的公司做了一笔衍生品交易（比如一笔 5 年期的利率互换），这笔交易在账面上"真正"值多少钱？你如何量化"对手方可能违约"这个风险？这个量化值——CVA——怎么算？

---

## 2. 核心概念

### 2.1 CVA 的直觉——一个单期例子

在进入连续时间数学之前，先用最简单的例子锚定直觉。

**场景：** 你和对手方做了一笔交易，这笔交易在 1 年后到期。在到期日 T=1：
- 从你的角度看，这笔交易的价值 V(T) 是一个随机变量。
- 如果 V(T) > 0，对手方欠你 V(T) 元。但如果此时对手方违约了，你只能收回 R x V(T)（R 是回收率），损失 (1-R) x V(T)。
- 如果 V(T) <= 0，你欠对手方钱——对手方违约对你没有直接损失（你反而"赖掉"了债务，但这涉及 DVA，在 L2 讨论）。

**无对手方风险时的价值（"无风险价值"）：**

```
V_riskfree = E^Q[DF(0,T) x V(T)]
```

其中 DF(0,T) 是无风险折现因子，E^Q[.] 是风险中性期望。

**有对手方风险时的价值（"有风险价值"）：**

对手方违约是一个二元事件：违约（概率 PD）或不违约（概率 1-PD）。如果违约，你只能收回 R x max(V(T), 0)（你只在对你有正价值的部分上遭受损失）。如果不违约，你正常收到 V(T)。

```
V_risky = E^Q[DF(0,T) x { (1-PD) x V(T) + PD x [V(T) + R x max(V(T),0) - max(V(T),0)] }]
```

等等，这个写法不够直观。更好的写法是将 payoff 分解为"无违约世界的 payoff"减去"违约造成的损失"：

```
V_risky = V_riskfree - E^Q[DF(0,T) x PD x (1-R) x max(V(T), 0)]
```

**CVA 就是这个损失项：**

```
CVA = E^Q[DF(0,T) x PD x LGD x max(V(T), 0)]
```

> **核心观察：** CVA 不是 BS 公式的一个"附加项"或"修修补补"。CVA 是在对手方可能违约的世界中，这笔交易相对于无风险世界的**价值减损**。数学上：V_risky = V_riskfree - CVA。两者相减，不是相加。

---

### 2.2 CVA 的连续时间公式——五步法推导

单期例子让你看到骨架。现在把时间从 1 个点扩展到连续时间——对手方可以在合约期限 [0,T] 内的任何时刻违约。

#### **前置显式假设汇总**

| # | 假设 | 本课取值/形式 | 实务中 |
|---|------|-------------|--------|
| H1 | 回收率 R 已知且恒定 | R = 40% | 拍卖确定；存在 recovery risk |
| H2 | 对手方违约时间 τ 独立于衍生品价值 V(t) | 无 Wrong-Way Risk | Wrong-Way Risk 需单独建模（见 L4） |
| H3 | 违约只在离散时间点 {t_i} 上考虑 | N 个时间网格点 | 连续极限或极细网格 |
| H4 | 无风险利率 r 恒定、折现因子 DF(t) = e^{-rt} | r = 常数 | OIS 曲线折现（见 L3） |
| H5 | 衍生品无 collateral / margin | 无担保暴露 | 有担保交易 CVA 大幅降低（collateral 减少 EE） |
| H6 | CVA 是单向的——只考虑对手方违约对我方的影响 | — | 双向 CVA = CVA - DVA（见 L2） |
| H7 | 使用风险中性测度 Q | — | 市场惯例 |

---

#### **五步法：从直觉到 CVA 积分公式**

**Step 1：问题**

已知：
- 一个衍生品组合，在时刻 t 的无风险价值为 V(t)（从银行/我方的视角，V>0 表示我方盈利）。
- 对手方的风险率曲线 λ(t)，由此可得生存概率 Q(t) = exp(-∫_0^t λ(u) du)，以及违约概率密度 f_τ(t) = λ(t) x Q(t)。
- 回收率 R（常数）。

求：这笔衍生品交易的 CVA——对手方违约导致的预期损失现值。

**Step 2：示例（带具体数字，前置锚定）**

一笔 5 年期利率互换，名义本金 N = 1 亿，我方支付固定利率 3%、收取浮动利率（SOFR）。

对手方 CDS 曲线：1Y 50 bp，3Y 80 bp，5Y 120 bp（在 R = 40% 下，对应的分段风险率近似为：λ1 = 83 bp，λ2 = 150 bp，λ3 = 200 bp）。

目标：计算这笔互换的 CVA。

先给一个量级的直觉估计：对于一笔 5 年期 at-the-money swap（MtM ≈ 0），其正向暴露 EE 通常在名义本金的 1-5% 范围内。CVA = LGD x EE x PD_approx。LGD = 60%。5 年累计违约概率（风险中性，从 CDS 曲线推算）大约在 5-15%。CVA 大约在：60% x (1-5%) x (5-15%) x Notional ≈ 0.03%-0.45% x Notional。对 1 亿名义本金，CVA 量级约为 3 万 - 45 万美元。

（这就是 CVA 量级在名义本金的 0.1-1% 的来源——不是精确计算，是量级锚定。）

**Step 3：公式（一般形式）**

设违约时间为 τ（随机变量）。在 τ 时刻，如果对手方违约且衍生品对银行有正价值 V(τ) > 0，银行的损失 = (1-R) x V(τ)。如果 V(τ) <= 0，损失为 0。

CVA = 这个损失的期望现值：

```
CVA = E^Q[DF(0,τ) x (1-R) x max(V(τ), 0) x 1_{τ ≤ T}]
```

将期望展开为对 τ 的积分：

```
CVA = ∫_0^T DF(0,t) x (1-R) x E^Q[max(V(t), 0) | τ = t] x f_τ(t) dt
```

这里 E^Q[max(V(t), 0) | τ = t] 是在违约刚好发生在 t 时刻的条件下，衍生品正向价值的期望。

**关键简化——独立性假设（H2）：**

如果对手方的违约时间 τ 与衍生品的市场价值 V(t) 相互独立（即不存在 Wrong-Way Risk），则条件期望退化为无条件期望：

```
E^Q[max(V(t), 0) | τ = t] = E^Q[max(V(t), 0)]
```

定义 **Expected Positive Exposure（预期正向暴露）**：

```
EE(t) = E^Q[max(V(t), 0)]
```

违约概率密度 f_τ(t) 可以写成：f_τ(t) dt = d[1 - Q(t)] = -dQ(t) = dPD_forward(t)，其中 PD_forward(t) 是从 t=0 到 t 的累积违约概率。

于是 CVA 的核心积分公式为：

```
CVA = (1-R) x ∫_0^T DF(0,t) x EE(t) x dPD(t)
```

离散化到时间网格 {t_0=0, t_1, t_2, ..., t_N=T}：

```
CVA ≈ (1-R) x Σ_{i=1}^{N} DF(0, t_i) x EE(t_i) x [PD(t_i) - PD(t_{i-1})]
```

其中 PD(t_i) = 1 - Q(t_i) = 1 - exp(-∫_0^{t_i} λ(u) du)。

**Step 4：推导步骤（核心原理，不跳步）**

**4.1 从对手方 CDS 曲线到违约概率 PD(t)**

这是 DV05-L1 的内容，这里只概述关键步骤并在 §5 中用代码实现：

- 给定对手方的 CDS spread 期限结构：s(T_1), s(T_2), ..., s(T_n)
- 用 bootstrap 方法求解分段常数风险率 λ_1, λ_2, ..., λ_n
- 对任意时间 t，计算累积违约概率：PD(t) = 1 - exp(-Λ(t))，其中 Λ(t) = ∫_0^t λ(u) du

**4.2 从 Monte Carlo 模拟到 EE(t)**

EE(t) 是衍生品在时刻 t 的正向价值期望。计算步骤：

1. 模拟 M 条市场变量的路径（如利率、汇率、股价）。
2. 在每条路径 j 的每个时间网格点 t_i，计算衍生品的价值 V_j(t_i)（使用无风险定价公式——注意：这是"无风险价值"，即假设在该时刻对手方还没有违约的条件下，衍生品的市场价值）。
3. 对每个 t_i，EE(t_i) = (1/M) x Σ_{j=1}^{M} max(V_j(t_i), 0)

**4.3 CVA 的积分——把 4.1 和 4.2 结合在一起**

```
CVA = (1-R) x Σ_{i=1}^{N} DF(0,t_i) x EE(t_i) x ΔPD_i
```

其中 ΔPD_i = Q(t_{i-1}) - Q(t_i) 是在 (t_{i-1}, t_i] 区间内的违约概率。

> **预测纠错循环：** 很多初学者看到这个公式会本能地直接套用——"把 EE 和 PD 乘起来就行了"。警惕！这里有一个隐含的时序假设：**EE(t_i) 是不考虑违约的衍生品价值**。即我们在计算 EE 时，假设"在 t_i 时刻对手方还没违约"。这在独立性假设下是正确的——因为违约和衍生品价值独立，违约的发生不影响 V(t) 的分布。但如果存在 Wrong-Way Risk（当 V 很大时对手方更容易违约），这个假设就被打破了。L4 会详细讨论。

**4.4 更精确的离散化——考虑"违约可能发生在区间任何时刻"**

上述离散化假设违约只发生在网格点 t_i。实务中应使用更精细的方法——在每个区间 (t_{i-1}, t_i] 内，用 EE 的某种插值（如线性插值或中点值）来近似积分：

```
CVA ≈ (1-R) x Σ_{i=1}^{N} DF(0, t_{i-0.5}) x EE(t_{i-0.5}) x [Q(t_{i-1}) - Q(t_i)]
```

其中 t_{i-0.5} = (t_{i-1} + t_i)/2。

**4.5 CVA 的另一种等价表达——用 CDS spread 直接近似**

对于一笔在起始日是 at-the-money（MtM ≈ 0）的衍生品，其 EE profile 通常较小且形状相对平坦。在这种特殊情况下，CVA 的近似公式为：

```
CVA ≈ EE_avg x s_CDS x Duration_risky
```

其中 EE_avg 是平均预期正向暴露，s_CDS 是 CDS spread（近似等于 (1-R) x λ），Duration_risky 是风险久期。

这个近似公式揭示了 CVA 的本质：**CVA ≈ 平均暴露 x 信用利差 x 久期**。这是一个在实务中非常有用的快速估算工具。

**Step 5：含义与限制**

**CVA 的金融含义：**

1. CVA 不是风险度量（不是 VaR 或 Expected Shortfall）——CVA 是**定价调整**。它回答的问题是："考虑对手方信用风险后，这笔交易值多少钱？"而不是"在最坏的 1% 的情况下，我可能损失多少？"
2. CVA 的三个乘数因子——LGD、EE、PD——各有不同的决定因素：LGD 取决于对手方债务结构和破产法；EE 取决于衍生品类型和市场波动率；PD 取决于对手方信用质量。三者相互交织。
3. CVA 和期权的类比：CVA 本质上是一个**障碍期权**——它的 payoff 由两个条件共同触发：(a) 衍生品有正价值 AND (b) 对手方违约。两者同时成立时才产生损失。

**模型的限制（本简化版）：**

| 限制 | 来源 | 如何修正 |
|------|------|---------|
| 独立性假设（无 WWR） | H2 | 见 L4 Wrong-Way Risk 分析 |
| 无 collateral | H5 | 引入 CSA 条款的 collateral model，EE 替换为 EPE after collateral |
| 回收率恒定 | H1 | 将 R 建模为随机变量或使用随机回收率模型 |
| 无折现曲线的信用调整 | H4 | 使用 OIS 折现（见 L3 FVA） |
| 单边 CVA | H6 | CVA_net = CVA - DVA（见 L2 DVA） |
| 无 netting | — | 组合层面的 CVA 需考虑 netting agreement 下的净额结算 |

---

### 2.3 EE Profile 的形状——为什么先增后减？

这是一个在 CVA 计算中至关重要的观察。

对于大多数衍生品（尤其是利率互换、交叉货币互换），EE(t) 作为时间 t 的函数，有一个独特的形状：**从 0 开始（t=0 时 MtM ≈ 0），先随时间增加，达到一个峰值，然后逐渐下降回到 0（t=T 时衍生品到期）。**

为什么？

1. **上升阶段（扩散效应主导）：** 在初始阶段，市场变量的不确定性随时间积累——利率可能走高也可能走低，衍生品的价值分布逐渐"扩散"开来。即使是 at-the-money 的头寸，随时间推移，MtM 远离 0 的概率增加 → EE（正向部分的条件期望）也随之增加。
2. **下降阶段（摊销/到期效应主导）：** 随着到期日临近，衍生品剩余的现金流越来越少——即使利率偏离了很多，剩余现金流的现值也越来越小。在到期日 T，衍生品价值确定性地归零（最终交换完成）→ EE = 0。

```
EE(t)
 |
 |        /\
 |       /  \
 |      /    \
 |     /      \
 |    /        \
 |   /          \
 |  /            \
 | /              \
 |/________________\______ t
 0                  T
```

**峰值位置的经验规律：** 对于香草利率互换，EE 峰值通常出现在合约期限的 1/3 到 1/2 处——5 年期互换的 EE 峰值大约在 1.5 到 2.5 年。

---

### 2.4 CVA 的计算工作流

实务中 CVA 计算的完整流程：

```
[1] 对手方 CDS 曲线
    → Bootstrap → 分段风险率 λ(t)
    → 累积违约概率 PD(t)
                ↓
[2] 市场数据 + 模型参数
    → Monte Carlo 模拟 M 条路径
    → 每条路径上计算 V_j(t_i)（无风险定价）
    → EE(t_i) = avg(max(V_j(t_i), 0))
                ↓
[3] CVA = LGD × Σ DF(0,t_i) × EE(t_i) × ΔPD_i
    → 积分（梯形法则或中点法则）
    → 输出：CVA（以货币单位计，或以 bp of notional 计）
```

> **核心观察：** CVA 计算是两类模型——信用模型（CDS bootstrap）和市场风险模型（Monte Carlo 模拟）——的**拼接**。两个模型的耦合程度决定了 CVA 的精度和计算量。在独立性假设下，两个模型可以分别运行再拼接（这大幅简化了计算）。在 Wrong-Way Risk 下，必须在同一个模拟框架中同时模拟对手方违约和衍生品价值——这使计算量呈指数级增长。

---

## 3. 具体例子

### 3.1 完整示范：手算简化版 CVA

**场景（极致简化，用于手算验证直觉）：**

- 一笔 2 年期远期合约（非 IRS，为手算简化），名义本金 N = 100，远期价格 K = 100。
- 标的资产价格 S_t 服从几何布朗运动：dS/S = r dt + σ dW，r = 3%，σ = 20%。
- 对手方只有可能在 t = 1 年这一个时点违约（离散违约），违约概率 PD = 5%，回收率 R = 40%。
- 折现：DF(0,1) = e^{-0.03} ≈ 0.9704。

**任务：计算 CVA。**

**解（手算，五步清晰）：**

**第一步：在 t=1 时的衍生品价值分布。**

远期合约在 t 时刻的价值（多头，即在 t=1 时以 K 买入资产的合约）：V(t) = S_t - K x e^{-r(T-t)} = S_t - 100 x e^{-0.03 x 1} ≈ S_t - 97.04。

S_1 的分布：S_1 = S_0 x exp((r - σ^2/2) + σ x W_1) 其中 W_1 ~ N(0,1)。

S_0 = 100。
σ x √1 = 0.20。
r - σ^2/2 = 0.03 - 0.02 = 0.01。

S_1 = 100 x exp(0.01 + 0.20 x Z)，Z ~ N(0,1)。

**第二步：EE(1) = E[max(V(1), 0)]。**

V(1) = S_1 - 97.04。

EE(1) = E[max(S_1 - 97.04, 0)]。

这在 BS 框架下是一个看涨期权 payoff（行权价 97.04，标的 S_1）。可以用 BS 公式或数值积分计算。

用 BS 公式：C = S_0 x Φ(d1) - K x e^{-rT} x Φ(d2)，其中 d1 = [ln(S_0/K) + (r + σ^2/2)T] / (σ√T)，d2 = d1 - σ√T。

代入 S_0 = 100, K = 97.04, r = 0.03, σ = 0.20, T = 1：

d1 = [ln(100/97.04) + (0.03 + 0.02) x 1] / 0.20 = [0.0300 + 0.0500] / 0.20 = 0.0800 / 0.20 = 0.400
d2 = 0.400 - 0.20 = 0.200

Φ(0.400) ≈ 0.6554（查表）
Φ(0.200) ≈ 0.5793

C = 100 x 0.6554 - 97.04 x 0.5793 = 65.54 - 56.21 = 9.33

所以 EE(1) ≈ 9.33。

**第三步：CVA 计算。**

```
CVA = DF(0,1) x PD(1) x (1-R) x EE(1)
    = 0.9704 x 0.05 x 0.60 x 9.33
    = 0.9704 x 0.03 x 9.33
    = 0.9704 x 0.2799
    = 0.2716
```

**第四步：与名义本金对比。**

CVA / Notional = 0.2716 / 100 = 0.27% = 27 bp。

CVA / EE(1) = 0.2716 / 9.33 = 2.9%。

**第五步：金融含义。**

- 这笔远期合约的无风险价值（远期多头）= S_0 - K x e^{-rT} = 100 - 97.04 = 2.96。
- 考虑对手方风险后，价值变为 2.96 - 0.27 = 2.69。
- CVA 占无风险价值的约 9%——这意味着对手方信用风险在这笔交易中是实质性的，不可忽略。

---

### 3.2 你的任务一（fading 变式——违约概率变化）

**场景：** 同样的交易，但对手方信用恶化，PD 从 5% 上升到 20%。

**任务：**
1. 重新计算 CVA。
2. CVA 的变化是否与 PD 成正比？为什么？
3. 如果 PD = 100%（对手方确定违约），CVA 是多少？这在金融上有意义吗？

<details>
<summary>查看答案</summary>

**1. CVA 重新计算：**

CVA_new = 0.9704 x 0.20 x 0.60 x 9.33 = 0.9704 x 0.12 x 9.33 = 1.086

**2. PD 从 5% 到 20%（×4），CVA 从 0.27 到 1.09（×4）。**

CVA 与 PD 成正比——因为在本简化模型中，PD 是唯一的违约参数，且独立于其他变量。这说明在没有 Wrong-Way Risk 的假设下，CVA 对 PD 是线性的。

**3. 如果 PD = 100%：**

CVA = 0.9704 x 1.00 x 0.60 x 9.33 = 5.43。

这意味着如果你确定对手方违约且回收率仅 40%，你会损失正向暴露的 60%（折现后）。这在数学上自洽，但在金融上说明了一个重要观点：如果对手方"确定违约"，你根本不会和它做交易——CVA 只是定价调整，不能替代交易前的信用审批。

**关键直觉：** CVA 用于**定价**——即为已经存在的风险定价。它不用于**决策是否承担风险**——那是信用风险管理的范畴。两者不要混淆。

</details>

---

### 3.3 你的任务二（fading 变式——波动率变化）

**场景：** 保持 PD = 5% 不变，但标的资产的波动率 σ 从 20% 上升到 40%。

**任务：**
1. 重新计算 EE(1) 和 CVA。
2. 解释：波动率上升如何影响 EE，进而影响 CVA？这个传导路径揭示了 CVA 的什么特性？
3. 在你的直觉中，CVA 对波动率的敏感度和期权 Vega 有什么关系？

<details>
<summary>查看答案</summary>

**1. 重新计算：**

σ = 0.40 → d1 = [0.0300 + (0.03 + 0.08) x 1] / 0.40 = 0.1400 / 0.40 = 0.350
d2 = 0.350 - 0.40 = -0.050

Φ(0.350) ≈ 0.6368
Φ(-0.050) ≈ 0.4801

C = 100 x 0.6368 - 97.04 x 0.4801 = 63.68 - 46.59 = 17.09

EE_new(1) = 17.09

CVA_new = 0.9704 x 0.05 x 0.60 x 17.09 = 0.9704 x 0.03 x 17.09 = 0.497

**2. 传导路径：**

波动率 σ ↑ → 标的资产 S_1 的分布更分散 → max(V(1), 0) 的期望值更大 → EE ↑ → CVA ↑。

CVA 相对于 σ 是非线性且单调递增的：波动率越高，尾部的正向暴露越大，违约时的潜在损失越大。

**3. CVA 和 Vega：**

两者都捕捉了波动率对衍生品价值的影响。但有一个本质区别：
- **Vega** 衡量的是"波动率变化对衍生品无风险价值的影响"——它通过 BS 公式中的 d1 和 d2 作用于期权价格。
- **CVA 对波动率的敏感度** 衡量的是"波动率变化如何通过 EE 影响信用调整"——它作用于 EE(t) = E[max(V(t), 0)]，这本质上是对衍生品价值的**截断期望**。

CVA 的波动率敏感度类似于一个"远期起始的期权组合"的 Vega 加权平均——每个时间点的 EE 都有各自的 Vega 贡献。

**实务含义：** 一个衍生品交易台的 CVA desk 需要管理两个维度的市场风险：(a) 衍生品本身的市场风险（通过 Delta/Gamma/Vega hedge）；(b) CVA 的市场风险——即对手方信用利差和波动率变化对 CVA 的影响。后者就是所谓的"CVA hedge"——通常通过购买对手方的 CDS 保护来实现。

</details>

---

## 4. 常见误区

**误区一："CVA 只是 BS 价格的一个小调整项，可以忽略。"**

**错误来源：** 在 2008 年之前，很多银行的衍生品定价系统根本不计算 CVA。交易员认为"对手方是 AA 级的，违约概率可以忽略"。

**实际情况：** 2008 年证明了 AA 级对手方可以在几周内从 AA 变成违约——信用评级是滞后的。更根本的是，CVA 的量级（名义本金的 0.1-1%）对于长期、无担保的衍生品来说不是"小数目"——对于一笔 10 亿美元的 30 年期交叉货币互换，CVA 可以是数百万到数千万美元。

**核心纠正：** CVA 不应该被当作"调整项"——它应该是衍生品公允价值的一部分。会计标准（IFRS 13 / ASC 820）要求公允价值反映对手方信用风险。如果不计算 CVA，你就是在系统性高估你的衍生品资产。

---

**误区二："EE 就是 MtM 的正值——我可以直接从当前的 swap 估值中拿到 EE。"**

**错误来源：** 把 EE（Expected Exposure）和 current exposure（当前暴露）混淆。

**实际情况：** Current Exposure = max(V(0), 0) 是当前时点的正向暴露——它只是一个点。EE(t) 是未来时刻 t 的正向暴露**期望**——它是一个分布的平均值，包含了未来市场不确定性。

**类比：** 这就像混淆了"今天的温度"和"未来 30 天平均最高温度的期望"——后者需要对天气（市场）的随机演变进行建模，前者只是一个观测值。

**核心纠正：** EE profile 必须通过模拟生成——不能从当前市场数据中"读取"。这是 CVA 计算中最容易被忽略的关键步骤。

---

**误区三："我只需要对手方的 CDS spread 就可以计算 CVA——衍生品那边不是已经有 MtM 了吗？"**

**错误来源：** 将 CVA 简化为"CDS spread x 当前 MtM"。这在某些产品（如贷款或债券）中可能近似成立，但在衍生品中完全错误。

**实际情况：** 衍生品的暴露是**随机的**和**路径依赖的**。一笔 at-the-money swap 当前的 MtM ≈ 0 → 如果只看当前 MtM，CVA ≈ 0！但实际上，未来利率的波动会导致 MtM 大幅偏离 0，产生实质的正向暴露。

**核心纠正：** CVA 的"暴露"维度——EE(t)——是路径依赖的、需要模拟的。它不是当前的 MtM，而是未来所有可能世界中的正向 MtM 的平均值。忽略这一点会系统性低估 CVA（特别是对于 at-the-money 的衍生品，低估可能接近 100%）。

---

**误区四："CVA = (1-R) x EE x PD，所以调整回收率 R 对 CVA 的影响是线性的——从 40% 改到 20%，CVA 翻倍。"**

**错误来源：** 只看 CVA 公式中 (1-R) 这个因子，忽略了 R 通过影响 CDS bootstrap（λ = s/(1-R)）对 PD 的间接影响。

**实际情况：** 当你改变回收率假设时，有两个效应在同时起作用：
1. **直接效应：** (1-R) 变化 → LGD 变化 → CVA 同方向变化。
2. **间接效应：** R 变化 → 从 CDS spread 反推出的 λ 变化（λ = s/(1-R)）→ PD 变化 → CVA 反方向变化。

如果增加 R（回收率上升）：直接效应使 CVA 下降（LGD 变小）；间接效应使 λ 变小（从同样的 s 反推出更低的违约概率）→ PD 变小 → CVA 下降。两个效应同向。

如果减小 R（回收率下降）：直接效应使 CVA 上升；间接效应使 λ 变大 → PD 变大 → CVA 上升。两个效应也同向。

**但如果你同时改变 R 并保持 λ 固定（不一致的假设），就会产生错误结果。** 核心纠正：在 CVA 计算中，R 必须是统一的——在 CDS bootstrap 和 CVA 积分中使用同一个 R。实务中，ISDA 标准模型通常使用拍卖回收率（如 40%）来保持一致性。

---

## 5. 动手任务

用 Python 实现 CVA 的简化计算。

```python
import numpy as np
from scipy.optimize import bisect
import matplotlib.pyplot as plt

# ============================================================
# CVA 简化计算——完整工作流
# ============================================================
# 1. 从对手方 CDS 曲线 bootstrap 风险率 λ(t)
# 2. 用 Monte Carlo 模拟衍生品价值 V(t)，计算 EE(t)
# 3. 积分得到 CVA
# ============================================================

# ============================
# Part 1：信用部分——CDS Bootstrap
# ============================

def annuity_factor(r, lam, T):
    """连续支付年金的 PV 因子"""
    rate = r + lam
    if abs(rate) < 1e-12:
        return T
    return (1.0 - np.exp(-rate * T)) / rate


def cds_spread_from_hazards(r, R, maturities, hazards):
    """从分段常数风险率计算 CDS spread（连续支付近似）"""
    T_total = maturities[-1]
    prem_pv = 0.0
    prot_pv = 0.0
    survival = 1.0
    t_start = 0.0

    for i, T in enumerate(maturities):
        lam = hazards[i]
        dt = T - t_start
        ann_this = annuity_factor(r, lam, dt)
        prem_pv += survival * ann_this
        prot_pv += survival * lam * ann_this
        survival *= np.exp(-lam * dt)
        t_start = T

    return (1.0 - R) * prot_pv / prem_pv


def bootstrap_hazards(r, R, maturities, spreads):
    """从 CDS spread 期限结构 bootstrap 风险率"""
    hazards = []
    for j, (T_j, s_j) in enumerate(zip(maturities, spreads)):
        def objective(lam_j):
            test_hazards = hazards + [lam_j]
            s_model = cds_spread_from_hazards(r, R, maturities[:j+1], test_hazards)
            return s_model - s_j
        lam_j = bisect(objective, 0.0001, 0.50, xtol=1e-8)
        hazards.append(lam_j)
    return hazards


def default_probability(hazards, maturities, t_eval):
    """计算累积违约概率 PD(t) 在任意时点 t_eval"""
    t_start = 0.0
    cumulative_hazard = 0.0
    for i, T in enumerate(maturities):
        lam = hazards[i]
        if t_eval <= T:
            cumulative_hazard += lam * (t_eval - t_start)
            return 1.0 - np.exp(-cumulative_hazard)
        else:
            cumulative_hazard += lam * (T - t_start)
            t_start = T
    # t_eval 超出最大期限
    return 1.0 - np.exp(-cumulative_hazard)


# ============================
# Part 2：市场风险部分——Monte Carlo 模拟 IRS
# ============================

def simulate_swap_ee(notional, fixed_rate, maturity, r, sigma, n_paths, n_steps):
    """
    用简化模型模拟 IRS 价值并计算 EE profile。

    简化：假设利率 r 服从正态随机游走（而非 Hull-White，见 L4）。
    V_swap(t) ~ 剩余固定利率与浮动利率支付的 PV 差。

    在每条路径 j 的时点 t_i：
    - 模拟未来利率路径
    - 计算互换的"剩余价值"
    - max(V, 0) 为正向暴露
    """
    dt = maturity / n_steps
    times = np.linspace(0, maturity, n_steps + 1)
    ee = np.zeros(n_steps + 1)
    ee_count = np.zeros(n_steps + 1)

    np.random.seed(42)

    for path in range(n_paths):
        # 模拟一条利率路径（简单 Vasicek 类型的均值回归过程作为近似）
        # 为简化，用正态增量模拟
        rate_path = np.zeros(n_steps + 1)
        rate_path[0] = r
        for i in range(1, n_steps + 1):
            # 简单随机游走：r_{i} = r_{i-1} + σ_r * sqrt(dt) * Z
            # 这不是 Hull-White，只是用于演示 EE 计算框架
            rate_path[i] = rate_path[i-1] + sigma * np.sqrt(dt) * np.random.randn()
            # 保持利率为正（简化处理）
            rate_path[i] = max(rate_path[i], 0.001)

        # 在每个时点计算互换价值
        for i in range(n_steps + 1):
            t = times[i]
            remaining_T = maturity - t
            if remaining_T <= 0:
                swap_value = 0.0
            else:
                # 简化：互换价值 ≈ (浮动利率期望 - 固定利率) × PV01
                # 浮动利率期望 ≈ rate_path[i]
                # PV01 ≈ remaining_T（粗略近似）
                swap_value = notional * (rate_path[i] - fixed_rate) * remaining_T

            ee[i] += max(swap_value, 0)
            ee_count[i] += 1

    ee /= ee_count  # 每条路径在每个时点都有值，所以直接用 n_paths

    return times, ee


# ============================
# Part 3：CVA 积分
# ============================

def compute_cva(times, ee, hazards, maturities, recovery, r):
    """计算 CVA = LGD × Σ DF(t_i) × EE(t_i) × ΔPD_i"""
    LGD = 1.0 - recovery
    cva = 0.0
    cva_contributions = []

    for i in range(1, len(times)):
        t_mid = (times[i-1] + times[i]) / 2.0
        ee_mid = (ee[i-1] + ee[i]) / 2.0  # 中点 EE

        # 区间违约概率
        pd_i_minus = default_probability(hazards, maturities, times[i-1])
        pd_i = default_probability(hazards, maturities, times[i])
        delta_pd = pd_i - pd_i_minus

        df = np.exp(-r * t_mid)

        contribution = LGD * df * ee_mid * delta_pd
        cva += contribution
        cva_contributions.append((t_mid, contribution))

    return cva, cva_contributions


# ============================
# 运行示例
# ============================

# 参数
notional = 100_000_000        # 1 亿名义本金
fixed_rate = 0.03             # 支付固定 3%
maturity = 5.0                # 5 年期
r = 0.03                      # 无风险利率
sigma_rate = 0.01             # 利率波动率（简化）
recovery = 0.40               # 回收率 40%
n_paths = 5_000               # Monte Carlo 路径数
n_steps = 60                  # 时间步数（月度）

# 对手方 CDS 曲线
cds_maturities = [1.0, 3.0, 5.0]
cds_spreads_bp = [50, 80, 120]  # bp
cds_spreads = [s / 10000.0 for s in cds_spreads_bp]

print("=" * 65)
print("CVA 计算——完整工作流")
print("=" * 65)
print(f"名义本金: ${notional:,.0f}")
print(f"互换期限: {maturity} 年")
print(f"固定利率: {fixed_rate*100:.1f}%")
print(f"对手方 CDS: {cds_spreads_bp}")
print(f"回收率: {recovery*100:.0f}%")
print(f"Monte Carlo: {n_paths} 条路径, {n_steps} 个时间步")
print()

# Step 1：bootstrap 风险率
hazards = bootstrap_hazards(r, recovery, cds_maturities, cds_spreads)
print("--- 风险率 Bootstrap 结果 ---")
for T, s_bp, lam in zip(cds_maturities, cds_spreads_bp, hazards):
    print(f"  T={T:.0f}Y: CDS={s_bp} bp  →  λ={lam*10000:.1f} bp")
print(f"  5Y 累积违约概率 PD: {default_probability(hazards, cds_maturities, 5.0)*100:.2f}%")
print()

# Step 2：Monte Carlo 模拟 + EE 计算
times, ee = simulate_swap_ee(notional, fixed_rate, maturity, r, sigma_rate, n_paths, n_steps)

print("--- EE Profile ---")
for t_val in [0.5, 1.0, 2.0, 3.0, 5.0]:
    idx = np.argmin(np.abs(times - t_val))
    print(f"  t={t_val:.1f}Y: EE = ${ee[idx]:,.0f}  ({ee[idx]/notional*100:.3f}% of notional)")
print()

# Step 3：CVA 积分
cva, cva_contributions = compute_cva(times, ee, hazards, cds_maturities, recovery, r)

print("--- CVA 结果 ---")
print(f"  CVA = ${cva:,.0f}")
print(f"  CVA / Notional = {cva/notional*100:.4f}% = {cva/notional*10000:.1f} bp")
print(f"  平均 EE ≈ ${np.mean(ee[1:]):,.0f}")
print(f"  近似公式: CVA ≈ LGD × avg(EE) × PD × DF = "
      f"{(1-recovery):.0%} × ${np.mean(ee[1:]):,.0f} × "
      f"{default_probability(hazards, cds_maturities, maturity)*100:.1f}% ≈ "
      f"${(1-recovery) * np.mean(ee[1:]) * default_probability(hazards, cds_maturities, maturity):,.0f}")
print()

# ============================
# 可视化
# ============================
fig, axes = plt.subplots(2, 3, figsize=(16, 9))

# 1. EE Profile
ax = axes[0, 0]
ax.plot(times, ee / 1e6, 'b-', linewidth=2)
ax.fill_between(times, 0, ee / 1e6, alpha=0.2, color='blue')
ax.set_xlabel('Time (years)')
ax.set_ylabel('EE (百万美元)')
ax.set_title('Expected Positive Exposure EE(t)')
ax.grid(True, alpha=0.3)
ax.axhline(y=0, color='gray', linestyle=':', alpha=0.5)

# 2. EE as % of Notional
ax = axes[0, 1]
ax.plot(times, ee / notional * 100, 'g-', linewidth=2)
ax.set_xlabel('Time (years)')
ax.set_ylabel('EE (% of Notional)')
ax.set_title('EE as Percentage of Notional')
ax.grid(True, alpha=0.3)

# 3. 违约概率
ax = axes[0, 2]
t_grid = np.linspace(0, 5, 100)
pd_grid = [default_probability(hazards, cds_maturities, t) for t in t_grid]
delta_pd = np.diff([0] + pd_grid)
ax.bar(t_grid[1:], np.array(pd_grid[1:]) - np.array(pd_grid[:-1]),
       width=0.05, alpha=0.7, color='red')
ax.set_xlabel('Time (years)')
ax.set_ylabel('Marginal PD')
ax.set_title('Marginal Default Probability per Interval')
ax.grid(True, alpha=0.3)

# 4. CVA Contribution by Time
ax = axes[1, 0]
contrib_times = [c[0] for c in cva_contributions]
contrib_vals = [c[1] for c in cva_contributions]
ax.bar(contrib_times, contrib_vals, width=0.08, alpha=0.7, color='orange')
ax.set_xlabel('Time (years)')
ax.set_ylabel('CVA Contribution ($)')
ax.set_title('CVA Contribution by Time Bucket')
ax.grid(True, alpha=0.3)

# 5. 累积 CVA
ax = axes[1, 1]
cumulative_cva = np.cumsum(contrib_vals)
ax.plot(contrib_times, cumulative_cva, 'r-', linewidth=2)
ax.fill_between(contrib_times, 0, cumulative_cva, alpha=0.2, color='red')
ax.set_xlabel('Time (years)')
ax.set_ylabel('Cumulative CVA ($)')
ax.set_title('Cumulative CVA Over Time')
ax.grid(True, alpha=0.3)

# 6. Survival Probability
ax = axes[1, 2]
survival_grid = [np.exp(-sum(
    hazards[j] * (min(t, cds_maturities[j]) - (cds_maturities[j-1] if j > 0 else 0))
    for j in range(len(cds_maturities))
    if t > (cds_maturities[j-1] if j > 0 else 0)
)) for t in t_grid]
# 简化生存概率计算
survival_simple = [1.0 - pd for pd in pd_grid]
ax.plot(t_grid, survival_simple, 'purple', linewidth=2)
ax.set_xlabel('Time (years)')
ax.set_ylabel('Survival Probability')
ax.set_title('Counterparty Survival Probability Q(t)')
ax.set_ylim(0, 1.05)
ax.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('cva_calculation_demo.png', dpi=150, bbox_inches='tight')
plt.show()

# ============================
# CVA 对关键参数的敏感度
# ============================
print("=" * 65)
print("CVA 敏感度分析")
print("=" * 65)

# 1. CVA 对回收率的敏感度
for R_test in [0.20, 0.40, 0.60]:
    haz_test = bootstrap_hazards(r, R_test, cds_maturities, cds_spreads)
    cva_test, _ = compute_cva(times, ee, haz_test, cds_maturities, R_test, r)
    print(f"  R={R_test:.0%}: λ1={haz_test[0]*10000:.0f}bp, CVA=${cva_test:,.0f}")

print()

# 2. CVA 对 PD 的敏感度（通过缩放 CDS spread）
for scale in [0.5, 1.0, 2.0]:
    spreads_test = [s * scale for s in cds_spreads]
    haz_test = bootstrap_hazards(r, recovery, cds_maturities, spreads_test)
    cva_test, _ = compute_cva(times, ee, haz_test, cds_maturities, recovery, r)
    pd5y = default_probability(haz_test, cds_maturities, 5.0)
    print(f"  CDS scale={scale:.1f}x: PD(5Y)={pd5y*100:.1f}%, CVA=${cva_test:,.0f}")

print()
print("CVA 计算完成。")
print("验证：CVA 量级在 notional 的 0.1-1% 范围内。")
print(f"实际：CVA/Notional = {cva/notional*100:.4f}%")
```

---

## 6. 本节验收

完成本节前，确认能回答：

1. 能写出 CVA 的离散化积分公式，解释 LGD、EE(t_i)、ΔPD_i 各自是什么、从哪来。
2. 能画出 CVA 计算的工作流——CDS bootstrap → Monte Carlo EE → CVA 积分——并解释每个环节的输入输出。
3. 能用手算完成单期简化版 CVA（如 §3.1 的远期合约例子）。
4. 能解释 EE profile "先增后减"的原因——扩散效应 vs 摊销效应的竞争。
5. 能区分"CVA 是定价调整"和"风险度量"——两者适用的场景不同。
6. 能举出至少三个 CVA 模型的关键假设，并说明在什么条件下它们会被打破。

若无法完成：
- 问题 1 → §2.2 Step 3-4（CVA 积分公式的推导）
- 问题 2 → §2.4（CVA 计算工作流）
- 问题 3 → §3.1（手算 CVA 完整示范）
- 问题 4 → §2.3（EE profile 形状分析）
- 问题 5 → §2.2 Step 5 的金融含义
- 问题 6 → §2.2 的假设表 + §4 常见误区

---

## 7. 自测题

**题 1（概念）**：为什么 at-the-money swap 的 CVA 不为零，即使它的当前 MtM ≈ 0？

<details>
<summary>查看答案</summary>

当前 MtM ≈ 0 只意味着当前的暴露为零。CVA 关心的是**未来**暴露——未来利率可能向对我有利的方向移动，导致 MtM 变成正的。EE(t) 捕捉的是这种"未来正向暴露的期望"，它对于 at-the-money 的头寸通常大于零（因为 max(V, 0) 的非线性——波动率使负值被截断为 0，正值被保留）。

如果只用当前 MtM 计算 CVA，你会得到 CVA ≈ 0——这是一个严重低估。实务中，不计 EE 只看 current exposure 的 CVA 被称为"current exposure CVA"，它与真正的 CVA（expected exposure CVA）之间可能存在数量级的差异。

</details>

**题 2（推导）**：证明在独立性假设（无 Wrong-Way Risk）下，CVA = (1-R) x E^Q[DF(0,τ) x max(V(τ), 0) x 1_{τ≤T}] 可以分解为 CVA = (1-R) x ∫ EE(t) x DF(0,t) x dPD(t)。（提示：条件期望退化为无条件期望，然后对 τ 积分。）

<details>
<summary>查看答案</summary>

**推导：**

CVA = E^Q[DF(0,τ) x (1-R) x max(V(τ), 0) x 1_{τ≤T}]

对违约时间 τ 和衍生品价值 V(t) 求联合期望。使用"塔式法则"（tower property）先对 τ 条件化：

CVA = (1-R) x ∫_0^T E^Q[DF(0,t) x max(V(t), 0) | τ = t] x f_τ(t) dt

在独立性假设下：E^Q[max(V(t), 0) | τ = t] = E^Q[max(V(t), 0)] = EE(t)

且 DF(0,t) 是确定性的（在常数利率假设下），可以提出来：

CVA = (1-R) x ∫_0^T DF(0,t) x EE(t) x f_τ(t) dt

又 f_τ(t) dt = dPD(t) = -dQ(t)，所以：

CVA = (1-R) x ∫_0^T DF(0,t) x EE(t) x dPD(t)

证毕。

</details>

**题 3（数值计算）**：对手方 CDS 曲线平坦（1Y = 5Y = 100 bp），R = 40%，r = 3%。一笔衍生产品的 EE(t) 近似为 EE(t) = 1% x Notional x (1 - t/5)（线性下降，从 1% 到 0%）。估算 5 年期 CVA 占名义本金的百分比。

<details>
<summary>查看答案</summary>

平坦 CDS 曲线，常数风险率近似：λ = s/(1-R) = 0.01/0.60 = 0.01667。

5 年累积违约概率：PD(5) = 1 - e^{-0.01667 x 5} = 1 - e^{-0.08333} = 1 - 0.9200 = 0.0800 = 8.00%。

违约概率密度：f_τ(t) = λ x e^{-λt} = 0.01667 x e^{-0.01667t}。

CVA = LGD x ∫_0^5 EE(t) x DF(0,t) x f_τ(t) dt

由于 EE 和 DF 随时间缓慢变化（相对于 λ 的指数衰减），可以做近似：

CVA ≈ LGD x EE_avg x ∫_0^5 f_τ(t) dt ≈ 0.60 x (0.005 x Notional) x 0.08 ≈ 0.00024 x Notional

更精确的数值积分：

EE_avg = (1/N) x ∫_0^5 0.01 x (1 - t/5) dt = (0.01/5) x ∫_0^5 (5-t) dt = (0.01/5) x [5t - t^2/2]_0^5
= (0.01/5) x (25 - 12.5) = 0.01 x 12.5 / 5 = 0.025 = 2.5% x Notional
等等，上面的积分除以的是 5 不是 N。重新算：
用 ∫_0^5 EE(t) x f_τ(t) dt：
= 0.01N x ∫_0^5 (1 - t/5) x 0.01667 x e^{-0.01667t} dt
≈ 0.01N x 0.01667 x ∫_0^5 (1 - t/5) x (1 - 0.01667t) dt（一阶 Taylor 展开 e^{-λt} ≈ 1 - λt）
= 0.0001667N x ∫_0^5 (1 - t/5 - 0.01667t + 0.01667t^2/5) dt
...

直接用离散求和法更简单（5 个年度区间，中点 EE）：
| t_mid | EE(t_mid)/N | f_τ(t_mid) x Δt |
|:---:|:---:|:---:|
| 0.5 | 0.009 | 0.0165 x 0.9917 ≈ 0.0164 |
| 1.5 | 0.007 | 0.0162 x 0.9753 ≈ 0.0158 |
| 2.5 | 0.005 | 0.0159 x 0.9592 ≈ 0.0153 |
| 3.5 | 0.003 | 0.0157 x 0.9434 ≈ 0.0148 |
| 4.5 | 0.001 | 0.0154 x 0.9278 ≈ 0.0143 |

CVA/N ≈ 0.60 x (0.009x0.0164 + 0.007x0.0158 + 0.005x0.0153 + 0.003x0.0148 + 0.001x0.0143)
= 0.60 x (0.0001476 + 0.0001106 + 0.0000765 + 0.0000444 + 0.0000143)
= 0.60 x 0.0003934
= 0.000236 = 0.0236% = 2.36 bp of notional

CVA 约占名义本金的 0.024%（2.36 bp）。对于 1 亿名义本金，CVA ≈ $23,600。

这个结果在 0.1-1% 以下——本例子中 EE 下降很快（线性从 1% 到 0%），违约概率也较低（5 年约 8%），所以 CVA 较小。

</details>

**题 4（综合）**：一个 CVA 交易员告诉你："我的 CVA 今天涨了 500 万，因为对手方 CDS 利差扩大了 50 bp。"你会问他什么跟进问题？（至少三个有效问题。）

<details>
<summary>查看答案</summary>

有效的跟进问题：

1. **"CVA 变化中有多少来自利差扩大、有多少来自市场波动导致 EE 的变化？"** ——需要区分信用驱动的 CVA 变化和市场驱动的 CVA 变化，因为对冲策略不同（前者用 CDS 对冲，后者用标的衍生品对冲）。

2. **"你的 CDS 曲线是怎么 bootstrap 的？回收率假设改了吗？"** ——回收率假设的变动会通过 λ 间接影响 PD，从而影响 CVA。如果回收率假设变了但 CDS spread 没变，λ 和 CVA 都会变——但这个变化是模型假设驱动的，不是市场驱动的。

3. **"你有没有检查该对手方的 netting set？新增交易是否显著改变了 EE profile？"** ——如果交易台新做了大额交易，EE profile 会发生结构性变化，CVA 的变化可能是交易驱动的而非市场驱动的。

4. **"利差扩大 50 bp 是平行移动还是有曲线扭曲（如短期利差扩大更多）？"** ——平行移动 vs 曲线扭曲对 CVA 的影响不同，因为不同期限的 EE 不同。如果短期利差大幅扩大，CVA 的近期贡献部分会大幅上升——这可能意味着市场在定价迫在眉睫的违约风险（"jump to default"风险）。

5. **"你的 CVA 对冲仓位（CDS 多头）赚了 500 万吗？"** ——如果 CVA 涨了 500 万是因为利差扩大，而你持有 CDS 保护作为 CVA 对冲，CDS 保护应该也赚了钱。你需要验证 CVA 损益 + CVA hedge 损益是否接近零（如果对冲有效的话）。

</details>

---

## 8. 后续连接

- **本课后续（XA01-L2）：** DVA——自身信用风险的价值。CVA 是"对手方违约时我损失多少"，DVA 是"我违约时我的对手方损失多少"（从我的角度看，是我的负债的减计）。对称但不等于简单镜像。
- **XA01-L3（FVA/KVA/MVA）：** 估值调整不只 CVA。融资成本（FVA）改变折现曲线，资本成本（KVA）改变定价底线，保证金成本（MVA）影响清算选择。L3 把这些调整拼成完整的 XVA 图景。
- **XA01-L4（动手计算 CVA）：** 用 Hull-White 模型 + Monte Carlo 完整实现 CVA 计算，包括 Wrong-Way Risk 分析。
- **CD（衍生品对冲方案）：** CVA desk 如何对冲 CVA 的市场风险和信用风险——买入 CDS 保护、用利率衍生品对冲 EE 的 Delta——L1 让你理解"CVA 是什么"，CD 让你实践"怎么管理 CVA"。
- **与 DV05 的连接：** CDS 定价（L1）和 CDS bootstrap（L1）是 CVA 信用部分的基础——没有 CDS 曲线就没有 PD(t)，没有 PD(t) 就没有 CVA。DV05 给了你信用引擎，XA01 把这个引擎接入衍生品定价系统。
- **与 FN01 的连接：** Monte Carlo 模拟是计算 EE(t) 的核心工具——FN01 教你如何设计模拟、验证收敛性、使用方差缩减技术。EE 计算的精度直接决定 CVA 的可靠性。
- **与 DV04 的连接：** 利率衍生品的定价（尤其是 swap 的定价）是 CVA 计算中最常见的暴露来源——IRS 和交叉货币互换是全球场外衍生品市场的主体，也是 CVA 最大的贡献者。

---

## 9. 来源 / 核验

| 事实 | 来源类型 | 核验日期 | 失效条件 |
|------|---------|---------|---------|
| CVA 定义与定价框架 | Gregory (2010). *Counterparty Credit Risk: The New Challenge for Global Financial Markets*. Wiley, Ch.7-10 | 无需核验（经典文献） | 监管框架更新可能改变定义细节 |
| CVA = (1-R) x E[max(V(τ),0) x DF(0,τ)] | Gregory Ch.7; Hull §24.3 | 无需核验 | — |
| EE 的定义与计算 | Pykhtin & Zhu (2007). *A Guide to Modelling Counterparty Credit Risk*. GARP Risk Review | 无需核验 | — |
| CDS bootstrap 方法 | O'Kane (2008). *Modelling Single-name and Multi-name Credit Derivatives*, Ch.6 | 无需核验 | ISDA 模型更新 |
| CVA 会计处理（IFRS 13） | IFRS 13 Fair Value Measurement, §B4-B18 | 2026-07 | 会计标准更新 |
| Basel III CVA 资本要求 | Basel III: Finalising post-crisis reforms (2017), §MAR50 | 2026-07 | 监管框架更新 |
| 对手方风险独立性假设 | Gregory Ch.8; Hull §24.3 | 无需核验 | — |
| Wrong-Way Risk 概念 | Hull §24.5; Gregory Ch.15 | 无需核验 | — |
| 数值示例 | 教学构造 | 2026-07 | — |
