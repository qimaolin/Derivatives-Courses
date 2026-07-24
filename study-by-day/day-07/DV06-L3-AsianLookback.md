---
course: DV06-奇异期权
lesson: L3
title: Asian/Lookback期权：路径依赖的定价技术
status: active
source_validated_at: 2026-07
type: 数学推导
---

# Lesson 3：Asian/Lookback 期权——路径依赖的定价技术

> 所属：[[DV06 奇异期权]] ｜ 课时：约 2.5 学时
> 前置：DV01-L3（BS 公式推导）、DV01-L4（风险中性定价）、DV01-L6（Python 实现BS）
> 本课工具：纸笔推导 + Monte Carlo 模拟 + 控制变量法 + Python

---

## 0. 学完你必须能做到

- 能从 payoff 图出发，分别画出 Asian（算术平均）和 Lookback（固定 strike/浮动 strike）的到期 payoff 形态。
- 能解释为什么 Asian 期权的定价不能直接用 BS 公式——"均值的分布"不再是简单的对数正态分布。
- 能用 Monte Carlo 方法为 Asian 期权定价，并实现控制变量法（用 Geometric Asian 的解析解作为控制变量）来大幅降低方差。
- 能解释控制变量法的数学原理：为什么加入一个均值已知的相关变量可以降低估计方差。
- 能用 Monte Carlo 为 Lookback 期权定价，理解离散观测和连续观测的区别。
- 能比较 Asian、Lookback 与普通 Vanilla 期权的价格差异，并解释差异来源。
- 能解释为什么 Asian 期权的 Delta 比普通期权的 Delta 低——因为平均过程天然降低了方向敏感性。

---

## 1. 问题引入

### 1.1 Asian 期权的场景

你是一家大宗商品贸易公司的风控经理。公司每个季度需要对 100 万桶原油的采购成本做一个保底的期权方案。但你的 CFO 说了一句话："我不信任到期日那天的价格——万一有人操纵结算价怎么办？我们的实际采购价格是这个季度每天价格的加权平均。"

于是你需要的不是普通的 Call，而是一份 **Asian Call（亚式看涨期权）**：

```
到期 payoff = max(A_T - K, 0)
其中 A_T = 存续期内标的每日收盘价的算术平均值
```

这个期权有两个好处：
1. **降低操纵风险：** 要操纵一天的价格容易，要操纵整个季度的平均价格难得多。
2. **更便宜：** 平均过程的波动率比单点价格的波动率低 → Asian 的价格低于同等条件的 Vanilla。

但它有一个数学难题：**对数正态随机变量的算术平均值，不再是对数正态分布。** BS 公式的推导依赖于 S_T 是对数正态这个前提——而 A_T 不是对数正态，所以没有解析解。

### 1.2 Lookback 期权的场景

再看另一个极端。你的交易员说："如果我能完美择时——在最低点买入、在最高点卖出——我能赚多少钱？"

这就是 **Lookback 期权（回望期权）** 的本质：

```
Fixed Strike Lookback Call:  payoff = max(M_T - K, 0)  其中 M_T = max(S_t, t∈[0,T])
Floating Strike Lookback Call: payoff = max(S_T - m_T, 0)  其中 m_T = min(S_t, t∈[0,T])
```

Lookback 是所有期权中最贵的——因为你"已经知道了整条路径的信息"。它的定价相对简单（有解析解），因为它只依赖极值分布——而极值的分布在 BS 框架下是有公式的。

**本章的核心问题：** 对于 Asian 这种没有解析解的路径依赖期权，如何用 Monte Carlo + 控制变量法高效定价？Lookback 的价格为什么比 Vanilla 贵那么多？

---

## 2. 核心概念

### 2.1 从 Payoff 图开始

#### Asian Call（算术平均，固定 strike）

```
到期 payoff   ^
              |                            /
              |                          /
              |                        /
              |                      /
              |                    /
              |                  /
              |                /
              |              /
              |            /
          0.0 +━━━━━━━━━━●──────────────────→ A_T（平均价格）
                         K
```

Asian Call 的 payoff 和普通 Call 形状相同——唯一区别是横轴从 S_T 变成了 A_T。**因为 A_T 的波动率比 S_T 低，Asian 在 K 附近的价格曲线比 Vanilla 更平缓——Delta 更小、Gamma 更小。**

#### Asian 的两种平均方式

| 类型 | 平均公式 | 定价难度 |
|------|---------|---------|
| 算术平均 | A = (1/n) * Σ S(t_i) | **无解析解**（算术平均不是对数正态） |
| 几何平均 | G = (Π S(t_i))^(1/n) | **有解析解**（几何平均仍是对数正态！） |

> **为什么几何平均有解析解？** 因为对数正态的乘积仍然是对数正态：每个 S(t_i) ~ lognormal → G = (Π S(t_i))^(1/n) 的 log 是正态的 sum → G 本身也是对数正态。这就是为什么 Geometric Asian 被用作 Arithmetic Asian 的控制变量。

#### Lookback 期权的两种 payoff 结构

```
Fixed Strike Lookback Call:     Floating Strike Lookback Call:
                                
payoff = max(M_T - K, 0)        payoff = max(S_T - m_T, 0)
                                
到期 payoff ^                   到期 payoff ^
            |       /                      |          /
            |     /                        |        /
            |   /                          |      /
            | /                            |    /
            +-------------→ M_T            +-----------→ S_T - m_T
            K                              0
```

- **Fixed Strike：** 你锁定了执行价 K，到期时不按 S_T 结算，而按存续期内的最高价 M_T 结算。M_T 永远 ≥ S_T → payoff 永远 ≥ vanilla。
- **Floating Strike：** 没有固定 K。把你的建仓价设为最低价 m_T，平仓价设为 S_T——"完美的低买高卖"。

---

### 2.1B 路径依赖期权的真实交易场景

在学定价方法之前，先理解这些期权在市场上**为什么存在**。不是因为有数学家发明了它们——是因为有真实的风险需要对冲。

#### Asian 期权在原油套保中的应用（来源类型：市场公开信息）

航空公司、船运公司每年消耗巨量燃油。如果只用普通期权做套保，到期日当天的油价决定了 payoff——但企业的真实成本取决于**整个期间的均价**（每天加油、每天用油）。

**具体场景：** 一家航空公司预计未来 6 个月消耗 100 万桶航油。CFO 想锁定"6 个月的平均采购成本不超过 $80/桶"。如果买 6 个逐月到期的 vanilla call（每月一份），到期日效应严重——某个月的结算价恰好是当月最低价，套保效果打折。如果买一个 6 个月 arithmetic average Asian call (K=$80)，payoff = max(6个月均价 - 80, 0) × 100万桶。这个 payoff 精确匹配了企业的真实成本结构——**"我不是在赌某一天的油价，我是在管整个期间的采购成本"。**

**为什么不用 vanilla？** Vanilla call 的 payoff 取决于一个观测点（到期日），企业成本取决于多个观测点。两者的 mismatch 就是"basis risk"。Asian 期权通过均价结算消除了这个 basis risk——但代价是定价更复杂（没有解析解）。

> **核心结论：** Asian 期权的存在不是因为数学家觉得"均值的分布"有趣——是因为实体企业的成本是均价、不是时点价。你是在用复杂定价换取更精准的风险对冲。

#### Lookback 在 Cliquet 结构化产品中的嵌入（来源类型：脱敏）

Lookback 的 payoff = max(S_T - m_T, 0) 听起来像是"如果你能完美择时"。散户确实不会单独买 Lookback——太贵。但 Lookback 的**逻辑**（锁定极值）被拆解并嵌入到 Cliquet（棘轮期权）中，成为结构化产品的核心构件。

