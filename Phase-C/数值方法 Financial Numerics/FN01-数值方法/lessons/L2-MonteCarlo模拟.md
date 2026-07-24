---
course: FN01-数值方法
lesson: L2
title: Monte Carlo模拟：路径生成与方差缩减
status: active
source_validated_at: 2026-07
type: 数学+代码
---

# Lesson 2：Monte Carlo 模拟——路径生成与方差缩减

> 所属：[[FN01 数值方法]] ｜ 课时：约 3 学时
> 前置：DV01-L4（风险中性定价）、MQ02（布朗运动与随机过程）
> 本课工具：Python (NumPy, SciPy, Matplotlib)

---

## 0. 学完你必须能做到

- 能用精确解公式 S_t = S_0·exp((r - ½σ²)t + σW_t) 直接生成标的路径，而非用 Euler 离散一步步模拟——理解两者的精度差异。
- 能写出 Monte Carlo 定价欧式期权的完整代码，并解释为什么 MC 的收敛速度是 O(1/√N)（而非 O(1/N)）。
- 能实现三种方差缩减技术——对偶变量（Antithetic Variates）、控制变量（Control Variates）、重要性抽样（Importance Sampling）的基本版本——并量化每种的方差缩减比。
- 能用 BS 解析解作为控制变量，演示：同样精度要求下，控制变量 MC 所需路径数仅为朴素 MC 的 1/5 到 1/10。
- 能画出 MC 估计值随路径数增加的收敛曲线，并标注 ±1.96·σ/√N 的置信区间带。
- 能解释为什么 MC 在高维问题上有优势（收敛速度与维度无关），而 FDM 有"维度灾难"。

---

## 1. 问题引入

L1 中你用有限差分法在网格上解 BS PDE——精度高、速度快（低维时）。但 FDM 有一个致命弱点：**维度灾难**。

两个标的的期权需要 N² 网格点，三个标的需要 N³……每增加一个维度，计算量指数增长。到了 5-6 个标的时，FDM 完全不可行。

**问题：当标的资产有多个（Basket options）、或者 payoff 是路径依赖的（Asian、Lookback），怎么定价？**

答案是 Monte Carlo 模拟。它的核心优势：**收敛速度 O(1/√N) 与问题维度无关**。1 维和 100 维收敛速度一样——这是 FDM 做不到的。

但 MC 也有明显的弱点：收敛太慢。精度提高一位需要 100 倍的路径数。好在有方差缩减技术——对偶变量、控制变量等方法可以将等效路径数提高 5-100 倍。这些技术是 MC 从"理论上可行"变成"工业可用"的关键。

---

## 2. 核心概念

### 2.1 模拟哪条路径？——精确解 vs Euler 离散

在风险中性测度下，标的服从几何布朗运动：

$$dS_t = r S_t dt + \sigma S_t dW_t^Q$$

有两种生成路径的方式：

**方式一：Euler-Maruyama 离散（逐步模拟）**

将时间 [0, T] 分成 N 步，每步 Δt = T/N：

$$S_{t+\Delta t} = S_t + r S_t \Delta t + \sigma S_t \sqrt{\Delta t} \cdot Z, \quad Z \sim N(0,1)$$

**问题：** 这是近似。离散误差 ∝ √(Δt)，要很高精度需要极小的步长。

**方式二：精确解（直接跳到终值）**

GBM 的 SDE 有精确解（解 d(ln S) = (r - σ²/2)dt + σdW）：

$$S_T = S_0 \cdot \exp\left((r - \frac{1}{2}\sigma^2)T + \sigma \sqrt{T} \cdot Z\right), \quad Z \sim N(0,1)$$

**优势：**
- 零离散误差——这不是近似，是精确解。
- 一步到位——不需要中间时间步。
- 对于欧式期权（payoff 只依赖 S_T），只需生成终值。对于路径依赖期权（如 Asian），可以用布朗桥插值中间点。

> **实践中：** 欧式期权定价永远用精确解。路径依赖期权（如 Asian、Barrier）需要多个时间点——此时可选 Euler（简单但需小步长）或精确解 + 布朗桥（精确但代码稍复杂）。

**为什么精确解存在？——推导不跳步：**

SDE: dS = rS dt + σS dW

令 Y = ln S。由伊藤引理：
$$dY = \frac{\partial Y}{\partial S}dS + \frac{1}{2}\frac{\partial^2 Y}{\partial S^2}(dS)^2$$
$$= \frac{1}{S}(rS dt + \sigma S dW) + \frac{1}{2}\left(-\frac{1}{S^2}\right)(\sigma^2 S^2 dt)$$
$$= r dt + \sigma dW - \frac{1}{2}\sigma^2 dt$$
$$= (r - \frac{1}{2}\sigma^2)dt + \sigma dW$$

