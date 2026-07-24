---
course: DV04-利率衍生品
lesson: L2
title: Swaption——期权上的IRS
status: active
source_validated_at: 2026-07
type: 数学推导
---

# Lesson 2：Swaption——期权上的IRS

> 所属：[[DV04 利率衍生品]] ｜ 课时：约 2 学时
> 前置：DV04-L1（IRS定价、零息曲线、discount factor、par swap rate）、DV01（BS框架）、DV03（波动率概念）
> 后续：DV04-L3（Cap/Floor）、DV04-L4（利率模型）
> 定价公式推导来源：Hull Ch.29；Black's model 适用性讨论：Brigo & Mercurio (2006) Ch.1

---

## 0. 学完你必须能做到

- 能区分 Payer Swaption 和 Receiver Swaption 的 payoff 方向——不是靠背诵，而是能从"担心利率涨还是跌"这个需求推导出来。
- 能从 Black's model 出发，写出 Swaption 价格的完整表达式，并解释每一项的金融含义（forward swap rate S、annuity factor A、d1、d2）。
- 能推导为什么 Swaption 的定价公式在结构上和股票 Call Option 的 BS 公式高度相似——并准确指出"相似"背后的关键差异（A 取代了 S 的位置）。
- 能解释为什么 Black's model 对利率 Swaption 只是"一阶近似"——term structure 和 mean reversion 这两个利率特有的性质在 Black's model 中完全被忽略。
- 能计算一个给定市场参数的 Payer Swaption 价格，并做敏感性分析（S 变动、σ 变动、T 变动的方向效应）。

---

## 1. 问题引入

你是某企业的财务总监。你的公司计划 6 个月后发行一笔 2 年期的浮动利率债券，融资金额 1 亿元。你担心 6 个月后利率大幅上升——届时你发债的融资成本会飙升。

你有几个选择：

**选择 A：现在就锁定。** 买入一个 6 个月后开始的 2 年期 IRS（Forward-starting swap），支付固定利率 3.5%，收取浮动利率。这样无论 6 个月后利率涨到多少，你的融资成本都被锁定在 3.5%。

但问题来了——如果 6 个月后利率反而大跌到 2.0% 呢？你现在锁定了 3.5%，到时候你的竞争对手用 2.0% 融资，你多付了 150bp。IRR 被侵蚀。

**选择 B：什么都不做。** 赌利率不会涨。利率涨了你就亏，利率跌了你就赚。

**选择 C：买一个 Swaption。** 支付一笔期权费，获得一个**权利（不是义务）**：6 个月后，你有权（但无义务）进入一个支付 3.5% 固定利率、收取浮动利率的 2 年期 IRS。

- 如果 6 个月后市场 swap rate > 3.5%：你行权，用 3.5% 的固定利率融资——省了钱。
- 如果 6 个月后市场 swap rate < 3.5%：你不行权，直接在市场上以更低的利率融资——期权费亏了，但融资成本更低了。

你的最大损失 = 期权费。你的保护 = 融资成本永远不会超过 3.5% + 期权费（年化折算）。

**这就是 Swaption。** 它是"期权 + IRS"——给你在将来某个时点进入一个 IRS 的权利。本节教你如何定价这个权利，以及为什么定价这个权利比定价股票期权困难得多。

---

## 2. 核心概念

**把上面的场景翻译成定价问题。** "6 个月后以 3.5% 进入一个 2 年期 IRS 的权利"在金融数学中可以精确地形式化。以下是逐步构建。

---

### 2.1 Swaption 的基本定义和 payoff

**Swaption（Swap Option）**是一份期权，到期日 T 时，持有者有权利（无义务）进入一个预先约定条款的利率互换（IRS）。

两个标准类型：

| 类型 | 权利 | 行权条件 | 方向类比 |
|------|------|---------|---------|
| **Payer Swaption** | 支付固定利率 K、收取浮动利率 | 市场 swap rate S(T) > K | 相当于"利率的 Call"——利率涨了你赚钱 |
| **Receiver Swaption** | 收取固定利率 K、支付浮动利率 | 市场 swap rate S(T) < K | 相当于"利率的 Put"——利率跌了你赚钱 |

**假设显式标注 [A1]**：此处讨论的是**实物交割（Physical Settlement）**的 Swaption——行权后双方确实进入一个 IRS。市场上也有现金交割（Cash Settlement）的变体，payoff 结构略有不同。

Swaption 的到期 payoff，对于 Payer Swaption，在每个 swap 付息日都有一笔现金流。将这些现金流全部折现到 swaption 到期日 T：