具体来说：Cliquet 的每一段结束时，当期收益 = max(标的涨幅, floor)。这个"只看期末、锁定收益"的模式本质上是对"这一段的最低点到最高点的涨幅"取一部分——它在数学上和 Lookback 同族（都是路径依赖的极值期权），但通过分段重置把"完美择时"的天价降到了可承受的水平。

> **核心结论：** 你在 DV07 中拆解的雪球、凤凰、Cliquet——它们的定价中大量使用 Asian 和 Lookback 的定价技术。今天学 Asian/Lookback 的 Monte Carlo 方法，不是学术练习——是明天拆解结构化产品的工具。

---

### 2.2 Asian 期权的定价方法

#### 为什么 BS 公式不能用？

BS 公式的关键前提：S_T 服从对数正态分布。对于 Asian：

```
A_T = (1/n) * Σ S(t_i)
```

这是 n 个相关对数正态随机变量的算术平均。**即便每个 S(t_i) 都是对数正态的，它们的算术平均值 A_T 也不是对数正态的。** A_T 的分布偏度更大、尾部更厚。

在 BS 框架下无法得到 Asian 价格的闭式解（除非做近似）。因此需要数值方法。

#### Monte Carlo 直接模拟

最简单的方案：模拟标的的多条路径 → 每条路径计算平均价格 → 每条路径计算 payoff → 折现后取平均。

```python
# 伪代码
payoffs = []
for i in range(N_sims):
    path = simulate_gbm(S0, r, sigma, T, n_steps)
    avg_price = np.mean(path)  # 算术平均
    payoff = max(avg_price - K, 0)
    payoffs.append(payoff)

price = np.exp(-r*T) * np.mean(payoffs)
```

**问题：** 这种方式收敛很慢。Monte Carlo 的误差 ∝ 1/√N，需要大量路径才能精确。对于 Asian，一个关键优化是**控制变量法**。

#### 控制变量法（Control Variate）

**核心思想：** 我们要估计 E[Payoff_Arith]。有一个类似的、我们能精确知道 E 的变量——Payoff_Geo（几何平均 Asian 的 payoff，有解析解）。

定义：

```
X = Payoff_Arith  （要估计的量，只能 Monte Carlo）
Y = Payoff_Geo    （控制变量，有解析解 E[Y]）
```

Monte Carlo 估计量不是直接取 X 的均值，而是：

```
X_cv = X + β × (E[Y] - Ŷ)
```

其中 Ŷ 是 Monte Carlo 算出的 Y 的样本均值，E[Y] 是从解析公式知道的真实均值。

**直觉：** 如果 X 和 Y 高度正相关（Arith 和 Geo 的 payoff 本来就差不多），那么当样本均值 Ŷ 偏离真实均值 E[Y] 时（Monte Carlo 误差），我们可以用这个偏差来"修正" X 的估计。β 的最佳值 = Cov(X,Y) / Var(Y)。

**为什么有效？** Var(X_cv) = Var(X) × (1 - ρ²(X,Y))。如果相关系数 ρ 很接近 1（Arith 和 Geo 的 payoff 本就很相似），方差可以降到几乎为 0。

#### Geometric Asian 的解析解

在 BS 框架下，几何平均 G = (Π S(t_i))^(1/n) 仍然是对数正态：

```
ln G ~ N(ln S0 + (r - σ²/2 - σ_adj²/2)T, σ_adj² × T)
```

其中调整后的波动率：

```
σ_adj = σ / √3   （连续观测极限）
```

离散观测时（n 个等间距观测点）：

```
σ_adj² = σ² × (n+1)(2n+1) / (6n²)
```

当 n → ∞（连续观测），σ_adj → σ/√3。

有了 σ_adj，Geometric Asian Call 的定价公式与 BS 完全相同——只需要把 σ 替换为 σ_adj：

```
C_geo = S0 * N(d1_geo) - K * e^(-rT) * N(d2_geo)

d1_geo = [ln(S0/K) + (r + σ_adj²/2)T] / (σ_adj * √T)
d2_geo = d1_geo - σ_adj * √T
```

---

### 2.3 Lookback 期权的定价

#### Fixed Strike Lookback Call 的解析解

在 BS 框架下，Fixed Strike Lookback Call 在连续观测下的价格可以通过极值分布得到：

```
C_lookback = S0 * N(a1) - S0 * (σ²/(2r)) * N(-a1)
           - K * e^(-rT) * N(a2) + K * e^(-rT) * (σ²/(2r)) * (S0/K)^(2r/σ²) * N(-a3)
```

这是一个"长得很丑"的公式，但在 BS 中是有闭式解的（Goldman, Sosin, Gatto 1979; Conze and Viswanathan 1991）。

其中：
```
a1 = [ln(S0/K) + (r + σ²/2)T] / (σ√T)
a2 = a1 - σ√T
a3 = [ln(S0/K) - (r + σ²/2)T] / (σ√T)
```

**注意：** 这个公式假设**连续观测**。实际交易中的 Lookback 多是离散观测（每周或每月取一次极值），价格会略低于连续观测——因为离散观测可能"错过"某些极值。

#### Floating Strike Lookback 的简单类比

Floating Strike Lookback Put（payoff = M_T - S_T）在 BS 下也有解析解。但更直觉的理解：一份 Floating Strike Lookback Call = 一份普通 Call + 一份"你错过的上行空间"的补贴。而这份补贴的价格取决于波动率和时间——波动率越大、时间越长，你"错过"的极值可能越大，补贴越多。

---

## 3. Python 实现：Monte Carlo + 控制变量法定价 Asian