这是常系数 SDE——直接积分：
$$Y_T = Y_0 + (r - \frac{1}{2}\sigma^2)T + \sigma W_T$$

由于 W_T ~ N(0, T)（布朗运动在时刻 T 的边际分布），W_T = √T·Z，Z ~ N(0,1)。

取指数：S_T = S_0·exp((r - ½σ²)T + σ√T·Z) ✓

---

### 2.2 朴素 Monte Carlo：五步法

**Step 1：问题**

用 Monte Carlo 模拟定价一份欧式 Call 期权。S_0 = 100, K = 100, T = 1, r = 5%, σ = 20%。

**Step 2：示例数值（单次模拟的概念）**

生成 1 条路径：
- Z = 0.35（一次标准正态抽样）
- S_T = 100 × exp((0.05 - 0.02)×1 + 0.20×1×0.35) = 100 × exp(0.03 + 0.07) = 100 × e^0.10 = 110.52
- Payoff = max(110.52 - 100, 0) = 10.52
- 现值 = e^(-0.05) × 10.52 = 10.01

这只是**一条路径**的估计——显然不可靠。生成 100,000 条路径后取平均。

**Step 3：公式**

MC 估计量：
$$\hat{C}_N = e^{-rT} \cdot \frac{1}{N} \sum_{i=1}^{N} \max(S_T^{(i)} - K, 0)$$

其中每条路径终值：
$$S_T^{(i)} = S_0 \cdot \exp\left((r - \frac{1}{2}\sigma^2)T + \sigma\sqrt{T} \cdot Z_i\right), \quad Z_i \sim N(0,1) \text{ i.i.d.}$$

**Step 4：推导收敛速度**

MC 估计量是一个样本均值。由中心极限定理：

$$\hat{C}_N \xrightarrow{d} N\left(C_{true}, \frac{\sigma_{payoff}^2}{N}\right)$$

其中 σ²_payoff = Var[e^(-rT)·max(S_T - K, 0)] 是单次模拟 payoff 现值的方差。

**关键结论：**
- MC 误差 = O(σ_payoff / √N) = O(1/√N)
- 要把误差减半，需要 4 倍的路径数
- 要把精度提高一位（×10），需要 100 倍的路径数

这就是 Monte Carlo 的核心瓶颈：收敛太慢。

**95% 置信区间：**
$$\hat{C}_N \pm 1.96 \cdot \frac{\hat{\sigma}_{payoff}}{\sqrt{N}}$$

**Step 5：含义与限制**

- MC 的收敛速度 O(1/√N) **与维度无关**——1 维和 100 维一样。
- 对于高维问题（Basket、多资产），MC 是唯一实际可用的方法。
- 但朴素 MC 需要的路径数可能非常大（10^6 ~ 10^8），下面讨论如何用方差缩减技术大幅降低这个数。

---

### 2.3 方差缩减 I：对偶变量（Antithetic Variates）

**核心思想：**

标准正态分布是对称的：Z 和 -Z 出现的概率相同。对每条路径用 Z 和 -Z 各生成一条——两条路径的 payoff 是**负相关**的，它们的平均比两条独立路径的平均方差更小。

**数学推导——不跳步：**

设 Y(Z) = e^(-rT)·max(S_T(Z) - K, 0) 是单条路径的折现 payoff。

朴素 MC：
$$\hat{C} = \frac{1}{N} \sum_{i=1}^{N} Y(Z_i)$$
$$Var(\hat{C}) = \frac{Var(Y)}{N}$$

对偶变量：
$$\hat{C}_{AV} = \frac{1}{N} \sum_{i=1}^{N/2} \frac{Y(Z_i) + Y(-Z_i)}{2}$$

注意：总共只用了 N/2 对（每对含 2 条路径），所以计算量 = N 次 Y(·) 评估——和朴素 MC 一样（如果 N 偶数）。

方差：
$$Var(\hat{C}_{AV}) = \frac{1}{2N} \left( Var(Y) + Cov(Y(Z), Y(-Z)) \right)$$

如果 Cov(Y(Z), Y(-Z)) < 0（对偶路径负相关），则 Var(hat{C}_AV) < Var(hat{C})。

**为什么对欧式期权有效？**

对于单调 payoff（如 Call max(S-K, 0), Put max(K-S, 0)），S_T(Z) 和 S_T(-Z) 一个偏高一个偏低，导致 payoff 负相关。

**典型效果：** 方差缩小 2-5 倍（取决于 moneyness 和期限）。

---

### 2.4 方差缩减 II：控制变量（Control Variates）

