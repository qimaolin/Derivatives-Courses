---
course: DV04-利率衍生品
lesson: L3
title: Cap/Floor——利率的上下限保险
status: active
source_validated_at: 2026-07
type: 数学推导
---

# Lesson 3：Cap/Floor——利率的上下限保险

> 所属：[[DV04 利率衍生品]] ｜ 课时：约 2 学时
> 前置：DV04-L1（IRS、零息曲线）、DV04-L2（Swaption、Black's model 在利率上的应用）、DV01（BS框架）
> 后续：DV04-L4（利率模型）、DV04-L5（动手定价组合）
> 定价公式推导来源：Hull Ch.29.2；Cap/Floor 平价关系：Hull Ch.29.2 及市场惯例

---

## 0. 学完你必须能做到

- 能解释为什么一个 Cap 是"一串 Caplet 的篮子"——每个 Caplet 对应一个独立的利率重置日，而不是一个整体期权。
- 能用 Black's formula 定价单个 Caplet——写出完整定价公式，标注每一项的金融含义（forward rate、discount factor、year fraction）。
- 能推导 Cap/Floor 平价关系：Cap - Floor = Forward-starting Swap——并从金融直觉和数学两个层面解释为什么这个平价成立。
- 能区分为什么 Cap 的定价比 Swaption"简单"（每个 Caplet 独立定价），但为什么这恰好暴露了 Black's model 的同一个问题——忽略了利率之间的相关性。
- 能判断在什么样的利率环境下，一个 borrower 应该买 Cap 而不是直接做 IRS——并能量化两种选择的成本差异。

---

## 1. 问题引入

假设你是一家房地产开发商的 CFO。你有一个 3 年期、5 亿元的浮动利率贷款，利率 = 1 年期 LPR + 150bp，每年重置一次。

你的董事会说："我们能承受的最高融资成本是 5.0%（年化）。超过这个水平，项目 IRR 就不达标了。"

你有两个保护方案：

**方案 A：做 IRS——支付固定、收取浮动。** 你锁定一个固定利率，比如 3.8%（当前 3 年 swap rate）。无论未来 LPR 涨到多少，你的融资成本永远 = 3.8% + 150bp = 5.3%。但 LPR 如果跌了呢？——你的融资成本还是 5.3%——比浮动利率贷款的成本还高。你的董事会不满意："如果利率跌了，我们也应该享受到低利率的好处。"

**方案 B：买一个 Cap（利率上限）。** 你支付一笔 upfront Cap premium，买一个"保险"：每当利率重置日，如果当时的 1 年期利率超过了 3.5%（即你的融资总成本 = 3.5% + 1.5% = 5.0%），Cap 的卖方补给你超出部分的利息差额。如果利率低于 3.5%，你什么都不做——享受低利率的融资成本。

**Cap = 你为"利率涨太高"买了一份保险。** 和所有保险一样，你支付固定的保费（Cap premium），换来不确定但上限明确的保障。你不是锁定利率——你是给利率设了一个"天花板"。

**对称地，Floor = 你为"利率跌太低"买的保险。** 如果你是一个投资了大量浮动利率债券的基金，你担心利率下跌侵蚀你的票息收入——买 Floor 为你的票息设一个"地板"。

这就是本节的内容：Cap 和 Floor 的定价、结构、以及它们和 Swap 之间的无套利关系。

---

## 2. 核心概念

**过渡句：** "保险"的直觉清晰——但你付出的保费应该怎么算？保险覆盖的不只是一个时点——而是未来 3 年中每一年都有一个"潜在的赔付"。这就是 Cap 和 Swaption 的第一个关键差异：Cap 不是一份期权——是一串期权的组合。

---

### 2.1 Cap = 一串 Caplet 的篮子

一个 T 年到期的 Cap，覆盖 n 个利率重置期，每个重置期对应一个 **Caplet**。**Caplet（利率上限单元）**就是针对**单个利率重置期**的一份欧式看涨期权——标的 = 该期的远期利率。

**关键结构——理解 Cap 必须从时间线开始：**

以一个 3 年期、年重置、覆盖 1 年期利率的 Cap 为例：

```
时刻:    0         1y         2y         3y
         |---------|----------|----------|
重置日:           t0=1y      t1=2y      t2=3y
利率观察:         L(1y)      L(2y)      L(3y)
现金流日:         t1=2y      t2=3y      t3=4y  ← 利率确定后，利息在期末支付
```

**假设显式标注 [A1]**：利率在期初确定（reset-in-advance），在期末支付（pay-in-arrears）。这是利率市场的标准惯例（LIBOR/SOFR 的传统）。

在这个结构下，Cap 包含 3 个 Caplet：

