---
course: CD-衍生品对冲方案
lesson: L3
title: Vega Hedge——波动率曲面上的风险与对冲
status: active
source_validated_at: 2026-07
type: 数学推导
---

# Lesson 3：Vega Hedge——波动率曲面上的风险与对冲

> 所属：[[CD Capstone 衍生品对冲方案]] ｜ 课时：约 3 学时
> 前置：DV03 全部（波动率微笑、曲面、VIX、方差互换）、DV02-L3（Vega）、CD-L1（对冲工具选择）
> 本课工具：Python (NumPy, SciPy, Matplotlib) + 波动率曲面数据

---

## 0. 学完你必须能做到

- 能解释为什么"对 Vega 的对冲"比"对 Delta 的对冲"复杂至少一个数量级——不是因为数学难，是因为你需要管理的是一个**曲面**而不是一个点。
- 能对仓位做 Vega bucketing：把跨不同 strike 和 tenor 的 Vega 暴露分配到各个 bucket，画出 Vega 热力图。
- 能对比 VIX futures、OTM Put、方差互换三种 Vega 对冲工具在具体场景下的利弊——特别是每种工具引入的"附带风险"（collateral risk）。
- 能识别和量化 cross-gamma：标的 and/or 波动率变化时，你的 Vega 对冲仓位自身的 Delta 和 Vega 如何变化。
- 能计算波动率曲面局部扭曲（如 skew steepening、term structure inversion）对你的对冲组合的影响——不只是平行移动。
- 能设计一个 Vega 对冲方案，明确指定每个 bucket 的对冲工具、对冲比例和调仓规则。

---

## 1. 问题引入

DV02-L3 教你算了 Vega：一份 ATM Call 的 Vega 是 +12.5（每 1% vol 变动，期权价格变 12.5 元）。你把这个数字加总，得到你的期权组合的净 Vega = -800（Short Vega）。你用 DV02-L5 的方法，买入了足够的 OTM Call，把组合的净 Vega 从 -800 调到了 0。

**第二天，波动率曲面变了——但 ATM vol 没变。**

VIX 从 18 涨到了 20——但你的组合 PnL 亏得比预期多得多。为什么？因为你 Short 的那个产品的 Vega 大部分在 6 个月期限、OTM strike 上——而 6 个月 OTM 的隐含波动率涨了不止 2 个点，它涨了 5 个点。而你对冲用的 OTM Call 是 1 个月期限的——1 个月 OTM vol 只涨了 1 个点。你的 Vega 在"量级"上匹配了，但在"位置"（strike/tenor）上错配了。

**这就是 Vega hedge 的核心难题：波动率不是一个数字——它是一个曲面。**

- Delta 对冲：你只需要消除对 S 的一阶敏感度（一个数字）
- Vega 对冲：你需要管理对 σ(K, T) 的一阶敏感度——这是一个二维函数（strike × tenor）

而 σ(K, T) 的形状在变动——有时候 skew 变陡、有时候 term structure 倒挂、有时候整个曲面向上平移。**你的 Vega 对不同的曲面变动有不同的敏感度——这就是 Vega bucketing 的起点。**

> **预测纠错循环：** 在往下读之前，写下你对"Vega 对冲"的理解。如果你写下的是"让组合的净 Vega = 0"——那就等于说"Delta 对冲就是让组合的净 Delta = 0"。这个理解在单一到期日、单一 strike 的世界是正确的——但在真实世界中，和"对冲 Delta 还不够（因为有 Gamma）"一样——对冲 Vega 也不够（因为有 Volga/Vanna——即波动率的曲面风险）。往下读，你会发现你需要的不是 Vega=0——你需要的是**在各个 bucket 上的净 Vega 都在容忍范围内**。

---

## 2. 核心概念

### 2.1 波动率不是单一数字：为什么"净 Vega = 0"不够

**问题设定：** 你的期权组合对波动率的敏感度不只依赖"波动率水平"——它依赖在不同的 strike（行权价）和 tenor（期限）上的隐含波动率。

**一个具体例子（敲醒直觉）：**

你的仓位有两个部位：
- 部位 A：Short 100 份 1 个月到期的 ATM Call（Vega = +12.5/份）
- 部位 B：Short 100 份 6 个月到期的 90% OTM Put（Vega = +31.2/份）

每个部位的 Vega（"总量"意义上的）不同：
- A 的总 Vega = -100 × 12.5 = -1,250
- B 的总 Vega = -100 × 31.2 = -3,120
- 净 Vega = -4,370

你决定用"净 Vega = 0"的方法对冲：你需要买 4,370 的 Vega。你可以：
- 买 350 份 1 个月 ATM Call（产生约 +4,370 Vega）
- 或者买 140 份 6 个月 90% OTM Put

"净 Vega = 0"的两种方案——选哪个？

| 情景 | 曲面变动 | 对冲到方案 A（全用 ATM） | 对冲到方案 B（全用 OTM） |
|------|---------|------------------------|------------------------|
| 情景 1 | 所有 vol 平行上移 +2% | Vega=0 → 完美对冲 | Vega=0 → 完美对冲 |
| 情景 2 | ATM vol 不变，OTM vol 上移 +5%（skew steepening） | 对冲工具（ATM）的Vega没变→没赚到对冲P&L | 对冲工具（OTM）的Vega涨了→赚到对冲P&L，但幅度和原始仓位（6M OTM）不完全一致因为期限不同 |
| 情景 3 | 短端 vol 涨 +3%，长端 vol 不变（term structure flattening） | 对冲工具（1M ATM）的 Vega 涨了→你赚到了，但原始仓位 B 的 6M Vega 没动→对冲过度 | 对冲工具（6M OTM）没动→没赚，但原始仓位 A 的 1M Vega 涨了→对冲不足 |

