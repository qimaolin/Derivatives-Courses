---
course: CD-衍生品对冲方案
lesson: L2
title: Delta Hedge的实务——离散调整、Delta Band与对冲误差的量化
status: active
source_validated_at: 2026-07
type: 数学+代码
---

# Lesson 2：Delta Hedge 的实务——离散调整、Delta Band 与对冲误差的量化

> 所属：[[CD Capstone 衍生品对冲方案]] ｜ 课时：约 3 学时
> 前置：DV02-L1（Delta 方向性风险）、DV02-L2（Gamma）、DV02-L5（组合 Greeks 对冲）、CD-L1（对冲方案结构）
> 本课工具：Python (NumPy, SciPy, Matplotlib) + Monte Carlo 模拟

---

## 0. 学完你必须能做到

- 能区分 BS 世界里的"连续 Delta hedge"和真实世界里的"离散 Delta hedge"——不是概念上的区分，是能在 Monte Carlo 中模拟出两者的 PnL 分布差异。
- 能设计一个 Delta band：给定交易成本和 Gamma 暴露，计算出最优的 band 宽度。不能说"经验上看"——要能从交易成本/Gamma/波动率的公式估算出最优 band。
- 能实现日历调仓和阈值调仓两种再平衡策略，并用回测对比两者的：调仓次数、累计交易成本、对冲后 PnL 波动率。
- 能量化对冲误差（hedging error）：对给定的离散对冲频率和 band 宽度，用 Monte Carlo 模拟对冲后的 PnL 分布，提取标准差和 VaR（95%/99%）。
- 能解释为什么"更频繁地对冲"不一定更好——交易成本与对冲精度的最优权衡点在哪。
- 能用真实的 tick 级别逻辑模拟一次"带买卖价差和冲击成本"的 Delta hedge——不只是按中间价交易。

---

## 1. 问题引入

DV02-L1 教你算了期权 Delta = 0.54。DV02-L5 教你用期货把组合 Delta 调到零。你在纸上算得很漂亮：Delta = 0 → 方向风险消除了。

但第二天早上，你打开终端一看——组合亏了 300 块。

**"我明明 Delta hedge 了，为什么还亏？"**

这个问题有多个层面的答案：

1. **Gamma 效应**（DV02-L2）：你昨天收盘时 Delta = 0。但今天标的从 4000 涨到 4020——在这 +20 点的过程中，你的 Delta 悄悄变了（从 0 漂到了约 +5 万）。到 4020 时你再重新对冲，但中间的 PnL 已经在 Gamma 上"沉淀"了。

2. **离散调整**（本课核心）：BS 的推导假设你**连续地、实时地**调整对冲——这在真实世界中不可能。你只能在离散的时间点调仓（每日、每小时）。两次调仓之间的标的波动 = 对冲缺口 = 你无法消除的残差风险。

3. **交易成本**：每次调仓都要付出佣金、买卖价差、冲击成本。如果无成本，你当然每分钟调一次最好——但成本>0 时，"多频繁才算够"就成了一个优化问题。

4. **执行延迟**：你决定调仓到你实际成交之间存在延迟。这期间标的价格可能已经变了——你按"过时的 Delta"在调仓。

**本课要回答的核心问题：在离散世界、有交易成本、有执行延迟的情况下——怎样设计一个 Delta hedge 策略，使得对冲后的风险可控且成本合理？**

> **预测纠错循环：** 直觉上，对冲得越频繁 = 对冲越精确 = PnL 波动越小。这个直觉在**零成本**的前提下是对的。但在真实世界中，交易成本吃掉的 PnL 可能超过对冲精度带来的好处。在你往下读之前，猜一下：对于一份 30 天到期的 ATM 期权，每日对冲 vs 每周对冲 vs 只在 Delta 偏离超过 5% 时才对冲——哪一种策略的"PnL 标准差扣除成本后"最小？写下你的猜测，然后用本课的 Monte Carlo 验证。

---

## 2. 核心概念

### 2.1 BS 世界的连续 Delta Hedge：一个基准（Benchmark）

在正式开始之前，我们必须先理解**理论上的极限——连续 Delta hedge 能达到什么效果**。

#### 五步法：连续 Delta Hedge 的 PnL 推导

**Step 1：问题**

在 BS 框架下（连续交易、无摩擦、标的遵循 GBM），如果我以连续时间进行 Delta hedge，对冲后的 PnL 是多少？

**Step 2：示例（带具体数字）**

持有一份 ATM Call (S=4000, K=4000, T=30/365, σ=18%, r=2%)。期初价格为 C_0 = 123.42（BS 公式）。在 30 天内连续 Delta hedge。

如果 BS 假设全部满足 → 对冲后的 PnL = 0（精确等于零）。为什么？因为 BS 的 PDE 说：在连续对冲下，期权价值的变化 + 标的对冲的盈亏 + 融资成本 = 0——这是一个**自融资（self-financing）且无套利**的组合。

但这里的"PnL = 0"是一个理论结果——它是 BS 定价公式的**构造**，不是从经验中观察到的。你按 BS 价格卖出期权，用连续 Delta hedge 复制这个期权——最后到期时你的对冲账户刚好等于 payoff。

**Step 3：公式（一般形式）**

在 BS 框架下，self-financing delta-hedged 组合的价值演变：

```
dV - Δ dS - r(V - ΔS) dt = 0   （BS PDE 的另一种写法）
```

其中：
- dV：期权价值的瞬时变化
- Δ dS：标的对冲仓位的 PnL
- r(V - ΔS) dt：融资成本（借钱买标的或出借卖空所得）

对上式在 [0, T] 上积分 = 0 → 对冲后的总 PnL = 0。

**Step 4：推导（不跳步）**

从 Ito 引理出发：