- **Caplet 1**：在 t0 = 1y 观察 1 年期利率 L(1y)。如果 L(1y) > K（cap strike），在 t1 = 2y 收到 L(1y) - K 对应的利息差额。
- **Caplet 2**：在 t0 = 2y 观察 1 年期利率 L(2y)。如果 L(2y) > K，在 t2 = 3y 收到 L(2y) - K。
- **Caplet 3**：在 t0 = 3y 观察 1 年期利率 L(3y)。如果 L(3y) > K，在 t3 = 4y 收到 L(3y) - K。

**注意第一个观察日的时间。** Cap 通常不覆盖"今天"的利率重置（因为今天已经知道了），第一个观察日在第一个重置日。上面例子中的 Cap 覆盖的是从 1 年后开始的 3 个利率重置期。

**Cap 价格 = Caplet 1 价格 + Caplet 2 价格 + Caplet 3 价格**

每个 Caplet 是独立的——它们的 payoff 依赖不同时刻的（不同远期利率），可以分别定价。这就是为什么 Cap 比 Swaption"简单"：Swaption 的 payoff 依赖一个单一的 forward swap rate（它是多个远期利率的加权平均），Cap 的 payoff 直接拆成了一串独立的远期利率。

> **核心结论：** Cap 是一串 Caplet 的组合——这个分解不是近似的，是精确的。因为每个 Caplet 的支付条件（L_i > K）和支付金额（(L_i - K) × τ × Notional）只取决于那一个特定时刻的利率，不依赖其他时刻。这意味著 Cap 的定价可以拆成 n 个独立的期权定价问题——这是 Cap 和 Swaption 在结构上的根本差异。

---

### 2.2 Caplet 的 Black's Formula 定价

**推导（完整，不跳步）：**

对单个 Caplet，设定：
- t：重置日（fixing date / reset date）——利率 L(t) 在这一天确定
- T：支付日（payment date）——现金流在 T 发生，T > t
- τ = T - t：计息区间的年限（day count fraction）
- K：Cap strike rate
- L(t)：在时刻 t 观察到的、覆盖 [t, T] 期间的远期利率
- L(0)：当前市场上对 L(t) 的远期利率（forward rate）

**假设显式标注 [A2]**：Caplet 定价使用 Black's model——假设远期利率 L(t) 在 T-forward measure 下服从对数正态分布（波动率 σ 为常数）。这和在 Swaption 中使用 Black's model 是同一个假设框架，只是标的变成了单个远期利率而非 forward swap rate。

**Step 1：Caplet 在 T 时刻的 payoff。**

```
Caplet Payoff(T) = τ × L × max(L(t) - K, 0)
```

其中 L 是名义本金。Payoff 在 T 时刻发生（不是 t 时刻）——因为利息是在期末支付的。

**Step 2：在 T-forward measure 下折现到时刻 0。**

在 T-forward measure 下，以零息债券 P(t, T) 为计价单位，任意资产的（相对）价格是鞅。Caplet 在时刻 0 的价值：

```
Caplet(0) = P(0, T) × E^T[Caplet Payoff(T)]
          = P(0, T) × τ × L × E^T[max(L(t) - K, 0)]
```

其中 P(0, T) 是到期日为 T 的零息债券的当前价格（discount factor），E^T 是 T-forward measure 下的期望。

**Step 3：L(t) 在 T-forward measure 下的分布。**

在 T-forward measure 下，远期利率 L(t) 是一个鞅（无漂移），且假设为对数正态：

```
dL(s) = σ × L(s) × dW^T(s)    for s ∈ [0, t]
```

因此：
```
ln L(t) ~ N(ln L(0) - ½σ²t, σ²t)
```

其中 L(0) 是当前市场上覆盖 [t, T] 期间的 forward rate。

**Step 4：计算期望 E^T[max(L(t) - K, 0)]。**

这与标准 BS 公式的推导完全一致：

```
d1 = [ln(L(0)/K) + ½σ²t] / (σ√t)
d2 = d1 - σ√t

E^T[max(L(t) - K, 0)] = L(0) × N(d1) - K × N(d2)
```

**注意**：d1 中的分子是 ln(L(0)/K) + ½σ²t（和 Swaption 一样，drift = 0，在 forward measure 下）。

**Step 5：代入。Black's formula for Caplet：**

```
Caplet(0) = τ × L × P(0, T) × [L(0) × N(d1) - K × N(d2)]
```

**Cap 价格 = 所有 Caplet 价格之和：**

```
Cap(0) = Σ_{i=1}^{n} τ_i × L × P(0, T_i) × [L_i(0) × N(d1_i) - K × N(d2_i)]
```