```
Payoff(T) = max(S(T) - K, 0) × A(T)
```

其中：
- **S(T)**：到期日 T 时的市场 forward swap rate（标的 swap 的 par rate）
- **K**：Swaption 的行权利率（strike）
- **A(T)**：**Annuity Factor（年金因子）**——从到期日 T 开始的 swap 存续期内，每单位利差（spread）对应的一系列现金流的折现总值

**为什么有 A(T)？** Swaption 行权后，你获得的不是 S(T)-K 的单笔支付，而是一系列现金流：每个付息日你都获得（或支付）S(T)-K 的净额。A(T) 的作用是把这一系列未来现金流"压缩"成到期日的一个等价值。

Annuity Factor 的正式定义：

```
A(T) = Σ_{i=1}^{n} τ_i × P(T, T_i)
```

- T_i 是 swap 的第 i 个付息日（i = 1, ..., n）
- τ_i 是第 i 个计息区间的年限（day count fraction，如 Act/360 或 30/360）
- P(T, T_i) 是在时刻 T 时、到期日为 T_i 的零息债券价格（discount factor）

> **核心结论：** Swaption 的 payoff 不是简单的 max(S-K, 0)，而是 max(S-K, 0) × A。A 是 swap 的 PV01——每 1bp 利差对应的现值。PV01 越大（swap 期限越长、利率越低），同样的利差 S-K 对应的现金价值越大。

---

### 2.2 Black's Model 应用于 Swaption

Black's model（1976）最初是为商品期货期权开发的，但市场惯例将它用于利率期权。核心思路：**假设 forward swap rate S(t) 在风险中性测度下服从对数正态分布**。

**假设显式标注 [A2]**：Black's model 假设 S(t) 是对数正态的，波动率 σ 是常数。对于股票期权，这个假设可能还能接受；对于利率——我们会在 §2.4 中看到为什么这个假设非常脆弱。

在 annuity measure（以 A(t) 为计价单位）下，S(t) 是一个鞅（martingale）。这意味着：

```
dS(t) = σ × S(t) × dW^A(t)
```

其中 W^A 是 annuity measure 下的标准布朗运动，σ 是 S 的波动率（常数）。

**推导（完整，不跳步）：**

**Step 1：写出 Swaption 在时刻 0 的价值。** 以 A 为计价单位，Swaption 价格 = A(0) × E^A[Payoff(T)/A(T)]。

```
Payer(0) = A(0) × E^A[max(S(T) - K, 0) × A(T) / A(T)]
         = A(0) × E^A[max(S(T) - K, 0)]
```

关键一步——A(T)/A(T) = 1，消掉了！这就是用 annuity measure 的妙处：payoff 的 A(T) 因子被计价单位消掉了，问题退化为对 max(S(T)-K, 0) 在标准对数正态分布下的期望。

**Step 2：S(T) 在 annuity measure 下是对数正态。** 给定 S 的 SDE dS = σS dW^A，伊藤引理给出：

```
d(ln S) = -½σ² dt + σ dW^A
```

积分：
```
ln S(T) = ln S(0) - ½σ²T + σ W^A(T)
```

即：
```
ln S(T) ~ N(ln S(0) - ½σ²T, σ²T)
```

**Step 3：计算期望 E^A[max(S(T)-K, 0)]。** 这与 BS 公式中计算 E[max(S_T-K, 0)] 的推导完全一致——只是 S 的漂移项不同（这里没有 r，因为在 annuity measure 下 S 是鞅，漂移 = 0）。

令 d1 = [ln(S(0)/K) + ½σ²T] / (σ√T)，d2 = d1 - σ√T。

则 E^A[max(S(T)-K, 0)] = S(0)·N(d1) - K·N(d2)

**注意**：d1 公式中的分子是 ln(S(0)/K) + ½σ²T（加号），不是 ln(S(0)/K) + (r+½σ²)T。因为在 annuity measure 下 S 的漂移是 0，不是 r。

**Step 4：代回。** 得到 Black's formula for Payer Swaption：

```
Payer Swaption Price = L × A(0) × [S(0) × N(d1) - K × N(d2)]
```

其中 L 是名义本金（notional）。

**Receiver Swaption 的对称推导：**

Receiver payoff = max(K - S(T), 0) × A(T)

对称地：
```
Receiver Swaption Price = L × A(0) × [K × N(-d2) - S(0) × N(-d1)]
```

**Put-Call Parity for Swaptions**（用 annuity measure 下的鞅性质验证）：

```
Payer - Receiver = L × A(0) × [S(0) - K]
```