**结论：两种方案在情景 1（平行移动）下等效——但在情景 2 和情景 3（非平行移动 = 曲面的形状变了）下，效果天差地别。**

> **核心结论：** "净 Vega = 0"只在波动率曲面发生**平行移动**时有效。真实世界中的波动率变化几乎从来不是平行的——skew 在变、term structure 在变、wing 在变。要对冲这些非平行移动，你需要**Vega bucketing**——把 Vega 暴露分解到不同的 strike/tenor 桶上，逐桶管理。

---

### 2.2 Vega Bucketing：分解仓位在波动率曲面上的暴露

**概念定义：** Vega bucketing = 把仓位的 Vega 暴露分配到波动率曲面的不同区域（buckets），使得你可以独立管理每个区域的风险。

**为什么需要 bucketing？** 因为市场对不同区域的波动率定价是独立变动的。期权做市商不会说"I think vol is going up"——他们会说"I think the 3-month 25-delta risk reversal is going to widen"（= 短端 skew 变陡的精确表述）。

**Bucket 的划分方案（行业实践）：**

```
Tenor 轴（期限）：
  ┌──────┬──────┬──────┬──────┬──────┐
  │ 1W   │ 1M   │ 3M   │ 6M   │ 1Y   │ 2Y+
  └──────┴──────┴──────┴──────┴──────┘

Strike 轴（行权价，以 delta 表示——更标准）：
  ┌──────┬──────┬──────┬──────┬──────┐
  │ 10Δ  │ 25Δ  │ 50Δ  │ 25Δ  │ 10Δ  │
  │ Put  │ Put  │(ATM) │ Call │ Call │
  └──────┴──────┴──────┴──────┴──────┘
```

总共 = 6（tenor buckets）× 5（strike buckets）= 30 个 Vega buckets。实践中通常不会全部独立管理——会根据仓位的集中度重点关注部分 buckets。

**计算仓位在每个 bucket 上的 Vega 暴露：**

设仓位有 n 个期权部位。每个部位 i 有 BS Vega = ν_i（对**其自身**的隐含波动率 σ_i 的敏感度）。

部位 i 自己的隐含波动率 σ_i = σ(K_i, T_i)（从曲面上提取）。

当曲面上某个 bucket (k, t) 的波动率 σ_{k,t} 发生微小变动 dσ_{k,t} 时，它如何影响部位 i 的隐含波动率 σ_i？

这取决于**插值假设**。在标准的 vol surface 构造中，σ_i 是通过对 bucket points 的插值（如线性插值、样条插值或 SABR 插值）得到的。因此：

```
∂σ_i / ∂σ_{k,t} = 插值权重 w_{i,(k,t)}
```

这一权重取决于部位 i 的 (K_i, T_i) 与 bucket 中心 (K_k, T_t) 的"距离"。

**部位 i 对 bucket (k, t) 的 Vega 暴露：**

```
Vega_bucket(i, k, t) = ν_i × w_{i,(k,t)}
```

**组合对 bucket (k, t) 的 Vega 暴露：**

```
Vega_bucket(port, k, t) = Σ_i qty_i × ν_i × w_{i,(k,t)}
```

其中 qty_i 是部位 i 的份数（正 = long，负 = short）。

**"净 Vega = 0"vs"bucket Vega = 0"的对比：**

```
净 Vega = Σ_{k,t} Vega_bucket(port, k, t)
        （所有 bucket 的总和）

如果能做到所有 (k, t) 的 Vega_bucket = 0 → 完美 Vega hedge（任何曲面变动都不影响 PnL）
如果只是 net Vega = 0 → 只在平行移动时工作
```

> **核心结论：** Vega bucketing 是对冲方案从"学生作业"到"职业级"的分水岭。它把一个模糊的"我对波动率敏感"转化为精确的"我在 3M ATM vol 上有 -1500 的 Vega 暴露，在 6M 25Δ Put vol 上有 -800 的 Vega 暴露"——有了这个分解，你才能精确地选择和配置对冲工具。

---

### 2.3 三种 Vega 对冲工具的深入对比

#### A. VIX 期货（或波动率指数期货）

VIX 是 S&P 500 的 30 天隐含波动率指数——它代表了 1 个月 ATM vol 的"市场共识"。在中国市场，类似功能的产品（如中金所波动率指数相关产品）也在发展。

**Vega 对冲机制：** 买 VIX 期货 = Long 前端波动率。做多 VIX 期货 → 如果市场 vol 上移，VIX 涨 → 期货盈利 → 抵消你 Short Vega 的亏损。

| 维度 | 分析 |
|------|------|
| **覆盖的 bucket** | 主要为 1 个月 ATM vol（VIX = 30 天） |
| **不覆盖的** | 长端 vol、OTM vol、skew |
| **附带风险** | **Term structure risk：** VIX futures 的价格 = 预期的未来 VIX 水平。如果 VIX 期货曲线处于 contango（远月高于近月——这是常态），你做多 VIX 期货需要付出"正展期成本"（positive roll yield = negative carry）。| **Spread risk：** VIX 期货 - VIX 现货 = basis。这个基差本身会波动。 |
| **实用建议** | 适合对冲**大规模的前端 vol 风险**（如 big event risk——选举、FOMC）。不适合用于对冲尾部风险或 skew 变化。 |

#### B. OTM 期权（如 OTM Put）

用一个期权的 Vega 来对冲另一个期权的 Vegas——这是最灵活但最"脏"的 Vega 对冲方法。