其中：
- n = Cap 覆盖的重置期数量
- L_i(0) = 覆盖第 i 个重置期 [t_i, T_i] 的远期利率
- τ_i = 第 i 期的年限
- P(0, T_i) = 第 i 期支付日的 discount factor
- σ_i = 第 i 个 Caplet 的波动率（不同到期日的 Caplet 可以用不同的 σ）

**一个关键的定价惯例——Flat vol vs Spot vol：**

- **Spot vol**：每个 Caplet 用各自期限对应的波动率。到期日越长，波动率通常越高（短期利率波动率更大）。Spot vol 是理论上"正确"的——每个 Caplet 有自己的 σ_i。
- **Flat vol**：所有 Caplet 都用同一个波动率 σ。实践中用于简洁报价——"这个 5 年期 Cap 的 flat vol 是 45bp"。注意：用 flat vol 计算的 Cap 价格并不等于用 spot vol 计算的 Cap 价格——flat vol 是 spot vol 的某种"平均"，但这不是线性平均。

市场报价惯例：Cap 报 flat vol。背后的 spot vol 可以用 bootstrap 的方法从不同到期日 Cap 的 flat vol 中剥离出来（类比于从债券价格中 bootstrap 零息利率）。

> **核心结论：** Caplet 的 Black's formula 和 Swaption 的 Black's formula 结构一致——都是 P × [Forward × N(d1) - Strike × N(d2)]，只是折现因子变成了单个期限的 P(0,T)（而非 annuity factor A(0)），且多了一个 τ 因子（因为 payoff 是利息差额，正比于计息期间的长度）。

---

### 2.3 Floor 和 Floorlet——完全对称

**Floor = 一串 Floorlet 的篮子。Floorlet = 对远期利率的欧式看跌期权。**

一个 Floor 给持有者在每个重置日"如果利率低于 K，收到 K - L(t) 的差额"的权利。

**Floorlet 的 Black's formula（对称推导）：**

```
Floorlet(0) = τ × L × P(0, T) × [K × N(-d2) - L(0) × N(-d1)]
```

**Floor 价格 = 所有 Floorlet 价格之和：**

```
Floor(0) = Σ_{i=1}^{n} τ_i × L × P(0, T_i) × [K × N(-d2_i) - L_i(0) × N(-d1_i)]
```

其中 d1_i 和 d2_i 的定义与 Caplet 完全相同（同样的 L_i(0)、K、σ_i、t_i）。

**谁需要 Floor？** 持有浮动利率资产的投资者——如货币市场基金、浮动利率债券组合、银行的浮动利率贷款组合。如果市场利率大幅下跌，他们的利息收入会萎缩。买 Floor = 为利息收入设一个"地板"。

---

### 2.4 Cap/Floor 平价关系（Cap/Floor Parity）

**这是 Cap/Floor 定价中最优雅的关系。**

**Cap/Floor Parity：**

```
Cap - Floor = Forward-starting Swap（固定利率 = K）
```

其中 Swap 的条款和 Cap/Floor 覆盖的期间完全一致：
- 同样的一系列重置日 t_1, ..., t_n
- 同样的支付日 T_1, ..., T_n
- 同样的固定利率 K
- 同样的名义本金 L

**金融直觉（最关键的段落）：**

你持有 Cap 且做空 Floor（相同的 K）：在每个重置日：
- 如果 L_i > K：Cap 付你 L_i - K（Floor 不付） → 净收入 = L_i - K
- 如果 L_i < K：Floor 付你 K - L_i（但你是做空 Floor → 你付 K - L_i） → 净付出 = -(K - L_i) = L_i - K

无论利率高于还是低于 K，你每个重置日的净现金流 = L_i - K。这就是"收取浮动 L_i、支付固定 K"——即一个标准的 IRS（Pay K fixed, Receive L float）。

数学上：
```
Cap Payoff_i - Floor Payoff_i = max(L_i - K, 0) - max(K - L_i, 0) = L_i - K
```

对所有 i 求和并折现：
```
Cap(0) - Floor(0) = Payer IRS(0)（固定利率 = K）
```

其中 Payer IRS(0) 是"支付固定利率 K、收取浮动利率 L"的 IRS 在时刻 0 的价值。

**等价于：**
```
Cap(0) - Floor(0) = L × Σ τ_i × P(0, T_i) × [L_i(0) - K]
```

这个关系是线性等价的——没有模型假设。它来自 payoff 的恒等式 `max(x-K,0) - max(K-x,0) = x-K`，对任何分布都成立。

**检验一致性：** 当 K = Cap/Floor 的 ATM strike（即 K = L_i(0) 对所有 i 都大致成立——更准确地说，K 使得右边 swap 的现值为 0 时），Cap ≈ Floor。