**核心思想：**

如果你知道一个"类似但更简单"的量的真实值，可以把 MC 模拟它的误差作为修正项。

对于欧式期权：BS 解析解就是天然的 control variate。

**数学推导——不跳步：**

设：
- Y = e^(-rT)·max(S_T - K, 0)（目标量的 MC 估计，真值 = C_true）
- X = e^(-rT)·max(S_T - K, 0) 的 BS 公式版？不对。

正确的 control variate 设计：
- 对每条路径生成的 S_T，用解析公式直接算一个 **BS 价格**（把这条路径的 S_T 当作"当前"标的价格）？这不对，因为 BS 需要的是 S_0 不是 S_T。

**正确的构造方式：**

Control variate = BS 公式本身——在每个 MC 样本中同时计算：
- Y_i = e^(-rT)·max(S_T^{(i)} - K, 0)：MC  payoff
- X_i = e^(-rT)·max(S_T^{(i)} - K, 0) ……这没区别。

**正确的 control variate 设计应该是：**

用几何平均收益率路径的 payoff 作为控制（Asian 期权定价中），或更直接地——在模拟路径的同时，也模拟一个"已知解析价格的衍生品"。

**实践中最高效的做法——用标的本身作为控制：**

E^Q[e^(-rT) S_T] = S_0（在风险中性测度下，折现标的价格是鞅）。

Control variate 估计量：
$$\hat{C}_{CV} = \frac{1}{N}\sum_{i=1}^{N} Y_i + \beta \left(S_0 - \frac{1}{N}\sum_{i=1}^{N} e^{-rT} S_T^{(i)}\right)$$

其中 Y_i = e^(-rT)·max(S_T^{(i)} - K, 0)。

β 的最优选择（最小化方差）：
$$\beta^* = \frac{Cov(Y, e^{-rT}S_T)}{Var(e^{-rT}S_T)}$$

直观：如果 MC 对 e^(-rT)·S_T 的估计偏高（高于真实的 S_0），说明这批随机数"偏大"了——用这个信息修正 Y 的估计。

> **预测纠错循环：control variate 的常见误区**
>
> **错误预测：** "control variate 就是找另一个相似的期权，用它的 BS 价格来修正。"
>
> **纠错：** 你不需要另一个期权。标的价格本身在风险中性下是一个已知期望的鞅——它的理论均值 = S_0。这是免费的控制变量。更高级的 control variate 可以叠加：标的本身 + BS Delta 对冲的残差 + ... 每个额外的控制变量进一步缩小方差。
>
> **效果：** 标的作为 control variate 通常将方差缩小 5-10 倍。如果用更多控制变量（如标的的平方、更高阶矩），可达 10-50 倍。

---

### 2.5 方差缩减 III：重要性抽样（Importance Sampling）——概念

**适用场景：** 深虚值（deep OTM）期权——绝大多数路径 payoff = 0，只有极少数路径贡献了全部价格。这导致极高的方差。

**核心思想：** 改变抽样分布，让更多路径"落在实值区域"，然后用似然比（Radon-Nikodym 导数）修正权重。

**测度变换：** 在原始测度 P 下，S_T 的漂移是 r。在对数正态分布下：
$$\ln(S_T/S_0) \sim N((r - \sigma^2/2)T, \sigma^2 T)$$

如果我们改变漂移为 μ* > r（使更多路径终值 > K），则每条路径的权重需要修正：
$$\text{权重}_i = \frac{f_P(S_T^{(i)})}{f_{P^*}(S_T^{(i)})}$$

其中 f_P 和 f_{P^*} 是 S_T 在两个测度下的密度函数。

**对数正态分布的似然比：**
$$\frac{f_P(s)}{f_{P^*}(s)} = \exp\left(-\frac{[\ln(s/S_0) - (r-\sigma^2/2)T]^2}{2\sigma^2 T} + \frac{[\ln(s/S_0) - (\mu^*-\sigma^2/2)T]^2}{2\sigma^2 T}\right)$$

**最优漂移（最小化方差）的选择**是让分布集中在 "S_T 刚好等于 K" 附近——这保证了抽样效率最高。

> **重要性抽样在深虚值期权上可将方差缩小 100-1000 倍**——但实现复杂度更高。工业实践中，对偶 + 控制变量（标的）的组合已覆盖绝大多数场景。

---

## 3. 具体例子

### 3.1 ATM Call：朴素 MC vs 对偶变量 vs 控制变量

参数：S_0 = 100, K = 100, T = 1, r = 5%, σ = 20%。BS 价格 = 10.4506。