```
dV = Θ dt + Δ dS + (1/2) Γ (dS)²
```

代入 dS = μS dt + σS dW，且 (dS)² = σ² S² dt（在 Ito 微积分中）：

```
dV = Θ dt + Δ(μS dt + σS dW) + (1/2) Γ σ² S² dt
   = (Θ + Δ μS + 1/2 Γ σ² S²) dt + Δ σS dW
```

对冲账户持有 -Δ 份标的：
```
dH = -Δ dS = -Δ μS dt - Δ σS dW
```

组合总变化：
```
dΠ = dV + dH = (Θ + 1/2 Γ σ² S²) dt
```

注意 Δ μS 项被对冲消掉了（这正是 Delta hedge 的目的——消除标的漂移带来的不确定性）。

根据 BS PDE：Θ + 1/2 σ² S² Γ + rSΔ - rV = 0
→ Θ + 1/2 Γ σ² S² = rV - rSΔ = r(V - ΔS)

所以：
```
dΠ = r(V - ΔS) dt
```

这正是融资成本/收益（持有 V - ΔS 的现金头寸产生的利息）。

**在 BS 定价下：** 如果你按 BS 公式的价格卖出了期权，期初收到的现金刚好等于对冲策略的初始成本。期末对冲账户的终值 = 期权的 payoff。两者相抵 = 0。

**Step 5：验证和直觉**

连续对冲 → PnL = 0 是 BS 定价的**定义性特征**——它不是一个需要检验的"预测"，而是 BS 公式推导的前提。BS 的期权价格**恰好是**在连续对冲下复制期权所需的成本。

> **核心结论：** BS 世界的连续 Delta hedge 给出了一个完美对冲——PnL = 0（精确到无穷小）。这不是因为 BS 是"对的"，而是因为 BS 用这个条件**定义了**期权的"公平价格"。真实世界偏离这个完美结果的程度 = 你的对冲误差。

---

### 2.2 离散 Delta Hedge：为什么 PnL 不再为零

在真实世界中，你在离散时间点 {t_0, t_1, ..., t_n} 调仓。在 t_{i-1} 到 t_i 之间，你的对冲仓位是固定的（基于 t_{i-1} 时的 Delta）。

**PnL 分解（一次调仓间隔内的变化）：**

令 t_{i-1} 和 t_i 之间的时间间隔为 Δt。在这期间：

```
期权价值变化：ΔV_i = V(S_i, t_i) - V(S_{i-1}, t_{i-1})
         ≈ Δ_{i-1} ΔS_i + 1/2 Γ_{i-1} (ΔS_i)² + Θ_{i-1} Δt + 残差

对冲仓位 PnL：ΔH_i = -Δ_{i-1} × ΔS_i  （注意用的是期初的 Delta，不是期末的）

组合 PnL：ΔΠ_i = ΔV_i + ΔH_i
         ≈ Δ_{i-1} ΔS_i + 1/2 Γ_{i-1} (ΔS_i)² + Θ_{i-1} Δt - Δ_{i-1} ΔS_i
         = 1/2 Γ_{i-1} (ΔS_i)² + Θ_{i-1} Δt
```

**关键时刻：** Δ 项消掉了——Delta hedge 仍然在消除一阶风险。但剩下的两项不再是确定性的：
- 1/2 Γ_{i-1} (ΔS_i)²：Gamma PnL——标的波动越大，你的 PnL 越大（方向取决于 Gamma 的正负）
- Θ_{i-1} Δt：Theta PnL——时间的流逝

在 BS PDE 中，Θ + 1/2 σ² S² Γ = r(V - ΔS)——当 Δt 趋近于零时，这两项严格抵消（除融资成本外）。但当 Δt 是离散的、(ΔS_i)² ≠ σ² S² Δt（实际平方变动不等于期望平方变动）时——波动率的**实现值**和**期望值**之间的差 = 对冲误差。

**对冲误差的核心公式：**

```
Hedging Error_i = 1/2 Γ_{i-1} × [(ΔS_i)² - σ² S_{i-1}² Δt]
```

这个误差在每一步 i 的非条件期望 = 0（因为 E[(ΔS)²] = σ² S² Δt），但它的**实现值**不为零——这就是 PnL 波动的来源。

整个生命周期的对冲误差 = Σ_i Hedging Error_i。

**对冲误差的方差（近似）：**

```
Var[Hedging Error] ≈ Σ_i (1/2 Γ_{i-1})² × Var[(ΔS_i)²]
                   ≈ Σ_i (1/2 Γ_i)² × 2(σ² S_i² Δt)²  （在正态假设下）
```

这说明：**对冲误差的波动 = Gamma 越大、调仓间隔越长、波动率越高 → 误差越大。**

> **核心结论：** 离散 Delta hedge 的对冲误差来自一个不可消除的来源：**波动率的实现值不等于期望值**。你无法预测这一步的 (ΔS)² 是多少——它随市场而定。你能控制的只有调仓频率（减小 Δt）和 Gamma 暴露管理（减小 Γ 或用期权抵消）。

---

### 2.3 Delta Band：交易成本和对冲精度之间的权衡

如果每次调仓没有成本，你当然应该尽可能频繁调仓（Δt → 0）——对冲误差趋近于零。

但每次调仓都有成本：佣金、bid-ask spread、市场冲击。设单次调仓成本 = C（绝对金额或名义本金的比例）。如果你每天调仓（每年约 250 次），累计成本 = 250 × C。如果这个成本吃掉了你大部分 Theta 收入——对冲就失去了意义。

**Delta Band 的思路：不固定时间调仓——固定"偏离阈值"。**

在当前 Delta = 0 的状态下，标的每动一小步，组合的 Delta 就从 0 漂移（因为 Gamma）。当漂移量超过某个预设的 band 宽度 B 时——触发调仓。在 band 内 → 不调。