| 维度 | 分析 |
|------|------|
| **覆盖的 bucket** | 可以选择 strike 和 tenor 来接近地匹配你的暴露 |
| **附带风险** | **Delta 污染：** OTM Put 有负 Delta（Delta 约 -0.1 到 -0.3）→ 你买入 OTM Put 来对冲 Vega 时，同时获得了负 Delta——需要用标的/期货再对冲一次（"二手 Delta"）。**Gamma 污染：** OTM Put 有正的 Gamma → 你同时还引入了正的 Gamma 暴露——这可能是你想要的（同时对冲 Gamma 和 Vega），也可能是不想要的。**新的 Vega 曲面暴露：** OTM Put 本身的 Vega 也分布在它的 strike 和 tenor 附近——你虽然在对冲原始仓位的 Vega，但同时引入了对冲工具自身在曲面其他位置的 Vega 暴露。 |
| **实用建议** | 适合灵活地对冲特定 bucket 的 Vega——特别是 skew/wing 风险（因为 OTM 期权的 Vega 集中在 OTM 区域）。代价是附带风险——需要额外管理。 |

#### C. 方差互换（Variance Swap）

方差互换是你和对手方约定：在未来一段时间内，你支付一个固定的"执行方差"（strike variance），同时收取这段时间内的"已实现方差"。

如果你买入方差互换：已实现方差 > 执行方差 → 你赚钱；反之亦然。

**为什么方差互换是"纯净"的 Vega 对冲？** 一个已经被 delta-hedged 的方差互换（动态对冲了 delta）——在理想情况下——没有 Delta 或 Gamma 暴露（近似），但保留了纯粹的"已实现波动率 vs 隐含波动率"的暴露。它的 PnL = Vega Notional × (已实现方差 - 执行方差)。

| 维度 | 分析 |
|------|------|
| **覆盖的 bucket** | 覆盖方差互换期限内的"整个波动率曲面"——如果你买入 6 个月方差互换，你获得了 6 个月内所有 strike 的加权 Vega 暴露（权重偏向 OTM——因为方差对 OTM 更敏感）。 |
| **附带风险** | **曲面形状风险：** 方差互换的"公平价格"不只取决于 ATM vol——它取决于波动率曲面的整个形状（特别是 OTM wing 的厚度）。如果你买方差互换来对冲前端 ATM vol 的风险——但市场的变动来自 OTM wing 的变厚而 ATM vol 没变——你的方差互换赚得比预期的多（因为方差互换对 wing 更敏感），而你的原始仓位 Vega 对冲的需求来自 ATM——你"过度对冲"了。**对手方风险：** 场外交易 → 无中央清算（在中国市场尤其相关——中国目前没有活跃的场内方差互换市场）。**流动性：** 场外 min size 大、bid-ask 宽、不易中途关闭。 |
| **实用建议** | 适合大规模、较长期限的 Vega 对冲——尤其适合需要对冲"整个波动率水平"（而不仅仅是 ATM）的场景。代价是曲面形状风险和对手方风险。 |

**工具选择决策矩阵：**

| 场景 | 推荐工具 | 理由 |
|------|---------|------|
| 前端 ATM vol 风险（如事件驱动）| VIX 期货 | 直接覆盖前端、流动性好 |
| 特定 tenor/strike 的 Vega（如 barrier 附近）| OTM 期权 | 灵活、可精准匹配 bucket |
| 大规模 Vega 风险、希望"干净"对冲 | 方差互换 | 没有 Delta/Gamma 附带风险 |
| 尾部风险对冲（deep OTM puts）| OTM Put | 唯一真正覆盖 deep OTM vol 的工具 |

---

### 2.4 Cross-Gamma：当标的价格和波动率一起变动

**Cross-gamma（交叉 Gamma）= Vanna + Volga 的组合效应。**

**Vanna = ∂Δ/∂σ = ∂Vega/∂S**：标的价格变化时，你的 Vega 暴露如何变化。

当你 Delta hedge 之后（净 Delta = 0），你本以为方向风险消除了。但：

- 标的价格变动 → Vanna 说你所有部位的 Vega 都微调了
- Vega 微调 → 你的 Vega hedge 不再精确
- 更重要的是：在极端行情下，标的跳水和波动率飙升通常**同时发生**

**一个具体例子：**

```
初始状态：
  你 Short 1000 份 ATM Call（Short Vega = -12,500）
  你 Long 800 份 OTM Put 来对冲 Vega（Long Vega = +12,500）
  净 Vega = 0 ✓

标的跳水 -5%（S 从 4000 → 3800）：
  原始 ATM Call 的 Vega：从 12.5 变到约 11.2（因为 Call 变 OTM 了）
  → 你的 Short Vega 暴露减少了：-12,500 → -11,200
  
  对冲用的 OTM Put 的 Vega：从 15.6 变到约 18.9（因为 Put 变 ATM 了）
  → 你的 Long Vega 暴露增加了：+12,500 → +15,120

净 Vega = -11,200 + 15,120 = +3,920
→ 你从"Vega neutral"变成了"Long Vega"——而如果此时波动率也跌了（危机过后 vol 回调），你的 Long Vega 会让你亏损。
```

**这就是 Vanna 的效应：** 标的变动改变了你的 Vega hedge 的有效性——而你如果没有提前管理 Vanna，你会在"已经 Delta 和 Vega 都有变数"的情况下做决策——而那个时刻正是你最忙、流动性最差的时候。

**Volga = ∂Vega/∂σ**：波动率本身变化时，Vega 如何变化。

（Volga 是 Vega 对波动率的二阶敏感度——类似 Gamma 是 Delta 对标的的二阶敏感度。）

**Cross-gamma 的监控：** 在 §3 的代码中，我们将计算仓位在不同 S 和 σ 下的 Vega 和 Delta 暴露，生成一个二维的 sensitivity 矩阵。

> **核心结论：** Cross-gamma 是"对冲方案的暗物质"——它在平时看不见（当 S 和 σ 都在正常范围时），但在极端行情下（S 跳 + σ 飙升同时发生）会成为主要的 PnL 来源。职业级的对冲方案必须把 cross-gamma 纳入监控和压力测试（L4 展开）。