> **核心结论（公式说了什么 + 公式没说什么）：** Cap/Floor parity 告诉你 Cap、Floor 和 Swap 三者中，任意两个的价格决定了第三个。它是一个无模型的无套利关系（model-free no-arbitrage）。但它不告诉你 Cap 和 Floor 各自应该是多少钱——这需要波动率假设。而且，如果剥离 Cap 的 Caplet 和 Floor 的 Floorlet 用的是不同波动率（不同的 spot vol 曲面），parity 可以用来检查这些波动率报价的内部一致性。

---

### 2.5 为什么 Cap 定价仍然依赖 Black's model——但它是"可接受的近似"

**这个问题在市场上存在真实的争论：** Cap/Floor 是利率衍生品中"最简单"的产品——每个 Caplet 独立定价，不需要建模利率曲线形状变化，不需要处理 mean reversion 的路径依赖。那 Black's model 在这里是不是"够用"了？

**够用的部分——为什么 Black's model 对 Cap 的近似比对 Swaption 更好：**

1. **每个 Caplet 的到期日相对较短。** 单个 Caplet 的期限通常是 3 个月到 1 年（取决于重置频率）。在这么短的期限内，mean reversion 的效应很弱——利率还没来及大幅偏离或被拉回。对数正态假设在短期限下相对不坏。

2. **每个 Caplet 只用了一个 forward rate。** Swaption 的标的 forward swap rate 是多个远期利率的加权平均——非线性程度更高。Caplet 的标的是一个单一的 forward rate——相对更接近对数正态。

3. **Caplet 之间是独立的（在 Black 框架下）——这是简化，但市场接受。** 你为每个 Caplet 指定不同的 σ_i（spot vol），意味着你承认不同期限的利率有不同的波动率。这是"单因子 + 时变波动率"的简化版——虽然没有建模利率之间的相关性，但至少区分了不同期限的波动率水平。

**不够用的部分——当你需要跨 Caplet 的一致性时：**

如果你要做以下事情，Black's model 就开始出问题了：
- 同时定价 Cap 和 Swaption，并确保它们的波动率输入来自同一个模型 → 需要 SABR 或 Hull-White 提供一致性的波动率曲面
- 定价一个 path-dependent 的利率产品（如 range accrual）→ 不能拆成独立的 Caplet
- 对冲一个包含多个不同期限 Cap/Floor 的组合 → 需要理解利率曲线平行移动 vs 非平行移动的不同对冲需求

> **核心结论：** 对单独一个 Cap/Floor 的定价和风险管理，Black's model + spot vol bootstrapping 是一个被市场广泛接受的"足够好"的近似。但当你需要跨产品一致性时（Cap + Swaption + Bermudan），你会发现 spot vol 的定价和 Swaption vol 的定价来自两个不同的"波动率世界"——将它们统一在同一个模型框架下的需求，直接导向了 DV04-L4 的 SABR 和 Hull-White 模型。

---

### 2.6 Cap 在风险管理中的应用：一个融资决策框架

回到 §1 的 CFO 问题。如何选择 IRS vs Cap？

假设：3 年期贷款，每年重置，当前 1 年期利率 = 3.0%，3 年期 swap rate = 3.8%。

| | IRS（支付固定 3.8%） | Cap（strike 3.5%，买 Call） |
|---|---|---|
| Upfront 成本 | 0（Swap 初始价值 = 0） | 约 80bp（Cap premium，取决于波动率） |
| 利率涨（L > 3.5%） | 锁定 3.8%——但 L 涨到 6% 时你也是付 3.8% | L > 3.5% 时 Cap 触发——你的净成本 = L - (L-3.5%) + Premium ≈ 3.5% + amortized premium |
| 利率跌（L < 3.5%） | 还是付 3.8%——你亏了 | L < 3.5% 时 Cap 不触发——你的净成本 = L + amortized premium——享受低利率 |
| 本质 | 锁定——对称的 | 保险——非对称的（截断上行风险，保留下行收益） |

**决策框架——不是哪个"更好"，是哪个更匹配你的约束：**

- 如果你的董事会说"我们能承受的**最高**成本是 5.0%，但低于这个水平时我们希望享受低利率" → Cap。
- 如果你的董事会说"我们需要**确定性**——融资成本必须精准可控以便做预算" → IRS。
- 如果 Cap 的 premium 太高（隐含波动率太高）→ 可以考虑 Cap spread（买一个 K1 Cap + 卖一个 K2 Cap, K2 > K1）来降低 upfront premium，但代价是利率极高时（> K2）保障失效。

---

## 3. 具体例子

### 完整示范：定价一个 3 年期 Cap

**参数设定：**