右边恰好是"一个 forward-starting swap，固定利率为 K"的现值。当 K = S(0)（ATM）时，Payer = Receiver。

> **核心结论：** Black's model 下的 Swaption 定价公式在结构上和 BS 股票期权定价公式几乎一模一样——S(0) 替代了股票现货价，K 仍是 strike，σ 仍是波动率，T 仍是期限。但关键差异在于：**没有 e^{-rT} 折现因子出现在 S(0)·N(d1) 项前**（因为在 annuity measure 下 S 的漂移是 0），且整个表达式外面乘的是 **A(0) 而非单一的 e^{-rT}**——A(0) 是多个折现因子的加权和，反映了利率期限结构的复杂性。

---

### 2.3 Annuity Factor A(0) 的深入理解

A(0) 是 Swaption 定价中最容易被忽略但最核心的量。让我们彻底拆解它。

**A(0) 的构造：**

对于一个支付频率为 f（如 f=2 是半年付）、期限为 n 年的 swap，annuity factor 为：

```
A(0) = Σ_{j=1}^{n×f} τ_j × P(0, T_j)
```

其中：
- T_j = T + j/f（从 swaption 到期日 T 开始，每 1/f 年一次付息）
- τ_j = 第 j 个区间的实际年限（通常 ≈ 1/f，但受 day count convention 影响）
- P(0, T_j) = 今日到 T_j 的 discount factor

**A(0) 的金融含义——三个等价的解释：**

**解释一：PV01（Dollar Value of 1bp）。** A(0) 就是 swap 的 PV01——如果固定利率变化 1bp（0.0001），swap 的现值变化量。对于 1 亿名义本金、2 年期 swap，如果利率水平约 3%，A(0) ≈ 1.91 年——意味着 1bp 变化对应约 19100 元的 PV 变化。

**解释二：单位 annuity 的现值。** 如果你每年收到 1 元、连续收 n 年，这个现金流的现值就是 A(0)。（但这忽略了一个技术细节：A(0) 的现金流从 T 之后才开始，且各期金额 = τ_j 可能不完全 = 1。）

**解释三：计价单位（Numeraire）的缩放因子。** 在以 A 为计价单位的测度变换中，A(0) 是将 payoff 从 annuity measure 折现回风险中性测度的缩放因子。

**A(0) 对利率的敏感性——为什么 Swaption 的定价比股票期权复杂：**

```
A(0) = Σ τ_j × P(0, T_j)
```

每个 discount factor P(0, T_j) = exp(-∫_0^{T_j} r(s) ds) 在随机利率下本身就是随机的。这意味着：

- 在 Black's model 中，A(0) 被当作**已知的、确定的**量来计算。这是 Black's model 的简化假设。
- 在真实世界中，A(0) 依赖于整条利率曲线——曲线形状的变化会同时影响 S(0) 和 A(0)，且两者的变化方向可能不同。

> **核心结论（公式说了什么 + 公式没说什么）：** A(0) 告诉你"1bp 利差值多少钱"——它的金融含义清晰且实用。但 Black's model 把 A(0) 当作确定性的常数——这忽略了 A(0) 本身随利率随机变化的 Vega-like 效应。在真实市场中，当利率曲线陡峭化时，A(0) 的变化方向和 S(0) 的变化方向之间的关系是 Swaption 对冲的核心挑战。

---

### 2.4 为什么 Black's Model 不够——利率的两个特殊性质

**这是本节最关键的段落。** 如果你从股票期权直接跳到利率期权，直觉告诉你"换一个标的就行了"——这个直觉会害了你。利率和股票有三个根本差异。

---

**差异一：利率有 Term Structure——它不是"一个数字"**

股票期权：标的 = 一只股票的价格 S。S 是一个数。

利率 Swaption：标的 = 一个 forward swap rate S(0)。但 S(0) 本身不是"一个数"——它是从整条利率曲线计算出来的：

```
S(0) = [1 - P(0, T_n)] / [Σ τ_i × P(0, T_i)]
```

S(0) 取决于 P(0, T_0), P(0, T_1), ..., P(0, T_n)——n 个 discount factors。每个 discount factor 背后是一段利率。这些不同期限的利率不完全同步变动——2 年期利率和 5 年期利率之间的 spread 会变（curve steepening/flattening）。

Black's model 把 S(0) 当做一个单一的标的——它假设 S 的变动可以完全由一个波动率参数 σ 描述。但真实世界中，S 的变动来自利率曲线上多个点的联合变动——这需要多个因子来描述。

