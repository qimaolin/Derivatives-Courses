---
course: DV06-奇异期权
lesson: L2
title: Digital/Binary期权：不连续的payoff
status: active
source_validated_at: 2026-07
type: 数学推导
---

# Lesson 2：Digital/Binary 期权——不连续的 payoff

> 所属：[[DV06 奇异期权]] ｜ 课时：约 2 学时
> 前置：DV01-L1（期权payoff图）、DV01-L3（BS公式推导）、DV02-L1（Delta）、DV02-L2（Gamma）
> 本课工具：纸笔推导 + Python 画图 + 数值极限分析

---

## 0. 学完你必须能做到

- 能从 payoff 图出发，画出 Cash-or-Nothing Digital Call 和 Put 的到期 payoff 形态，并解释"在 K 处跳跃"的含义。
- 能推导 Digital Call 在 BS 框架下的定价公式：C_digital = e^(-rT) * N(d2)，解释为什么它和普通 Call 的 Delta 形式相似但含义完全不同。
- 能推导 Digital Call 的 Delta 公式：Δ_digital = e^(-rT) * N'(d2) / (S * σ * √T)，并与普通 Call 的 Delta 做对比。
- 能用 Python 模拟 Digital 期权的 Delta 随 T→0 的极限行为：在 ATM 附近 Delta 趋近于无穷（Dirac δ 函数的离散近似）。
- 能用 Python 模拟 Gamma 在临近到期时在 strike 附近的剧烈震荡，解释为什么 Digital 是"hedging 的噩梦"。
- 能解释为什么 Digital 期权不能用标的持续 Delta hedge——因为 Delta 从 0 到极大值的变化只在极窄的价格区间内完成。
- 能说明实际交易中如何近似对冲 Digital（用 Call Spread 逼近），并解释 spread 宽度与对冲成本的权衡。

---

## 1. 问题引入

你是一个期权做市商。某天，一个高频交易基金找到你，说："我赌明天的非农数据公布后，SPX 收盘会高于 4500。给我报一个 Digital Call 的价格——如果收盘 > 4500，你付我 100 万美元；如果 ≤ 4500，你一分不付。"

现在是下午 3 点，SPX 在 4498，离收盘还有 1 小时。你心里估算：标的现在离 strike 差 2 个点，还剩 1 小时。你该报什么价？更重要的是——**如果你卖出了这个 Digital，你怎么对冲？**

你打开 Greeks 计算器，输入参数：S=4498, K=4500, T=1/2520（1 小时 ≈ 1/2520 年，假设每年 252 个交易日、每天 10 个交易小时），σ=18%, r=5%。你看到 Delta = **4.7**。

4.7 是什么意思？一个普通的 ATM Call，Delta 大约是 0.5——意思是买 1 份 Call ≈ 持有 0.5 股。但 Digital 的 Delta = 4.7——意味着**为了对冲 1 份面值为 $1M 的 Digital Call（notional $1M），你需要买入 $4.7M 的标的。** 而且这个 Delta 在接下来 1 小时里会因为标的的微小波动而剧烈变化。

你突然意识到：**Digital 期权的 Delta 不是介于 0 和 1 之间的——它可以远远大于 1。** 这彻底颠覆了你对 Delta 的直觉。

本章要回答的核心问题：**为什么 Digital 期权的 payoff 上的一个"跳跃"会导致 Delta 在到期日附近爆炸？为什么 Gamma 在 strike 附近剧烈震荡，使得传统的 Delta hedge 完全失效？**

---

## 2. 核心概念

### 2.1 从 payoff 图开始：Digital 和其他期权的根本不同

#### Cash-or-Nothing Digital Call 的到期 payoff

```
到期 payoff   ^
              |
          1.0 +              ●━━━━━━━━━━━━━━━━━━
              |              |
              |              |
              |              |
              |              |
              |              |
          0.0 +━━━━━━━━━━━━●
              +--------------+-----------------→ S_T
                             K
```

这是所有奇异期权中最简单、也最危险的 payoff 形态。**标的价格超过 K 一步，payoff 从 0 跳到 1——没有任何过渡区域。**

对比普通 Call 的 payoff：max(S_T - K, 0)——它在 K 处以一条 45 度斜线逐渐上升。**普通 Call 的 payoff 是连续的，Digital 的 payoff 是不连续的。**

这个"一跳"就是你所有麻烦的根源。

#### Asset-or-Nothing vs Cash-or-Nothing

Digital（Binary）期权有两种常见形式：

| 类型 | 到期 payoff | 含义 |
|------|------------|------|
| Cash-or-Nothing Call | 1 如果 S_T > K，否则 0 | 支付固定金额（如 $1） |
| Asset-or-Nothing Call | S_T 如果 S_T > K，否则 0 | 支付标的资产本身 |

> **重要关系：** 普通 Call = Asset-or-Nothing Call - K * Cash-or-Nothing Call。因为普通 Call 的 payoff = max(S_T - K, 0) = S_T * 1_{S_T > K} - K * 1_{S_T > K}。

这意味着 **Digital 是更基础的构件**——你可以用 Digital 期权的组合构造任何 payoff。这也是为什么 Digital 被称为"building block"。

#### 为什么 Digital 的 Delta 可以大于 1？

回到普通期权的直觉：Delta 是 payoff 图的切线斜率。普通 Call 的 payoff 在到期日是一条折线——0 到 1 的斜率变化分散在一个价格区间内。但 Digital 的 payoff 是**一步跳上去的**——在 K 这一点，斜率是"无穷大"。

当 T>0 时，时间把这条"阶梯"平滑成了一条 S 形曲线——类似于 N(d2) 的形状。如果 T 很大，这条 S 形曲线很平缓，Delta 很小（比如 0.2）。但如果 T 很小（比如 1 小时），这条 S 形曲线变得非常陡——在很窄的价格区间内从 0 跳到接近 1，**Delta（切线斜率）可以达到几倍甚至几十倍。**

极限 T→0：价格函数趋近于一个**阶跃函数（Heaviside step function）**——它的导数是一个**Dirac δ 函数**，在 K 处无限大、其他地方为 0。这就是 Digital Delta 的极限形态。

---

### 2.2 BS 框架下 Digital 期权的定价（五步法）

#### Step 1：问题

在 BS 框架下（几何布朗运动、连续对冲、无摩擦），Cash-or-Nothing Digital Call 的价格公式是什么？它和普通 Call 的关系是什么？

#### Step 2：示例（带具体数字，先算再看公式）

参数：S=100, K=100, T=0.5（半年）, r=5%, σ=20%。

```
d2 = [ln(100/100) + (0.05 - 0.20²/2)×0.5] / (0.20×√0.5)
   = [0 + (0.05 - 0.02)×0.5] / (0.20×0.7071)
   = [0.03×0.5] / 0.14142
   = 0.015 / 0.14142
   = 0.1061

C_digital = e^(-0.05×0.5) × N(0.1061)
          = 0.97531 × 0.5423
          = 0.5289
```