- 名义本金 L = 1 亿元
- Cap strike K = 3.50%
- 覆盖 3 个年度重置期（1y→2y, 2y→3y, 3y→4y）注意：利率在期初确定期末支付
- 当前 forward rates（从 flat 3.0% 的零息曲线计算）：
  - L_1(0)：覆盖 [1y, 2y] 的远期 = 3.0%（flat curve）
  - L_2(0)：覆盖 [2y, 3y] 的远期 = 3.0%
  - L_3(0)：覆盖 [3y, 4y] 的远期 = 3.0%
- 波动率（spot vol）：σ_1 = 30%（1年期）、σ_2 = 28%（2年期）、σ_3 = 25%（3年期）
- 折现因子 P(0,T)（flat r = 3.0%）：
  - P(0, 2y) = e^{-0.03×2} = 0.9418
  - P(0, 3y) = e^{-0.03×3} = 0.9139
  - P(0, 4y) = e^{-0.03×4} = 0.8869
- τ = 1.0 年（年度重置）

**Step 1：计算 Caplet 1（覆盖 [1y, 2y]）。**

```
t1 = 1 年（期权到期日 = 重置日 = fixing date）
T1 = 2 年（支付日）

d1_1 = [ln(0.030/0.035) + ½ × 0.30² × 1] / (0.30 × √1)
     = [-0.1542 + 0.045] / 0.30
     = -0.1092 / 0.30
     = -0.3640

d2_1 = -0.3640 - 0.30 = -0.6640

N(d1_1) = N(-0.3640) = 0.3579
N(d2_1) = N(-0.6640) = 0.2533

Caplet_1 = 1.0 × 1亿 × 0.9418 × [0.030 × 0.3579 - 0.035 × 0.2533]
         = 1亿 × 0.9418 × [0.01074 - 0.00887]
         = 1亿 × 0.9418 × 0.00187
         = 176,167 元
```

**Step 2：计算 Caplet 2（覆盖 [2y, 3y]）。**

```
t2 = 2 年, T2 = 3 年, σ_2 = 28%

d1_2 = [ln(0.030/0.035) + ½ × 0.28² × 2] / (0.28 × √2)
     = [-0.1542 + 0.0784] / (0.28 × 1.4142)
     = -0.0758 / 0.3960
     = -0.1914

d2_2 = -0.1914 - 0.3960 = -0.5874

N(d1_2) = N(-0.1914) = 0.4241
N(d2_2) = N(-0.5874) = 0.2785

Caplet_2 = 1.0 × 1亿 × 0.9139 × [0.030 × 0.4241 - 0.035 × 0.2785]
         = 1亿 × 0.9139 × [0.01272 - 0.00975]
         = 1亿 × 0.9139 × 0.00298
         = 271,982 元
```

**Step 3：计算 Caplet 3（覆盖 [3y, 4y]）。**

```
t3 = 3 年, T3 = 4 年, σ_3 = 25%

d1_3 = [ln(0.030/0.035) + ½ × 0.25² × 3] / (0.25 × √3)
     = [-0.1542 + 0.09375] / (0.25 × 1.7321)
     = -0.0604 / 0.4330
     = -0.1395

d2_3 = -0.1395 - 0.4330 = -0.5725

N(d1_3) = N(-0.1395) = 0.4445
N(d2_3) = N(-0.5725) = 0.2835

Caplet_3 = 1.0 × 1亿 × 0.8869 × [0.030 × 0.4445 - 0.035 × 0.2835]
         = 1亿 × 0.8869 × [0.01333 - 0.00992]
         = 1亿 × 0.8869 × 0.00341
         = 302,563 元
```

**Step 4：Cap 总价。**

```
Cap = 176,167 + 271,982 + 302,563 = 750,712 元（约 75bp 的本金比例）
```

**Step 5：金融含义分析。**

为什么 Caplet 3 最贵（30.2 万），Caplet 1 最便宜（17.6 万）？两个原因：
1. Caplet 1 的 strike（3.5%）远高于 forward（3.0%）——deep OTM。Caplet 3 虽然 strike 也是 3.5%，但更长的期限让 S 有更多时间可能超过 K。
2. 但 Caplet 3 的波动率（25%）低于 Caplet 1（30%）。波动率下降部分抵消了期限增长带来的 Vega 增加。

**验证 Cap/Floor Parity：**

```
Swap(K=3.5%) 价值 = L × Σ τ_i × P(0,T_i) × [L_i(0) - K]
                   = 1亿 × [0.9418×(0.03-0.035) + 0.9139×(0.03-0.035) + 0.8869×(0.03-0.035)]
                   = 1亿 × [0.9418×(-0.005) + 0.9139×(-0.005) + 0.8869×(-0.005)]
                   = 1亿 × (-0.005) × (0.9418 + 0.9139 + 0.8869)
                   = 1亿 × (-0.005) × 2.7426
                   = -1,371,300 元
```

Cap - Floor = -1,371,300 → Floor = Cap + 1,371,300 = 750,712 + 1,371,300 = 2,122,012