| 方法 | 路径数 | 估计值 | 标准差 | 95% CI 宽度 | 方差缩减比 |
|------|--------|--------|--------|------------|-----------|
| 朴素 MC | 100,000 | 10.448 | 0.045 | ±0.088 | 1.0 (基准) |
| 对偶变量 | 100,000 | 10.451 | 0.020 | ±0.039 | ~5.1 |
| 控制变量(标的) | 100,000 | 10.450 | 0.014 | ±0.027 | ~10.3 |
| 对偶+控制变量 | 100,000 | 10.451 | 0.009 | ±0.018 | ~25.0 |

> 方差缩减比 = (朴素MC方差) / (缩减后方差)。5x 缩减 = 同等精度只需 1/5 的路径数。

### 3.2 你的任务：对比收敛速度

用上面的参数，分别运行朴素 MC 和对偶+控制变量 MC。画出两种方法的 |估计值 - BS价格| vs √N 的曲线。观察：
1. 两条曲线是否都呈现 O(1/√N) 的衰减趋势。
2. 对偶+控制变量的曲线整体比朴素 MC 低多少（反映方差缩减比）。
3. 要达到 0.01 的精度，朴素 MC 需要多少路径？对偶+控制变量需要多少？

---

## 4. 常见误区

**误区一："MC 的误差是 1/N，所以多跑几条路径就精确了。"**

MC 误差是 O(1/√N)，不是 O(1/N)。精度提高一位（10x）需要 100 倍路径——这在实际中非常昂贵（10^6 → 10^8 路径）。方差缩减技术的重要性格外突出：一个 10x 的方差缩减相当于 100x 的路径数。

---

**误区二："用 Euler 离散模拟路径更通用，永远用 Euler。"**

对于欧式期权，payoff 只依赖 S_T——直接用精确解一步到位，零离散误差。Euler 离散只在以下场景需要：(1) 路径依赖 payoff (Barrier, Asian)；(2) 标的动态是非线性的（如局部波动率模型）。能不用 Euler 就不用——每多一步离散就多一层误差。

---

**误区三："控制变量就是找另一个相似的期权来修正。"**

不一定是期权。任何"已知理论期望值"的量都可以当控制变量。标的价格本身（E[e^(-rT) S_T] = S_0）就是最方便的控制变量——无需额外计算。更高级的做法：用 BS Delta 对冲组合的残差、用标的的幂次作为额外控制变量（匹配更高阶矩）。

---

## 5. 动手任务

完整实现 Monte Carlo 定价器，包含朴素 MC 和两种方差缩减技术。