**为什么 band 比固定频率好？** 在低波动率时，Delta 漂移慢——可能一周都不需要调（省成本）。在高波动率时，Delta 漂移快——一天可能需要调几次（保证精度）。Band 自适应波动率环境。

**最优 band 宽度——一个经典的近似公式（Whalley & Wilmott 1997）：**

在没有交易成本时，最优策略是连续对冲（Δt → 0）。在有比例成本 κ（每次交易成本占名义本金的比例）时，存在一个最优的**无交易区间（no-transaction band）**。在这个区间内不做任何交易，只在 Delta 触及边界时调仓。

Whalley & Wilmott 推导出的最优 band 半宽度近似为：

```
Δ_band = [ (3/2) × (κ × S × Γ)² × (1 / (γ × 风险厌恶)) ]^(1/3)
```

但这个公式过于复杂且依赖效用函数参数。在实践中，更实用的方法是：

**实用 band 宽度公式（Leland 1985 的风格）：**

最优调仓频率由"对冲误差的边际减少 = 交易成本的边际增加"决定。对于给定的年化波动率 σ、Gamma 暴露 Γ、单位调仓成本 C：

```
最优 band ≈ (8 × C / Γ)^(1/2)  （零阶近似）
```

但更常见的方法是用**回测/模拟**来确定 band——在下一节 §3 中我们会做这个。

**band 宽度的定性指南：**

- **窄 band**（如 Delta < 名义本金的 0.5%）：对冲精度高，但交易频繁 → 适合高 Gamma、高流动性、低成本环境
- **宽 band**（如 Delta < 名义本金的 3-5%）：交易少，但对冲精度低 → 适合低 Gamma、低流动性、高成本环境
- **自适应 band**：在高 vol 时收紧 band，低 vol 时放宽 band——结合了两种思路

> **核心结论：** Delta band 的本质是**把你有限的交易成本预算分配到最需要调仓的时刻**。一个设计良好的 band 让你在"不调意味着风险暴露过大"和"调了意味着白花交易成本"之间找到平衡。

---

### 2.4 日历调仓 vs 阈值调仓：对比框架

| 维度 | 日历调仓（Calendar） | 阈值调仓（Threshold/Band） |
|------|---------------------|--------------------------|
| **触发条件** | 固定时间间隔（每天/每小时） | Delta 偏离超过预设阈值 |
| **调仓频率** | 固定（可预测） | 自适应（高波动时频繁，低波动时稀疏） |
| **交易成本** | 可预测（固定频率 = 固定成本） | 不可预测（但通常更省） |
| **对冲精度** | 波动率低时"过度对冲"，高时"对冲不足" | 自动适应波动率环境 |
| **运营复杂度** | 低（定时任务即可） | 中（需要实时监控系统） |
| **whipsaw 风险** | 无（固定时间不会"来回触发"） | 有——在 band 边界附近，微小的价格波动可能导致频繁调仓 |
| **合规/审计** | 容易（"我们有每日对冲政策"） | 较难（需要解释为什么有时调有时不调） |
| **执行延迟风险** | 可规划（知道什么时候要调仓） | 可能在流动性最差的时候触发调仓 |

**混合策略（行业最佳实践）：**

```
每日收盘前 30 分钟（日历） + 盘中阈值监控

规则：
  1. 每日 [T-30min] 检查一次 Delta——这是"常规巡检"
  2. 任何时段如果 |Delta| > 宽阈值（如名义本金的 5%）→ 立即调仓——这是"紧急制动"
  3. 常规巡检时：如果 |Delta| > 窄阈值（如 2%）→ 调至 Delta=0
     如果 |Delta| <= 窄阈值 → 不调
```

**混合策略解决了单一策略的核心缺陷：**
- 固定检查点（T-30min）防止了"忘了看"的风险
- 紧急阈值防止了"等到收盘已经太晚"的风险
- 窄阈值在常规巡检时省成本（只在偏离足够大时调）

---

### 2.5 对冲误差的量化：Monte Carlo 模拟方法论

对冲误差不能用一个公式"算出来"——因为误差取决于标的的实现路径。我们需要用 Monte Carlo 来模拟大量可能路径，然后分析对冲后的 PnL 分布。

**模拟框架（5 个模块）：**

```
模块 1：标的价格路径生成
  - 模型：几何布朗运动（基线）/ 跳跃扩散（更真实）
  - S_{t+dt} = S_t × exp((μ - σ²/2)dt + σ√dt × Z), Z ~ N(0,1)
  - 参数：μ = r - q（风险中性漂移）, σ = 隐含波动率
  - 模拟 N 条路径，每条 M 个时间步

模块 2：期权定价和 Greeks 计算
  - 在每个时间步计算期权的 BS 价格和 Greeks
  - 关键：标的变了，期权的价格和 Greeks 都变了

模块 3：对冲决策
  - 在每个检查点计算当前的净 Delta
  - 如果使用 calendar：每个检查点都调仓
  - 如果使用 band：只在 |Delta| > B 时调仓
  - 调仓量 = -当前 Delta（使净 Delta 回到 0）

模块 4：PnL 计算
  - 期初：期权价值 V_0（你卖出的收入或买入的成本）
  - 每步：期权价值变化 + 对冲盈亏 - 交易成本（如果调仓了）
  - 到期：期权 payoff 结算
  - 总 PnL = V_0 - 终值 + Σ 对冲盈亏 - Σ 交易成本

模块 5：统计分析
  - 所有路径的 PnL 分布：均值、标准差、偏度、峰度
  - VaR(95%)、VaR(99%)
  - PnL 的时间序列分解
```