**用数字直观感受：** 如果 2 年期 IRS 的 S(0) 从 3.5% 涨到 3.6%（+10bp），这个变化可能来自：
- 2 年期利率涨了 10bp，5 年期没动（curve flattening）
- 5 年期利率涨了 15bp，2 年期涨了 5bp（curve steepening）
- 整条曲线平行上移 10bp

这三种情况的 S(0) 变化都是 +10bp，但它们对未来利率路径的暗示完全不同。Black's model 无法区分这三种情况。

---

**差异二：利率有 Mean Reversion——它不是随机游走**

股票的典型模型：dS/S = μ dt + σ dW（几何布朗运动）。S 可以涨到天上（S → ∞），虽然概率很小。

利率的典型特征：**Mean Reversion（均值回复）**。央行把政策利率定在某个目标附近，市场利率围绕这个水平波动。短期利率不可能长期维持在 20%，也不可能长期为负（负利率政策下有个下限，但不会到 -10%）。

Black's model 假设 forward swap rate S 服从几何布朗运动（无漂移，在 annuity measure 下）：
```
dS = σ S dW
```
这个 SDE 的解是 S(t) = S(0) × exp(-½σ²t + σ W(t))。当 t → ∞ 时：
- S(t) → +∞ 的概率 > 0（因为布朗运动的方差随 t 线性增长）
- S(t) → 0 的概率 > 0

利率不会这样——利率不会无限制地涨到 100% 或者跌到 0%。Mean reversion 意味着利率 SDE 中必须有一个"拉回"项，将利率拉向某个长期均值 θ：

```
dr = a × (θ - r) × dt + σ × dW
```

其中 a > 0 是均值回复速度。当 r 高于 θ 时，漂移项 a(θ-r) < 0——把 r 往下拉。当 r 低于 θ 时，漂移项 > 0——把 r 往上拉。

**这对期权定价的影响：** 均值回复意味着长期期权的波动率不随 √T 线性增长——长期波动率会趋于一个常数（因为利率不会无限制地扩散）。Black's model 的 σ√T 假设（波动率随 T 线性增长）在长期 Swaption 上会显著高估期权价值。

---

**差异三：利率市场存在波动率微笑——单一 σ 不够**

Black's model 只有一个 σ 参数。但在 Swaption 市场上，不同 strike 的 Swaption 有不同的隐含波动率——这就是波动率微笑（volatility smile）或偏斜（skew）。

对于利率市场，典型的波动率形态是：
- ATM 附近的 Swaption 波动率较低
- 低 strike（OTM Receiver）的波动率偏高——市场为利率大跌支付更多保费
- 高 strike（OTM Payer）的波动率也可能偏高——取决于市场对利率上涨的担忧

Black's model 无法描述这种波动率结构——它需要一个单一的 σ。你可以为每个 strike 和 expiry 分别 fit 一个 σ（这叫做"用 Black's model 作为报价工具"），但你不能用同一个 σ 同时定价 Payer 和 Receiver——这破坏了模型的内部一致性。

> **核心结论：** Black's model 对 Swaption 定价的作用，类似 BS 对股票期权定价的作用——它是市场的"通用语言"（你报价时说"ATM Swaption 波动率 45bps"而不是说价格），它是一个"翻译器"而不是一个"预测器"。当你需要做以下事情时，Black's model 就不够用了：①为不同 strike 和 expiry 的 Swaption 构建一致的定价框架 ②计算 Swaption 组合的 Greeks 并进行动态对冲 ③定价路径依赖的利率衍生品（如 Bermudan Swaption）。这些需要 SABR 或 Hull-White 等更复杂的模型——这正是 DV04-L4 的内容。

---

### 2.5 隐含波动率报价惯例

Swaption 市场不直接报价格，而是报**隐含正态波动率（Normal Vol）**或**隐含对数正态波动率（Lognormal Vol）**。

**对数正态波动率（Black vol）：** 就是上面 Black's formula 中的 σ。单位是百分比（如 20% 表示 S 的年化对数收益率波动率为 20%）。

**正态波动率（Normal vol / Bachelier vol）：** 假设 S 服从正态分布（而非对数正态）时的波动率参数。单位是 basis points（如 80bp 表示 S 的年化标准差为 0.80%）。

市场从 2021 年后（SOFR 替代 LIBOR、利率时常接近零甚至负值）越来越多地使用 Normal vol。对数正态模型在利率接近零时会崩坏（ln(0.01%) → -∞）。Normal vol 在利率为负时也成立。