**解读：** 半年后到期，ATM Digital Call 的价格约为 0.529——有一半多一点的概率在到期时 S_T > K。为什么是 0.542 而不是 0.5？因为标的在风险中性下有正漂移（r > 0），所以到期时 S_T > K 的概率略高于 50%。

#### Step 3：公式（一般形式）

```
C_digital = e^(-rT) × N(d2)
P_digital = e^(-rT) × N(-d2)
```

其中：
- **d2** = [ln(S/K) + (r - σ²/2)T] / (σ√T) — 来自 BS 公式的标准定义
- **N(·)**：标准正态分布的累积分布函数 CDF
- **e^(-rT)**：将到期时的 1 元折现到现在的折现因子

> **金融直觉：** N(d2) 是风险中性下 S_T > K 的概率。Digital 的价格 = 概率 × 折现。简单得几乎不需要公式——但这就是它危险的地方：你看到的是一个"概率"，实际上你需要对冲的是一个"跳跃"。

#### Step 4：推导步骤

**起点：风险中性定价框架（来自 DV01-L4）**

在风险中性测度 Q 下，任何衍生品的价格 = 折现后的期望 payoff：

```
C_digital = e^(-rT) × E^Q [1_{S_T > K}]
          = e^(-rT) × Q(S_T > K)
```

现在只需要计算风险中性下 S_T > K 的概率。在 BS 框架下：

```
ln(S_T/S) ~ N( (r - σ²/2)T, σ²T )
```

所以：

```
Q(S_T > K) = Q(ln(S_T/S) > ln(K/S))
           = Q( (ln(S_T/S) - (r-σ²/2)T) / (σ√T) > (ln(K/S) - (r-σ²/2)T) / (σ√T) )
```

定义：

```
Z = (ln(S_T/S) - (r-σ²/2)T) / (σ√T) ~ N(0,1)
```

则：

```
Q(S_T > K) = Q( Z > -d2 )
            = 1 - N(-d2)
            = N(d2)      ← 利用对称性 N(-x) = 1 - N(x)
```

其中 d2 = [ln(S/K) + (r - σ²/2)T] / (σ√T)。

因此：

```
C_digital = e^(-rT) × N(d2)
```

**一句话总结推导：** Digital 的价格 = 折现因子 × 行权概率。行权概率来自对数正态分布的尾概率——正是 N(d2)。

#### Step 5：直觉验证

1. **边界检查：** S → ∞ 时，d2 → ∞，N(d2) → 1，C_digital → e^(-rT) ——深度 ITM 的 Digital 价值 = 到期 1 元的现值。S → 0 时，d2 → -∞，N(d2) → 0，C_digital → 0 ——深度 OTM 的 Digital 一文不值。正确。

2. **T → ∞：** d2 ≈ (r - σ²/2)√T / σ → 如果 r > σ²/2，N(d2) → 1，否则 → 0。长期 Digital 的价值取决于漂移率。直觉上：时间越长，标的越可能远离 K。

3. **与普通 Call 的关系检验：** 普通 Call = S*N(d1) - K*e^(-rT)*N(d2)。对 K 求偏导（不是对 S！）：∂C/∂K = -e^(-rT)*N(d2) = -P_digital。所以 **Digital Put 的价格 = -∂C/∂K**——这是用普通 Call 复制 Digital 的基础（后面会详细展开）。

---

### 2.3 Digital 期权的 Delta——为何会爆炸

#### Delta 公式推导

对 Digital Call 价格关于 S 求偏导：

```
C_digital = e^(-rT) × N(d2)

Δ_digital = ∂C_digital/∂S = e^(-rT) × N'(d2) × ∂d2/∂S
```

已知 ∂d2/∂S = 1/(S·σ·√T)，N'(x) = (1/√(2π)) × e^(-x²/2)：

```
Δ_digital = e^(-rT) × N'(d2) / (S·σ·√T)
```

展开 N'(d2)：

```
Δ_digital = e^(-rT) × exp(-d2²/2) / (S·σ·√(2πT))
```

> **对比普通 Call：** Δ_call = N(d1)，取值范围 (0, 1)。Δ_digital 取值范围 (0, ∞)——**它可以远大于 1。**

#### 为什么 Delta 可以大于 1？

**直观理解：** Delta 衡量的不是"你持有多少等效股票"，而是"标的价格涨 1 元，期权价格涨多少"。对于 Digital，如果 T 很小且 S 在 K 附近，标的涨 1 元可能意味着行权概率从 40% 跳到 60%——期权价格涨了 e^(-rT)×20%。所以 Delta = 0.20（很大的比例变化）——但如果面值是 $1M，Delta = $200K 的标的面值，这就是"名义 Delta"。如果面值是 $1，Delta = 0.20 > 1？不对，Digital 的面值不是标的而是固定金额。

更关键的是：**当 T 非常小时，N'(d2)/(S·σ·√T) 中的 1/√T 项会主导一切。** d2 ≈ 0（ATM）时，N'(0) ≈ 0.399，所以：

```
Δ_digital ≈ e^(-rT) × 0.399 / (S·σ·√T)
```

当 T → 0，Δ_digital → ∞。这就是 Delta 爆炸。

#### Delta 作为 Dirac δ 函数的极限行为

当 T → 0 时：

- 如果 S > K：d2 → +∞，N(d2) → 1 — Digital 价格 → e^(-rT) ≈ 1
- 如果 S < K：d2 → -∞，N(d2) → 0 — Digital 价格 → 0
- 如果 S = K：d2 → 0，N(d2) → 0.5 — Digital 价格 → 0.5 × e^(-rT)

**价格函数趋近于阶跃函数。**

阶跃函数的导数是 Dirac δ 函数：在 K 处无限大、其他地方为 0。Delta → ∞ 在 K 处，Delta → 0 在其他地方。

**这意味着：** 在到期日附近，你需要在一个极其狭窄的价格区间内（K 附近几个 bps），完成从 0 到极大值的仓位调整。这在现实中不可能做到——所以 Digital 无法通过连续 Delta hedge 来复制。

---

### 2.4 Gamma——在 strike 附近的噩梦

Digital 的 Gamma = ∂²C/∂S² = ∂Δ/∂S。

对 Δ 再次求导：

```
Γ_digital = ∂/∂S [e^(-rT) × N'(d2) / (S·σ·√T)]
```

用链式法则和乘法律（详细推导见附录）：

```
Γ_digital = -e^(-rT) × N'(d2) × [d2/(σ·√T) + 1] / (S²·σ·√T)
```

当 S 在 K 附近（d2 ≈ 0）、T 很小：

```
Γ_digital ≈ -e^(-rT) × N'(0) / (S²·σ·√T)
         ∝ -1/√T
```