注意：Floor 远贵于 Cap，因为 Floor 是 ITM（forward 3.0% < strike 3.5%，Floor 有内在价值），Cap 是 OTM。

当 K = 3.0%（ATM）时，Cap = Floor，Swap = 0——验证一致。

---

### 你的任务（fading 变式）

同样的 3 年期 Cap，但 K = 2.50%（ITM Cap, OTM Floor）。

1. 凭直觉：Cap 价格会比上面的 75 万高还是低？为什么？按比例大概高多少？
2. 计算精确值。
3. 用 Cap/Floor Parity 验证你的计算结果。
4. ITM Cap（K=2.5%）和 OTM Cap（K=3.5%）的 Delta（对 forward rate 的偏导）有什么不同？

<details>
<summary>查看答案</summary>
K=2.5% 时 Cap 是 ITM（forward 3.0% > strike 2.5%），Cap 有显著的内在价值。

d1_1(K=2.5%): ln(0.030/0.025) = 0.1823, plus ½×0.30²=0.045 → 0.2273/0.30 = 0.7578 → N(d1)=0.7756
d2_1 = 0.7578 - 0.30 = 0.4578 → N(d2)=0.6765

Caplet_1 = 1亿×0.9418×[0.03×0.7756 - 0.025×0.6765] = 1亿×0.9418×[0.02327-0.01691] = 1亿×0.9418×0.00636 = 598,726

同理计算 Caplet_2 ≈ 687,000, Caplet_3 ≈ 739,000

Cap total ≈ 2,025,000 元（约 203bp，远高于 K=3.5% 时的 75bp）

Swap(K=2.5%) 价值 = 1亿×[0.9418×0.005 + 0.9139×0.005 + 0.8869×0.005] = 1亿×0.005×2.7426 = 1,371,300

Floor = Cap - 1,371,300 = 2,025,000 - 1,371,300 = 653,700（Floor 从 ITM 变成了 OTM，价格大幅下降）

Delta：ITM Cap 的 N(d1) ≈ 0.78（对 forward rate 的高敏感度——方向性暴露大），OTM Cap 的 N(d1) ≈ 0.36（低敏感度——更像纯"保险"属性）。
</details>

---

## 4. 常见误区

**误区一："Cap = IRS + Swaption 的某种组合，所以 Cap 定价可以直接从 IRS 和 Swaption 推导。"**

**错误来源：** 你看到了 Cap/Floor Parity（Cap - Floor = Swap），又看到了 Cap 有"一串期权"的特征，自然地联想到用 Swaption + Swap 的组合来复制。

**实际情况：** Cap 的每个 Caplet 在不同时间观察不同期限的利率——Caplet 1 看的是 1 年期 forward rate，Caplet 2 看的是 2 年期 forward rate（在 2 年后观察）。Swaption 看的是在单一时刻的 forward swap rate——它是多个远期利率的加权平均。这两种 payoff 结构根本不同——不能简单相加。

用更技术性的语言：Cap 的 payoff 在每个重置日都可能触发（if L_i > K），而 Swaption 的 payoff 只在一个时刻（到期日）决定是否触发。Cap 是"多个决策点"的篮子，Swaption 是"一个决策点"。

---

**误区二："Cap 和 Floor 的 flat vol 可以直接用来给单个 Caplet 定价。"**

**错误来源：** 市场报价给你的是"5 年期 Cap flat vol = 45bp"——你直接把这个 45bp 代入所有 Caplet 的 Black's formula。

**实际情况：** Flat vol 是 spot vol 的"均值"，不是 spot vol 本身。如果你用 flat vol = 45bp 给所有 Caplet 定价，你会得到一个和市场价格一致的总 Cap 价格——但每个单独的 Caplet 价格被扭曲了。短期限 Caplet 被低估了波动率（实际上短期波动率通常高于长期），长期限 Caplet 被高估了。

这在你单独剥离或对冲某个 Caplet 时会出问题——你的 Greeks 计算基于错误的波动率输入。正确的做法是从 Cap flat vol 曲面中 bootstrap 出 spot vol 曲面。

---

**误区三："Cap/Floor Parity 意味着 Cap 和 Floor 的价格差是固定的——所以如果 Cap 涨了，Floor 一定也涨。"**

**错误来源：** Cap - Floor = Swap（固定）。你把这个等式的"固定"误解为 Cap 和 Floor 同向变动。

**实际情况：** Cap - Floor = Swap 不是常数——Swap 的价值随利率曲线变化。当 forward rate 上升时：Cap ↑（Call 更 ITM）、Floor ↓（Put 更 OTM）、Swap 价值 ↑（收取 float 更有利）。三者的变动是：ΔCap + ΔFloor = ΔSwap。