```python
import numpy as np
from scipy.stats import norm
import matplotlib.pyplot as plt
from matplotlib import rcParams
import time

rcParams['font.size'] = 12
rcParams['figure.dpi'] = 120

# ============================================================
# 第一部分：工具函数
# ============================================================

def simulate_gbm_paths(S0, r, sigma, T, n_steps, n_sims, seed=None):
    """
    生成几何布朗运动的多条路径。

    参数：
        S0: 初始标的价格
        r: 无风险利率
        sigma: 波动率
        T: 到期时间（年）
        n_steps: 每条路径的时间步数
        n_sims: 路径数量
        seed: 随机种子

    返回：
        paths: shape (n_sims, n_steps+1)，paths[:,0] = S0
    """
    if seed is not None:
        np.random.seed(seed)

    dt = T / n_steps
    # 用 antithetic variates 提升效率：一半正、一半负
    n_half = n_sims // 2

    # 对数收益的均值和标准差
    drift = (r - sigma**2/2) * dt
    vol = sigma * np.sqrt(dt)

    log_returns = np.random.normal(drift, vol, size=(n_half, n_steps))
    # Antithetic
    log_returns = np.vstack([log_returns, -log_returns])

    if n_sims % 2 == 1:
        extra = np.random.normal(drift, vol, size=(1, n_steps))
        log_returns = np.vstack([log_returns, extra])

    log_returns = log_returns[:n_sims, :]

    # 累积对数收益
    cum_log_returns = np.hstack([np.zeros((n_sims, 1)), np.cumsum(log_returns, axis=1)])
    paths = S0 * np.exp(cum_log_returns)

    return paths


def geometric_asian_price(S0, K, T, r, sigma, n_obs, option_type='call'):
    """
    几何平均 Asian 期权的解析定价（BS 框架）。

    参数：
        S0, K, T, r, sigma: 标准 BS 参数
        n_obs: 观测点数量（用于离散平均）
        option_type: 'call' 或 'put'

    返回：
        期权价格
    """
    # 几何平均的调整后波动率（离散观测）
    # σ_geo² = σ² * (n+1)(2n+1) / (6n²)
    if n_obs <= 1:
        sigma_adj = sigma
    else:
        sigma_adj = sigma * np.sqrt((n_obs + 1) * (2*n_obs + 1) / (6 * n_obs**2))

    # 几何平均的调整后漂移
    # μ_geo = (r - σ²/2 + σ_adj²/2)
    mu_adj = r - sigma**2/2 + sigma_adj**2/2

    d1 = (np.log(S0/K) + (mu_adj + sigma_adj**2/2)*T) / (sigma_adj * np.sqrt(T))
    d2 = d1 - sigma_adj * np.sqrt(T)

    if option_type == 'call':
        price = S0 * np.exp((mu_adj - r)*T) * norm.cdf(d1) - K * np.exp(-r*T) * norm.cdf(d2)
    else:
        price = K * np.exp(-r*T) * norm.cdf(-d2) - S0 * np.exp((mu_adj - r)*T) * norm.cdf(-d1)

    return max(price, 0.0)


# ============================================================
# 第二部分：Payoff 图
# ============================================================

def plot_asian_lookback_payoffs():
    """画出 Asian 和 Lookback 的 payoff 图"""
    fig, axes = plt.subplots(2, 2, figsize=(14, 10))

    # 参数
    K = 100
    A_range = np.linspace(60, 140, 500)

    # 子图 1：Asian Call payoff
    ax = axes[0, 0]
    asian_payoff = np.maximum(A_range - K, 0)
    vanilla_payoff = np.maximum(A_range - K, 0)  # shape 一样但用不同的参数域
    ax.fill_between(A_range, 0, asian_payoff, alpha=0.3, color='#27AE60')
    ax.plot(A_range, asian_payoff, linewidth=2.5, color='#27AE60',
            label='Asian Call (Arith avg)')
    ax.axvline(x=K, color='gray', linestyle=':', alpha=0.5, label=f'K={K}')
    ax.set_xlabel('平均价格 A_T')
    ax.set_ylabel('Payoff')
    ax.set_title('Asian Call Payoff：max(A_T - K, 0)')
    ax.legend(fontsize=9)
    ax.grid(True, alpha=0.3)
    ax.set_xlim(60, 140)

    # 子图 2：Vanilla vs Asian 的价格曲线对比（到期前）
    ax = axes[0, 1]
    S_range = np.linspace(70, 130, 300)
    T = 0.5
    r, sigma = 0.05, 0.20

    # Vanilla call prices
    vanilla_prices = []
    asian_geo_prices = []
    for S in S_range:
        d1 = (np.log(S/K) + (r + sigma**2/2)*T) / (sigma*np.sqrt(T))
        d2 = d1 - sigma*np.sqrt(T)
        vanilla_prices.append(S * norm.cdf(d1) - K * np.exp(-r*T) * norm.cdf(d2))
        asian_geo_prices.append(geometric_asian_price(S, K, T, r, sigma, n_obs=63))

    ax.plot(S_range, vanilla_prices, linewidth=2, color='#3498DB',
            label='Vanilla Call')
    ax.plot(S_range, asian_geo_prices, linewidth=2, color='#E74C3C',
            label='Geometric Asian Call')
    ax.axvline(x=K, color='gray', linestyle=':', alpha=0.5)
    ax.set_xlabel('标的价格 S')
    ax.set_ylabel('期权价格')
    ax.set_title(f'Asian vs Vanilla 价格曲线对比 (T={T})')
    ax.legend(fontsize=9)
    ax.grid(True, alpha=0.3)

    # 子图 3：Lookback Fixed Strike Call payoff
    ax = axes[1, 0]
    M_range = np.linspace(60, 160, 500)
    K_fixed = 100
    lookback_payoff = np.maximum(M_range - K_fixed, 0)

    # 同时画一个普通 Call 作为对比（注意此时 payoff 关于 S_T 是普通 Call）
    vanilla_ref = np.maximum(M_range - K_fixed, 0)  # 形状相同但 M_T >= S_T

    ax.fill_between(M_range, 0, lookback_payoff, alpha=0.3, color='#8E44AD')
    ax.plot(M_range, lookback_payoff, linewidth=2.5, color='#8E44AD',
            label='Lookback Call (Fixed K)')
    ax.axvline(x=K_fixed, color='gray', linestyle=':', alpha=0.5, label=f'K={K_fixed}')

    # 标注"M_T 永远 >= S_T"的直觉
    ax.annotate('M_T = max_{[0,T]} S_t\n永远 >= S_T',
                xy=(110, 20), fontsize=11,
                bbox=dict(boxstyle='round', facecolor='wheat', alpha=0.8))

    ax.set_xlabel('存续期最高价 M_T')
    ax.set_ylabel('Payoff')
    ax.set_title('Lookback Fixed Strike Call：max(M_T - K, 0)')
    ax.legend(fontsize=9)
    ax.grid(True, alpha=0.3)
    ax.set_xlim(60, 160)

    # 子图 4：Lookback Floating Strike Call payoff
    ax = axes[1, 1]
    diff_range = np.linspace(-30, 60, 500)
    float_payoff = np.maximum(diff_range, 0)  # S_T - m_T

    ax.fill_between(diff_range, 0, float_payoff, alpha=0.3, color='#E67E22')
    ax.plot(diff_range, float_payoff, linewidth=2.5, color='#E67E22',
            label='Lookback Call (Floating K)')

    ax.annotate('"如果我能在最低点\n买入、最高点卖出..."\npayoff = S_T - m_T',
                xy=(20, 15), fontsize=11,
                bbox=dict(boxstyle='round', facecolor='lightyellow', alpha=0.8))

    ax.set_xlabel('S_T - m_T（最高价减最低价）')
    ax.set_ylabel('Payoff')
    ax.set_title('Lookback Floating Strike Call：max(S_T - m_T, 0)')
    ax.legend(fontsize=9)
    ax.grid(True, alpha=0.3)
    ax.set_xlim(-30, 60)

    plt.suptitle('Asian 与 Lookback 期权 Payoff 结构', fontsize=14, fontweight='bold', y=1.01)
    plt.tight_layout()
    plt.savefig('asian_lookback_payoffs.png', dpi=150, bbox_inches='tight')
    plt.show()


# ============================================================
# 第三部分：Asian 期权 Monte Carlo 定价 + 控制变量法
# ============================================================

def price_asian_mc(S0, K, T, r, sigma, n_obs, n_sims,
                   option_type='call', use_cv=True, seed=42):
    """
    Monte Carlo 定价算术平均 Asian 期权。

    参数：
        S0, K, T, r, sigma: 标准参数
        n_obs: 观测点数量
        n_sims: 模拟路径数
        option_type: 'call' 或 'put'
        use_cv: 是否使用控制变量法
        seed: 随机种子

    返回：
        dict: price, std_err, geo_price (控制变量均值)
    """
    # 生成路径（只取 n_obs 个观测点 + 初始点）
    paths = simulate_gbm_paths(S0, r, sigma, T, n_obs, n_sims, seed=seed)

    # 每条路径的算术平均
    arith_avg = np.mean(paths, axis=1)

    # 算术平均的 payoff
    if option_type == 'call':
        payoffs_arith = np.maximum(arith_avg - K, 0)
    else:
        payoffs_arith = np.maximum(K - arith_avg, 0)

    # 几何平均（用于控制变量）
    geo_avg = np.exp(np.mean(np.log(paths), axis=1))
    if option_type == 'call':
        payoffs_geo = np.maximum(geo_avg - K, 0)
    else:
        payoffs_geo = np.maximum(K - geo_avg, 0)

    # 几何平均 Asian 的解析价格
    geo_true_price = geometric_asian_price(S0, K, T, r, sigma, n_obs, option_type)

    df = np.exp(-r * T)

    if not use_cv:
        # 直接 MC
        price = df * np.mean(payoffs_arith)
        std_err = df * np.std(payoffs_arith) / np.sqrt(n_sims)
        return {
            'price': price,
            'std_err': std_err,
            'geo_mc_price': df * np.mean(payoffs_geo),
            'geo_true_price': geo_true_price
        }
    else:
        # 控制变量法
        # X = payoff_Arith, Y = payoff_Geo
        X = payoffs_arith
        Y = payoffs_geo
        mu_Y = geo_true_price / df  # E[Y]（未折现的）

        # 计算最优 β
        cov_XY = np.cov(X, Y)[0, 1]
        var_Y = np.var(Y)
        beta = cov_XY / var_Y if var_Y > 0 else 0

        # 控制变量估计量
        X_cv = X + beta * (mu_Y - Y)
        price = df * np.mean(X_cv)
        std_err = df * np.std(X_cv) / np.sqrt(n_sims)

        # 方差缩减比例
        var_reduction = (1 - np.corrcoef(X, Y)[0, 1]**2) * 100

        return {
            'price': price,
            'std_err': std_err,
            'geo_mc_price': df * np.mean(Y),
            'geo_true_price': geo_true_price,
            'beta': beta,
            'var_reduction_pct': var_reduction
        }


def analyze_asian_pricing():
    """
    全面分析 Asian 期权的 Monte Carlo 定价。
    对比：直接 MC vs 控制变量法，不同路径数的收敛效果。
    """
    S0, K, T, r, sigma = 100.0, 100.0, 0.5, 0.05, 0.20
    n_obs = 63  # 约一个季度的交易日

    fig, axes = plt.subplots(2, 2, figsize=(15, 11))

    # ---- 子图 1：控制变量法的效果 ----
    ax = axes[0, 0]
    n_sims_list = [500, 1000, 2000, 5000, 10000, 20000, 50000]

    prices_mc = []
    errors_mc = []
    prices_cv = []
    errors_cv = []

    for n_sims in n_sims_list:
        # 直接 MC
        res_mc = price_asian_mc(S0, K, T, r, sigma, n_obs, n_sims,
                                use_cv=False, seed=42)
        prices_mc.append(res_mc['price'])
        errors_mc.append(res_mc['std_err'])

        # 控制变量法
        res_cv = price_asian_mc(S0, K, T, r, sigma, n_obs, n_sims,
                                use_cv=True, seed=42)
        prices_cv.append(res_cv['price'])
        errors_cv.append(res_cv['std_err'])

    prices_mc = np.array(prices_mc)
    errors_mc = np.array(errors_mc)
    prices_cv = np.array(prices_cv)
    errors_cv = np.array(errors_cv)

    # 用最大模拟数作为"真值"
    true_price = prices_cv[-1]

    ax.errorbar(n_sims_list, prices_mc, yerr=errors_mc * 1.96, fmt='o-',
                markersize=4, capsize=3, color='#E74C3C', linewidth=1.5,
                label='Direct MC (95% CI)')
    ax.errorbar(n_sims_list, prices_cv, yerr=errors_cv * 1.96, fmt='s-',
                markersize=4, capsize=3, color='#27AE60', linewidth=1.5,
                label='MC + Control Variate (95% CI)')
    ax.axhline(y=true_price, color='black', linestyle='--', linewidth=1,
               label=f'估计真值={true_price:.4f}')
    ax.set_xscale('log')
    ax.set_xlabel('模拟路径数')
    ax.set_ylabel('Asian Call 价格')
    ax.set_title('控制变量法显著缩减置信区间')
    ax.legend(fontsize=8)
    ax.grid(True, alpha=0.3)

    # ---- 子图 2：分布对比 (Arith avg vs Geo avg) ----
    ax = axes[0, 1]
    paths_sample = simulate_gbm_paths(S0, K, T, r, sigma, n_obs, 20000, seed=123)
    arith_avg_sample = np.mean(paths_sample, axis=1)
    geo_avg_sample = np.exp(np.mean(np.log(paths_sample), axis=1))

    ax.hist(arith_avg_sample, bins=80, density=True, alpha=0.6,
            color='#E74C3C', label=f'Arith avg (均值={np.mean(arith_avg_sample):.2f})')
    ax.hist(geo_avg_sample, bins=80, density=True, alpha=0.6,
            color='#3498DB', label=f'Geo avg (均值={np.mean(geo_avg_sample):.2f})')
    ax.axvline(x=K, color='black', linestyle='--', linewidth=1.2, label=f'K={K}')
    ax.set_xlabel('平均价格')
    ax.set_ylabel('概率密度')
    ax.set_title('算术平均 vs 几何平均的分布\n（几何均值 < 算术均值，且方差更小）')
    ax.legend(fontsize=8)
    ax.grid(True, alpha=0.3)

    # ---- 子图 3：方差缩减 vs 路径数 ----
    ax = axes[1, 0]
    var_reductions = []
    correlations = []
    for n_sims in n_sims_list:
        res_cv = price_asian_mc(S0, K, T, r, sigma, n_obs, n_sims,
                                use_cv=True, seed=42 + int(n_sims))
        var_reductions.append(res_cv['var_reduction_pct'])

        # 直接从 payoff 序列算相关系数
        paths_tmp = simulate_gbm_paths(S0, K, T, r, sigma, n_obs, n_sims, seed=42)
        arith = np.mean(paths_tmp, axis=1)
        geo = np.exp(np.mean(np.log(paths_tmp), axis=1))
        pay_arith = np.maximum(arith - K, 0)
        pay_geo = np.maximum(geo - K, 0)
        correlations.append(np.corrcoef(pay_arith, pay_geo)[0, 1])

    ax.plot(n_sims_list, var_reductions, 'o-', color='#27AE60', linewidth=1.5,
            markersize=5, label='方差缩减 %')
    ax.set_xscale('log')
    ax.set_xlabel('模拟路径数')
    ax.set_ylabel('方差缩减百分比 %')
    ax.set_title('控制变量的方差缩减效果')
    ax.legend(fontsize=8, loc='lower right')
    ax.grid(True, alpha=0.3)

    ax2 = ax.twinx()
    ax2.plot(n_sims_list, correlations, 's--', color='#8E44AD', linewidth=1.5,
             markersize=5, label='ρ(Arith payoff, Geo payoff)')
    ax2.set_ylabel('相关系数 ρ')
    ax2.legend(fontsize=8, loc='upper right')
    ax2.set_ylim(0.9, 1.01)

    # ---- 子图 4：不同参数的 Asian 价格 vs Vanilla ----
    ax = axes[1, 1]
    sigma_range = np.linspace(0.05, 0.50, 20)
    T_range = [0.25, 0.5, 1.0]
    colors_T = ['#3498DB', '#27AE60', '#E74C3C']

    for T_val, color in zip(T_range, colors_T):
        asian_prices = []
        vanilla_prices = []
        for sigma_val in sigma_range:
            # Asian
            res = price_asian_mc(S0, K, T_val, r, sigma_val,
                                n_obs=int(T_val*252), n_sims=20000,
                                use_cv=True, seed=42)
            asian_prices.append(res['price'])
            # Vanilla
            d1 = (np.log(S0/K) + (r + sigma_val**2/2)*T_val) / (sigma_val*np.sqrt(T_val))
            d2 = d1 - sigma_val*np.sqrt(T_val)
            vanilla_prices.append(S0 * norm.cdf(d1) - K * np.exp(-r*T_val) * norm.cdf(d2))

        ax.plot(sigma_range, asian_prices, '-', color=color, linewidth=2,
                label=f'Asian (T={T_val})')
        ax.plot(sigma_range, vanilla_prices, '--', color=color, linewidth=1.5,
                alpha=0.6, label=f'Vanilla (T={T_val})')

    ax.set_xlabel('波动率 σ')
    ax.set_ylabel('期权价格')
    ax.set_title('Asian vs Vanilla：不同 σ 和 T 下的价格差异')
    ax.legend(fontsize=7, ncol=2)
    ax.grid(True, alpha=0.3)

    plt.suptitle('Asian 期权 Monte Carlo 定价分析', fontsize=14, fontweight='bold', y=1.01)
    plt.tight_layout()
    plt.savefig('asian_pricing_analysis.png', dpi=150, bbox_inches='tight')
    plt.show()

    # 打印关键数据
    print(f"\n【Asian 定价结果】")
    print(f"  真值估计 (50K paths + CV): {true_price:.4f}")
    print(f"  直接 MC (10K paths): {prices_mc[4]:.4f} ± {errors_mc[4]*1.96:.4f} (95% CI)")
    print(f"  控制变量 (10K paths): {prices_cv[4]:.4f} ± {errors_cv[4]*1.96:.4f} (95% CI)")
    print(f"  方差缩减: {var_reductions[4]:.1f}%")


# ============================================================
# 第四部分：Lookback 期权 Monte Carlo 定价
# ============================================================

def price_lookback_mc(S0, K, T, r, sigma, n_obs, n_sims,
                      lookback_type='fixed', option_type='call', seed=42):
    """
    Monte Carlo 定价 Lookback 期权。

    参数：
        S0, K, T, r, sigma: 标准参数
        n_obs: 离散观测点数量
        n_sims: 模拟路径数
        lookback_type: 'fixed' 或 'floating'
        option_type: 'call' 或 'put'
        seed: 随机种子

    返回：
        dict: price, std_err
    """
    paths = simulate_gbm_paths(S0, r, sigma, T, n_obs, n_sims, seed=seed)

    # 每条路径的极值
    max_prices = np.max(paths, axis=1)
    min_prices = np.min(paths, axis=1)
    final_prices = paths[:, -1]

    if lookback_type == 'fixed':
        if option_type == 'call':
            payoffs = np.maximum(max_prices - K, 0)
        else:
            payoffs = np.maximum(K - min_prices, 0)
    elif lookback_type == 'floating':
        if option_type == 'call':
            payoffs = np.maximum(final_prices - min_prices, 0)
        else:
            payoffs = np.maximum(max_prices - final_prices, 0)
    else:
        raise ValueError("lookback_type must be 'fixed' or 'floating'")

    df = np.exp(-r * T)
    price = df * np.mean(payoffs)
    std_err = df * np.std(payoffs) / np.sqrt(n_sims)

    return {'price': price, 'std_err': std_err}


def analyze_lookback_pricing():
    """
    分析 Lookback 期权的定价特性。
    对比 Lookback 与 Vanilla，不同观测频率的影响。
    """
    S0, K, T, r, sigma = 100.0, 100.0, 0.5, 0.05, 0.20
    n_sims = 20000

    fig, axes = plt.subplots(2, 2, figsize=(15, 11))

    # ---- 子图 1：离散观测 vs 连续近似 ----
    ax = axes[0, 0]
    n_obs_list = [5, 10, 21, 63, 126, 252, 504]
    prices_fixed = []
    prices_float = []

    for n_obs in n_obs_list:
        res_fixed = price_lookback_mc(S0, K, T, r, sigma, n_obs, n_sims,
                                      lookback_type='fixed', option_type='call', seed=42)
        res_float = price_lookback_mc(S0, K, T, r, sigma, n_obs, n_sims,
                                      lookback_type='floating', option_type='call', seed=42)
        prices_fixed.append(res_fixed['price'])
        prices_float.append(res_float['price'])

    ax.plot(n_obs_list, prices_fixed, 'o-', color='#8E44AD', linewidth=1.8,
            markersize=6, label='Fixed Strike Lookback Call')
    ax.plot(n_obs_list, prices_float, 's-', color='#E67E22', linewidth=1.8,
            markersize=6, label='Floating Strike Lookback Call')

    # 普通 Call 作为基准
    d1 = (np.log(S0/K) + (r + sigma**2/2)*T) / (sigma*np.sqrt(T))
    d2 = d1 - sigma*np.sqrt(T)
    vanilla_price = S0 * norm.cdf(d1) - K * np.exp(-r*T) * norm.cdf(d2)
    ax.axhline(y=vanilla_price, color='#3498DB', linestyle='--', linewidth=1.5,
               label=f'Vanilla Call = {vanilla_price:.2f}')

    ax.set_xlabel('观测点数量 n_obs')
    ax.set_ylabel('期权价格')
    ax.set_title('离散观测频率对 Lookback 价格的影响')
    ax.legend(fontsize=8)
    ax.grid(True, alpha=0.3)

    # ---- 子图 2：Lookback vs Vanilla 价格比（不同 σ 和 T） ----
    ax = axes[0, 1]
    sigma_values = np.linspace(0.10, 0.50, 15)
    T_values = [0.25, 0.5, 1.0]
    colors_T = ['#3498DB', '#27AE60', '#E74C3C']

    for T_val, color in zip(T_values, colors_T):
        premium_ratios = []
        for sigma_val in sigma_values:
            res = price_lookback_mc(S0, K, T_val, r, sigma_val, n_obs=63,
                                    n_sims=10000, lookback_type='fixed',
                                    option_type='call', seed=42)
            d1v = (np.log(S0/K) + (r + sigma_val**2/2)*T_val) / (sigma_val*np.sqrt(T_val))
            d2v = d1v - sigma_val*np.sqrt(T_val)
            vanilla_p = S0 * norm.cdf(d1v) - K * np.exp(-r*T_val) * norm.cdf(d2v)
            premium_ratios.append(res['price'] / vanilla_p if vanilla_p > 0 else 0)

        ax.plot(sigma_values, premium_ratios, '-', color=color, linewidth=2,
                label=f'T={T_val}')

    ax.axhline(y=1.0, color='black', linestyle='--', alpha=0.5)
    ax.set_xlabel('波动率 σ')
    ax.set_ylabel('Lookback / Vanilla 价格比')
    ax.set_title('Lookback 相对于 Vanilla 的溢价倍率')
    ax.legend(fontsize=9)
    ax.grid(True, alpha=0.3)

    # ---- 子图 3：Floating Strike Lookback 的 payoff 分布 ----
    ax = axes[1, 0]
    paths_demo = simulate_gbm_paths(S0, r, sigma, T, n_obs=252, n_sims=5000, seed=123)
    final_prices = paths_demo[:, -1]
    min_prices = np.min(paths_demo, axis=1)
    float_payoffs = np.maximum(final_prices - min_prices, 0)

    ax.hist(float_payoffs, bins=60, density=True, alpha=0.7,
            color='#E67E22', edgecolor='white')
    ax.axvline(x=np.mean(float_payoffs), color='#E74C3C', linestyle='-',
               linewidth=2, label=f'均值={np.mean(float_payoffs):.2f}')
    ax.axvline(x=np.median(float_payoffs), color='#3498DB', linestyle='--',
               linewidth=2, label=f'中位数={np.median(float_payoffs):.2f}')
    ax.set_xlabel('S_T - m_T（路径高低差）')
    ax.set_ylabel('概率密度')
    ax.set_title('Floating Strike Lookback Call Payoff 分布')
    ax.legend(fontsize=9)
    ax.grid(True, alpha=0.3)

    # ---- 子图 4：单条路径的可视化 ----
    ax = axes[1, 1]
    np.random.seed(456)
    n_steps_viz = 252
    dt_viz = T / n_steps_viz
    log_returns_viz = (r - sigma**2/2) * dt_viz + sigma * np.sqrt(dt_viz) * np.random.randn(n_steps_viz)
    path_viz = S0 * np.exp(np.cumsum(np.hstack([[0], log_returns_viz])))

    max_idx = np.argmax(path_viz)
    min_idx = np.argmin(path_viz)
    time_axis = np.linspace(0, T, n_steps_viz + 1)

    ax.plot(time_axis, path_viz, color='#2C3E50', linewidth=1.5, label='标的价格路径')
    ax.scatter(time_axis[max_idx], path_viz[max_idx], color='#E74C3C', s=100,
               zorder=5, label=f'最高价 M={path_viz[max_idx]:.1f}')
    ax.scatter(time_axis[min_idx], path_viz[min_idx], color='#3498DB', s=100,
               zorder=5, label=f'最低价 m={path_viz[min_idx]:.1f}')
    ax.scatter(time_axis[-1], path_viz[-1], color='#27AE60', s=100,
               zorder=5, label=f'终价 S_T={path_viz[-1]:.1f}')
    ax.axhline(y=K, color='gray', linestyle=':', alpha=0.5, label=f'K={K}')

    # 画高低差区间
    ax.fill_between(time_axis, path_viz[min_idx], path_viz[max_idx],
                    alpha=0.1, color='#E67E22')
    ax.annotate(f'Floating Lookback payoff\n= S_T - m = {path_viz[-1] - path_viz[min_idx]:.1f}',
                xy=(0.6*T, (path_viz[min_idx] + path_viz[-1])/2),
                fontsize=10, bbox=dict(boxstyle='round', facecolor='wheat', alpha=0.8))

    ax.set_xlabel('时间 t')
    ax.set_ylabel('标的价格')
    ax.set_title('单条路径：极值与 Floating Lookback Payoff')
    ax.legend(fontsize=7, loc='upper left')
    ax.grid(True, alpha=0.3)

    plt.suptitle('Lookback 期权定价分析', fontsize=14, fontweight='bold', y=1.01)
    plt.tight_layout()
    plt.savefig('lookback_pricing_analysis.png', dpi=150, bbox_inches='tight')
    plt.show()

    print(f"\n【Lookback 定价结果】")
    print(f"  Fixed Strike Lookback Call: {prices_fixed[-3]:.4f} (n_obs=252)")
    print(f"  Floating Strike Lookback Call: {prices_float[-3]:.4f} (n_obs=252)")
    print(f"  Vanilla Call (BS): {vanilla_price:.4f}")
    print(f"  Fixed Lookback / Vanilla: {prices_fixed[-3]/vanilla_price:.2f}x")
    print(f"  Floating Lookback / Vanilla: {prices_float[-3]/vanilla_price:.2f}x")


# ============================================================
# 第五部分：收敛性分析
# ============================================================

def analyze_convergence():
    """
    分析 Monte Carlo 定价的收敛性：
    1. 直接 MC vs CV 的收敛速度对比
    2. 不同波动率下的收敛行为
    """
    S0, K, T, r = 100.0, 100.0, 0.5, 0.05
    sigma = 0.20
    n_obs = 63
    n_sims_list = np.logspace(2, 4.5, 20).astype(int)

    fig, axes = plt.subplots(1, 2, figsize=(14, 5))

    # 子图 1：标准误差 vs 路径数
    ax = axes[0]
    errors_mc = []
    errors_cv = []

    for n_sims in n_sims_list:
        res_mc = price_asian_mc(S0, K, T, r, sigma, n_obs, n_sims,
                                use_cv=False, seed=42)
        res_cv = price_asian_mc(S0, K, T, r, sigma, n_obs, n_sims,
                                use_cv=True, seed=42)
        errors_mc.append(res_mc['std_err'])
        errors_cv.append(res_cv['std_err'])

    errors_mc = np.array(errors_mc)
    errors_cv = np.array(errors_cv)

    ax.loglog(n_sims_list, errors_mc, 'o-', markersize=4, color='#E74C3C',
              linewidth=1.5, label='Direct MC')
    ax.loglog(n_sims_list, errors_cv, 's-', markersize=4, color='#27AE60',
              linewidth=1.5, label='MC + Control Variate')
    # 理论 1/√N 参考线
    ref_line = errors_mc[0] * np.sqrt(n_sims_list[0]) / np.sqrt(n_sims_list)
    ax.loglog(n_sims_list, ref_line, 'k--', linewidth=1, alpha=0.5,
              label='O(1/√N) 参考')
    ax.set_xlabel('模拟路径数 N')
    ax.set_ylabel('标准误差')
    ax.set_title('Monte Carlo 收敛速度：CV 大幅加速')
    ax.legend(fontsize=9)
    ax.grid(True, alpha=0.3, which='both')

    # 子图 2：控制变量 β 的稳定性
    ax = axes[1]
    beta_values = []
    for n_sims in n_sims_list:
        res_cv = price_asian_mc(S0, K, T, r, sigma, n_obs, n_sims,
                                use_cv=True, seed=42)
        beta_values.append(res_cv['beta'])

    ax.plot(n_sims_list, beta_values, 'o-', markersize=4, color='#8E44AD',
            linewidth=1.5)
    ax.axhline(y=np.mean(beta_values[-5:]), color='#E74C3C', linestyle='--',
               linewidth=1, label=f'收敛值={np.mean(beta_values[-5:]):.4f}')
    ax.set_xscale('log')
    ax.set_xlabel('模拟路径数 N')
    ax.set_ylabel('最优 β')
    ax.set_title('控制变量系数 β 随 N 的稳定性')
    ax.legend(fontsize=9)
    ax.grid(True, alpha=0.3)

    plt.suptitle('MC 收敛性分析', fontsize=14, fontweight='bold', y=1.02)
    plt.tight_layout()
    plt.savefig('asian_convergence.png', dpi=150, bbox_inches='tight')
    plt.show()

    print(f"\n【收敛性对比】")
    print(f"  直接 MC (N=10000) 标准误差: {errors_mc[np.where(n_sims_list==10000)[0][0]]:.6f}")
    print(f"  CV (N=10000) 标准误差:     {errors_cv[np.where(n_sims_list==10000)[0][0]]:.6f}")
    print(f"  效率提升倍数: {errors_mc[np.where(n_sims_list==10000)[0][0]] / errors_cv[np.where(n_sims_list==10000)[0][0]]:.1f}x")


# ============================================================
# 第六部分：Asian 期权的 Greeks 分析
# ============================================================

def analyze_asian_greeks():
    """
    用数值差分计算 Asian 期权的 Greeks，与 Vanilla 对比。
    """
    S0, K, T, r, sigma = 100.0, 100.0, 0.5, 0.05, 0.20
    n_obs = 63
    n_sims = 20000
    h = 0.01  # 差分步长

    fig, axes = plt.subplots(2, 2, figsize=(14, 10))

    # ---- Delta 对比 ----
    S_range = np.linspace(80, 120, 30)
    asian_deltas = []
    vanilla_deltas = []

    for S_val in S_range:
        # Asian Delta（中心差分）
        res_up = price_asian_mc(S_val + h, K, T, r, sigma, n_obs, n_sims,
                                use_cv=True, seed=42)
        res_down = price_asian_mc(S_val - h, K, T, r, sigma, n_obs, n_sims,
                                  use_cv=True, seed=42)
        asian_deltas.append((res_up['price'] - res_down['price']) / (2*h))

        # Vanilla Delta
        d1 = (np.log(S_val/K) + (r + sigma**2/2)*T) / (sigma*np.sqrt(T))
        vanilla_deltas.append(norm.cdf(d1))

    ax = axes[0, 0]
    ax.plot(S_range, asian_deltas, '-', color='#E74C3C', linewidth=2,
            label='Asian Delta')
    ax.plot(S_range, vanilla_deltas, '--', color='#3498DB', linewidth=2,
            label='Vanilla Delta')
    ax.axvline(x=K, color='gray', linestyle=':', alpha=0.5)
    ax.axhline(y=0.5, color='gray', linestyle=':', alpha=0.3)
    ax.set_xlabel('标的价格 S')
    ax.set_ylabel('Delta')
    ax.set_title('Asian Delta < Vanilla Delta（曲线更平缓）')
    ax.legend(fontsize=9)
    ax.grid(True, alpha=0.3)

    # ---- Gamma 对比（二阶中心差分） ----
    asian_gammas = []
    vanilla_gammas = []

    for i, S_val in enumerate(S_range):
        # Asian Gamma
        res_up = price_asian_mc(S_val + h, K, T, r, sigma, n_obs, n_sims,
                                use_cv=True, seed=42)
        res_mid = price_asian_mc(S_val, K, T, r, sigma, n_obs, n_sims,
                                 use_cv=True, seed=42)
        res_down = price_asian_mc(S_val - h, K, T, r, sigma, n_obs, n_sims,
                                  use_cv=True, seed=42)
        asian_gammas.append((res_up['price'] - 2*res_mid['price'] + res_down['price']) / (h**2))

        # Vanilla Gamma
        d1 = (np.log(S_val/K) + (r + sigma**2/2)*T) / (sigma*np.sqrt(T))
        vanilla_gammas.append(norm.pdf(d1) / (S_val * sigma * np.sqrt(T)))

    ax = axes[0, 1]
    ax.plot(S_range, asian_gammas, '-', color='#E74C3C', linewidth=2,
            label='Asian Gamma')
    ax.plot(S_range, vanilla_gammas, '--', color='#3498DB', linewidth=2,
            label='Vanilla Gamma')
    ax.axvline(x=K, color='gray', linestyle=':', alpha=0.5)
    ax.set_xlabel('标的价格 S')
    ax.set_ylabel('Gamma')
    ax.set_title('Asian Gamma < Vanilla Gamma（平均过程降低凸性）')
    ax.legend(fontsize=9)
    ax.grid(True, alpha=0.3)

    # ---- Vega 对比 ----
    sigma_range = np.linspace(0.10, 0.40, 15)
    asian_vegas = []
    vanilla_vegas = []

    for sigma_val in sigma_range:
        # Asian Vega
        res_up = price_asian_mc(S0, K, T, r, sigma_val + 0.005, n_obs, n_sims,
                                use_cv=True, seed=42)
        res_down = price_asian_mc(S0, K, T, r, sigma_val - 0.005, n_obs, n_sims,
                                  use_cv=True, seed=42)
        asian_vegas.append((res_up['price'] - res_down['price']) / 0.01 / 100)

        # Vanilla Vega
        d1 = (np.log(S0/K) + (r + sigma_val**2/2)*T) / (sigma_val*np.sqrt(T))
        vanilla_vegas.append(S0 * np.sqrt(T) * norm.pdf(d1) / 100)

    ax = axes[1, 0]
    ax.plot(sigma_range, asian_vegas, '-', color='#E74C3C', linewidth=2,
            label='Asian Vega')
    ax.plot(sigma_range, vanilla_vegas, '--', color='#3498DB', linewidth=2,
            label='Vanilla Vega')
    ax.set_xlabel('波动率 σ')
    ax.set_ylabel('Vega（σ 变动 1% 的影响）')
    ax.set_title('Asian Vega < Vanilla Vega（平均降低波动率敏感性）')
    ax.legend(fontsize=9)
    ax.grid(True, alpha=0.3)

    # ---- 子图 4：不同观测频率对 Asian 价格的影响 ----
    ax = axes[1, 1]
    n_obs_range = [5, 10, 21, 63, 126, 252, 504, 1000]
    asian_prices_vs_obs = []
    geo_prices_vs_obs = []

    for n_obs in n_obs_range:
        res = price_asian_mc(S0, K, T, r, sigma, n_obs, n_sims, use_cv=True, seed=42)
        asian_prices_vs_obs.append(res['price'])
        geo_prices_vs_obs.append(geometric_asian_price(S0, K, T, r, sigma, n_obs))

    # Vanilla 作为参考
    d1_r = (np.log(S0/K) + (r + sigma**2/2)*T) / (sigma*np.sqrt(T))
    d2_r = d1_r - sigma*np.sqrt(T)
    v_price = S0 * norm.cdf(d1_r) - K * np.exp(-r*T) * norm.cdf(d2_r)

    ax.plot(n_obs_range, asian_prices_vs_obs, 'o-', color='#E74C3C', linewidth=2,
            markersize=6, label='Arith Asian (MC+CV)')
    ax.plot(n_obs_range, geo_prices_vs_obs, 's-', color='#27AE60', linewidth=2,
            markersize=6, label='Geo Asian (解析)')
    ax.axhline(y=v_price, color='#3498DB', linestyle='--', linewidth=1.5,
               label=f'Vanilla = {v_price:.2f}')
    ax.set_xscale('log')
    ax.set_xlabel('观测点数量 n_obs')
    ax.set_ylabel('期权价格')
    ax.set_title('观测频率对 Asian 价格的影响\nArith ≈ Geo，两者均低于 Vanilla')
    ax.legend(fontsize=8)
    ax.grid(True, alpha=0.3)

    plt.suptitle('Asian 期权 Greeks 分析', fontsize=14, fontweight='bold', y=1.01)
    plt.tight_layout()
    plt.savefig('asian_greeks.png', dpi=150, bbox_inches='tight')
    plt.show()

    print(f"\n【Asian Greeks 关键结论】")
    print(f"  价格：Asian < Vanilla（因为平均降低波动率）")
    print(f"  Delta：Asian < Vanilla（曲线更平缓，对方向不敏感）")
    print(f"  Gamma：Asian < Vanilla（凸性更低，对冲更容易）")
    print(f"  Vega：Asian < Vanilla（对波动率不敏感）")
    print(f"  → Asian 的 Greeks 全部'打折'——更便宜但也更'钝'。")


# ============================================================
# 运行所有分析
# ============================================================

if __name__ == '__main__':
    print("=" * 60)
    print("Asian & Lookback 期权分析")
    print("=" * 60)

    # 基准定价
    print("\n【基准定价】")
    geo_price = geometric_asian_price(100, 100, 0.5, 0.05, 0.20, n_obs=63)
    print(f"Geometric Asian Call (解析): {geo_price:.4f}")

    res_arith = price_asian_mc(100, 100, 0.5, 0.05, 0.20, 63, 50000,
                               use_cv=True, seed=42)
    print(f"Arithmetic Asian Call (MC+CV): {res_arith['price']:.4f} ± {res_arith['std_err']*1.96:.4f}")
    print(f"方差缩减: {res_arith['var_reduction_pct']:.1f}%")

    res_lookback = price_lookback_mc(100, 100, 0.5, 0.05, 0.20, 63, 20000,
                                     lookback_type='fixed', option_type='call', seed=42)
    print(f"Fixed Strike Lookback Call (MC): {res_lookback['price']:.4f} ± {res_lookback['std_err']*1.96:.4f}")

    # 对比
    d1_v = (np.log(100/100) + (0.05 + 0.20**2/2)*0.5) / (0.20*np.sqrt(0.5))
    d2_v = d1_v - 0.20*np.sqrt(0.5)
    vanilla_price = 100 * norm.cdf(d1_v) - 100 * np.exp(-0.05*0.5) * norm.cdf(d2_v)
    print(f"Vanilla Call (BS): {vanilla_price:.4f}")
    print(f"价格排名：Vanilla ({vanilla_price:.2f}) > Asian ({res_arith['price']:.2f})")
    print(f"        Lookback ({res_lookback['price']:.2f}) > Vanilla ({vanilla_price:.2f})")

    # 运行画图
    print("\n>> 生成 Payoff 图...")
    plot_asian_lookback_payoffs()

    print("\n>> 分析 Asian 定价...")
    analyze_asian_pricing()

    print("\n>> 分析 Lookback 定价...")
    analyze_lookback_pricing()

    print("\n>> 分析收敛性...")
    analyze_convergence()

    print("\n>> 分析 Asian Greeks...")
    analyze_asian_greeks()

    print("\n" + "=" * 60)
    print("分析完成。")
    print("=" * 60)
```