**Gamma 的绝对值也以 1/√T 的速度发散！**

更糟糕的是，Gamma 在 strike 两侧**变号**：
- S 略低于 K：d2 < 0 → Gamma > 0（Delta 随 S 上升）
- S 略高于 K：d2 > 0 → Gamma < 0（Delta 随 S 下降）

当 T → 0 时，正负 Gamma 的区域被压缩在一个极窄的价格区间内——Gamma 在 strike 附近剧烈震荡，无法稳定。**这是 Digital hedging 的噩梦。**

---

## 3. Python 模拟：Delta 和 Gamma 的极限行为

以下是完整的 Python 代码。我们将用数值计算和画图来验证上面的所有理论结论。

```python
import numpy as np
from scipy.stats import norm
import matplotlib.pyplot as plt
from matplotlib import rcParams

# 设置中文字体（如果系统支持）
rcParams['font.size'] = 12
rcParams['figure.dpi'] = 120

# ============================================================
# 第一部分：Digital 期权的定价与 Greeks 计算
# ============================================================

def digital_option(S, K, T, r, sigma, option_type='call', notional=1.0):
    """
    Cash-or-Nothing Digital 期权定价 + 全部 Greeks。

    参数：
        S (float or array): 标的价格
        K (float): 执行价
        T (float): 到期时间（年）
        r (float): 无风险利率
        sigma (float): 波动率
        option_type (str): 'call' 或 'put'
        notional (float): 名义本金（到期支付的金额）

    返回：
        dict: price, delta, gamma, vega, theta, d2
    """
    # 防止 T=0 的除零
    if T <= 1e-10:
        T = 1e-10

    d2 = (np.log(S/K) + (r - sigma**2/2)*T) / (sigma*np.sqrt(T))
    d1 = d2 + sigma*np.sqrt(T)
    Nd2 = norm.cdf(d2)
    Nprimed2 = norm.pdf(d2)  # N'(d2) = 标准正态 PDF

    # 定价
    if option_type == 'call':
        price = notional * np.exp(-r*T) * Nd2
    else:
        price = notional * np.exp(-r*T) * norm.cdf(-d2)

    # Delta: ∂price/∂S
    # 注意：Delta 的量纲是 (notional) / (S 的单位)
    if option_type == 'call':
        delta = notional * np.exp(-r*T) * Nprimed2 / (S * sigma * np.sqrt(T))
    else:
        delta = -notional * np.exp(-r*T) * Nprimed2 / (S * sigma * np.sqrt(T))

    # Gamma: ∂²price/∂S² = ∂delta/∂S
    # 推导：对 delta 表达式求导
    common = notional * np.exp(-r*T) * Nprimed2 / (S**2 * sigma * np.sqrt(T))
    if option_type == 'call':
        gamma = -common * (d2 / (sigma * np.sqrt(T)) + 1)
    else:
        gamma = common * (d2 / (sigma * np.sqrt(T)) + 1)

    # Vega: ∂price/∂σ （除以 100 得到 σ 变动 1% 的影响）
    d1_sym = d2 + sigma*np.sqrt(T)
    vega_common = notional * np.exp(-r*T) * Nprimed2 * np.sqrt(T)
    if option_type == 'call':
        vega = -vega_common * d1_sym / sigma / 100
    else:
        vega = vega_common * d1_sym / sigma / 100

    # Theta: ∂price/∂t （负的 ∂price/∂T），除以 365 得到每天
    sqrt_T = np.sqrt(T)
    theta_common = notional * np.exp(-r*T)
    if option_type == 'call':
        theta = -theta_common * (r * Nd2 + Nprimed2 * d1_sym / (2*T))
    else:
        theta = -theta_common * (r * norm.cdf(-d2) - Nprimed2 * d1_sym / (2*T))
    theta = theta / 365

    return {
        'price': price, 'delta': delta, 'gamma': gamma,
        'vega': vega, 'theta': theta, 'd2': d2
    }


# ============================================================
# 第二部分：Payoff 图 —— 一切从这里开始
# ============================================================

def plot_digital_payoff():
    """画出 Digital Call 和普通 Call 的到期 payoff 对比"""
    fig, axes = plt.subplots(1, 2, figsize=(14, 5))

    S_range = np.linspace(70, 130, 500)
    K = 100

    # 左图：到期 payoff
    digital_payoff = np.where(S_range > K, 1.0, 0.0)
    vanilla_payoff = np.maximum(S_range - K, 0) / (S_range.max() - K) * 0.8  # 缩放以便对比

    ax = axes[0]
    ax.step(S_range, digital_payoff, where='post', linewidth=2.5,
            label='Digital Call (Cash-or-Nothing)', color='#E74C3C')
    ax.plot(S_range, vanilla_payoff, linewidth=2, linestyle='--',
            label='Vanilla Call（缩放后）', color='#3498DB', alpha=0.8)
    ax.axvline(x=K, color='gray', linestyle=':', alpha=0.7, label=f'K={K}')
    ax.set_xlabel('到期标的价格 S_T')
    ax.set_ylabel('Payoff')
    ax.set_title('到期日 Payoff 对比：Digital vs Vanilla')
    ax.legend(fontsize=9)
    ax.grid(True, alpha=0.3)
    ax.set_ylim(-0.05, 1.2)

    # 右图：到期前价格曲线（不同 T）
    T_values = [1.0, 0.25, 0.05, 0.01]  # 年
    colors = ['#2C3E50', '#E74C3C', '#F39C12', '#27AE60']

    ax = axes[1]
    for T, color in zip(T_values, colors):
        prices = []
        for S in S_range:
            res = digital_option(S, K, T, r=0.05, sigma=0.20, option_type='call')
            prices.append(res['price'])
        ax.plot(S_range, prices, linewidth=2, color=color,
                label=f'T={T*252:.0f} 交易日' if T >= 0.04 else f'T={T*252:.1f} 交易日')

    # 叠加到期 payoff（阶跃）
    payoff_T0 = np.where(S_range > K, 1.0, 0.0)
    ax.step(S_range, payoff_T0, where='post', linewidth=2,
            color='black', linestyle='--', alpha=0.5, label='到期 payoff (T=0)')

    ax.set_xlabel('标的价格 S')
    ax.set_ylabel('Digital Call 价格')
    ax.set_title('价格曲线随 T→0 趋近阶跃函数')
    ax.legend(fontsize=9)
    ax.grid(True, alpha=0.3)

    plt.tight_layout()
    plt.savefig('digital_payoff.png', dpi=150, bbox_inches='tight')
    plt.show()
    print("【直觉检查】左图：Digital 的 payoff 在 K 处一步跳到 1——没有过渡。")
    print("右图：T 越大，价格曲线越平滑（S 形）。T→0，趋近到期日的阶跃函数。")


# ============================================================
# 第三部分：Delta 的极限行为 —— 趋近 Dirac δ
# ============================================================

def plot_digital_delta_limit():
    """展示 Digital Delta 随 T→0 趋近 Dirac δ 函数"""
    fig, axes = plt.subplots(2, 2, figsize=(14, 10))

    S_range = np.linspace(85, 115, 1000)
    K = 100
    r, sigma = 0.05, 0.20

    # 子图 1：不同 T 下的 Delta 曲线
    T_values = [1.0, 0.5, 0.25, 0.10, 0.05, 0.02, 0.01]
    colors = plt.cm.Reds(np.linspace(0.3, 0.95, len(T_values)))

    ax = axes[0, 0]
    for i, (T, color) in enumerate(zip(T_values, colors)):
        deltas = []
        for S in S_range:
            res = digital_option(S, K, T, r, sigma, option_type='call')
            deltas.append(res['delta'])
        ax.plot(S_range, deltas, linewidth=1.8, color=color,
                label=f'T={T*252:.1f}天' if T < 0.25 else f'T={T:.2f}年')

    ax.axvline(x=K, color='gray', linestyle=':', alpha=0.5)
    ax.set_xlabel('标的价格 S')
    ax.set_ylabel('Delta (∂V/∂S)')
    ax.set_title('Delta 随 T→0 趋近 Dirac δ 函数')
    ax.legend(fontsize=7, loc='upper right')
    ax.grid(True, alpha=0.3)

    # 子图 2：ATM Delta 随 T 的发散（对数坐标）
    T_fine = np.logspace(-4, 0, 200)  # 从 ~1小时 到 1年（约）
    delta_atm = []

    for T in T_fine:
        res = digital_option(K, K, T, r, sigma, option_type='call')
        delta_atm.append(res['delta'])

    # 理论渐近线：Δ_ATM ≈ N'(0) / (S·σ·√T)
    T_days = T_fine * 252
    delta_theory = norm.pdf(0) / (K * sigma * np.sqrt(T_fine))

    ax = axes[0, 1]
    ax.loglog(T_days, delta_atm, linewidth=2, color='#E74C3C',
              label='数值 Delta (ATM)')
    ax.loglog(T_days, delta_theory, linewidth=1.5, color='black',
              linestyle='--', alpha=0.7,
              label='渐近理论 Δ≈N\'(0)/(Sσ√T)')
    ax.set_xlabel('到期时间 T（交易日）')
    ax.set_ylabel('ATM Delta')
    ax.set_title('ATM 处 Delta 随 T 发散（log-log）')
    ax.legend(fontsize=9)
    ax.grid(True, alpha=0.3, which='both')

    # 子图 3：Delta 的峰值位置随 T 的变化
    ax = axes[1, 0]
    T_vals = np.logspace(-3, 0, 50)
    peak_deltas = []
    peak_positions = []

    for T in T_vals:
        # 查找 Delta 最大值出现的位置（在 K 附近细搜）
        S_around_K = np.linspace(K*0.9, K*1.1, 2000)
        deltas = []
        for S in S_around_K:
            res = digital_option(S, K, T, r, sigma, option_type='call')
            deltas.append(res['delta'])
        max_idx = np.argmax(deltas)
        peak_deltas.append(deltas[max_idx])
        peak_positions.append(S_around_K[max_idx])

    ax.plot(T_vals * 252, peak_deltas, 'o-', markersize=3,
            color='#E74C3C', linewidth=1.5)
    ax.set_xscale('log')
    ax.set_yscale('log')
    ax.set_xlabel('到期时间 T（交易日）')
    ax.set_ylabel('Delta 峰值')
    ax.set_title('Delta 峰值随 T 减小的发散')
    ax.grid(True, alpha=0.3, which='both')

    # 子图 4：Delta 在不同 S 下随 T 的变化（展示收敛到 0 或 ∞）
    ax = axes[1, 1]
    T_grid = np.logspace(-3, 0.5, 200)
    S_values_for_T = [K - 5, K - 1, K, K + 1, K + 5]
    linestyles = ['-', '--', '-', '--', '-']
    colors_S = ['#3498DB', '#2ECC71', '#E74C3C', '#2ECC71', '#3498DB']

    for S_val, ls, color in zip(S_values_for_T, linestyles, colors_S):
        deltas_over_T = []
        for T in T_grid:
            res = digital_option(S_val, K, T, r, sigma, option_type='call')
            deltas_over_T.append(res['delta'])
        label = f'S={S_val}' + (' (ATM)' if S_val == K else
                ' (ITM)' if S_val > K else ' (OTM)')
        ax.plot(T_grid * 252, deltas_over_T, linewidth=1.5,
                linestyle=ls, color=color, label=label, alpha=0.85)

    ax.set_xscale('log')
    ax.set_yscale('log')
    ax.set_xlabel('到期时间 T（交易日）')
    ax.set_ylabel('Delta')
    ax.set_title('不同 S 位置 Delta 随 T 的路径')
    ax.legend(fontsize=8)
    ax.grid(True, alpha=0.3, which='both')

    plt.suptitle('Digital 期权 Delta 的极限行为分析', fontsize=14, fontweight='bold', y=1.01)
    plt.tight_layout()
    plt.savefig('digital_delta_limit.png', dpi=150, bbox_inches='tight')
    plt.show()
    print("【直观结论】")
    print("1. T 越大，Delta 曲线越宽、峰值越低。T→0，Delta 在 K 处趋近 ∞（Dirac δ）。")
    print("2. log-log 图上，ATM Delta 以 1/√T 的速度发散——与理论一致。")
    print("3. 当 S 远离 K 时，Delta 随 T 减小趋近于 0（无论 OTM 还是 ITM！）。")
    print("   这很反直觉：S=105 是 ITM，但 T→0 时 Delta→0。因为 Digital 的 payoff 是 1（固定金额），")
    print("   不是 S_T，所以深度 ITM 时，标的再涨对 payoff 也没增量——Delta 自然趋近 0。")


# ============================================================
# 第四部分：Gamma 在 strike 附近的剧烈震荡
# ============================================================

def plot_digital_gamma_behavior():
    """展示 Digital Gamma 在 strike 附近的震荡行为"""
    fig, axes = plt.subplots(1, 3, figsize=(16, 5))

    S_range = np.linspace(85, 115, 1500)
    K = 100
    r, sigma = 0.05, 0.20

    # 子图 1：不同 T 下的 Gamma 曲线
    T_values = [1.0, 0.25, 0.10, 0.05, 0.02, 0.01]
    colors = plt.cm.coolwarm(np.linspace(0.1, 0.9, len(T_values)))

    ax = axes[0]
    for T, color in zip(T_values, colors):
        gammas = []
        for S in S_range:
            res = digital_option(S, K, T, r, sigma, option_type='call')
            gammas.append(res['gamma'])
        ax.plot(S_range, gammas, linewidth=1.8, color=color,
                label=f'T={T*252:.1f}天' if T < 0.25 else f'T={T:.2f}年')

    ax.axvline(x=K, color='gray', linestyle=':', alpha=0.5)
    ax.axhline(y=0, color='gray', linestyle='-', alpha=0.3)
    ax.set_xlabel('标的价格 S')
    ax.set_ylabel('Gamma (∂²V/∂S²)')
    ax.set_title('Gamma 在 strike 附近变号且随 T→0 剧烈震荡')
    ax.legend(fontsize=7)
    ax.grid(True, alpha=0.3)

    # 子图 2：Gamma 的绝对值峰值随 T 的发散
    T_fine = np.logspace(-3, 0.5, 200)
    gamma_peak_pos = []
    gamma_peak_neg = []

    for T in T_fine:
        # 在 K 附近细搜正负 Gamma 的极值
        S_below = np.linspace(K*0.85, K*0.999, 1000)
        S_above = np.linspace(K*1.001, K*1.15, 1000)

        gammas_below = []
        for S in S_below:
            res = digital_option(S, K, T, r, sigma, option_type='call')
            gammas_below.append(res['gamma'])
        gamma_peak_pos.append(max(gammas_below) if gammas_below else 0)

        gammas_above = []
        for S in S_above:
            res = digital_option(S, K, T, r, sigma, option_type='call')
            gammas_above.append(res['gamma'])
        gamma_peak_neg.append(min(gammas_above) if gammas_above else 0)

    ax = axes[1]
    ax.loglog(T_fine * 252, gamma_peak_pos, linewidth=2, color='#27AE60',
              label='Gamma 正峰值（S<K 区域）')
    ax.loglog(T_fine * 252, [-g for g in gamma_peak_neg], linewidth=2,
              color='#E74C3C', linestyle='--',
              label='|Gamma 负峰值|（S>K 区域）')
    # 理论渐近线：|Γ| ∝ 1/√T
    theory_slope = norm.pdf(0) / (K**2 * sigma) * T_fine**(-0.5)
    ax.loglog(T_fine * 252, theory_slope * 0.02, linewidth=1.5,
              color='black', linestyle=':', alpha=0.6,
              label='渐近 ∝1/√T')
    ax.set_xlabel('到期时间 T（交易日）')
    ax.set_ylabel('|Gamma| 峰值')
    ax.set_title('Gamma 峰值以 1/√T 发散')
    ax.legend(fontsize=8)
    ax.grid(True, alpha=0.3, which='both')

    # 子图 3：变号区间宽度随 T→0 收窄
    ax = axes[2]
    T_vals = np.logspace(-3, 0, 100)
    crossing_widths = []

    for T in T_vals:
        # 找 Gamma 从正变负的精确位置（应该在 S≈K 处）
        S_near_K = np.linspace(K*0.99, K*1.01, 2000)
        gammas = []
        for S in S_near_K:
            res = digital_option(S, K, T, r, sigma, option_type='call')
            gammas.append(res['gamma'])

        # 找 Gamma 从正到负的过零点
        signs = np.sign(gammas)
        zero_crossings = []
        for i in range(len(signs)-1):
            if signs[i] != signs[i+1] and signs[i] != 0:
                # 线性插值
                cross_S = S_near_K[i] - gammas[i] * (S_near_K[i+1] - S_near_K[i]) / (gammas[i+1] - gammas[i])
                zero_crossings.append(cross_S)

        # 变号区域宽度 = 最左和最右过零点的距离
        if len(zero_crossings) >= 2:
            crossing_widths.append(zero_crossings[-1] - zero_crossings[0])
        else:
            crossing_widths.append(np.nan)

    crossing_widths = np.array(crossing_widths)
    valid = ~np.isnan(crossing_widths)
    ax.loglog(T_vals[valid] * 252, crossing_widths[valid], 'o-',
              markersize=3, color='#8E44AD', linewidth=1.5)
    ax.set_xlabel('到期时间 T（交易日）')
    ax.set_ylabel('Gamma 变号区间宽度')
    ax.set_title('Gamma 正负交替区间随 T→0 急剧收窄')
    ax.grid(True, alpha=0.3, which='both')

    plt.suptitle('Digital 期权 Gamma 的极端行为', fontsize=14, fontweight='bold', y=1.02)
    plt.tight_layout()
    plt.savefig('digital_gamma_behavior.png', dpi=150, bbox_inches='tight')
    plt.show()
    print("【直观结论】")
    print("1. Gamma 在 K 左侧为正、K 右侧为负——过 K 时剧烈变号。")
    print("2. T→0 时，正负 Gamma 峰值都以 1/√T 发散。")
    print("3. 正负交替区间的宽度随 T→0 收窄——在 T=0 时，正负 Gamma 在 K 处同时爆炸。")
    print("   → 这意味着任何离散 Delta hedge 都会在 K 附近经历剧烈的方向反复。")


# ============================================================
# 第五部分：Hedging 分析 —— 为什么 Digital 是对冲的噩梦
# ============================================================

def simulate_digital_hedge():
    """
    模拟离散 Delta hedge 的 PnL 分布。
    展示：对 Digital 期权做离散 Delta hedge 会产生极大的 tracking error。
    """
    np.random.seed(42)

    S0 = 100.0
    K = 100.0
    T = 5.0 / 252  # 5 个交易日
    r = 0.05
    sigma = 0.20
    notional = 1_000_000  # $1M 名义本金
    n_sims = 5000
    n_steps = int(T * 252 * 6.5)  # 每交易小时调仓一次

    dt = T / n_steps
    hedge_pnl = []

    for sim in range(n_sims):
        # 生成一条价格路径
        S_path = [S0]
        for _ in range(n_steps):
            dW = np.random.normal(0, np.sqrt(dt))
            dS = r * S_path[-1] * dt + sigma * S_path[-1] * dW
            S_path.append(S_path[-1] + dS)
        S_path = np.array(S_path)

        # 初始定价
        res0 = digital_option(S0, K, T, r, sigma, option_type='call', notional=notional)
        option_price_0 = res0['price']

        # Hedge：short Digital + delta hedge
        # 组合价值变化 = -(期权价值变化) + (标的持仓 * 标的变动) + (现金利息)
        cash = option_price_0  # 卖出期权收到的现金
        stock_holding = res0['delta']  # 买入 delta 份标的（用收到的现金）
        cash -= stock_holding * S0  # 买入标的花费现金

        # 逐期调仓
        for step in range(1, n_steps + 1):
            t_remaining = T - step * dt
            S_current = S_path[step]

            # 计算当前 Delta
            if t_remaining > 1e-10:
                res = digital_option(S_current, K, t_remaining, r, sigma,
                                     option_type='call', notional=notional)
                current_delta = res['delta']
            else:
                # 到期：Delta 由 payoff 决定
                current_delta = 0  # 到期后不再需要 hedge

            # 调仓
            delta_change = current_delta - stock_holding
            cash -= delta_change * S_current  # 买/卖标的
            stock_holding = current_delta

            # 现金利息（连续复利）
            cash *= np.exp(r * dt)

        # 到期结算
        S_T = S_path[-1]
        option_payoff = notional if S_T > K else 0

        # 组合最终价值 = 现金 + 标的 - 期权 payoff
        # （因为我们是 short 期权，所以要付出 payoff）
        portfolio_value = cash + stock_holding * S_T - option_payoff

        # Hedge PnL = 组合最终价值（应该是 0，如果不完美则非零）
        hedge_pnl.append(portfolio_value)

    hedge_pnl = np.array(hedge_pnl)

    # 画图
    fig, axes = plt.subplots(1, 2, figsize=(14, 5))

    # PnL 分布直方图
    ax = axes[0]
    ax.hist(hedge_pnl / notional * 100, bins=80, density=True, alpha=0.7,
            color='#E74C3C', edgecolor='white')
    ax.axvline(x=0, color='black', linestyle='--', linewidth=1.5, label='理论 PnL=0')
    ax.axvline(x=np.mean(hedge_pnl) / notional * 100, color='#3498DB',
               linestyle='-', linewidth=2,
               label=f'均值={np.mean(hedge_pnl)/notional*100:.3f}%')
    ax.set_xlabel('Hedge PnL（名义本金 %）')
    ax.set_ylabel('概率密度')
    ax.set_title(f'离散 Delta Hedge PnL 分布\n'
                 f'T={T*252:.0f}天, 每小时调仓, {n_sims}条路径\n'
                 f'std={np.std(hedge_pnl)/notional*100:.2f}%')
    ax.legend(fontsize=9)
    ax.grid(True, alpha=0.3)

    # 一条典型路径的逐期分析
    ax = axes[1]
    np.random.seed(123)
    S_demo = [S0]
    for _ in range(n_steps):
        dW = np.random.normal(0, np.sqrt(dt))
        dS = r * S_demo[-1] * dt + sigma * S_demo[-1] * dW
        S_demo.append(S_demo[-1] + dS)
    S_demo = np.array(S_demo)

    deltas = []
    for step in range(n_steps + 1):
        t = T - step * dt
        S = S_demo[step]
        if t > 1e-10:
            res = digital_option(S, K, t, r, sigma, option_type='call', notional=notional)
            deltas.append(res['delta'])
        else:
            deltas.append(0)

    time_axis = np.linspace(T*252, 0, n_steps + 1)

    ax_twin = ax.twinx()
    ax.plot(time_axis, S_demo, color='#3498DB', linewidth=1.5, label='标的价格 S')
    ax_twin.plot(time_axis, deltas, color='#E74C3C', linewidth=1.5,
                 linestyle='--', label='Delta（右轴）')
    ax.axhline(y=K, color='gray', linestyle=':', alpha=0.5)
    ax.set_xlabel('距到期时间（交易日）')
    ax.set_ylabel('标的价格 S', color='#3498DB')
    ax_twin.set_ylabel('Delta', color='#E74C3C')
    ax.set_title('典型路径：S 微动→Delta 巨变')
    lines1, labels1 = ax.get_legend_handles_labels()
    lines2, labels2 = ax_twin.get_legend_handles_labels()
    ax.legend(lines1 + lines2, labels1 + labels2, fontsize=8, loc='upper left')
    ax.grid(True, alpha=0.3)
    ax.invert_xaxis()  # 从左到右：离到期越来越近

    plt.tight_layout()
    plt.savefig('digital_hedge_analysis.png', dpi=150, bbox_inches='tight')
    plt.show()

    print(f"【Hedge 模拟结果】")
    print(f"  离散 hedge PnL 均值: {np.mean(hedge_pnl)/notional*100:.4f}% of notional")
    print(f"  离散 hedge PnL 标准差: {np.std(hedge_pnl)/notional*100:.2f}% of notional")
    print(f"  最大亏损: {np.min(hedge_pnl)/notional*100:.2f}% of notional")
    print(f"  最大盈利: {np.max(hedge_pnl)/notional*100:.2f}% of notional")
    print(f"  PnL 在 ±1% 以内的占比: {np.mean(np.abs(hedge_pnl)/notional < 0.01)*100:.1f}%")
    print(f"【结论】离散 Delta hedge 的 tracking error 非常大——标准差可达名义本金的几个百分点。")


# ============================================================
# 第六部分：Call Spread 近似对冲 —— 实际交易中的方案
# ============================================================

def analyze_call_spread_approximation():
    """
    展示用 Call Spread 逼近 Digital 期权的方法。
    Digital Call ≈ [Call(K-ε) - Call(K+ε)] / (2ε)
    """
    from scipy.stats import norm as norm_dist

    def bs_call(S, K, T, r, sigma):
        d1 = (np.log(S/K) + (r + sigma**2/2)*T) / (sigma*np.sqrt(T))
        d2 = d1 - sigma*np.sqrt(T)
        return S * norm_dist.cdf(d1) - K * np.exp(-r*T) * norm_dist.cdf(d2)

    S_range = np.linspace(85, 115, 500)
    K = 100
    T = 0.05  # ~12.6 个交易日
    r, sigma = 0.05, 0.20

    fig, axes = plt.subplots(1, 3, figsize=(16, 5))

    # 子图 1：Call Spread 的 payoff vs Digital payoff
    eps_values = [5.0, 2.0, 1.0, 0.5]
    colors_eps = plt.cm.Blues(np.linspace(0.4, 0.9, len(eps_values)))

    ax = axes[0]
    for eps, color in zip(eps_values, colors_eps):
        K_low = K - eps
        K_high = K + eps
        spread_payoff = (np.maximum(S_range - K_low, 0) - np.maximum(S_range - K_high, 0)) / (2*eps)
        ax.plot(S_range, spread_payoff, linewidth=1.5, color=color,
                label=f'Call Spread (ε={eps})')

    digital_payoff = np.where(S_range > K, 1.0, 0.0)
    ax.step(S_range, digital_payoff, where='post', linewidth=2,
            color='black', linestyle='--', label='Digital payoff')
    ax.set_xlabel('到期标的价格 S_T')
    ax.set_ylabel('Payoff')
    ax.set_title('Call Spread 逼近 Digital：payoff 视角')
    ax.legend(fontsize=8)
    ax.grid(True, alpha=0.3)

    # 子图 2：不同 ε 下的 Delta 曲线（near expiry）
    ax = axes[1]
    for eps, color in zip(eps_values, colors_eps):
        deltas = []
        for S in S_range:
            # Call Spread Delta = (Delta(K_low) - Delta(K_high)) / (2*eps)
            K_low = K - eps
            K_high = K + eps
            # 用 BS Delta formula
            d1_low = (np.log(S/K_low) + (r + sigma**2/2)*T) / (sigma*np.sqrt(T)) if T > 1e-10 else 0
            d1_high = (np.log(S/K_high) + (r + sigma**2/2)*T) / (sigma*np.sqrt(T)) if T > 1e-10 else 0
            delta_low = norm_dist.cdf(d1_low)
            delta_high = norm_dist.cdf(d1_high)
            spread_delta = (delta_low - delta_high) / (2*eps)
            deltas.append(spread_delta)

        ax.plot(S_range, deltas, linewidth=1.5, color=color,
                label=f'ε={eps}')

    # 对比 Digital 的 Delta
    digital_deltas = []
    for S in S_range:
        res = digital_option(S, K, T, r, sigma, option_type='call')
        digital_deltas.append(res['delta'])
    ax.plot(S_range, digital_deltas, linewidth=2, color='black',
            linestyle='--', alpha=0.6, label='Digital Delta')

    ax.set_xlabel('标的价格 S')
    ax.set_ylabel('Delta')
    ax.set_title(f'Call Spread Delta vs Digital Delta (T={T*252:.1f}天)')
    ax.legend(fontsize=7)
    ax.grid(True, alpha=0.3)

    # 子图 3：对冲成本 vs ε 的权衡
    ax = axes[2]
    eps_range = np.logspace(-1.5, 1.0, 50)

    # 计算不同 ε 下 Call Spread 的成本 = [C(K-ε) - C(K+ε)] / (2ε)
    costs = []
    max_delta = []
    for eps in eps_range:
        K_low = K - eps
        K_high = K + eps
        C_low = bs_call(S_range[len(S_range)//2], K_low, T, r, sigma)
        C_high = bs_call(S_range[len(S_range)//2], K_high, T, r, sigma)
        spread_cost = (C_low - C_high) / (2*eps)
        costs.append(spread_cost)

        # Delta 峰值
        S_peak = np.linspace(K*0.9, K*1.1, 1000)
        d1_low_peak = (np.log(S_peak/(K-eps)) + (r + sigma**2/2)*T) / (sigma*np.sqrt(T))
        d1_high_peak = (np.log(S_peak/(K+eps)) + (r + sigma**2/2)*T) / (sigma*np.sqrt(T))
        deltas_peak = (norm_dist.cdf(d1_low_peak) - norm_dist.cdf(d1_high_peak)) / (2*eps)
        max_delta.append(np.max(deltas_peak))

    ax.semilogx(eps_range, costs, 'o-', markersize=3, color='#27AE60',
                linewidth=1.5, label='Call Spread 成本')
    ax.set_xlabel('ε（spread 半宽）')
    ax.set_ylabel('Call Spread 价格')
    ax.set_title('Call Spread 逼近成本 vs ε')

    ax2 = ax.twinx()
    ax2.semilogx(eps_range, max_delta, 's-', markersize=3, color='#E74C3C',
                 linewidth=1.5, label='Delta 峰值（右轴）')
    ax2.set_ylabel('Delta 峰值', color='#E74C3C')

    lines1, labels1 = ax.get_legend_handles_labels()
    lines2, labels2 = ax2.get_legend_handles_labels()
    ax.legend(lines1 + lines2, labels1 + labels2, fontsize=8, loc='upper left')
    ax.grid(True, alpha=0.3)

    plt.suptitle('Call Spread 近似对冲 Digital 期权', fontsize=14, fontweight='bold', y=1.02)
    plt.tight_layout()
    plt.savefig('digital_callspread_approx.png', dpi=150, bbox_inches='tight')
    plt.show()

    print("【Call Spread 对冲分析】")
    print("ε 越小 → Call Spread 越接近 Digital → 但 Delta 峰值越大、hedging 越困难")
    print("ε 越大 → Call Spread Delta 更平滑、hedging 更容易 → 但近似误差大")
    print("实际交易中，ε 的选择是 hedging 成本 vs 精度的权衡。")


# ============================================================
# 运行所有分析
# ============================================================

if __name__ == '__main__':
    print("=" * 60)
    print("Digital/Binary 期权分析")
    print("=" * 60)

    # 验证定价：边界值检查
    print("\n【定价验证】")
    res_atm = digital_option(100, 100, 0.5, 0.05, 0.20, 'call')
    print(f"ATM Digital Call (T=0.5): {res_atm['price']:.4f}")
    print(f"  Delta: {res_atm['delta']:.4f}")
    print(f"  Gamma: {res_atm['gamma']:.6f}")

    res_deep_itm = digital_option(150, 100, 0.5, 0.05, 0.20, 'call')
    print(f"Deep ITM Digital Call (S=150): {res_deep_itm['price']:.4f}")
    print(f"  Delta: {res_deep_itm['delta']:.6f}")

    res_deep_otm = digital_option(50, 100, 0.5, 0.05, 0.20, 'call')
    print(f"Deep OTM Digital Call (S=50): {res_deep_otm['price']:.4f}")
    print(f"  Delta: {res_deep_otm['delta']:.6f}")

    # Put-Call Parity for Digital: C_digital + P_digital = e^(-rT)
    res_put = digital_option(100, 100, 0.5, 0.05, 0.20, 'put')
    parity_check = res_atm['price'] + res_put['price']
    df = np.exp(-0.05 * 0.5)
    print(f"\nDigital Put-Call Parity: C+P={parity_check:.4f}, e^(-rT)={df:.4f}")
    print(f"  Parity error: {abs(parity_check - df):.2e}")

    # 运行画图
    print("\n>> 生成 Payoff 对比图...")
    plot_digital_payoff()

    print("\n>> 生成 Delta 极限行为分析...")
    plot_digital_delta_limit()

    print("\n>> 生成 Gamma 震荡行为分析...")
    plot_digital_gamma_behavior()

    print("\n>> 运行 Hedge 模拟...")
    simulate_digital_hedge()

    print("\n>> 生成 Call Spread 近似分析...")
    analyze_call_spread_approximation()

    print("\n" + "=" * 60)
    print("分析完成。")
    print("=" * 60)
```