两者的粗略转换（ATM 附近）：σ_lognormal ≈ σ_normal / S(0)。

例如：S(0) = 3.5%，Normal vol = 70bp → Lognormal vol ≈ 0.70% / 3.5% = 20%。

实际市场中这个转换不精确——因为两者的分布假设不同。

---

## 3. 具体例子

### 完整示范：定价一个 Payer Swaption

**参数设定：**

- Swaption 到期日 T = 1 年（option 存续期）
- 标的 swap：2 年期，半年付息（f = 2），从 option 到期日开始
- 名义本金 L = 1 亿元
- Strike K = 3.50%（ATM：当前 forward swap rate 就是这个水平）
- 当前 forward swap rate S(0) = 3.50%
- 对数正态波动率 σ = 25%（Black vol）
- 利率曲线（为简化，假设 flat at r = 3.00%）：
  - P(0, 1y) = e^{-0.03×1} = 0.9704
  - P(0, 1.5y) = e^{-0.03×1.5} = 0.9560
  - P(0, 2y) = e^{-0.03×2} = 0.9418
  - P(0, 2.5y) = e^{-0.03×2.5} = 0.9277
  - P(0, 3y) = e^{-0.03×3} = 0.9139

**Step 1: 计算 Annuity Factor A(0)。**

标的 swap 的付息日：T_1 = 1.5y, T_2 = 2.0y, T_3 = 2.5y, T_4 = 3.0y。每期 τ = 0.5 年。

```
A(0) = 0.5 × [P(0,1.5) + P(0,2.0) + P(0,2.5) + P(0,3.0)]
     = 0.5 × [0.9560 + 0.9418 + 0.9277 + 0.9139]
     = 0.5 × 3.7394
     = 1.8697 年
```

金融含义：这个 swap 的 PV01 ≈ 1.87 年——利率每变动 1bp（0.01%），1 亿名义本金下 swap 价值变动约 18700 元。

**Step 2: 计算 d1 和 d2。**

```
d1 = [ln(S/K) + ½σ²T] / (σ√T)
   = [ln(1.0) + ½ × 0.25² × 1] / (0.25 × √1)
   = [0 + ½ × 0.0625] / 0.25
   = 0.03125 / 0.25
   = 0.125

d2 = d1 - σ√T = 0.125 - 0.25 = -0.125
```

**Step 3: 查 N(d1) 和 N(d2)。**

N(0.125) = 0.5497（约 55% 的概率）
N(-0.125) = 0.4503

Python 验证：`from scipy.stats import norm; norm.cdf(0.125)` → 0.5497

**Step 4: 代入 Black's formula。**

```
Payer = L × A(0) × [S(0) × N(d1) - K × N(d2)]
      = 1亿 × 1.8697 × [0.035 × 0.5497 - 0.035 × 0.4503]
      = 1亿 × 1.8697 × [0.01924 - 0.01576]
      = 1亿 × 1.8697 × 0.00348
      = 1亿 × 0.006507
      = 650,700 元
```

**Step 5: 金融含义解读。**

你付出 650,700 元（约 65bp 的本金比例），获得为期 1 年的权利：1 年后以 3.50% 的固定利率进入一个 2 年期 IRS。如果 1 年后市场 swap rate 高于 3.50%，你行权省钱；如果低于，你不行权在市场上直接做。

**Step 6: 敏感性分析。**

| 参数变化 | Payer 价格变化方向 | 直觉 |
|---------|-------------------|------|
| S(0) ↑ | ↑ | 远期利率越高，call option 越倾向 ITM |
| K ↑ | ↓ | 行权价越贵，option 越倾向 OTM |
| σ ↑ | ↑ | 波动率越大，option 价值越高（Long Vega） |
| T ↑（option 到期日） | ↑ | 更多时间等待有利变动（Long Theta，但 pay later） |
| Swap 期限 ↑（A(0) 变大） | ↑ | 更多付息期 → PV01 更大 → 同样的利差更值钱 |

**验证 Put-Call Parity：**

```
Receiver = L × A(0) × [K × N(-d2) - S(0) × N(-d1)]
         = 1亿 × 1.8697 × [0.035 × N(0.125) - 0.035 × N(-0.125)]
         = 1亿 × 1.8697 × [0.035 × 0.5497 - 0.035 × 0.4503]
         = 1亿 × 1.8697 × [0.01924 - 0.01576]
         = 650,700 元
```

ATM 时 Payer = Receiver——符合预期（K = S(0)）。

---

### 你的任务（fading 变式）

同样的 Swaption 参数，但 K = 3.00%（ITM Payer，OTM Receiver）。