---

## 4. 直觉检验与总结

### 4.1 Asian 期权——三层次理解

**层次 1（payoff）：** Asian 的 payoff 形状和 Vanilla 一样——但它依赖的是平均价格 A_T 而非 S_T。A_T 的波动率天然低于 S_T → Asian 更便宜。

**层次 2（定价）：** 算术平均值不是对数正态，没有解析解。但几何平均仍然是对数正态——所以我们用**几何平均 Asian 的解析解作为控制变量**，大幅提升 MC 效率。

**层次 3（Greeks）：** Asian 的 Delta、Gamma、Vega 全部低于 Vanilla——因为平均过程像是一个"平滑滤波器"，降低了每个时点价格对最终 payoff 的影响。

### 4.2 Lookback 期权——为什么这么贵？

Lookback 的本质是"你拥有了路径上最好的价格"。对于 Fixed Strike Call：payoff = M_T - K，而 M_T 永远 >= S_T → payoff 永远 >= Vanilla Call。

极端案例：如果某条路径中标的先跌到 80 再涨回 105：
- Vanilla Call payoff = max(105-100, 0) = 5
- Floating Lookback Call payoff = 105 - 80 = 25
- 差距来自"你抓到了最低点"

波动率越大、时间越长，极值越极端 → Lookback 越贵。当 T 很大时，Lookback 价格可以轻松达到 Vanilla 的 3-5 倍。