---

## 4. 直觉检验与总结

### 4.1 三层次理解

**层次 1（payoff）：** Digital 的 payoff 在 K 处不连续——从 0 跳到 1，没有任何过渡。这个"跳跃"是一切麻烦的源头。

**层次 2（定价）：** C_digital = e^(-rT) * N(d2)——优美而简单。但 N(d2) 的导数 N'(d2)（正态密度函数）有一个尖峰——这个尖峰在 T→0 时被 1/√T 放大，导致 Delta→∞。

**层次 3（hedging）：** Delta 爆炸意味着你需要在一个极窄的价格区间内完成极大规模的仓位调整。任何离散 hedge 都会留下巨大的 tracking error。这就是为什么没有人"直接"用标的对冲 Digital——实际中用 Call Spread 来近似。

### 4.2 为什么 Digital 是 hedging 的噩梦——逐条拆解

1. **Delta 不限于 (0,1)：** Digital Delta 可以远大于 1——"我买了 100 万的 Digital，需要买入 470 万的标的来对冲"。直觉上：Delta 不是"等效仓位比例"，而是"payoff 对标的变化的敏感度"。

2. **Gamma 变号：** 在 K 左侧 Gamma 为正（Delta 在加速增长），在 K 右侧 Gamma 为负（Delta 在加速减小）。这意味着你的对冲操作在 K 附近需要"先加仓、后减仓"——方向反复切换。