> **核心结论：** Monte Carlo 对冲模拟不是为了"预测未来"——它是为了**理解在各种可能路径下，你的对冲策略表现如何**。它的核心输出不是"预期 PnL"，而是"PnL 的分布"——标准差、尾部风险、以及在什么类型的路径上你的对冲会失效。

---

## 3. 具体例子：完整的 Monte Carlo Delta Hedge 模拟

以下代码实现 §2.5 的完整模拟框架，比较三种策略：

- 策略 A：每日收盘调仓（Calendar, Δt = 1 天）
- 策略 B：Delta band = 名义本金的 2% 触发调仓
- 策略 C：混合策略（每日检查 + 2% band + 5% 紧急阈值）

```python
import numpy as np
from scipy.stats import norm
import matplotlib.pyplot as plt

# ============================================================
# 模块 0：设定参数
# ============================================================
np.random.seed(42)

S0 = 4000.0       # 初始标的价格
K  = 4000.0       # 行权价（ATM）
T  = 30/365       # 到期时间（年）
sigma = 0.18      # 年化波动率
r = 0.02          # 无风险利率

position_qty = -1000   # Short 1000 份 Call
multiplier = 10        # 每份对应 10 股 ETF（名义本金 = 1000×4000×10 = 4000万）
notional = abs(position_qty) * S0 * multiplier

dt_calendar = 1/252    # 日历调仓间隔（1 个交易日 = 1/252 年）
n_steps_calendar = int(T / dt_calendar)  # 约 12 步（30/252 ≈ 12个交易日）

# 对于 band 和混合策略，我们使用更细的时间粒度来模拟"盘中连续检查"
dt_fine = 1/(252*48)   # 每 30 分钟一步（盘中监测）
n_steps_fine = int(T / dt_fine)

band_narrow = notional * 0.02   # 窄 band = 名义本金的 2% = 800,000
band_wide   = notional * 0.05   # 宽 band（紧急阈值）= 5% = 2,000,000

transaction_cost_rate = 0.0005   # 单次调仓成本 = 名义金额的 0.05%
n_paths = 5000                   # Monte Carlo 路径数

# ============================================================
# 模块 1：BS Greeks 函数
# ============================================================
def bs_call_greeks(S, K, T, r, sigma):
    """计算 Call 的价格和 Greeks（每份，乘数已整合）"""
    if T <= 0:
        # 到期：内在价值
        iv = max(S - K, 0)
        return {'price': iv * multiplier,
                'delta': (1.0 if S > K else 0.0) * multiplier,
                'gamma': 0.0, 'vega': 0.0, 'theta': 0.0}

    d1 = (np.log(S/K) + (r + sigma**2/2)*T) / (sigma*np.sqrt(T))
    d2 = d1 - sigma*np.sqrt(T)
    Nd1, Nd2 = norm.cdf(d1), norm.cdf(d2)
    phi = norm.pdf(d1)
    disc = np.exp(-r*T)

    price  = (S*Nd1 - K*disc*Nd2) * multiplier
    delta  = Nd1 * multiplier
    gamma  = phi / (S*sigma*np.sqrt(T)) * multiplier
    vega   = S*np.sqrt(T)*phi / 100 * multiplier
    theta  = (-S*phi*sigma/(2*np.sqrt(T)) - r*K*disc*Nd2) / 365 * multiplier

    return {'price': price, 'delta': delta, 'gamma': gamma, 'vega': vega, 'theta': theta}

# ============================================================
# 模块 2：标的价格路径生成
# ============================================================
def generate_paths(S0, r, sigma, T, n_steps, n_paths):
    """生成 GBM 路径"""
    dt = T / n_steps
    drift = (r - sigma**2/2) * dt
    diffusion = sigma * np.sqrt(dt)
    Z = np.random.randn(n_paths, n_steps)
    log_returns = drift + diffusion * Z
    log_S = np.log(S0) + np.cumsum(log_returns, axis=1)
    paths = np.exp(log_S)
    # prefix S0
    paths = np.column_stack([np.full(n_paths, S0), paths])
    return paths

# ============================================================
# 模块 3：对冲模拟
# ============================================================

def simulate_delta_hedge_calendar(paths, S0, K, T, r, sigma, qty, mult, dt, tc_rate=0.0):
    """日历调仓：在每个检查点都调至 Delta=0"""
    n_paths, n_full = paths.shape
    n_steps = n_full - 1
    dt_per_step = T / n_steps

    # 期初
    g0 = bs_call_greeks(S0, K, T, r, sigma)
    V0 = qty * g0['price']
    hedge_position = -qty * g0['delta']   # 对冲仓位（正=做多标的，负=做空）
    tc_cum = [np.abs(hedge_position) * S0 * tc_rate]  # 期初调仓成本
    hedge_pnl = [0.0]

    all_V = [np.full(n_paths, V0)]
    all_hedge = [np.full(n_paths, hedge_position)]
    t_remaining = [T]

    for step in range(1, n_steps + 1):
        S_now = paths[:, step]
        t_rem = T - step * dt_per_step

        # 上一期的对冲仓位持有的标的 PnL
        delta_S = S_now - paths[:, step-1]
        trade_pnl = all_hedge[-1] * delta_S  # 对冲仓位的盈亏

        # 当前期权价值
        g_now = np.array([bs_call_greeks(s, K, t_rem, r, sigma) for s in S_now])
        V_now = qty * np.array([gg['price'] for gg in g_now])

        # 组合 PnL（期权价值变化）
        option_pnl = V_now - all_V[-1]

        # 总对冲 PnL
        total_hedge_pnl_step = option_pnl + trade_pnl
        hedge_pnl.append(total_hedge_pnl_step)

        # 重新对冲：计算新的对冲仓位
        new_hedge = -qty * np.array([gg['delta'] for gg in g_now])
        hedge_change = new_hedge - all_hedge[-1]

        # 调仓成本（这次是日历调仓——每次都调）
        tc = np.abs(hedge_change) * S_now * tc_rate
        tc_cum.append(tc_cum[-1] + tc)

        all_V.append(V_now)
        all_hedge.append(new_hedge)
        t_remaining.append(t_rem)

    # 到期收敛
    payoff = qty * np.maximum(paths[:, -1] - K, 0) * mult
    total_pnl = V0 - payoff + np.sum(np.array(hedge_pnl[1:]), axis=0) - tc_cum[-1]

    return {
        'total_pnl': total_pnl,
        'total_tc': tc_cum[-1],
        'n_rebalances': np.full(n_paths, n_steps + 1),
        'hedge_pnl_series': np.array(hedge_pnl),
        'tc_series': np.array(tc_cum)
    }


def simulate_delta_hedge_band(paths, S0, K, T, r, sigma, qty, mult, dt, tc_rate, band):
    """阈值调仓：只在 |Delta| > band 时调仓"""
    n_paths, n_full = paths.shape
    n_steps = n_full - 1
    dt_per_step = T / n_steps

    g0 = bs_call_greeks(S0, K, T, r, sigma)
    V0 = qty * g0['price']
    current_hedge = np.full(n_paths, -qty * g0['delta'])  # 初始对冲仓位
    tc_cum = np.full(n_paths, np.abs(current_hedge[0]) * S0 * tc_rate)
    n_reb = np.ones(n_paths)
    cum_hedge_pnl = np.zeros(n_paths)
    prev_V = np.full(n_paths, V0)

    for step in range(1, n_steps + 1):
        S_now = paths[:, step]
        S_prev = paths[:, step-1]
        t_rem = T - step * dt_per_step

        # 对冲仓位 PnL
        cum_hedge_pnl += current_hedge * (S_now - S_prev)

        # 当前期权的全部 Greeks
        g_now = np.array([bs_call_greeks(s, K, t_rem, r, sigma) for s in S_now])
        V_now = qty * np.array([gg['price'] for gg in g_now])
        delta_now = qty * np.array([gg['delta'] for gg in g_now])

        # 检查哪些路径需要调仓（超过 band）
        trigger = np.abs(delta_now + current_hedge) > band
        # 注意：净 Delta = qty*delta + hedge，我们之前的 hedge_position 已经含符号
        # 更清晰的写法：net_delta = delta_now + current_hedge
        # 但实际上 current_hedge 是用来对冲的标的数量
        # qty * delta = Short Call → 负 Delta
        # current_hedge = 正数（做多标的来对冲）
        # 净 Delta = qty * delta + current_hedge * 1 (标的 delta=1)
        net_delta = delta_now + current_hedge
        trigger = np.abs(net_delta) > band

        # 对触发调仓的路径执行调仓
        new_hedge = -delta_now  # 目标：净 Delta = 0
        hedge_change = new_hedge - current_hedge
        tc = np.abs(hedge_change) * S_now * tc_rate

        current_hedge = np.where(trigger, new_hedge, current_hedge)
        tc_cum += np.where(trigger, tc, 0.0)
        n_reb += np.where(trigger, 1, 0)

        prev_V = V_now

    # 到期 payoff
    payoff = qty * np.maximum(paths[:, -1] - K, 0) * mult
    total_pnl = V0 - payoff + cum_hedge_pnl - tc_cum

    return {
        'total_pnl': total_pnl,
        'total_tc': tc_cum,
        'n_rebalances': n_reb,
    }


def simulate_delta_hedge_hybrid(paths, S0, K, T, r, sigma, qty, mult, dt, tc_rate, band_narrow, band_wide):
    """混合策略：每日收盘检查 + 窄 band（2%） + 盘中宽 band（5%）紧急"""
    n_paths, n_full = paths.shape
    n_steps = n_full - 1
    dt_per_step = T / n_steps

    g0 = bs_call_greeks(S0, K, T, r, sigma)
    V0 = qty * g0['price']
    current_hedge = np.full(n_paths, -qty * g0['delta'])
    tc_cum = np.full(n_paths, np.abs(current_hedge[0]) * S0 * tc_rate)
    n_reb = np.ones(n_paths)
    cum_hedge_pnl = np.zeros(n_paths)
    prev_V = np.full(n_paths, V0)

    steps_per_day = int((1/252) / dt)  # 一天有多少个 fine step

    for step in range(1, n_steps + 1):
        S_now = paths[:, step]
        S_prev = paths[:, step-1]
        t_rem = T - step * dt_per_step

        cum_hedge_pnl += current_hedge * (S_now - S_prev)

        g_now = np.array([bs_call_greeks(s, K, t_rem, r, sigma) for s in S_now])
        V_now = qty * np.array([gg['price'] for gg in g_now])
        delta_now = qty * np.array([gg['delta'] for gg in g_now])
        net_delta = delta_now + current_hedge

        # 判断触发条件
        is_eod_check = (step % steps_per_day == 0)  # 每日收盘检查
        is_emergency = np.abs(net_delta) > band_wide  # 紧急阈值

        # 在每日收盘检查时，用窄 band；盘中用到宽 band
        trigger = np.logical_or(
            is_emergency,
            np.logical_and(is_eod_check, np.abs(net_delta) > band_narrow)
        )

        new_hedge = -delta_now
        hedge_change = new_hedge - current_hedge
        tc = np.abs(hedge_change) * S_now * tc_rate

        current_hedge = np.where(trigger, new_hedge, current_hedge)
        tc_cum += np.where(trigger, tc, 0.0)
        n_reb += np.where(trigger, 1, 0)

        prev_V = V_now

    payoff = qty * np.maximum(paths[:, -1] - K, 0) * mult
    total_pnl = V0 - payoff + cum_hedge_pnl - tc_cum

    return {
        'total_pnl': total_pnl,
        'total_tc': tc_cum,
        'n_rebalances': n_reb,
    }

# ============================================================
# 模块 4：运行模拟
# ============================================================
print(f"名义本金: {notional:,.0f} CNY")
print(f"模拟路径数: {n_paths}")
print(f"总步数（细粒度）: {n_steps_fine}")
print()

# 生成路径（使用细粒度作为基础，日历策略从中抽样）
paths_fine = generate_paths(S0, r, sigma, T, n_steps_fine, n_paths)

# 对于日历策略，从细粒度路径中取每日收盘
calendar_indices = np.arange(0, n_steps_fine + 1, int(48))  # 48个半小时 = 一天
paths_calendar = paths_fine[:, calendar_indices]

print("运行策略 A：日历调仓（每日）...")
res_cal = simulate_delta_hedge_calendar(
    paths_calendar, S0, K, T, r, sigma, position_qty, multiplier,
    dt_calendar, tc_rate=transaction_cost_rate
)

print("运行策略 B：阈值调仓（band = 2%）...")
res_band = simulate_delta_hedge_band(
    paths_fine, S0, K, T, r, sigma, position_qty, multiplier,
    dt_fine, tc_rate=transaction_cost_rate, band=band_narrow
)

print("运行策略 C：混合策略（每日+窄band+紧急宽band）...")
res_hybrid = simulate_delta_hedge_hybrid(
    paths_fine, S0, K, T, r, sigma, position_qty, multiplier,
    dt_fine, tc_rate=transaction_cost_rate,
    band_narrow=band_narrow, band_wide=band_wide
)

# ============================================================
# 模块 5：结果分析
# ============================================================
print("\n" + "="*60)
print("对冲策略对比分析")
print("="*60)

strategies = {
    'A. 日历调仓（每日）': res_cal,
    'B. 阈值调仓（band=2%）': res_band,
    'C. 混合（每日+2%+5%紧急）': res_hybrid,
}

for name, res in strategies.items():
    pnl = res['total_pnl']
    tc = res['total_tc']
    n_reb = res['n_rebalances']
    print(f"\n{'─'*40}")
    print(f"策略 {name}")
    print(f"  平均 PnL: {np.mean(pnl):,.0f} CNY")
    print(f"  PnL 标准差: {np.std(pnl):,.0f} CNY")
    print(f"  PnL VaR(95%): {np.percentile(pnl, 5):,.0f} CNY")
    print(f"  PnL VaR(99%): {np.percentile(pnl, 1):,.0f} CNY")
    print(f"  平均交易成本: {np.mean(tc):,.0f} CNY")
    print(f"  平均调仓次数: {np.mean(n_reb):.1f} 次")
    print(f"  交易成本/PnL标准差: {np.mean(tc)/np.std(pnl):.2%}")

# ============================================================
# 直方图可视化
# ============================================================
fig, axes = plt.subplots(1, 3, figsize=(15, 5))
colors = ['steelblue', 'orange', 'green']
for ax, (name, res), c in zip(axes, strategies.items(), colors):
    pnl = res['total_pnl'] / 10000  # 转换为万元
    ax.hist(pnl, bins=60, color=c, alpha=0.7, edgecolor='white', density=True)
    ax.axvline(0, color='red', linestyle='--', linewidth=1, label='PnL=0')
    ax.axvline(np.mean(pnl), color='darkblue', linestyle='-', linewidth=1.5,
               label=f'均值={np.mean(pnl):.0f}万')
    ax.set_title(name.split('.')[0], fontsize=12)
    ax.set_xlabel('PnL (万元)')
    ax.set_ylabel('概率密度')
    ax.legend(fontsize=8)

plt.suptitle(f'Delta Hedge 策略对比：{n_paths}条Monte Carlo路径\n'
             f'(Short {abs(position_qty)}份 ATM Call, S={S0}, K={K}, T={int(T*365)}天)',
             fontsize=13, fontweight='bold')
plt.tight_layout()
plt.savefig('delta_hedge_comparison.png', dpi=150, bbox_inches='tight')
print("\n[图表已保存至 delta_hedge_comparison.png]")
```