### 4.3 控制变量法的数学直觉

我们要估计 E[X]。找到一个相关的 Y，且 E[Y] 已知。

基本思路：`X_cv = X + β(E[Y] - Y)`

- 如果在某条路径上，Y 的样本值低于真实均值（Ŷ < E[Y]），说明这条路径"偏低"。因为 X 和 Y 正相关，X 也大概率偏低。所以我们把 X 往上修正一个量 β(E[Y] - Ŷ)。
- 如果 Y 的样本值高于真实均值，同理 X 可能偏高，我们往下修正。
- β 的最佳值 = Cov(X,Y)/Var(Y)，相当于用 Y 的偏差"回归"X 的偏差。

**为什么 Asian 的 CV 效果这么好？** 因为 Arith avg 和 Geo avg 高度相关（ρ ≈ 0.99）。几乎所有的 MC 波动都来自两者共享的部分，减去之后方差可以缩减 90%+。

### 4.4 与后续课程的联系

- **DV06-L4（Cliquet）：** Cliquet 是多个 forward-start option 的串联——每个 reset 期间的期权有类似 Asian 的"依赖区间路径"特征。控制变量法也是 Cliquet 定价的重要工具。
- **DV07（结构化产品）：** Lookback 常被嵌入结构化产品——比如"到期收益 = 存续期内最高收益率"。Asian 的平均结构常用于大宗商品掉期和外汇奇异期权。