3. **时间衰减不规律：** 如果标的远离 K，Digital 的 Theta 很小（价格已经稳定在 0 或 e^(-rT) 附近）。如果标的在 K 附近，Theta 非常大——你每天都在"赌概率"。

4. **跳空风险（Gap Risk）：** 如果标的跳空越过 K（比如从 99.9 跳到 100.1），你在跳空前 Delta 还很大，跳空后 Delta 几乎归零——但你没有机会调仓，hedging 完全失效。

### 4.3 实际交易中的解决方案

- **Call Spread 近似：** Digital ≈ [Call(K-ε) - Call(K+ε)] / (2ε)。当 ε→0 时，这精确等于 -∂C/∂K，而 Call Spread 的 Greeks 是"正常"的（Delta 介于 0 和 1/ε 之间，Gamma 不会变号）。

- **混合对冲篮子：** 部分用标的、部分用其他期权——降低整体 Greeks 的非线性程度。

- **静态复制（Static Replication）：** 用一系列普通期权构造一个 payoff 尽可能接近 Digital 的组合，并在构造完成后不再调仓。这避免了动态对冲的 tracking error，代价是复制误差。

- **风险管理和限额：** 对 Digital 的净持仓设置严格的名义本金上限——因为它的尾部风险比普通期权大得多。