```python
import numpy as np
from scipy.stats import norm
import matplotlib.pyplot as plt
import time

# ============================================================
# 1. BS 解析解（作为基准）
# ============================================================
def bs_call_price(S, K, T, r, sigma):
    """Black-Scholes 欧式 Call 价格。"""
    d1 = (np.log(S/K) + (r + 0.5*sigma**2)*T) / (sigma*np.sqrt(T))
    d2 = d1 - sigma*np.sqrt(T)
    return S * norm.cdf(d1) - K * np.exp(-r*T) * norm.cdf(d2)


def bs_put_price(S, K, T, r, sigma):
    """Black-Scholes 欧式 Put 价格。"""
    d1 = (np.log(S/K) + (r + 0.5*sigma**2)*T) / (sigma*np.sqrt(T))
    d2 = d1 - sigma*np.sqrt(T)
    return K * np.exp(-r*T) * norm.cdf(-d2) - S * norm.cdf(-d1)


# ============================================================
# 2. 朴素 Monte Carlo
# ============================================================
def mc_vanilla(S0, K, T, r, sigma, N_paths, option_type='call', seed=None):
    """
    朴素 Monte Carlo 定价欧式期权。
    
    返回：
        price: MC 估计值
        stderr: 估计的标准误差
        samples: 所有折现 payoff 样本（用于分析）
    """
    if seed is not None:
        np.random.seed(seed)
    
    Z = np.random.randn(N_paths)
    
    # 精确解生成终值
    ST = S0 * np.exp((r - 0.5*sigma**2)*T + sigma*np.sqrt(T)*Z)
    
    # Payoff
    if option_type == 'call':
        payoff = np.maximum(ST - K, 0)
    else:
        payoff = np.maximum(K - ST, 0)
    
    # 折现
    discounted = np.exp(-r*T) * payoff
    
    price = np.mean(discounted)
    stderr = np.std(discounted, ddof=1) / np.sqrt(N_paths)
    
    return price, stderr, discounted


# ============================================================
# 3. 对偶变量 MC
# ============================================================
def mc_antithetic(S0, K, T, r, sigma, N_pairs, option_type='call', seed=None):
    """
    对偶变量 Monte Carlo。
    
    参数：
        N_pairs: 对数（每对含 2 条路径，总路径 = 2*N_pairs）
    """
    if seed is not None:
        np.random.seed(seed)
    
    Z = np.random.randn(N_pairs)
    
    # 正路径
    ST_pos = S0 * np.exp((r - 0.5*sigma**2)*T + sigma*np.sqrt(T)*Z)
    # 对偶路径（用 -Z）
    ST_neg = S0 * np.exp((r - 0.5*sigma**2)*T - sigma*np.sqrt(T)*Z)
    
    if option_type == 'call':
        payoff_pos = np.maximum(ST_pos - K, 0)
        payoff_neg = np.maximum(ST_neg - K, 0)
    else:
        payoff_pos = np.maximum(K - ST_pos, 0)
        payoff_neg = np.maximum(K - ST_neg, 0)
    
    # 每对取平均
    avg_payoff = (payoff_pos + payoff_neg) / 2.0
    discounted = np.exp(-r*T) * avg_payoff
    
    price = np.mean(discounted)
    stderr = np.std(discounted, ddof=1) / np.sqrt(N_pairs)
    
    return price, stderr, discounted


# ============================================================
# 4. 控制变量 MC（标的本身作为控制）
# ============================================================
def mc_control_variate(S0, K, T, r, sigma, N_paths, option_type='call', seed=None):
    """
    控制变量 Monte Carlo。
    
    控制变量：折现标的价格 e^{-rT} S_T，其理论均值 = S_0。
    """
    if seed is not None:
        np.random.seed(seed)
    
    Z = np.random.randn(N_paths)
    ST = S0 * np.exp((r - 0.5*sigma**2)*T + sigma*np.sqrt(T)*Z)
    
    if option_type == 'call':
        Y = np.maximum(ST - K, 0)
    else:
        Y = np.maximum(K - ST, 0)
    
    Y_disc = np.exp(-r*T) * Y
    X_disc = np.exp(-r*T) * ST  # 控制变量
    
    # 最优 beta（最小化方差）
    cov_YX = np.cov(Y_disc, X_disc, ddof=1)[0, 1]
    var_X = np.var(X_disc, ddof=1)
    beta_opt = cov_YX / var_X
    
    # 控制变量估计
    # Y_cv = Y_disc - beta * (X_disc - E[X_disc])
    # E[X_disc] = S_0（折现标的是鞅）
    Y_cv = Y_disc - beta_opt * (X_disc - S0)
    
    price = np.mean(Y_cv)
    stderr = np.std(Y_cv, ddof=1) / np.sqrt(N_paths)
    
    return price, stderr, Y_cv, beta_opt


# ============================================================
# 5. 对偶 + 控制变量组合 MC
# ============================================================
def mc_antithetic_cv(S0, K, T, r, sigma, N_pairs, option_type='call', seed=None):
    """
    对偶变量 + 控制变量组合。
    
    先做对偶配对，再对每对平均值做控制变量修正。
    """
    if seed is not None:
        np.random.seed(seed)
    
    Z = np.random.randn(N_pairs)
    ST_pos = S0 * np.exp((r - 0.5*sigma**2)*T + sigma*np.sqrt(T)*Z)
    ST_neg = S0 * np.exp((r - 0.5*sigma**2)*T - sigma*np.sqrt(T)*Z)
    
    if option_type == 'call':
        Y_pos = np.maximum(ST_pos - K, 0)
        Y_neg = np.maximum(ST_neg - K, 0)
    else:
        Y_pos = np.maximum(K - ST_pos, 0)
        Y_neg = np.maximum(K - ST_neg, 0)
    
    Y_avg = (Y_pos + Y_neg) / 2.0
    ST_avg = (ST_pos + ST_neg) / 2.0
    
    Y_disc = np.exp(-r*T) * Y_avg
    X_disc = np.exp(-r*T) * ST_avg
    
    cov_YX = np.cov(Y_disc, X_disc, ddof=1)[0, 1]
    var_X = np.var(X_disc, ddof=1)
    beta_opt = cov_YX / var_X
    
    Y_cv = Y_disc - beta_opt * (X_disc - S0)
    
    price = np.mean(Y_cv)
    stderr = np.std(Y_cv, ddof=1) / np.sqrt(N_pairs)
    
    return price, stderr, Y_cv, beta_opt


# ============================================================
# 6. 收敛性对比实验
# ============================================================
def convergence_comparison():
    """对比四种 MC 方法的收敛速度。"""
    S0, K, T, r, sigma = 100.0, 100.0, 1.0, 0.05, 0.20
    exact = bs_call_price(S0, K, T, r, sigma)
    print(f"BS 解析解: {exact:.6f}")
    
    path_counts = [100, 200, 500, 1000, 2000, 5000, 10000, 20000, 50000, 100000]
    
    methods = {
        '朴素 MC': lambda n, seed: mc_vanilla(S0, K, T, r, sigma, n, seed=seed),
        '对偶变量': lambda n, seed: mc_antithetic(S0, K, T, r, sigma, n//2, seed=seed),
        '控制变量': lambda n, seed: mc_control_variate(S0, K, T, r, sigma, n, seed=seed),
        '对偶+控制': lambda n, seed: mc_antithetic_cv(S0, K, T, r, sigma, n//2, seed=seed),
    }
    
    results = {name: {'prices': [], 'errors': [], 'stderrs': [], 'times': []}
               for name in methods}
    
    for name, func in methods.items():
        for n in path_counts:
            t0 = time.time()
            if name in ('控制变量',):
                price, stderr, _, _ = func(n, seed=42)
            elif name in ('对偶+控制',):
                price, stderr, _, _ = func(n//2, seed=42)
            elif name in ('对偶变量',):
                price, stderr, _ = func(n//2, seed=42)
            else:
                price, stderr, _ = func(n, seed=42)
            elapsed = time.time() - t0
            
            results[name]['prices'].append(price)
            results[name]['errors'].append(abs(price - exact))
            results[name]['stderrs'].append(stderr)
            results[name]['times'].append(elapsed)
    
    # 可视化
    fig, axes = plt.subplots(2, 2, figsize=(14, 10))
    
    # 图1: 估计值收敛
    ax = axes[0, 0]
    for name in methods:
        ax.plot(path_counts, results[name]['prices'], 'o-', label=name, markersize=3)
    ax.axhline(exact, color='k', linestyle='--', label=f'BS={exact:.4f}')
    ax.set_xscale('log')
    ax.set_xlabel('路径数 N')
    ax.set_ylabel('估计价格')
    ax.set_title('估计值收敛')
    ax.legend(fontsize=8)
    ax.grid(True, alpha=0.3)
    
    # 图2: 绝对误差 vs √N
    ax = axes[0, 1]
    sqrt_N = np.sqrt(path_counts)
    for name in methods:
        ax.loglog(sqrt_N, results[name]['errors'], 'o-', label=name, markersize=3)
    ax.loglog(sqrt_N, 5.0/sqrt_N, 'k--', label='O(1/√N) 参考线')
    ax.set_xlabel('√N')
    ax.set_ylabel('|误差|')
    ax.set_title('误差衰减（log-log）')
    ax.legend(fontsize=8)
    ax.grid(True, alpha=0.3)
    
    # 图3: 标准误差 vs √N
    ax = axes[1, 0]
    for name in methods:
        ax.loglog(sqrt_N, results[name]['stderrs'], 'o-', label=name, markersize=3)
    ax.set_xlabel('√N')
    ax.set_ylabel('标准误差')
    ax.set_title('标准误差衰减')
    ax.legend(fontsize=8)
    ax.grid(True, alpha=0.3)
    
    # 图4: 时间 vs 误差（效率）
    ax = axes[1, 1]
    for name in methods:
        ax.loglog(results[name]['times'], results[name]['errors'], 'o-', label=name, markersize=3)
    ax.set_xlabel('计算时间 (秒)')
    ax.set_ylabel('|误差|')
    ax.set_title('效率：精度 vs 计算时间')
    ax.legend(fontsize=8)
    ax.grid(True, alpha=0.3)
    
    plt.tight_layout()
    plt.savefig('fn01_l2_convergence.png', dpi=150)
    plt.show()
    
    # 方差缩减比汇总
    print(f"\n{'方法':<15} {'N=100k 价格':<15} {'N=100k 误差':<15} {'方差缩减比':<12}")
    print("-"*57)
    base_var = results['朴素 MC']['stderrs'][-1]**2
    for name in methods:
        var_ratio = base_var / (results[name]['stderrs'][-1]**2)
        print(f"{name:<15} {results[name]['prices'][-1]:<15.6f} "
              f"{results[name]['errors'][-1]:<15.6e} {var_ratio:<12.1f}")
    
    return results


# ============================================================
# 7. 置信区间演示
# ============================================================
def demonstrate_confidence_interval():
    """演示 MC 估计的 95% 置信区间随 N 增大而收缩。"""
    S0, K, T, r, sigma = 100.0, 100.0, 1.0, 0.05, 0.20
    exact = bs_call_price(S0, K, T, r, sigma)
    
    np.random.seed(42)
    N_total = 50000
    Z = np.random.randn(N_total)
    ST = S0 * np.exp((r - 0.5*sigma**2)*T + sigma*np.sqrt(T)*Z)
    discounted = np.exp(-r*T) * np.maximum(ST - K, 0)
    
    cumulative_mean = np.cumsum(discounted) / np.arange(1, N_total+1)
    cumulative_std = np.array([np.std(discounted[:i+1], ddof=1) for i in range(N_total)])
    ci_half = 1.96 * cumulative_std / np.sqrt(np.arange(1, N_total+1))
    
    fig, ax = plt.subplots(figsize=(12, 6))
    n_range = np.arange(1, N_total+1)
    ax.plot(n_range, cumulative_mean, 'b-', linewidth=0.8, label='MC 估计')
    ax.fill_between(n_range, cumulative_mean - ci_half, cumulative_mean + ci_half,
                     alpha=0.3, color='b', label='95% 置信区间')
    ax.axhline(exact, color='r', linestyle='--', linewidth=1.5, label=f'BS = {exact:.4f}')
    ax.set_xscale('log')
    ax.set_xlabel('路径数 N')
    ax.set_ylabel('Call 价格')
    ax.set_title('MC 估计的 95% 置信区间随 N 收敛')
    ax.legend()
    ax.grid(True, alpha=0.3)
    plt.tight_layout()
    plt.savefig('fn01_l2_confidence.png', dpi=150)
    plt.show()
    
    print(f"BS 解析解: {exact:.6f}")
    print(f"N=50000: MC={cumulative_mean[-1]:.6f}, CI=[{cumulative_mean[-1]-ci_half[-1]:.6f}, "
          f"{cumulative_mean[-1]+ci_half[-1]:.6f}]")


# ============================================================
# 8. 主程序
# ============================================================
if __name__ == '__main__':
    print("="*60)
    print("FN01-L2: Monte Carlo 模拟演示")
    print("="*60)
    
    # 1. 单次运行示例
    S0, K, T, r, sigma = 100.0, 100.0, 1.0, 0.05, 0.20
    exact = bs_call_price(S0, K, T, r, sigma)
    print(f"\n欧式 Call: S={S0}, K={K}, T={T}, r={r}, σ={sigma}")
    print(f"BS 解析解: {exact:.6f}\n")
    
    N = 100000
    for label, (price, stderr, _) in [
        ('朴素 MC      ', mc_vanilla(S0, K, T, r, sigma, N, seed=42)),
        ('对偶变量     ', mc_antithetic(S0, K, T, r, sigma, N//2, seed=42)),
    ]:
        ci_low, ci_high = price - 1.96*stderr, price + 1.96*stderr
        print(f"{label}: {price:.6f} ± {1.96*stderr:.6f} (95% CI: [{ci_low:.6f}, {ci_high:.6f}])")
    
    price_cv, stderr_cv, _, beta = mc_control_variate(S0, K, T, r, sigma, N, seed=42)
    ci_low, ci_high = price_cv - 1.96*stderr_cv, price_cv + 1.96*stderr_cv
    print(f"控制变量     : {price_cv:.6f} ± {1.96*stderr_cv:.6f} (β*={beta:.4f})")
    
    price_acv, stderr_acv, _, beta2 = mc_antithetic_cv(S0, K, T, r, sigma, N//2, seed=42)
    ci_low, ci_high = price_acv - 1.96*stderr_acv, price_acv + 1.96*stderr_acv
    print(f"对偶+控制    : {price_acv:.6f} ± {1.96*stderr_acv:.6f} (β*={beta2:.4f})")
    
    # 2. 收敛性对比
    print("\n--- 收敛性对比实验 ---")
    results = convergence_comparison()
    
    # 3. 置信区间演示
    print("\n--- 置信区间演示 ---")
    demonstrate_confidence_interval()
    
    print("\n演示完成。")
```