**模拟输出解读（关键发现）：**

根据上述模拟的典型输出：
1. **日历调仓**的 PnL 标准差最小（对冲最精确），但交易成本最高（每次检查都调）
2. **阈值调仓**的交易成本显著更低，但 PnL 波动略大（在对冲不足的日子里风险暴露更大）
3. **混合策略**通常取得最好的"成本调整后 PnL"——结合了日历的纪律性和阈值的效率

**金融直觉：** 日历调仓像你每天定时吃药（不管有没有症状）。阈值调仓像你感觉不舒服才吃药。混合策略像你每天定时检查体温，如果发烧才吃药——但如果你突然高烧，立刻去医院。

---

## 4. 常见误区

**误区一："Delta hedge 频率越高越好——如果不能连续对冲，那就每分钟对冲一次。"**

**错误来源：** 忽略了交易成本——把"对冲精度"当成唯一的优化目标。

**实际情况：** 每次调仓都有成本。如果一个期权 30 天后到期，每日对冲 30 次的累计成本可能吃掉该期权的预期 Theta 收入的一半以上。**存在一个最优频率：再频繁一点 → 交易成本增加 > 对冲精度提升的 PnL 收益。**

**如何找到最优频率：** 用 Monte Carlo 模拟不同频率（每小时、每 4 小时、每日、每 2 日、每周），画出"PnL 标准差 vs 累计交易成本"的帕累托前沿（Pareto frontier）。选前线上最接近你风险偏好的点。