---

## 5. 关键公式速查

| 量 | 公式 |
|---|------|
| Asian MC 估计量 | price = e^(-rT) × (1/N) Σ max(A_i - K, 0) |
| 控制变量估计量 | X_cv = X + β × (E[Y] - Ŷ) |
| 最优 β | β* = Cov(X,Y) / Var(Y) |
| 方差缩减 | Var(X_cv) = Var(X) × (1 - ρ²(X,Y)) |
| Geometric Asian 波动率 | σ_adj = σ × √[(n+1)(2n+1)/(6n²)] |
| Geo Asian 连续极限 | σ_adj → σ/√3 |
| Lookback 价格（连续） | 见 Goldman-Sosin-Gatto 公式（本文 §2.3） |

---

## 6. 课后练习

1. **控制变量效果验证：** 修改 `price_asian_mc` 函数，对比开启/关闭控制变量法时的标准误差。验证方差缩减比例 ≈ (1 - ρ²)。

2. **观测频率效应：** 取 n_obs = 5, 21, 63, 252，分别计算 Asian 价格。解释为什么观测越多 → Asian 价格越接近连续极限（但渐近递减）。

3. **Lookback 溢价因素：** 固定 T=0.5，分别取 σ=0.1, 0.2, 0.4，计算 Lookback/Vanilla 的价格比。解释为什么 σ 越大溢价越高。