---

### 2.5 波动率曲面的局部变动：Skew、Term Structure 和 Wing

**波动率曲面的变动可以分为以下几类"主成分"（PCA 风格）：**

| 变动模式 | 描述 | 对 Vega 对冲的影响 |
|---------|------|-------------------|
| **平行移动（Parallel shift）** | 所有 vol 同幅度上下移动 | 净 Vega = 0 即完美对冲 |
| **斜率变动（Skew steepening/flattening）** | Put wing vol 相对于 Call wing vol 的变化——通常由 Put skew 变动主导 | 如果你的 Put Vega 和 Call Vega 不平衡 → 暴露 |
| **期限结构变动（Term structure twist）** | 前端 vol 相对于长端 vol 的变化 | 如果你的短端 Vega 和长端 Vega 不平衡 → 暴露 |
| **曲率变动（Curvature / butterfly）** | ATM vol 相对于 OTM vol 的变化 | 如果你的 ATM Vega 和 OTM Vega 不平衡 → 暴露 |
| **Wing 变厚/变薄** | Deep OTM vol 的独立变动（如尾部风险定价的变化） | 如果你有 deep OTM 期权的暴露 → 暴露而在对冲中无法用 ATM 工具覆盖 |

**Vega bucketing 的数学本质：** 就是把你的 Vega 暴露投影到这些主成分上——确保你在每一个主成分方向上的暴露都在可容忍范围内。

---

## 3. 具体例子：Vega Bucketing 和 Vega Hedge 的完整实现

以下代码包含三个模块：
(A) Vega 暴露计算和 bucketing
(B) Vega 对冲工具选择和配置
(C) Cross-gamma 敏感性矩阵