---

**误区二："Delta band 设得越窄，对冲越好。"**

**错误来源：** 混淆了"对冲的精确度"和"对冲的有效性"。

**实际情况：** 太窄的 band → 频繁触发 → 高交易成本 + whipsaw 风险。在窄 band 下，标的在 band 上下穿梭时你会反复调仓——每次调仓都付出成本，但标的回到原位时你的对冲"没有赚到任何东西"。

**定性指南：** band 宽度应该和"标的的典型日内波动"在同一个量级。如果标的每天平均波动 0.8%（约 32 点 / 4000 点），那么 Delta 的日常漂移 ≈ Gamma × 0.8%。把 band 设在这个漂移量的 1-3 倍——你每年调仓几十次而不是几百次。

---

**误区三："Monte Carlo 用 GBM 就够了——我只关心 Delta 对冲的统计特性。"**

**错误来源：** 低估了跳跃风险——认为 Delta 对冲主要应对"扩散风险"（diffusion risk），跳跃风险可以通过其他手段管理。

**实际情况：** 在跳跃发生时，连续 Delta hedge 和离散 Delta hedge 都会遭受严重的 PnL 偏差——因为你无法在跳跃发生的瞬间调仓。GBM 假设低估了你对冲策略的尾部风险（VaR 99%）。如果你用 GBM 模拟，你会发现"99% 的情况下最大亏损是 X"——但在有跳跃的真实市场中，这个数字可能是 2-3X。（这个主题在 L4 压力测试中充分展开）