1. 凭直觉判断：Payer Swaption 的价格应该比上面的 650,700 高还是低？为什么？
2. 计算精确值。
3. 验证 Put-Call Parity：Payer - Receiver = L × A(0) × [S(0) - K]。
4. ITM Payer 的 Delta (= ∂Price/∂S) 应该接近 1 还是接近 0？实际计算 N(d1) 来验证。

<details>
<summary>查看答案</summary>

d1 = [ln(0.035/0.030) + ½×0.25²×1] / 0.25 = [0.1542 + 0.03125] / 0.25 = 0.7416
d2 = 0.7416 - 0.25 = 0.4916
N(d1) = 0.7709, N(d2) = 0.6885

Payer = 1亿 × 1.8697 × [0.035 × 0.7709 - 0.030 × 0.6885]
      = 1亿 × 1.8697 × [0.02698 - 0.02066]
      = 1亿 × 1.8697 × 0.00633
      = 1,183,000 元（比 ATM 高了约 82%——ITM 期权的内在价值显著）

Delta = ∂Payer/∂S = A(0) × N(d1) = 1.8697 × 0.7709 ≈ 1.44（单位名义本金下）。也就是说，S(0) 每涨 1bp，Payer 涨约 1.44bp——比 ATM（Delta ≈ 0.55）方向性暴露大得多。

Put-Call Parity: Payer - Receiver = L × A(0) × (0.035 - 0.030) = 1亿 × 1.8697 × 0.005 = 934,850

Receiver（OTM with K=3.0%, S=3.5%） = Payer - 934,850 = 1,183,000 - 934,850 = 248,150

ATM Receiver（K=3.5%） ≈ 650,700；OTM Receiver（K=3.0%） ≈ 248,150——行权价更低，Receiver 更 OTM，价格确实更低。
</details>

---

## 4. 常见误区

**误区一："Swaption 就是股票 Call Option 换了个标的——改改输入参数就能定价。"**

**错误来源：** 你把 Black's formula 的形式相似性当成了本质相同性。Payer = L·A·[S·N(d1)-K·N(d2)] 在结构上和 C = S·N(d1)-K·e^{-rT}·N(d2) 很像——你看到了形式上的对应关系（S ↔ 股票价、K ↔ strike、A ↔ 折现因子），然后你假设"照搬股票期权的直觉就行"。

**实际情况：** 有三个关键差异让这个照搬失效。第一，股票的标的是可交易的（你可以在市场上买卖股票），forward swap rate S 不是可交易的——你无法"买入 S"来对冲 Swaption 的 Delta（你需要用利率期货、国债期货或 FRA 来对冲，这引入了额外的基差风险）。第二，股票的折现因子 e^{-rT} 是单个数值，A(0) 是一组折现因子的加权和——当利率曲线形状变化时，A(0) 的变化路径和 e^{-rT} 完全不同。第三，股票的波动率通常随期限增长（√T 规则），利率的波动率随期限可能先增后减——因为 mean reversion 限制了长期波动率。

---

**误区二："Black's model 假设利率是对数正态的——和 BS 一样。"**

**错误来源：** 你看到了 dS = σS dW 这个 SDE，以及最终公式中的 ln(S/K) 项，自然地推断"和 BS 完全一样的假设"。

**实际情况：** Black's model 假设的是**forward swap rate** S 是对数正态的——不是短期利率 r，不是零息债券价格 P，也不是远期利率 f。这些量在不同的测度下有完全不同的分布。Forward swap rate 是这些利率量的一个复杂的非线性组合——它是对数正态的这个假设，是一个**建模便利的假设**，不是一个有理论或实证基础的结论。

更具体地说：如果短期利率 r 服从某个分布，那么 P(0,t) = E[exp(-∫r ds)] 的分布和 r 完全不同（因为指数和非线性期望的复合）。而 S = [1-P(0,T_n)]/[Σ τ P] 又是 P 的非线性组合——这里面的分布关系非常复杂。Black's model 直接跳过所有这些，在 forward swap rate 的层面上假设对数正态——这在数学上是"方便的"，但在一致性上是"可疑的"。

---

**误区三："Swaption 的 Delta 就是 N(d1)。"**

**错误来源：** 类比 BS 公式 Δ_call = N(d1)，你自然地认为 Swaption 的 Delta = N(d1)。