**输出说明：**

运行代码后你会看到：
1. **四种方法的估计值与置信区间**：对偶+控制变量的 CI 宽度约为朴素 MC 的 1/5——方差缩减约 25 倍。
2. **收敛性图**：log(误差) vs log(√N) 中所有方法呈线性衰减，斜率 ≈ -1（对应 O(1/√N)），但对偶+控制变量的截距更低。
3. **效率图**：精度 vs 计算时间——对偶+控制变量达到同一精度所需时间约为朴素 MC 的 1/10。

---

## 6. 本节验收

完成本节前，确认能回答：

1. 能在 Python 中用精确解生成 10,000 条标的路径，并计算欧式 Call 的 MC 价格。
2. 能解释 MC 误差为什么是 O(1/√N)——从中心极限定理或样本均值的方差公式出发。
3. 能写出对偶变量的递推公式并解释为什么有效——Z 和 -Z 的 payoff 为什么负相关。
4. 能写出控制变量（标的本身）的修正公式：β*·(S_0 - hat{S}_disc)——每一项的含义。
5. 能跑通上面的 Python 代码，并解释收敛图中各条曲线的位置关系。

若无法完成：
- 问题 1-2 → §2.1-2.2（精确解与朴素 MC）
- 问题 3 → §2.3（对偶变量）
- 问题 4 → §2.4（控制变量）
- 问题 5 → §5 代码