```python
import numpy as np
from scipy.stats import norm
import matplotlib.pyplot as plt
from matplotlib.colors import LinearSegmentedColormap

# ============================================================
# 模块 0：设定和辅助函数
# ============================================================
np.random.seed(42)

S0 = 4000.0
r = 0.02

# 模拟一个简单的波动率曲面（参数化）
# σ(K, T) = σ_ATM(T) + skew(T) × log(K/S) + curvature(T) × (log(K/S))²
def vol_surface(K, T, sigma_atm=0.18, skew=-0.05, curvature=0.03):
    """
    参数化波动率曲面
    K: 行权价
    T: 到期时间
    sigma_atm: ATM 波动率
    skew: 偏度参数（负 = put skew = OTM put vol > ATM vol）
    curvature: 曲率参数（正 = smile）
    """
    moneyness = np.log(K / S0)
    sigma = sigma_atm + skew * moneyness + curvature * moneyness**2
    return np.maximum(sigma, 0.02)  # floor at 2%

def bs_greeks(S, K, T, r, sigma):
    """计算每份期权的价格和 Greeks（乘数 = 1，后面乘上 qty）"""
    if T <= 1e-8:
        iv = max(S - K, 0)
        return {'price': iv, 'delta': 1.0 if S > K else 0.0,
                'gamma': 0.0, 'vega': 0.0, 'theta': 0.0}

    d1 = (np.log(S/K) + (r + sigma**2/2)*T) / (sigma*np.sqrt(T))
    d2 = d1 - sigma*np.sqrt(T)
    Nd1, Nd2 = norm.cdf(d1), norm.cdf(d2)
    phi = norm.pdf(d1)

    price = S*Nd1 - K*np.exp(-r*T)*Nd2
    delta = Nd1
    gamma = phi / (S*sigma*np.sqrt(T))
    vega  = S*np.sqrt(T)*phi / 100.0  # 1% vol change → 价格变动
    theta = (-S*phi*sigma/(2*np.sqrt(T)) - r*K*np.exp(-r*T)*Nd2) / 365.0

    return {'price': price, 'delta': delta, 'gamma': gamma, 'vega': vega, 'theta': theta}

# ============================================================
# 模块 A：仓位定义和 Vega Bucketing
# ============================================================
# Bucket 定义
tenor_buckets = [1/12, 3/12, 6/12, 1.0, 2.0]    # 1M, 3M, 6M, 1Y, 2Y
tenor_labels  = ['1M', '3M', '6M', '1Y', '2Y']
strike_buckets = [0.85, 0.925, 1.0, 1.075, 1.15]  # 85%, 92.5%, 100%, 107.5%, 115%
strike_labels  = ['85%P', '92.5%P', 'ATM', '107.5%C', '115%C']

n_tenor = len(tenor_buckets)
n_strike = len(strike_buckets)

# 仓位（简化版——一个 Short Vega 的组合）
# [数量, 类型, K, T(年)]
positions = [
    (-1000, 'call', 4000, 1/12),      # Short 1M ATM Call
    (-800,  'put',  3400, 3/12),      # Short 3M 85% Put (OTM)
    (-500,  'call', 4200, 6/12),      # Short 6M 105% Call (OTM)
    (+600,  'put',  4000, 1/12),      # Long 1M ATM Put (对冲尝试)
    (+300,  'call', 4000, 6/12),      # Long 6M ATM Call (对冲尝试)
]

print("="*60)
print("模块 A：Vega Bucketing 分析")
print("="*60)

# 计算每个部位的 Greeks 和它落在哪个 bucket
results = []
for qty, opt_type, K, T in positions:
    sigma_i = vol_surface(K, T)
    g = bs_greeks(S0, K, T, r, sigma_i)
    g['qty'] = qty
    g['opt_type'] = opt_type
    g['K'] = K
    g['T'] = T
    g['sigma'] = sigma_i
    results.append(g)

# 计算每个部位在每个 bucket 上的 Vega 暴露（用简单的双线性插值权重）
def bucket_weights(T, K):
    """计算部位 (K,T) 到每个 bucket 的插值权重"""
    weights = np.zeros((n_tenor, n_strike))

    # Tenor 权重（线性插值）
    # 找到 T 落在哪两个 tenor bucket 之间，或外推
    if T <= tenor_buckets[0]:
        t_idx0, t_w0 = 0, 1.0
        t_idx1, t_w1 = 0, 0.0
    elif T >= tenor_buckets[-1]:
        t_idx0, t_w0 = n_tenor-1, 1.0
        t_idx1, t_w1 = n_tenor-1, 0.0
    else:
        for i in range(n_tenor-1):
            if tenor_buckets[i] <= T < tenor_buckets[i+1]:
                frac = (T - tenor_buckets[i]) / (tenor_buckets[i+1] - tenor_buckets[i])
                t_idx0, t_w0 = i, 1 - frac
                t_idx1, t_w1 = i+1, frac
                break

    # Strike 权重（线性插值）
    moneyness = K / S0
    if moneyness <= strike_buckets[0]:
        s_idx0, s_w0 = 0, 1.0
        s_idx1, s_w1 = 0, 0.0
    elif moneyness >= strike_buckets[-1]:
        s_idx0, s_w0 = n_strike-1, 1.0
        s_idx1, s_w1 = n_strike-1, 0.0
    else:
        for i in range(n_strike-1):
            if strike_buckets[i] <= moneyness < strike_buckets[i+1]:
                frac = (moneyness - strike_buckets[i]) / (strike_buckets[i+1] - strike_buckets[i])
                s_idx0, s_w0 = i, 1 - frac
                s_idx1, s_w1 = i+1, frac
                break

    # 组合权重（外积 → 4 个角）
    for ti, tw in [(t_idx0, t_w0), (t_idx1, t_w1)]:
        for si, sw in [(s_idx0, s_w0), (s_idx1, s_w1)]:
            weights[ti, si] += tw * sw

    return weights

# 计算 bucket Vega 矩阵
bucket_vega = np.zeros((n_tenor, n_strike))
for r in results:
    w = bucket_weights(r['T'], r['K'])
    vega_contrib = r['qty'] * r['vega'] * w
    bucket_vega += vega_contrib

# 打印 Vega 热力图数据
print("\nVega Bucket 暴露矩阵（行=Tenor, 列=Strike）：")
print(f"{'':>8}", end='')
for sl in strike_labels:
    print(f"{sl:>12}", end='')
print()
for i, tl in enumerate(tenor_labels):
    print(f"{tl:>8}", end='')
    for j in range(n_strike):
        print(f"{bucket_vega[i,j]:>12.1f}", end='')
    print()

net_vega = bucket_vega.sum()
print(f"\n净 Vega (所有bucket总和): {net_vega:.1f}")
print(f"最大 Vega Bucket 暴露: ({np.unravel_index(np.argmax(np.abs(bucket_vega)), bucket_vega.shape)})")
print(f"  Tenor={tenor_labels[np.unravel_index(np.argmax(np.abs(bucket_vega)), bucket_vega.shape)[0]]}")
print(f"  Strike={strike_labels[np.unravel_index(np.argmax(np.abs(bucket_vega)), bucket_vega.shape)[1]]}")
print(f"  暴露量={bucket_vega[np.unravel_index(np.argmax(np.abs(bucket_vega)), bucket_vega.shape)]:.1f}")

# 可视化 Vega 热力图
fig, ax = plt.subplots(figsize=(10, 6))
im = ax.imshow(bucket_vega, cmap='RdBu_r', aspect='auto',
               vmin=-abs(bucket_vega).max(), vmax=abs(bucket_vega).max())
ax.set_xticks(range(n_strike))
ax.set_xticklabels(strike_labels)
ax.set_yticks(range(n_tenor))
ax.set_yticklabels(tenor_labels)
ax.set_xlabel('Strike Bucket')
ax.set_ylabel('Tenor Bucket')
ax.set_title('Vega Bucket 暴露热力图\n(红色=Short Vega, 蓝色=Long Vega)', fontweight='bold')

# 标注每个 cell 的数值
for i in range(n_tenor):
    for j in range(n_strike):
        val = bucket_vega[i, j]
        color = 'white' if abs(val) > abs(bucket_vega).max()*0.5 else 'black'
        ax.text(j, i, f'{val:.0f}', ha='center', va='center', color=color, fontsize=9)

cbar = plt.colorbar(im, ax=ax)
cbar.set_label('Vega ($ per 1% vol change)')
plt.tight_layout()
plt.savefig('vega_bucket_heatmap.png', dpi=150, bbox_inches='tight')
print("\n[Vega热力图已保存至 vega_bucket_heatmap.png]")

# ============================================================
# 模块 B：Vega 对冲工具选择和配置
# ============================================================
print("\n" + "="*60)
print("模块 B：Vega 对冲工具分析")
print("="*60)

# 候选对冲工具
hedge_instruments = [
    {'name': '1M ATM Call',  'T': 1/12, 'K': S0,     'opt_type': 'call', 'vega_per': 0},
    {'name': '6M ATM Put',   'T': 6/12, 'K': S0,     'opt_type': 'put',  'vega_per': 0},
    {'name': '1M 85% Put',   'T': 1/12, 'K': S0*0.85,'opt_type': 'put',  'vega_per': 0},
    {'name': '3M 85% Put',   'T': 3/12, 'K': S0*0.85,'opt_type': 'put',  'vega_per': 0},
    {'name': '6M 105% Call', 'T': 6/12, 'K': S0*1.05,'opt_type': 'call', 'vega_per': 0},
]

# 计算每个对冲工具的 Greeks
for inst in hedge_instruments:
    s = vol_surface(inst['K'], inst['T'])
    g = bs_greeks(S0, inst['K'], inst['T'], r, s)
    inst['vega_per'] = g['vega']
    inst['delta_per'] = g['delta']
    inst['gamma_per'] = g['gamma']
    inst['sigma'] = s

# 对每个工具的附带风险分析
print("\n对冲工具附带风险分析：")
print(f"{'工具':<18} {'Vega/份':>8} {'Delta/份':>8} {'Gamma/份':>9} {'附带风险':>20}")
print("-"*70)
for inst in hedge_instruments:
    flag = ''
    if abs(inst['delta_per']) > 0.3:
        flag += 'High Delta! '
    if inst['vega_per'] < 5:
        flag += 'Low Vega '
    print(f"{inst['name']:<18} {inst['vega_per']:>8.2f} {inst['delta_per']:>8.3f} {inst['gamma_per']:>9.5f} {flag:>20}")

# ============================================================
# 模块 C：Cross-Gamma 敏感性矩阵
# ============================================================
print("\n" + "="*60)
print("模块 C：Cross-Gamma 敏感性矩阵")
print("="*60)

# 在 S 和 σ（ATM vol）的多组值下重新计算仓位的 Delta 和 Vega
S_grid = np.linspace(S0*0.90, S0*1.10, 11)   # -10% 到 +10%
sigma_atm_grid = np.linspace(0.10, 0.30, 11)  # 10% 到 30%

net_delta_matrix = np.zeros((len(sigma_atm_grid), len(S_grid)))
net_vega_matrix = np.zeros((len(sigma_atm_grid), len(S_grid)))

for i_sig, sig in enumerate(sigma_atm_grid):
    for i_s, S in enumerate(S_grid):
        total_delta = 0
        total_vega = 0
        for qty, opt_type, K, T in positions:
            sigma_i = vol_surface(K, T, sigma_atm=sig)  # 曲面随 ATM vol 平移
            g = bs_greeks(S, K, T, r, sigma_i)
            total_delta += qty * g['delta']
            total_vega  += qty * g['vega']
        net_delta_matrix[i_sig, i_s] = total_delta
        net_vega_matrix[i_sig, i_s] = total_vega

print(f"\n在 (S, σ_ATM) 变化下：")
print(f"  净 Delta 范围: {net_delta_matrix.min():.1f} ~ {net_delta_matrix.max():.1f}")
print(f"  净 Vega 范围:  {net_vega_matrix.min():.1f} ~ {net_vega_matrix.max():.1f}")
print(f"\n  Cross-gamma 洞察：")
print(f"  当 S 变动 (90%→110%) 时, Delta 的变动范围 = {net_delta_matrix[:,-1].mean() - net_delta_matrix[:,0].mean():.1f}")
print(f"  当 σ 变动 (10%→30%) 时, Delta 的变动范围 = {net_delta_matrix[-1,:].mean() - net_delta_matrix[0,:].mean():.1f}")
print(f"  → Vanna 效应: σ 变化改变了你的 Delta 暴露——你需要额外的 Delta 再对冲")

# 可视化 Cross-gamma
fig, axes = plt.subplots(1, 2, figsize=(14, 5))

# Delta 矩阵
im0 = axes[0].contourf(S_grid, sigma_atm_grid*100, net_delta_matrix, levels=15, cmap='RdBu_r')
axes[0].set_xlabel('标的价格 S')
axes[0].set_ylabel('ATM Vol (%)')
axes[0].set_title('净 Delta 暴露\n(S, σ) 敏感性', fontweight='bold')
plt.colorbar(im0, ax=axes[0])

# Vega 矩阵
im1 = axes[1].contourf(S_grid, sigma_atm_grid*100, net_vega_matrix, levels=15, cmap='RdBu_r')
axes[1].set_xlabel('标的价格 S')
axes[1].set_ylabel('ATM Vol (%)')
axes[1].set_title('净 Vega 暴露\n(S, σ) 敏感性', fontweight='bold')
plt.colorbar(im1, ax=axes[1])

plt.suptitle('Cross-Gamma 敏感性矩阵', fontsize=14, fontweight='bold')
plt.tight_layout()
plt.savefig('cross_gamma_sensitivity.png', dpi=150, bbox_inches='tight')
print("\n[Cross-gamma 敏感性图已保存至 cross_gamma_sensitivity.png]")

print("\n" + "="*60)
print("关键结论：")
print("="*60)
print("1. Vega bucketing 揭示了你在波动率曲面上不同位置的暴露——")
print("   净 Vega=0 不意味着每个 bucket 都安全。")
print("2. 每种 Vega 对冲工具都有附带风险（Delta污染、Gamma引入、曲面错配）——")
print("   选择合适的工具 = 匹配bucket + 最小化附带风险。")
print("3. Cross-gamma (Vanna/Volga) 在正常市场下可以忽略，")
print("   但在极端行情下（L4详述）——S和σ同时大幅变动时——")
print("   它们会成为主要的P&L来源，且你的所有对冲都需要重新校正。")
```