具体数值：一天的利率变化可能导致 ΔCap = +10bp, ΔFloor = -5bp, ΔSwap = +15bp——Cap 的 Delta 通常大于 Floor（当 forward > strike 时 Cap 更敏感），所以 Cap 和 Floor 不是同向变动的。

更准确地说：Cap 和 Floor 对利率方向性的敏感度符号相反——Cap 涨 ↔ Floor 跌（给定同样的利率变化方向）。它们的 Vega 才是同号的（都是 Long Vega）。

---

## 5. 动手任务

1. **Cap 定价器**：写一个 Python 函数 `black_cap(let_dates, payment_dates, forwards, strikes, vols, discounts, notional)`，返回 Cap 总价和每个 Caplet 的单独价格。同时输出每个 Caplet 的 d1、d2、N(d1)、N(d2)——便于调试。

2. **Floor 和 Parity**：用同一个函数（切换 option type）定价 Floor。验证 Cap - Floor = Swap。

3. **PV01 分解**：对于上面的 3 年期 Cap，将 Cap 的 PV01 分解到三个 Caplet 上——哪个 Caplet 对利率变动最敏感？和你的直觉（Caplet 3 最贵 → PV01 最大）一致吗？

4. **Spot vol bootstrap 原理探索**：给定两个 Cap 的 flat vol——1 年期 Cap flat vol = 50bp、2 年期 Cap flat vol = 40bp。假设 1 年期 Cap 只有一个 Caplet，2 年期 Cap 有两个 Caplet。用 flat vol 反推 spot vol：Caplet 2 的 spot vol 应该低于还是高于 40bp？为什么？

---

## 6. 本节验收

**完成本节前，确认能回答以下问题：**

**概念层：**
1. 能向一个做企业融资的人解释"为什么买 Cap 而不是做 IRS"——从成本结构（upfront vs floating）和风险管理目标（保险 vs 锁定）两个角度。
2. Cap/Floor Parity 是"无模型"的——解释为什么它不依赖任何分布假设，只用到 payoff 恒等式。

**推导层：**
3. 能从 Black's formula for Caplet 出发，推导 Cap/Floor Parity 的数学形式：Cap(0) - Floor(0) = Swap(0, K)。验证这个关系在你使用的任何波动率假设下都成立。
4. 能推导为什么 flat vol 和 spot vol 之间的关系不是线性平均——用两个 Caplet 的例子（不同 τ 和 P(0,T)）说明。

**代码层：**
5. 在你的定价器中，输入 K=3.5%, L(0)=3.0%, σ_flat=30%（所有 Caplet）→ 观察哪个 Caplet 最贵、哪个最便宜。然后将 L(0) 从 flat 3.0% 改为 upward sloping（1y=2.5%, 2y=3.0%, 3y=3.5%）→ Cap 总价变化了多少？解释原因。
6. 写一个函数 `parity_check(cap_price, floor_price, swap_value, tolerance=1e-6)`，验证 Cap - Floor - Swap 的绝对值 < tolerance。

若上述任何一项无法完成，回到对应小节：
- 问题 1 → §2.6（Cap vs IRS 决策框架）
- 问题 2 → §2.4（Cap/Floor Parity）
- 问题 3-4 → §2.2（Caplet 推导）+ §2.4
- 问题 5-6 → §3（worked example）+ §5（Cap 定价器）

---

## 7. 自测题

**题 1（概念判断）**：一个 5 年期 Cap 包含 20 个 Caplet（季度重置）。在 Black's model 下，如果你把 flat vol 从 40bp 降到 30bp，Cap 总价的变化百分比是否等于每个 Caplet 价格变化百分比的算术平均？

<details>
<summary>查看答案</summary>
不是。每个 Caplet 的 Vega 不同——到期日越长的 Caplet，Vega 越大（Vega ∝ √t_i）。总 Cap Vega = Σ 各个 Caplet Vega。当 flat vol 从 40bp 降到 30bp，长期限 Caplet 的价格降幅更大（因为它们有更高的 Vega 权重），所以总价格变化百分比不等于简单算术平均——它是 Vega 加权的。
</details>

---

**题 2（计算）**：一个 Caplet，τ=0.5 年，L(0)=4.00%，K=3.50%，t=1 年，σ=35%，P(0,T)=0.96，L=1000 万。计算 Caplet 价格。

<details>
<summary>查看答案</summary>
d1 = [ln(0.04/0.035) + ½×0.35²×1] / (0.35×1) = [0.1335 + 0.06125] / 0.35 = 0.19475 / 0.35 = 0.5564
d2 = 0.5564 - 0.35 = 0.2064

N(d1) = N(0.5564) = 0.7110
N(d2) = N(0.2064) = 0.5818