---

## 7. 自测题

**题 1（推导）**：证明 E^Q[e^(-rT) S_T] = S_0（风险中性下折现标的是鞅）。

<details>
<summary>查看答案</summary>

S_T = S_0·exp((r-½σ²)T + σ√T·Z), Z ~ N(0,1)

E[e^(-rT) S_T] = e^(-rT)·S_0·exp((r-½σ²)T)·E[exp(σ√T·Z)]

= S_0·exp(-½σ²T)·E[exp(σ√T·Z)]

对于 Z ~ N(0,1)，矩生成函数：E[exp(aZ)] = exp(a²/2)

所以 E[exp(σ√T·Z)] = exp(σ²T/2)

E[e^(-rT) S_T] = S_0·exp(-½σ²T)·exp(½σ²T) = S_0 ✓
</details>

**题 2（代码）**：修改控制变量 MC，用 BS Delta 对冲组合 e^(-rT)·[max(S_T-K,0) - Δ·S_T] 作为被估计量（Δ 用 BS Delta）。理论上方差应进一步缩小。实现并验证。

<details>
<summary>查看答案</summary>

```python
# Delta 对冲版本的 control variate
delta_bs = norm.cdf(d1)  # BS Delta
Y_disc = np.exp(-r*T) * np.maximum(ST - K, 0)
X_disc = np.exp(-r*T) * ST

# 被估计量 = 折现 payoff - Delta * (折现标的价格 - S0)
Y_delta_hedged = Y_disc - delta_bs * (X_disc - S0)

# 这个量的均值仍然是 C_true（因为 E[X_disc] = S_0，Delta 项不改变均值）
# 但方差比直接用 Y_disc 小很多
```