**模拟输出的关键解读：**

从 Vega 热力图可以看出："Short Vega"并不是均匀分布在所有 bucket 上——它集中在特定的一两个 bucket（通常是仓位的核心期限和行权价附近）。你的 Vega 对冲应该优先覆盖这些高暴露的 bucket。

Cross-gamma 敏感性矩阵展示了：当标的价格偏离当前水平时（无论涨跌），你的净 Delta 和净 Vega 都会漂移。这意味着在极端行情下（L4）——你同时暴露于"标的跳空 + 波动率飙升 + Greeks 全部失效"的三重打击。

---

## 4. 常见误区

**误区一："Vega 对冲就是让净 Vega = 0——和 Delta 对冲一样。"**

**错误来源：** 把波动率当成一个标量——忽略了波动率曲面是一个二维函数。

**实际情况：** "Vega = 0"只在波动率曲面发生平行移动时有效。现实中的波动率变动几乎从不平行——skew、term structure、wing 各自独立变动。Vega bucketing 是对冲曲面风险的第一步——确保你在每个 bucket 上的暴露都受控。

---

**误区二："我可以用 VIX 期货对冲我所有仓位的 Vega——VIX 代表波动率。"**

**错误来源：** 把 VIX（30 天 ATM vol）当成了"波动率"的同义词。