### 4.4 与后续课程的联系

- **DV06-L1（Barrier 期权）：** Barrier 的 payoff 也有"sudden death"的特征——在 barrier 附近 Delta/Gamma 行为与 Digital 类似。Digital 的 Delta 爆炸是理解 Barrier Greeks 的前置知识。

- **DV07（结构化产品）：** 很多结构化产品嵌入了 Digital payoff——比如"如果指数 > 某水平，支付固定票息"。理解了 Digital 的危险性，你才能理解为什么卖方在定价这些产品时要收很高的 spread。

---

## 5. 关键公式速查

| 量 | 公式 |
|---|------|
| 价格 | C = e^(-rT) * N(d2) |
| Delta | Δ = e^(-rT) * N'(d2) / (S * σ * √T) |
| ATM Delta (大 T) | Δ ≈ e^(-rT) / (S * σ * √(2πT)) |
| Gamma | Γ = -e^(-rT) * N'(d2) * [d2/(σ√T) + 1] / (S² * σ * √T) |
| ATM Gamma (\|大 T\|) | \|Γ\| ≈ e^(-rT) / (S² * σ * √(2πT)) |
| Vega | ν = -e^(-rT) * N'(d2) * d1 / σ （除以 100） |

---

## 6. 课后练习

1. **推导验证：** 从 C_digital = e^(-rT) * N(d2) 出发，手算 ∂C/∂S，证明 Δ_digital = e^(-rT) * N'(d2) / (S * σ * √T)。提示：用 ∂d2/∂S = 1/(S * σ * √T)。