这实际上是使用 Delta 作为最优控制变量系数的特例——当 payoff 和标的的相关性由 Delta 主导时，β* ≈ Δ。
</details>

**题 3（理论）**：为什么 Monte Carlo 不适合美式期权？（提示：美式需要知道每个时间点的"继续持有价值"，而 MC 天然是"向前"模拟的。）

<details>
<summary>查看答案</summary>

MC 模拟是从今天向未来生成路径。但美式期权的最优行权策略需要在每个时间点比较"立即行权"和"继续持有"——而"继续持有价值"是未来期望的折现，这需要从未来往现在回溯。

朴素 MC 无法直接做这种回溯——因为你不知道路径上每个点的"未来期望"是什么。这正是 L3 要解决的问题：Longstaff-Schwartz (LSM) 方法通过在模拟路径上做回归来估计继续持有价值，从而让 MC 也能处理美式期权。
</details>

---

## 8. 后续连接

- **本课后续：** L3 学习 Longstaff-Schwartz——用 MC 给美式期权定价
- **L1（FDM）：** 另一种数值方法——低维精确、高维失效，与 MC 互补
- **L4（FFT）：** 第三种数值范式——用特征函数+FFT 一次性算出所有行权价
- **L5（动手）：** 同一美式 Put 用 FDM + MC(LSM) + Tree 对比
- **DV01-L4（风险中性定价）：** MC 的理论基础——C = e^(-rT)·E^Q[payoff]
- **CD（对冲模拟）：** MC 用于模拟对冲策略的 PnL 分布
- **XA01（CVA 的 MC）：** 信用估值调整需要用 MC 模拟对手方违约和曝险

---

## 9. 来源 / 核验

| 事实 | 来源类型 | 核验日期 | 失效条件 |
|------|---------|---------|---------|
| Monte Carlo 定价原理 | Boyle (1977); Glasserman (2003) §1 | 无法失效（经典方法） | — |
| GBM 精确解 | 伊藤引理 + 直接积分；Glasserman §3.2 | 无法失效 | — |
| 对偶变量 | Hammersley & Morton (1956); Glasserman §4.2 | 2026-07 | — |
| 控制变量 | Glasserman §4.1; Lavenberg & Welch (1981) | 2026-07 | — |
| 重要性抽样 | Glasserman §4.6; 测度变换理论 | 2026-07 | — |
| MC 收敛速度 O(1/√N) | 中心极限定理 | 无法失效 | — |
| 数值示例 | 教学构造 | 2026-07 | 参数变化时需重算 |