**实际情况：** VIX 只代表 S&P 500 的 30 天 ATM 隐含波动率。如果你对冲的是一个 6 个月期限、挂钩中证 500 的雪球产品——VIX 期货的对冲有效性可能很低。你需要匹配 vol surface 上的 bucket——而不是用一个"通配"工具。

---

**误区三："方差互换是完美的 Vega 对冲——没有 Delta 和 Gamma 附带风险。"**

**错误来源：** 过度简化的教科书叙事——"delta-hedged variance swap = pure vega exposure"。

**实际情况：** 一个 delta-hedged variance swap 在理想模型中是 pure vega。但在现实中：
- 方差互换的 vega 权重不是均匀的——它偏向 OTM wing（因为方差对 OTM 更敏感）
- 用方差互换对冲 ATM Vega → 曲面形状风险（如果 wing vol 变动而 ATM 不变）
- 场外产品的对手方风险和流动性风险远高于场内
- 在中国市场，场外方差互换的可获得有限——你可能需要通过场内 VIX-like 产品或 options 组合来复制

---

## 5. 动手任务

### 任务 1：Vega Bucketing 实践
用 §3 模块 A 的代码，在以下场景下重做 Vega bucketing：
1. 新增一个部位：Long 2000 份 2Y ATM Call——各 bucket 的 Vega 如何变化？
2. 把所有期限从"统一的 vol surface"改为"各自独立随机变动 1-2 个 vol 点"——哪些 bucket 的 PnL 波动最大？

### 任务 2：对冲工具配置优化
给定 bucket Vega 矩阵，设定一个优化问题：选择对冲工具的数量和类型，使得：
- 所有 bucket 的净 Vega 的绝对值 < 500
- 对冲工具的总成本（用 premium 或 spread 估算）最小
- 附带风险（新引入的 Delta 和 Gamma）可控

### 任务 3：Cross-gamma 压力情景
在 §3 模块 C 的代码基础上，生成以下 3 个情景并分析 PnL：
1. "波动率恐慌"：S 跌 10%，所有 tenors 的 vol 涨 10 个点（平行上移）
2. "Skew 爆炸"：S 跌 10%，ATM vol 不变但 OTM Put vol 涨 15 个点（skew steepening extreme）
3. "期限结构倒挂"：S 跌 3%，前端 vol 涨 15 个点，长端 vol 跌 2 个点

### 任务 4：为 L5 的雪球仓位做 Vega 分析
雪球的 Vega 暴露高度集中在前端 ATM（敲出结构）和长端 OTM（敲入结构）。用本节的方法对雪球的 Vega 做 bucketing——这将是 L5 的基础输入。

---

## 6. 本节验收

完成本节前，确认能回答：

1. 为什么"净 Vega = 0"不够？什么情况下它足够？
2. Vega bucketing 的具体做法是什么？如何把仓位分配到各个 bucket？
3. VIX futures、OTM Put、方差互换各有什么附带风险？选型标准是什么？
4. Vanna 和 Volga 分别是什么？它们如何影响你的对冲在极端行情下的有效性？
5. 波动率曲面的主要变动模式（PCA 成分）是什么？如何用 Vega bucketing 来对冲这些变动？
6. 一段代码：用 Python 实现 Vega bucketing 和跨情景 PnL 分析。

若无法完成：问题 1 → §2.1；问题 2 → §2.2；问题 3 → §2.3；问题 4 → §2.4；问题 5 → §2.5；问题 6 → §3。

---

## 7. 自测题

**题 1（概念）**：你的仓位在 3M ATM bucket 上有 +3000 Vega，在 6M 25Δ Put bucket 上有 -2500 Vega。市场发生了"skew steepening"（ATM vol 不变，OTM Put vol 涨 3 个点）。你的 Vega PnL 大概是多少？

<details>
<summary>查看答案</summary>

3M ATM bucket：ATM vol 不动 → Vega PnL = +3000 × 0 = 0
6M 25Δ Put bucket：OTM Put vol 涨 3 个点 → Vega PnL = -2500 × 3 = -7,500

总 Vega PnL = -7,500（亏损 7,500）

你虽然有正的总 Vega (3000 - 2500 = +500)，但因为 Vega 暴露在错误的 bucket 上，你反而亏了钱。"Long Vega"在这个情景下是错的——因为你的 Vega 不是在动了的那个 vol 上。

**教训：** 总 Vega 的符号不能告诉你你在波动率变动中会赚还是会亏——你需要知道你的 Vega 分布在哪些 bucket 上，以及哪些 bucket 的 vol 在变动。
</details>

**题 2（推导）**：从 BS Call 的 Vega 公式 ν = S φ(d1) √T 出发，推导 Vanna = ∂ν/∂S = ∂Δ/∂σ。证明 Vanna = -φ(d1) d2 / σ。（提示：∂φ(d1)/∂S = -d1 φ(d1) ∂d1/∂S，且 ∂d1/∂S = 1/(S σ √T)）

<details>
<summary>查看答案</summary>

**Step 1：表达 Vega**
ν_call = S φ(d1) √T （再除以 100 转换为百分比形式，这里保留原始形式）

**Step 2：对 S 求偏导**
∂ν/∂S = ∂/∂S [S φ(d1) √T]

用乘积法则：
= φ(d1) √T + S √T × ∂φ(d1)/∂S

∂φ(d1)/∂S = φ'(d1) × ∂d1/∂S = -d1 φ(d1) × ∂d1/∂S
（因为 φ(z) = 1/√(2π) e^{-z²/2}，所以 φ'(z) = -z φ(z)）