**实际情况：** 这里你需要精确：**对 S 的偏导**确实是 A(0) × N(d1)（乘以名义本金 L），而不是单纯的 N(d1)。而且更关键的是——你在实际对冲中无法直接交易 S（forward swap rate 不是一个可交易资产）。你需要把对 S 的 Delta **拆解**为对可对冲工具（如 Eurodollar futures、SOFR futures、国债期货、FRA）的 Delta——这需要一个映射。

这个映射就是 **Delta ladder** 或 **bucket Delta**：将 Swaption 对 S 的 Delta = A(0) × N(d1)，按 S 对各个期限利率的偏导数（∂S/∂r_i），分配到各个期限上。每个期限上的 Delta 再映射到该期限最流动的利率期货合约。这整个链条（S Delta → bucket Delta → futures Delta）在 Black's model 中每一步都是基于不完善的假设——因为 Black's model 没有建模利率曲线形状变化的多元结构。

---

## 5. 动手任务

1. **定价器实现**：写一个 Python 函数 `black_swaption(L, S0, K, T, sigma, A0, payer=True)`，返回 Swaption 价格。验证 ATM Payer = ATM Receiver。

2. **波动率敏感度分析**：对于上述 ATM Swaption（参数同 §3），计算 Vega = ∂Price/∂σ。分别用数值微分（σ 加 1%，重算价格）和解析公式（Vega = L × A(0) × S(0) × √T × N'(d1)）验证两者一致。

3. **期限结构效应**：改变利率曲线从 flat 3% 变为 upward sloping（1y=2%, 2y=2.5%, 3y=3%）→ 重新计算 P(0,T) 和 A(0) → 观察 S(0) 和 A(0) 如何同时变化 → Swaption 价格变化的净效应是什么？

4. **推导**：用纸笔从 d1 和 d2 的定义出发验证：∂N(d1)/∂S > 0 和 ∂N(d2)/∂S > 0 是否总是成立？这对 Swaption Delta 的方向意味着什么？

---

## 6. 本节验收

**完成本节前，确认能回答以下问题：**

**概念层：**
1. 能用自己的话向一个做债券交易但不做衍生品的人解释 Payer Swaption 解决什么问题——不许用"期权"或"Black's model"这些词。
2. 为什么 Swaption 定价公式中的 drift 是 0（在 annuity measure 下），而股票期权的 drift 是 r？

**推导层：**
3. 能从 S 的 SDE（dS = σS dW^A）出发，推导出 S(T) 的对数正态分布参数（均值和方差）。
4. 能写出 annuity factor A(0) 的完整定义，并解释为什么它出现在 Swaption 价格公式的外面而不是里面。

**代码层：**
5. 在你的定价器中，分别计算 K = 2.5%, 3.0%, 3.5%, 4.0%, 4.5% 的 Payer Swaption 价格（保持 S(0) = 3.5%）。画价格 vs Strike 曲线——验证其单调性和凸性。
6. 验证 Put-Call Parity：对于所有 strike，Payer(K) - Receiver(K) 应该等于常数（L × A(0) × [S(0) - K]）。

若上述任何一项无法完成，回到对应小节：
- 问题 1-2 → §2.1-2.2（Swaption 定义与 annuity measure）
- 问题 3-4 → §2.2（推导步骤）
- 问题 5-6 → §3（worked example）+ notebook

---

## 7. 自测题

**题 1（概念判断）**：Payer Swaption + Receiver Swaption（相同 strike、相同 expiry、相同标的 swap）的价格之和，是否等于 Forward-starting Swap 的现值？如果是 ATM（K = S(0)），两者各自的价格是多少？

<details>
<summary>查看答案</summary>
不是。Put-Call Parity 是 Payer - Receiver = L × A(0) × [S(0) - K]，而不是 Payer + Receiver = Forward Swap PV。

Payer + Receiver 在 ATM 时 = 2 × Payer（因为 ATM 时 Payer = Receiver）。没有任何简洁的无套利关系使 Payer + Receiver 等于某个简单量。
</details>

---

**题 2（计算）**：一个 6 个月到期的 ATM Payer Swaption，标的 swap 为 5 年期，S(0) = 4.00%，σ = 30%，L = 5000 万。假设 flat curve at r = 4%。
计算：A(0)、d1、d2、Swaption 价格。

<details>
<summary>查看答案</summary>
Swap 付息日：T=0.5 到期，之后 5 年半年付息 → T_1=1.0, T_2=1.5, ..., T_10=5.5

A(0) = 0.5 × Σ_{j=1}^{10} e^{-0.04 × (0.5 + j×0.5)}
用等比数列求和：A(0) ≈ 4.49 年