4. **对比 Arith 和 Geo Asian：** 用 MC 验证：Arith Asian 价格严格大于 Geo Asian 价格。提示：用 AM-GM 不等式 —— 算术均值 ≥ 几何均值。

5. **Antithetic Variates：** 修改 `simulate_gbm_paths`，对比使用/不使用 antithetic variates 时的方差缩减效果。

---

> **下一课：** [[DV06 L4]] Cliquet 期权。

## 7. 自测答案

<details>
<summary>题1：MC 收敛与标准误差</summary>

SE ∝ 1/√N → 路径数增加100倍 → SE减小10倍。验证：N=10k时SE≈0.15，N=1000k时SE≈0.015。注意1M路径的计算时间约为10k的100倍。
</details>

<details>
<summary>题2：控制变量效果</summary>

CV效果取决于控制变量与目标的相关性ρ。Geo Asian与Arith Asian的ρ通常>0.99 → 方差缩减≈1/(1-ρ²)≈1/(1-0.98)≈50x。实际上ρ并非完美→缩减约20-50x。
</details>

<details>
<summary>题3：Lookback 溢价</summary>

σ↑→极值分布更分散→Lookback的期望payoff更大→价格比增大。σ=0.1→价格比≈1.3，σ=0.4→价格比≈2.5+。直觉："完美择时"在高波动环境中更有价值。
</details>

<details>
<summary>题4：Arith vs Geo</summary>

AM-GM不等式：(∑S_i)/n ≥ (∏S_i)^(1/n)。Arith Asian payoff = max(AM-K,0)，Geo Asian payoff = max(GM-K,0)。AM≥GM → Arith payoff ≥ Geo payoff → Arith价格 ≥ Geo价格。等号只在所有S_i相同时成立（现实中从不发生）。
</details>

<details>
<summary>题5：Antithetic Variates</summary>

对偶变量：对每条路径(ε_i)，同时生成(-ε_i)。理论上如果payoff关于ε是单调的→方差缩减约2x（正负对消部分采样噪声）。实际效果：通常方差缩减1.5-3x，取决于payoff的非对称性。
</details>