∂d1/∂S = 1/(S σ √T)（从 d1 = [ln(S/K) + (r+σ²/2)T] / (σ√T) 对 S 求偏导）

所以：
∂ν/∂S = φ(d1) √T + S √T × (-d1 φ(d1)) × 1/(S σ √T)
       = φ(d1) √T - d1 φ(d1) √T / (σ √T) × ... 等等让我重算。

∂ν/∂S = φ(d1) √T + S √T × [-d1 φ(d1) × 1/(S σ √T)]
       = φ(d1) √T - d1 φ(d1) × 1/σ
       = φ(d1) √T - (d1/σ) φ(d1)
       = φ(d1) (√T - d1/σ)

等等，我需要检查这是否等于 -φ(d1) d2 / σ。

已知 d2 = d1 - σ√T。

-φ(d1) d2 / σ = -φ(d1) (d1 - σ√T) / σ = -φ(d1) d1 / σ + φ(d1) √T
= φ(d1) √T - φ(d1) d1 / σ ✓

这正是我们推导的结果！所以 Vanna = ∂ν/∂S = -φ(d1) d2 / σ。

**Step 3：验证 Vanna = ∂Δ/∂σ（对称性）**
Δ_call = N(d1)
∂Δ/∂σ = N'(d1) × ∂d1/∂σ = φ(d1) × (-[ln(S/K) + (r+σ²/2)T]/(σ²√T) + √T)
       = φ(d1) × (-d1/σ + √T)
       = φ(d1) × (σ√T - d1)/σ
       = -φ(d1) × (d1 - σ√T)/σ
       = -φ(d1) × d2 / σ ✓

对称性成立：∂ν/∂S = ∂Δ/∂σ。这是一个交叉偏导的对称性——在 BS 框架下，只要函数二次连续可微（成立），混合偏导相等。

**金融含义：** Vanna 量化了"标的价格变动时，你的 Vega 如何变"（或等价地，"波动率变动时，你的 Delta 如何变"）。在 delta-vega neutral 的仓位中，Vanna 效应意味着标的一动 → Delta 和 Vega 都漂移 → 你的对冲在两个维度上都失效了。
</details>

**题 3（代码）**：在 §3 模块 C 的基础上，计算仓位的 Vanna 暴露（组合级别）。提示：对每个部位，Vanna_i = -qty_i × φ(d1) × d2 / σ / 100（除以 100 因为我们的 Vega 定义是 1% vol change）。然后加总得到组合的 Vanna。

<details>
<summary>查看答案</summary>

```python
def bs_vanna(S, K, T, r, sigma):
    """计算每份期权的 Vanna = ∂Vega/∂S = ∂Delta/∂σ"""
    d1 = (np.log(S/K) + (r + sigma**2/2)*T) / (sigma*np.sqrt(T))
    d2 = d1 - sigma*np.sqrt(T)
    phi = norm.pdf(d1)
    vanna = -phi * d2 / sigma / 100.0  # 除以100使单位与vega定义一致
    return vanna

# 计算组合 Vanna
total_vanna = 0
for qty, opt_type, K, T in positions:
    s = vol_surface(K, T)
    v = bs_vanna(S0, K, T, r, s)
    total_vanna += qty * v

print(f"组合 Vanna: {total_vanna:.2f}")
print(f"含义：标的价格涨 1%，组合的 Vega 暴露改变 {total_vanna:.2f}")
```

**解释：** 如果 Vanna < 0 且你 Short Vega → 标的跌 → Vega 暴露变少了（绝对值变小）→ 你现有的 Vega 对冲"过量"了 → 你变成了 Long Vega。在波动率也下跌的环境下（典型的危机后回调），这个 Long Vega 会让你亏损。
</details>

---

## 8. 后续连接

- **直接后续：L4（压力测试）**——把 Vega bucketing 和 cross-gamma 暴露放到极端行情下检验。当曲面发生剧烈非平行变动时，你的 Vega 对冲是否还站得住？
- **L5（动手完整对冲方案）**——把本节的 Vega bucketing 方法应用到雪球仓位——雪球的 Vega 集中在 barrier 附近的不同期限上，需要仔细的 bucketing 和对冲工具选择。
- **与 DV03 全部（波动率）连接**：DV03-L2（波动率微笑）解释了为什么波动率曲面不是平的——这是 Vega bucketing 必要性的理论基础。DV03-L5（方差互换）是方差互换定价和对冲机制的详细展开。
- **与 DV02-L3（Vega）连接**：本节的 BS Vega 公式来自 DV02-L3。
- **与 FN01 的连接**：波动率曲面的 PCA 分解和 Vega bucketing 的数学框架需要 FN01 的数值线性代数（插值、主成分分析）。

---

## 9. 来源 / 核验

| 事实 | 来源类型 | 核验日期 | 失效条件 |
|------|---------|---------|---------|
| Vega bucketing 方法论 | Taleb (1997) *Dynamic Hedging* §10; 卖方衍生品台实务 | 2026-07 | — |
| Vanna = -φ(d1) d2/σ 推导 | Hull §19 appendix; 教学推导 | 无时效（BS 框架内的数学恒等式） | BS 假设不成立（但 Vanna 的概念可推广） |
| 波动率曲面主成分（PCA） | Cont & da Fonseca (2002); Derman (1999) *Regimes of Volatility* | 2026-07 | — |
| 方差互换与波动率曲面关系 | Demeterfi, Derman, Kamal, Zou (1999); DV03-L5 | 2026-07 | — |
| VIX 期货基差和展期成本 | 行业实务; CBOE VIX futures 结算规则 | 2026-07 | — |
| 波动率曲面参数化（SVI/SABR） | Gatheral (2006) *The Volatility Surface* §2-4 | 2026-07 | — |