d1 = [ln(1) + ½×0.30²×0.5] / (0.30 × √0.5) = 0.0225 / 0.2121 = 0.1061
d2 = 0.1061 - 0.2121 = -0.1060

N(d1) ≈ 0.5422, N(d2) ≈ 0.4578

Payer = 5000万 × 4.49 × [0.04 × 0.5422 - 0.04 × 0.4578]
      = 5000万 × 4.49 × 0.04 × 0.0844
      = 5000万 × 4.49 × 0.003376
      = 5000万 × 0.01516
      ≈ 758,000 元
</details>

---

**题 3（推导）**：从 Payer Swaption 的 Black's formula 出发，推导 Vega（= ∂Price/∂σ）的解析表达式。验证 Vega > 0 对所有参数成立。

<details>
<summary>查看答案</summary>
Vega = L × A(0) × S(0) × √T × N'(d1)

推导过程：∂Price/∂σ = L × A(0) × [S(0) × N'(d1) × ∂d1/∂σ - K × N'(d2) × ∂d2/∂σ]

关键：N'(d1) = (1/√2π) × e^{-d1²/2}，且 S(0) × N'(d1) = K × N'(d2)（通过对数正态分布的性质）

∂d1/∂σ = -[ln(S/K) + ½σ²T] / (σ²√T) + √T/2 ≠ √T（注意这不是简单的 √T）

经过代数化简，∂Price/∂σ = L × A(0) × S(0) × √T × N'(d1) > 0（所有因子均为正）
</details>

---

**题 4（应用）**：你持有 1000 万名义的 ATM Receiver Swaption（6m×2y，S=3.5%，σ=25%）。市场 forward swap rate 从 3.5% 下降到 3.3%（降 20bp），波动率从 25% 上升到 28%。你的 PnL 大概是多少？方向对了吗？（不需要精确计算，直觉判断即可）

<details>
<summary>查看答案</summary>
Receiver Swaption = 利率的 Put → S 下降 → 对你有利（+PnL）。
同时 Vega > 0 → σ 上升 → 也对你有利（+PnL）。
两个效应同向，都是正 PnL。

粗略估算：S 下降 20bp → Delta ≈ A(0) × [N(d1)-1] 方向 × 0.002 ≈ 1.87×(-0.45)×0.002 × 1000万 ≈ -16,830（per 1% notional）→ 这个需要仔细算符号。Receiver Delta = A(0) × [N(-d1)-1] < 0，S 降 20bp → +PnL。
Vega ≈ A(0) × S(0) × √T × N'(d1) × 1000万 × 0.03 ≈ 正数。

总体两个效应都是正收益，组合 PnL 显著为正。
</details>

---

## 8. 后续连接

- **DV04-L3（Cap/Floor）**：Cap/Floor 同样用 Black's model，但标的变成 forward rates（而非 forward swap rate）——你会发现相同的公式结构重复出现，但 annuity factor 变成了一组单个期限的 discount factor。
- **DV04-L4（利率模型）**：本节 §2.4 提出的三个 Black's model 的局限——term structure、mean reversion、volatility smile——将在 L4 中用 Hull-White 和 SABR 模型逐一解决。
- **DV04-L5（动手定价组合）**：用 Hull-White 模型重新定价本节中的 Swaption，比较 Black's model 和 Hull-White 给出的价格差异。
- **DV05（信用衍生品）**：CDS 定价中也出现类似的"annuity factor"概念——Risky PV01（RPV01）。
- **DV06（奇异期权）**：Bermudan Swaption（可在多个日期提前行权的 Swaption）是 Swaption 的自然延伸——由于路径依赖性，Black's model 完全无法处理，必须用利率模型（HW 或 LMM）。

---

## 9. 来源 / 核验

| 事实 | 来源 | 核验日期 |
|------|------|---------|
| Black's model for Swaptions 公式 | Hull (2022) Ch.29.3, Brigo & Mercurio (2006) Ch.1.5 | 2026-07 |
| Annuity measure / change of numeraire | Brigo & Mercurio (2006) Ch.1.4, Geman, El Karoui & Rochet (1995) | 2026-07 |
| Mean reversion 对长期波动率的影响 | Hull (2022) Ch.32.2 | 2026-07 |
| Swaption 波动率报价惯例（Normal vs Lognormal） | 市场惯例，参见 ISDA Swaption Standard Terms | 2026-07 |
| Swaption 的 Delta ladder / bucket delta 映射 | Andersen & Piterbarg (2010) Ch.7 | 2026-07 |
| Put-Call Parity for Swaptions | Hull (2022) Ch.29.3 | 2026-07 |