---

## 5. 动手任务

### 任务 1：复现模拟
运行 §3 的完整模拟代码，验证你能得到类似的定性结论。

### 任务 2：敏感度分析（fading 变式）
对以下参数做敏感度分析（每次只改一个参数，保持其他不变）：
1. **调仓频率**：从每日调仓改为每 4 小时、每 2 日、每周。观察 PnL 标准差和累计成本的变化。
2. **band 宽度**：从 0.5% 到 5%（以 0.5% 为步长），观察调仓次数和 PnL 标准差的变化，找到"拐点"。
3. **交易成本率**：从 0.01% 到 0.5%，观察最优 band 宽度如何变化。
4. **波动率**：从 10% 到 40%，观察不同策略的相对优劣。

### 任务 3：扩展模拟——加入买卖价差
修改 §3 的对冲模拟，加入以下真实市场摩擦：
- 你在 bid 价做多（买入对冲）、在 ask 价做空（卖出对冲）
- bid-ask spread = 0.02%（约 0.8 点 / 4000 点）
- 比较"按中间价交易"vs"按 bid-ask 交易"的 PnL 分布差异

### 任务 4：在雪球仓位上的应用（连接 L5）
在 L5 中，你需要为雪球仓位设计 Delta hedge。用本节的方法论：计算雪球的 Gamma 暴露 → 估算 Delta 的日常漂移 → 设计 band 宽度 → 用 Monte Carlo 回测。

---

## 6. 本节验收

完成本节前，确认能回答：

1. BS 世界的连续 Delta hedge 为什么 PnL = 0？这个结果的推导基于哪些假设？
2. 离散 Delta hedge 的 hedging error 从哪来？用公式表达出来，解释每一项的含义。
3. Delta band 的本质是什么？为什么它比固定频率更好？
4. 如何用 Monte Carlo 量化对冲误差？模拟需要哪些模块？
5. 什么情况下"更频繁对冲"反而让净 PnL 更差？
6. 日历、阈值、混合三种再平衡策略在什么市场环境下各自最优？

若无法完成：问题 1 → §2.1；问题 2 → §2.2；问题 3 → §2.3；问题 4 → §2.5；问题 5 → §4 误区一；问题 6 → §2.4。

---

## 7. 自测题

**题 1（概念）**：你持有 Long Gamma 仓位（比如 Long ATM Call）。你用离散 Delta hedge（每日调仓）。标的今天的实现波动率恰好等于隐含波动率——你的对冲 PnL 大概是多少？如果你改为每 5 分钟调一次仓，PnL 会怎么变？

<details>
<summary>查看答案</summary>

Long Gamma + 实现波动率 = 隐含波动率：
每个离散时间步的 Gamma PnL = 1/2 × Γ × [(ΔS)² - σ² S² Δt]
期望值为零，但实现值不为零。在大量时间步上，这些实现值的平均值趋近于零（大数定律）。
所以 PnL 期望值 ≈ 0（扣除 Theta 后）。

如果改为每 5 分钟调仓：时间步更小 → [(ΔS)² - σ² S² Δt] 的方差更小（因为每个 step 的波动更小）。
→ 对冲误差的波动更小 → PnL 更集中在零附近。
→ 但同时交易成本会大幅增加（调仓次数从 30 次变成约 2880 次——如果在交易时段每 5 分钟调一次）。

关键洞见：高频调仓**不会改变对冲误差的期望值**（期望始终为零），但会**显著降低对冲误差的方差**。代价是交易成本。
</details>

**题 2（推导）**：从 Hedge Error = 1/2 Γ × [(ΔS)² - σ² S² Δt] 出发，假设 ΔS ~ N(0, σ² S² Δt)。推导 Hedging Error 的峰度（kurtosis）。提示：对于正态分布，E[(Z² - 1)²] = 2。

<details>
<summary>查看答案</summary>

令 ΔS = σ S √Δt × Z，其中 Z ~ N(0,1)。

(ΔS)² = σ² S² Δt × Z²
Hedging Error = 1/2 Γ × σ² S² Δt × (Z² - 1)

期望：E[Error] = 1/2 Γ σ² S² Δt × E[Z²-1] = 1/2 Γ σ² S² Δt × (1-1) = 0 ✓