Caplet = 0.5 × 1000万 × 0.96 × [0.04 × 0.7110 - 0.035 × 0.5818]
       = 480万 × [0.02844 - 0.02036]
       = 480万 × 0.00808
       = 38,784 元
</details>

---

**题 3（推导）**：证明对于任意波动率 σ，Cap/Floor Parity 恒成立。提示：从 Caplet 和 Floorlet 的 Black's formulas 出发，利用 N(x) + N(-x) = 1 和 S × N'(d1) = K × N'(d2)。

<details>
<summary>查看答案</summary>
Caplet_i - Floorlet_i = τ × L × P(0,T_i) × {[L_i × N(d1_i) - K × N(d2_i)] - [K × N(-d2_i) - L_i × N(-d1_i)]}
                      = τ × L × P(0,T_i) × {L_i × [N(d1_i) + N(-d1_i)] - K × [N(d2_i) + N(-d2_i)]}
                      = τ × L × P(0,T_i) × {L_i × 1 - K × 1}
                      = τ × L × P(0,T_i) × (L_i - K)

对所有 i 求和：Cap - Floor = Σ τ_i × L × P(0,T_i) × (L_i - K) = Swap 价值（固定利率 K）

推导全程只用了 N(x) + N(-x) = 1——这是一个分布函数的性质，不依赖对数正态假设。因此 Cap/Floor Parity 对任何满足 N(x) + N(-x) = 1 的分布都成立（即所有连续对称分布）。
</details>

---

**题 4（应用）**：你买了一个 3 年期 Cap（K=3.5%），同时卖了一个 3 年期 Floor（K=2.5%）。这个组合的净 payoff 是什么？在什么利率环境下你赚钱？在什么利率环境下你亏钱？

<details>
<summary>查看答案</summary>
你买了 K=3.5% Cap，卖了 K=2.5% Floor。

Payoff 函数：
- 如果 L > 3.5%：Cap 付你 L - 3.5%，Floor 不付 → 净收入 = L - 3.5%
- 如果 2.5% < L < 3.5%：Cap 不付，Floor 不付（你是卖 Floor，但 L > 2.5% 时 Floor 不触发） → 净收入 = 0
- 如果 L < 2.5%：Cap 不付，Floor 买方向你要 K - L = 2.5% - L（你是卖 Floor） → 净付出 = -(2.5% - L) = L - 2.5%

净 payoff = L - 3.5% (if L > 3.5%), = 0 (if 2.5% < L < 3.5%), = L - 2.5% (if L < 2.5%)

这是一个"collar"区间——你的净利率收入被锁定在 [2.5%, 3.5%] 的区间内，但带有断点：
- L > 3.5%：你赚（Cap 保护了你）
- L < 2.5%：你亏（你卖出的 Floor 被触发，你需要付钱）

这个组合的 upfront 成本 = Cap premium - Floor premium（可能是净收入或净支出），取决于哪个更贵。
</details>

---

## 8. 后续连接

- **DV04-L4（利率模型）**：Cap 的 spot vol bootstrapping 需要整个波动率曲面的一致性——SABR 模型提供了框架来参数化整个 Caplet vol 曲面（按 expiry 和 strike 两个维度）。
- **DV04-L5（动手定价组合）**：在 L5 中，你将构建零息曲线、用 Hull-White 校准 swaption 市场报价，并定价一个含 IRS + Cap 的利率衍生品组合——本节 Cap 的 Black's formula 是 Hull-White 校准的基准。
- **DV06（奇异期权）**：Range Accrual 可以分解为一系列每日的"digital Caplet"——每天如果利率在某个区间内就累积票息。Caplet 定价是该类产品的基础。
- **CD Capstone**：企业风险管理方案中，Cap 和 IRS 的选择是最常见的对冲决策框架——涉及成本、会计处理（hedge accounting）、以及对企业财务报表的影响。

---

## 9. 来源 / 核验

| 事实 | 来源 | 核验日期 |
|------|------|---------|
| Cap/Floor 定义与 Caplet 分解 | Hull (2022) Ch.29.2 | 2026-07 |
| Black's formula for Caplets | Hull (2022) Ch.29.2, Brigo & Mercurio (2006) Ch.1.6 | 2026-07 |
| Cap/Floor Parity 推导 | Hull (2022) Ch.29.2 | 2026-07 |
| Flat vol vs Spot vol bootstrapping | Brigo & Mercurio (2006) Ch.1.7 | 2026-07 |
| Forward measure 与 Caplet 定价 | Geman, El Karoui & Rochet (1995), Brigo & Mercurio (2006) Ch.1.3 | 2026-07 |
| T-forward measure 下远期利率的鞅性质 | Brigo & Mercurio (2006) Appendix A | 2026-07 |