2. **数值验证：** 用上文的 Python 代码验证：T=0.5 年时 ATM Digital 的 Delta 是否在 0.5 附近？T=1/252（1 天）时 ATP Digital 的 Delta 是否远大于 1？

3. **极限分析：** 证明 lim_{T→0} Δ_digital(S=K) = ∞。提示：用 N'(0) = 1/√(2π) ≈ 0.3989。

4. **Call Spread 逼近：** 取 ε=1，计算 Call Spread [Call(K-1) - Call(K+1)] / 2 的价格和 Delta，与 Digital 的对应值做对比。解释为什么 Call Spread 的 Delta 不会爆炸。

5. **Hedge PnL：** 运行 `simulate_digital_hedge()` 函数。改变调仓频率（每小时→每 30 分钟→每 15 分钟），观察 PnL 分布的变化。结论：调仓频率的提高对降低 tracking error 的效果有多大？

---

> **下一课：** [[DV06 L3]] Asian/Lookback 期权。

## 7. 自测答案

<details>
<summary>题1：Delta 推导</summary>

∂C/∂S = e^(-rT) * ∂N(d2)/∂S = e^(-rT) * N'(d2) * ∂d2/∂S
∂d2/∂S = 1/(S*σ*√T) （因为 d2 = [ln(S/K)+(r-σ²/2)T]/(σ√T)，对 S 求导得 1/(Sσ√T)）
∴ Δ = e^(-rT) * N'(d2) / (S*σ*√T)
</details>