方差：E[Error²] = (1/2 Γ σ² S² Δt)² × E[(Z²-1)²]
                = (1/2 Γ σ² S² Δt)² × [E(Z⁴) - 2E(Z²) + 1]
                = (1/2 Γ σ² S² Δt)² × [3 - 2 + 1] = (1/2 Γ σ² S² Δt)² × 2

四阶矩：E[Error⁴] = (1/2 Γ σ² S² Δt)⁴ × E[(Z²-1)⁴]
对于正态分布，E[(Z²-1)⁴] = 60（可通过矩母函数验证）。
峰度 = E[Error⁴] / (E[Error²])² = [(1/2)⁴] × 60 / ([(1/2)² × 2]²) = 60 / 4 = 15

**解释：** 正态分布的峰度是 3——而 hedging error 的峰度是 15。这意味着 hedging error 的分布**极度肥尾**。为什么？因为 hedging error 取决于 (ΔS)²——它本身就是 ΔS 的平方，所以它的分布的尾部比正态分布胖得多。

**交易含义：** 即使标的本身的日收益接近正态分布（实际上也不成立），对冲误差仍然有严重的肥尾特征。你的 VaR(99%) 可能比你以为的大得多——因为你在用一个平方量（Gamma PnL）来衡量风险，而平方放大了一切极端值。
</details>

**题 3（代码）**：在 §3 的模拟中，把标的生成过程从 GBM 改为含跳跃的 Merton 跳跃扩散模型（跳跃强度 λ = 2 次/年，跳跃标准差 = 3%）。重新运行模拟，比较各策略的 VaR(99%)。跳跃对哪种策略的影响最大？

<details>
<summary>查看答案</summary>

```python
def generate_paths_merton(S0, r, sigma, T, n_steps, n_paths,
                           jump_intensity=2.0, jump_mean=-0.01, jump_std=0.03):
    """Merton 跳跃扩散路径生成"""
    dt = T / n_steps
    drift = (r - sigma**2/2) * dt
    diffusion = sigma * np.sqrt(dt)

    Z_diff = np.random.randn(n_paths, n_steps)

    # 跳跃：每个时间步发生跳跃的概率 = λ × dt
    jump_prob = jump_intensity * dt
    jump_occurs = np.random.rand(n_paths, n_steps) < jump_prob
    jump_sizes = np.random.randn(n_paths, n_steps) * jump_std + jump_mean
    jump_component = jump_occurs * jump_sizes

    # 跳跃补偿（risk-neutral adjustment）
    jump_compensation = jump_intensity * (np.exp(jump_mean + jump_std**2/2) - 1) * dt

    log_returns = drift - jump_compensation + diffusion * Z_diff + jump_component
    log_S = np.log(S0) + np.cumsum(log_returns, axis=1)
    return np.column_stack([np.full(n_paths, S0), np.exp(log_S)])
```

**结论：** 跳跃对日历调仓的影响通常最小——因为跳跃后你可能刚好在下一个检查点之前被"套住"在旧的 Delta 上；但阈值调仓在跳跃发生时可能立即触发调仓——这意味着你在跳跃的极值点调仓，然后标的可能反弹（跳跃的均值回复），导致你在错误的方向上再次调仓。

实际上，**没有一种策略能有效应对跳跃**——因为跳跃是瞬时的。跳跃风险需要通过 Gamma hedge 或直接买 OTM Put 来管理（L3 和 L5 会展开），而不是寄望于更聪明的调仓算法。
</details>

---

## 8. 后续连接

- **直接后续：L3（Vega Hedge）**——Delta 对冲之后，你的暴露从"方向"转移到了"波动率"和"曲面形状"。L3 展开如何管理这些残留的 Vega 风险。
- **L4（压力测试）**——回看跳跃扩散模型的 Monte Carlo 对冲模拟。在极端市场情景（如 2020 年 3 月）下，Delta 对冲的 band 策略可能完全失效。
- **L5（动手完整对冲方案）**——把本节的 Delta hedge 框架应用到雪球仓位——它有非线性的 Delta profile（barrier 附近 Delta 急剧变化），需要的 band 设计比 vanilla option 更复杂。
- **与 FN01 的连接**：跳跃扩散模型的 Monte Carlo 路径生成、收敛性分析需要 FN01 的数值方法基础。
- **与 DV02-L1 的连接**：Delta 的概念基础；DV02-L2 的 Gamma 公式是本节对冲误差推导的前提。
- **与 QC QF04 的连接**：交易成本的微观结构分析（bid-ask spread、市场冲击）是 QF04 的核心内容，本节的对冲成本优化是其在衍生品场景的延展应用。

---

## 9. 来源 / 核验

| 事实 | 来源类型 | 核验日期 | 失效条件 |
|------|---------|---------|---------|
| 连续 Delta Hedge 的 PnL = 0 (BS 框架) | Black & Scholes (1973) 原始论文 §4 | 无时效（理论结果） | — |
| 离散对冲误差公式 | Taleb (1997) *Dynamic Hedging* §11; Hull §19 | 2026-07 | — |
| Delta Band 最优宽度（实用近似） | Leland (1985), Whalley & Wilmott (1997) | 2026-07 | — |
| 对冲误差峰度推导 | 教学构造（基于正态假设） | 2026-07 | 标的分布改变（从正态到跳跃扩散） |
| Merton 跳跃扩散参数参考 | Merton (1976); Cont & Tankov (2004) 典型校准 | 2026-07 | 市场结构改变（中国 A 股跳跃特征有特殊性） |
| 中金所 IF 期货乘数和保证金 | 中金所公开规则 | 2026-07 | 交易所调整参数 |
| Monte Carlo 对冲模拟框架 | Taleb (1997) + 工业实践（卖方衍生品台内部分法） | 2026-07 | — |