<details>
<summary>题2：数值验证</summary>

T=0.5时，d2=(0+(0.05-0.02)*0.5)/(0.2*√0.5)=0.015/0.141=0.106，N'(0.106)≈0.395，Δ=e^(-0.025)*0.395/(100*0.2*0.707)≈0.975*0.395/14.14≈0.027。Δ<0.5。

T=1/252时，d2≈0.015/0.0126=1.19，N'(1.19)≈0.196，Δ≈0.9998*0.196/(100*0.2*0.063)≈0.196/1.26≈0.156。仍然<1！这是因为我们的参数（σ=20%, T=1天）还不足以看到Delta爆炸。需要更短的T或更小的S。
</details>

<details>
<summary>题3：极限分析</summary>

lim_{T→0} Δ(S=K) = lim_{T→0} e^(-rT)*N'(d2)/(S*σ*√T)
当S=K, T→0: d2→0, N'(0)=1/√(2π)≈0.3989, e^(-rT)→1
∴ Δ ≈ 0.3989/(S*σ*√T) → ∞ as T→0
</details>

<details>
<summary>题4：Call Spread 逼近</summary>

Call Spread = [C(K-1) - C(K+1)]/(2*1)。Delta_spread = [Δ(K-1) - Δ(K+1)]/2。
与Digital对比：Digital Delta随T→0趋近δ函数；Call Spread Delta有上限（≈1/2）。Call Spread的Delta不会爆炸因为它是两个"正常"期权的差——每个期权的Delta都在[0,1]内。
</details>

<details>
<summary>题5：Hedge PnL</summary>

调仓频率加倍→tracking error减少约1/√2（理想情况下）。但实际改善受bid-ask spread限制——太频繁调仓→交易成本侵蚀改善。最优频率由"对冲精度改善"和"交易成本增加"的trade-off决定。
</details>
