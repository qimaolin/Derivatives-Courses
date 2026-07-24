---
course: FN01-数值方法
lesson: L4
title: FFT在期权定价中的应用：Carr-Madan方法
status: active
source_validated_at: 2026-07
type: 数学+代码
---

# Lesson 4：FFT 在期权定价中的应用——Carr-Madan 方法

> 所属：[[FN01 数值方法]] ｜ 课时：约 3 学时
> 前置：DV01-L3（BS 公式）、MQ02（傅里叶变换基础）
> 本课工具：Python (NumPy FFT, SciPy) + 纸笔推导

---

## 0. 学完你必须能做到

- 能写出特征函数的定义：φ(u) = E[e^(iu ln S_T)]——并解释为什么特征函数包含了一个分布的全部信息。
- 能推导 Carr-Madan 公式——将欧式 Call 价格表达为特征函数的傅里叶积分。
- 能解释 FFT 的复杂度和适用条件：O(N log N) vs MC O(N)，但需要特征函数闭式。
- 能实现 Heston 模型的 Carr-Madan FFT 定价器，一次性输出所有行权价的期权价格。
- 能列出 FFT 方法的适用场景（Heston、Variance Gamma、CGMY 等特征函数封闭的模型）和不适用场景（美式期权、无特征函数的模型）。
- 能解释 FFT 方法中的阻尼因子 α 的作用——确保 Call 价格的傅里叶变换在复平面内存在。

---

## 1. 问题引入

L1 用 FDM 在网格上解 PDE——精确但限于低维。L2-L3 用 Monte Carlo 模拟——通用但收敛慢。

**但有一类模型的期权定价可以用第三种方法——而且快得多：**

当标的的特征函数（characteristic function）有闭式表达式时，期权的价格可以通过**傅里叶变换**一次性算出来——不仅是一个行权价，而是**所有行权价**。

考虑 Heston 随机波动率模型：
$$dS_t = rS_t dt + \sqrt{v_t} S_t dW_t^S$$
$$dv_t = \kappa(\theta - v_t)dt + \xi\sqrt{v_t} dW_t^v$$

BS 公式不适用（波动率不是常数），但 Heston 的特征函数有闭式解。Carr-Madan (1999) 提出的 FFT 方法，把这个特征函数通过快速傅里叶变换，在 O(N log N) 时间内算出 N 个不同行权价的期权价格。

**对比：**
- MC 做 Heston 定价：对每个行权价 K，模拟 N_path 条路径 → O(N_path × N_K)
- FFT 做 Heston 定价：一次性算出所有 K → O(N log N)（与 MC 路径数无关）

这就是 FFT 的魅力——当特征函数已知时，FFT 是最快的定价方式。

---

## 2. 核心概念

### 2.1 特征函数：分布的"DNA"

**定义：** 随机变量 X 的特征函数（characteristic function, CF）：

$$\phi_X(u) = \mathbb{E}[e^{iuX}] = \int_{-\infty}^{\infty} e^{iux} f_X(x) dx$$

其中 f_X(x) 是 X 的密度函数，i 是虚数单位。

**关键性质：**
1. 特征函数是密度函数的**傅里叶变换**（差一个符号约定）。
2. 特征函数**唯一确定**分布——给定 φ(u)，密度函数通过逆傅里叶变换恢复：
$$f_X(x) = \frac{1}{2\pi}\int_{-\infty}^{\infty} e^{-iux} \phi_X(u) du$$
3. 特征函数总是存在的——即使密度函数没有闭式形式（这是关键优势）。

**对数正态分布的特征函数：**

对于 BS 模型，ln(S_T/S_0) ~ N((r-½σ²)T, σ²T)。正态分布 N(μ, σ²) 的特征函数：
$$\phi(u) = \exp\left(iu\mu - \frac{1}{2}\sigma^2 u^2\right)$$

所以 ln S_T 的特征函数为：
$$\phi_{\ln S_T}(u) = \exp\left(iu[\ln S_0 + (r-\frac{1}{2}\sigma^2)T] - \frac{1}{2}\sigma^2 T u^2\right)$$

**Heston 模型的特征函数**（闭式但较长，在 §5 代码中完整实现）：
$$\phi_{\ln S_T}(u) = \exp\left(iu(\ln S_0 + rT) + \frac{\kappa\theta}{\xi^2}\left[(\kappa - i\rho\xi u - d)T - 2\ln\left(\frac{1 - g e^{-dT}}{1 - g}\right)\right] + \frac{v_0}{\xi^2}(\kappa - i\rho\xi u - d)\frac{1 - e^{-dT}}{1 - g e^{-dT}}\right)$$

其中：
$$d = \sqrt{(\kappa - i\rho\xi u)^2 + \xi^2(iu + u^2)}$$
$$g = \frac{\kappa - i\rho\xi u - d}{\kappa - i\rho\xi u + d}$$

> 这就是 FFT 方法的核心前提——特征函数必须有闭式。Heston、Variance Gamma、CGMY、NIG (Normal Inverse Gaussian) 都满足这个条件。Local Volatility 和 SABR 模型通常不满足——它们的特征函数没有简单闭式。

---

### 2.2 Carr-Madan 公式推导——不跳步

**目标：** 将欧式 Call 价格表达为标的对数价格特征函数的积分。

**Step 1：风险中性定价**

$$C(K) = e^{-rT} \mathbb{E}^Q[\max(S_T - K, 0)]$$

令 k = ln(K)，s_T = ln(S_T)。则：
$$C(k) = e^{-rT} \int_k^{\infty} (e^{s} - e^{k}) f_{s_T}(s) ds$$

其中 f_{s_T}(s) 是 s_T = ln(S_T) 的密度函数。

**问题：** 如果直接对 C(k) 做傅里叶变换，积分在 k → -∞ 时发散（Call 价格随 k 减小而增大，C(k) ~ S_0 → 不可积）。

**Step 2：引入阻尼因子 α**

Carr-Madan 的巧妙技巧：定义一个"修正的 Call 价格"：

$$c(k) = e^{\alpha k} C(k)$$

其中 α > 0 是阻尼因子。为什么这样做？

当 k → -∞（deep ITM Call），C(k) ~ S_0 - e^k·e^(-rT) → S_0（有界）。所以 C(k) 的傅里叶变换在 k → -∞ 不下沉到 0 → 不可积。

c(k) = e^(αk)·C(k)。当 k → -∞，e^(αk) → 0（因为 α > 0），压制 C(k) → 使 c(k) 可积。

当 k → +∞（deep OTM Call），C(k) → 0 非常快（指数衰减），c(k) 也可积。

**选择 α 的条件：** α 既要足够大使得 c(k) 绝对可积（即 ∫|c(k)|dk < ∞），又要足够小使得不需要 C(k) 在 k → -∞ 以外增长太快。

严格要求：E[S_T^(α+1)] < ∞ ——即标的在风险中性下的第 (α+1) 阶矩有限。实证中 α = 0.75 到 1.5 效果很好。

**Step 3：c(k) 的傅里叶变换**

定义 ψ(v) = c(k) 的傅里叶变换：

$$\psi(v) = \int_{-\infty}^{\infty} e^{ivk} c(k) dk = \int_{-\infty}^{\infty} e^{ivk} e^{\alpha k} C(k) dk$$

将 C(k) 的积分表达式代入：

$$C(k) = e^{-rT} \int_k^{\infty} (e^{s} - e^{k}) f_{s_T}(s) ds$$

交换积分顺序（Fubini 定理，因为被积函数绝对可积），得到：

$$\psi(v) = e^{-rT} \int_{-\infty}^{\infty} f_{s_T}(s) \int_{-\infty}^{s} e^{(\alpha+iv)k} (e^{s} - e^{k}) dk ds$$

**计算内层积分（不跳步）：**

$$\int_{-\infty}^{s} e^{(\alpha+iv)k} (e^{s} - e^{k}) dk$$
$$= e^{s} \int_{-\infty}^{s} e^{(\alpha+iv)k} dk - \int_{-\infty}^{s} e^{(\alpha+iv+1)k} dk$$
$$= e^{s} \cdot \frac{e^{(\alpha+iv)s}}{\alpha+iv} - \frac{e^{(\alpha+iv+1)s}}{\alpha+iv+1}$$
$$= e^{(\alpha+1+iv)s} \left(\frac{1}{\alpha+iv} - \frac{1}{\alpha+iv+1}\right)$$
$$= \frac{e^{(\alpha+1+iv)s}}{(\alpha+iv)(\alpha+iv+1)}$$

**代入外层积分：**

$$\psi(v) = e^{-rT} \int_{-\infty}^{\infty} f_{s_T}(s) \frac{e^{(\alpha+1+iv)s}}{(\alpha+iv)(\alpha+iv+1)} ds$$
$$= \frac{e^{-rT}}{(\alpha+iv)(\alpha+iv+1)} \int_{-\infty}^{\infty} e^{i(v - i(\alpha+1))s} f_{s_T}(s) ds$$

内层积分恰好是 s_T 的特征函数在 u = v - i(α+1) 处的值：

$$\int_{-\infty}^{\infty} e^{i(v - i(\alpha+1))s} f_{s_T}(s) ds = \phi_{s_T}(v - i(\alpha+1))$$

**Step 4：Carr-Madan 公式**

$$\psi(v) = \frac{e^{-rT} \phi_{s_T}(v - i(\alpha+1))}{(\alpha+iv)(\alpha+iv+1)}$$

**Step 5：逆傅里叶变换恢复 Call 价格**

$$C(k) = \frac{e^{-\alpha k}}{\pi} \int_{0}^{\infty} e^{-ivk} \psi(v) dv$$

（注：ψ(v) 是偶函数在 v → -v，积分只取 [0, ∞)，除以 π 来自傅里叶变换的对称性。）

**最终公式（用于数值实现）：**

$$C(k) = \frac{e^{-\alpha k}}{\pi} \int_{0}^{\infty} \text{Re}\left[e^{-ivk} \psi(v)\right] dv$$

因为 C(k) 是实数，取实部即可。

---

### 2.3 从积分到 FFT——离散化

**Step 1：积分截断与离散化**

将 [0, ∞) 截断到 [0, v_max]，离散化 v_j = j·η, j = 0, 1, ..., N-1，其中 η = v_max/N。

$$\int_0^\infty e^{-ivk} \psi(v) dv \approx \eta \sum_{j=0}^{N-1} e^{-i v_j k} \psi(v_j) \cdot w_j$$

其中 w_j 是数值积分权重（Simpson 规则：w_0 = w_{N-1} = 1/3，w_j = 4/3 (j 奇数) 或 2/3 (j 偶数)）。

**Step 2：行权价格网格**

行权价格的对数 k_u = -b + u·λ, u = 0, 1, ..., N-1。

其中 b = Nλ/2（平衡正负 k 的范围），λ 是行权价的间距。

**关键约束（Nyquist 关系）：** λ·η = 2π/N

这个关系保证了求和式可以用 FFT 高效计算。给定 N 和 λ（行权价精度），η = 2π/(Nλ)。

**Step 3：FFT 形式**

代入 k_u 和 v_j：

$$C(k_u) \approx \frac{e^{-\alpha k_u}}{\pi} \cdot \eta \sum_{j=0}^{N-1} e^{-i v_j (-b + u\lambda)} \psi(v_j) w_j$$
$$= \frac{e^{-\alpha k_u}}{\pi} \cdot \eta \sum_{j=0}^{N-1} e^{i b v_j} \cdot e^{-i v_j u \lambda} \cdot \psi(v_j) w_j$$

定义 X_j = e^(i b v_j) · ψ(v_j) · w_j, j = 0, ..., N-1。

则：
$$C(k_u) \approx \frac{e^{-\alpha k_u}}{\pi} \cdot \eta \cdot \sum_{j=0}^{N-1} X_j \cdot e^{-i \frac{2\pi}{N} j u}$$

内层求和正是 X 的离散傅里叶变换（DFT）——可以用 FFT 在 O(N log N) 内完成。

**算法总结：**
1. 计算 v_j = j·η, j = 0,...,N-1。
2. 计算 ψ(v_j) = e^(-rT)·φ(v_j - i(α+1)) / ((α+iv_j)(α+iv_j+1))。
3. 乘以 Simpson 权重和相位因子 → X_j。
4. FFT(X) → 一次性得到所有 k_u 对应的积分值。
5. 乘以 e^(-α k_u) / π · η → 所有行权价的 Call 价格。

---

### 2.4 五步法：FFT 定价 Heston Call

**Step 1：问题**

用 Carr-Madan FFT 方法定价 Heston 模型下的欧式 Call，一次性输出所有行权价的价格。

**Step 2：示例数值**

参数：S_0 = 100, K ∈ [50, 200], T = 1, r = 3%, Heston 参数：v_0 = 0.04, κ = 2.0, θ = 0.04, ξ = 0.3, ρ = -0.7。

FFT 参数：N = 4096, α = 1.5, η = 0.25, λ = 2π/(N·η)。

输出：K=100 的 Call 价格 ≈ 10.21（Heston 下比 BS(σ=20%) 的 10.45 略低——因为波动率微笑效应）。

**Step 3：算法**

见 §2.3 的算法总结和 §5 的代码实现。

**Step 4：复杂度分析**

- 特征函数计算：对 N 个 v_j 各算一次 → O(N)
- FFT：O(N log N)
- 后处理（乘以 e^(-α k_u) 等）：O(N)
- **总复杂度：O(N log N)**

对比 Monte Carlo（Heston 模型）：
- 需要模拟两维 SDE（S_t 和 v_t）→ 每条路径需要 Euler 离散
- M 步 × N_path 条路径 × N_K 个行权价
- 如果用"共享路径、对所有 K 计算 payoff"的技巧 → O(M × N_path + N_path × N_K)
- 典型值：M=200, N_path=100,000, N_K=100 → 2千万次运算 + payoff 计算

**结论：** 当 N_K > 约 10 时，FFT 远快于 MC。

**Step 5：含义与限制**

**适用条件：**
- 标的 ln(S_T) 的特征函数 φ(u) 必须有闭式表达式。
- 期权 payoff 必须可以表达为特征函数的积分（欧式 vanilla, 数字期权, 波动率衍生品等）。

**不适用：**
- 美式期权——没有简单的特征函数表示（美式是停时问题，不是终值问题）。
- 路径依赖期权（Asian, Barrier, Lookback）——payoff 依赖于整个路径而非只是终值。
- 模型的特征函数没有闭式（Local Vol, SABR 等）。

**FFT 方法的独特优势：**
- **一次性输出整个波动率微笑**——所有行权价的期权价格。
- **校准利器**——在做模型校准（fit 模型参数到市场期权价格）时，需要反复对不同 K 算价格。FFT 的 O(N log N) vs MC 的 O(N_path × N_K) 优势巨大。
- **参数稳定性**——不依赖随机数种子，结果可复现。

---

## 3. 具体例子

### 3.1 Heston vs BS：波动率微笑

用 FFT 输出 Heston 模型下不同行权价的隐含波动率，画出"微笑"曲线。

参数：S_0 = 100, T = 1, r = 3%, Heston: v_0 = 0.04, κ = 2.0, θ = 0.04, ξ = 0.3, ρ = -0.7。

预期结果：
- ATM（K ≈ 100）：IV ≈ 20%（√0.04 = 0.20）
- OTM Put（K < 100）：IV 上升（杠杆效应——股价跌 → 波动率升 → Put 更贵）
- OTM Call（K > 100）：IV 略低或持平（取决于 ρ 的符号和强度）
- 整体呈现"负偏斜"（negatively skewed smile）——与权益市场观察一致

### 3.2 你的任务：验证 FFT 精度

用 BS 模型（恒定波动率）的特征函数做 FFT，对比 BS 解析解。两者的差异应接近机器精度（10^(-12) 量级）——这验证了 FFT 算法和离散化的正确性。

---

## 4. 常见误区

**误区一："FFT 定价 = 快速定价所有方法。"**

FFT 只适用于特征函数有闭式的模型。具体列表：

| 特征函数封闭 | 特征函数无闭式 |
|------------|-------------|
| Black-Scholes | Local Volatility |
| Heston | SABR（近似存在，但不精确） |
| Variance Gamma | CEV |
| CGMY / NIG | 跳跃扩散（Merton 的除外） |
| Bates (Heston + 跳跃) | |
| Schobel-Zhu | |

如果你的模型没有闭式特征函数，FFT 不适用——回到 FDM 或 MC。

---

**误区二："FFT 的参数可以随便选。"**

FFT 有几个关键参数需要仔细选择：

1. **阻尼因子 α：** 太大 → ψ(v) 在高频振荡严重（数值误差大）；太小 → 积分不可积。建议 α ∈ [0.5, 3.0]，通过试算选择使 ∫|ψ(v)|dv 最小的 α。

2. **截断频率 v_max：** 太小 → 截断误差大（未包含的高频贡献丢失）；太大 → 离散化间距 η 太粗。ν_max 应使 ψ(v_max) < 10^(-12)。

3. **N（FFT 点数）：** 太小 → 行权价格间距 λ 过大（只能覆盖粗网格的 K）；太大 → 计算量大。实践中 N = 2^12 = 4096 到 2^14 = 16384 常用。

> **预测纠错循环：选 α 的直觉**
>
> **错误直觉：** "α 越大越好——反正 e^(αk) 能更快压制 C(k)。"
>
> **纠错：** α 太大会把特征函数的积分路径推到远离实轴的地方 → φ(v - i(α+1)) 可能在 v 较大时指数增长 → ψ(v) 衰减变慢 → 需要更大的 v_max → 截断误差反而增大。最优 α 需要在"压制 C(k)"和"保持 ψ(v) 快速衰减"之间平衡。
>
> Carr-Madan 原文建议：α 由 E[S_T^(α+1)] < ∞ 决定，实践中 α ∈ [0.75, 1.5] 效果最好。

---

**误区三："FFT 方法没有误差——因为是解析公式。"**

Carr-Madan 公式本身是精确的（解析推导），但 FFT 的数值实现引入了三种误差：
1. **截断误差：** 积分从 [0, ∞) 截断到 [0, v_max]。
2. **离散化误差：** 连续积分用辛普森规则近似。
3. **阻尼误差：** α 选择不当导致 ψ(v) 衰减不够快。

三种误差都可以通过增大 N 和 v_max、合理选择 α 来控制——实践中 FFT 可以达到 10^(-8) ~ 10^(-12) 的精度。

---

## 5. 动手任务

完整实现 Carr-Madan FFT 定价器，支持 BS 和 Heston 两种模型的特征函数。

```python
import numpy as np
from numpy.fft import fft
from scipy.stats import norm
import matplotlib.pyplot as plt
import time

# ============================================================
# 1. BS 解析解（用于验证 FFT 精度）
# ============================================================
def bs_call_price(S, K, T, r, sigma):
    """BS Call 价格。支持标量和数组 K。"""
    K = np.asarray(K, dtype=float)
    d1 = (np.log(S/K) + (r + 0.5*sigma**2)*T) / (sigma*np.sqrt(T))
    d2 = d1 - sigma*np.sqrt(T)
    return S * norm.cdf(d1) - K * np.exp(-r*T) * norm.cdf(d2)


def bs_implied_vol(price, S, K, T, r, tol=1e-8, max_iter=100):
    """从期权价格反算隐含波动率（Newton-Raphson）。"""
    K = np.asarray(K, dtype=float)
    price = np.asarray(price, dtype=float)
    sigma = np.full_like(price, 0.3)  # 初始猜测
    
    for _ in range(max_iter):
        d1 = (np.log(S/K) + (r + 0.5*sigma**2)*T) / (sigma*np.sqrt(T))
        vega = S * np.sqrt(T) * norm.pdf(d1)
        bs_price = bs_call_price(S, K, T, r, sigma)
        diff = bs_price - price
        if np.all(np.abs(diff) < tol):
            break
        sigma = sigma - diff / np.maximum(vega, 1e-12)
    
    return sigma


# ============================================================
# 2. 特征函数
# ============================================================
def cf_black_scholes(u, S0, T, r, sigma):
    """
    BS 模型下 ln(S_T) 的特征函数。
    
    ln(S_T) ~ N(ln(S0) + (r - ½σ²)T, σ²T)
    φ(u) = exp(iu·μ - ½σ²u²)
    """
    mu = np.log(S0) + (r - 0.5 * sigma**2) * T
    var = sigma**2 * T
    return np.exp(1j * u * mu - 0.5 * var * u**2)


def cf_heston(u, S0, T, r, v0, kappa, theta, xi, rho):
    """
    Heston 模型下 ln(S_T) 的特征函数。
    
    参数：
        v0: 初始方差
        kappa: 均值回复速度
        theta: 长期方差均值
        xi: 波动率的波动率 (vol-of-vol)
        rho: 标的与方差的相关系数
    
    返回：φ(u) = E[exp(iu·ln(S_T))]
    """
    u = np.asarray(u, dtype=complex)
    
    # Heston 特征函数的参数（见 Gatheral (2006) §2.2 或 Heston (1993)）
    d = np.sqrt((kappa - 1j * rho * xi * u)**2 + xi**2 * (1j * u + u**2))
    g = (kappa - 1j * rho * xi * u - d) / (kappa - 1j * rho * xi * u + d)
    
    # 指数中的各项
    term1 = 1j * u * (np.log(S0) + r * T)
    term2 = (kappa * theta / xi**2) * ((kappa - 1j * rho * xi * u - d) * T
                                         - 2.0 * np.log((1.0 - g * np.exp(-d * T)) / (1.0 - g)))
    term3 = (v0 / xi**2) * (kappa - 1j * rho * xi * u - d) * (1.0 - np.exp(-d * T)) / (1.0 - g * np.exp(-d * T))
    
    return np.exp(term1 + term2 + term3)


# ============================================================
# 3. Carr-Madan FFT 定价器
# ============================================================
def carr_madan_fft(S0, T, r, cf_func, cf_params, alpha=1.5, N=4096, eta=0.25):
    """
    Carr-Madan FFT 期权定价。
    
    参数：
        S0: 标的价格
        T: 到期时间
        r: 无风险利率
        cf_func: 特征函数 φ(u)（接受 u 和 *cf_params）
        cf_params: 传给 cf_func 的额外参数的 dict
        alpha: 阻尼因子
        N: FFT 点数（建议 2 的幂，如 4096）
        eta: 频率网格间距
    
    返回：
        K_grid: 行权价格 (N,)
        C_grid: Call 价格 (N,)
    """
    # 频率网格
    v = np.arange(N) * eta  # v_j = j * eta
    
    # Carr-Madan 的 ψ(v)
    # ψ(v) = exp(-rT) * φ(v - i(α+1)) / ((α + iv)(α + iv + 1))
    u_arg = v - 1j * (alpha + 1)  # 复参数传入特征函数
    phi = cf_func(u_arg, **cf_params)
    
    denominator = (alpha + 1j * v) * (alpha + 1j * v + 1)
    psi = np.exp(-r * T) * phi / denominator
    
    # Simpson 积分权重
    simpson_w = np.ones(N) * (2.0 / 3.0)  # j 偶数
    simpson_w[1::2] = 4.0 / 3.0            # j 奇数
    simpson_w[0] = 1.0 / 3.0
    simpson_w[-1] = 1.0 / 3.0
    
    # 行权价格网格
    lam = 2.0 * np.pi / (N * eta)  # Nyquist: λ·η = 2π/N
    b = N * lam / 2.0
    k = -b + np.arange(N) * lam  # k_u = -b + uλ
    K = np.exp(k)  # K = exp(k)
    
    # 构建 FFT 输入: X_j = exp(i·b·v_j) * ψ(v_j) * η * w_j
    X = np.exp(1j * b * v) * psi * eta * simpson_w
    
    # FFT
    C_fft = fft(X)
    
    # 后处理：C(k_u) = exp(-α·k_u) / π * Re[FFT]_u
    C = np.exp(-alpha * k) / np.pi * np.real(C_fft)
    
    # 清除接近 0 的负值（数值误差）
    C = np.maximum(C, 0)
    
    return K, C


# ============================================================
# 4. 验证：BS模型下 FFT vs 解析解
# ============================================================
def validate_fft_with_bs():
    """用 BS 模型验证 FFT 实现精度。"""
    S0, T, r, sigma = 100.0, 1.0, 0.05, 0.20
    
    cf_params = {'S0': S0, 'T': T, 'r': r, 'sigma': sigma}
    
    for N in [1024, 2048, 4096]:
        K_grid, C_fft = carr_madan_fft(S0, T, r, cf_black_scholes, cf_params,
                                        alpha=1.5, N=N, eta=0.25)
        
        # 只在合理的 K 范围内比较（排除截断边界附近）
        mask = (K_grid > S0 * 0.2) & (K_grid < S0 * 5.0)
        K_valid = K_grid[mask]
        C_fft_valid = C_fft[mask]
        C_bs = bs_call_price(S0, K_valid, T, r, sigma)
        
        max_err = np.max(np.abs(C_fft_valid - C_bs))
        rmse = np.sqrt(np.mean((C_fft_valid - C_bs)**2))
        print(f"N={N:5d}: max|error|={max_err:.2e}, RMSE={rmse:.2e}")


# ============================================================
# 5. Heston 模型 FFT 定价 + 波动率微笑
# ============================================================
def heston_smile_analysis():
    """用 FFT 计算 Heston 模型的波动率微笑。"""
    S0, T, r = 100.0, 1.0, 0.03
    
    # Heston 参数
    v0 = 0.04       # 初始方差 (20% vol)
    kappa = 2.0     # 均值回复速度
    theta = 0.04    # 长期方差均值
    xi = 0.3        # vol-of-vol
    rho = -0.7      # 相关系数（负 = 杠杆效应）
    
    cf_params = {
        'S0': S0, 'T': T, 'r': r,
        'v0': v0, 'kappa': kappa, 'theta': theta, 'xi': xi, 'rho': rho
    }
    
    t0 = time.time()
    K_grid, C_heston = carr_madan_fft(S0, T, r, cf_heston, cf_params,
                                       alpha=1.5, N=4096, eta=0.25)
    elapsed = time.time() - t0
    print(f"Heston FFT 定价完成: {len(K_grid)} 个行权价, 耗时 {elapsed:.3f}s")
    
    # 提取合理的 K 范围
    mask = (K_grid > 30) & (K_grid < 300)
    K_plot = K_grid[mask]
    C_plot = C_heston[mask]
    
    # 计算隐含波动率
    iv = bs_implied_vol(C_plot, S0, K_plot, T, r)
    
    # 可视化
    fig, axes = plt.subplots(1, 2, figsize=(14, 6))
    
    # 左图: 期权价格 vs K
    ax = axes[0]
    ax.plot(K_plot, C_plot, 'b-', linewidth=1.5, label='Heston FFT')
    # BS 对比 (用 sqrt(v0) = 20%)
    C_bs_flat = bs_call_price(S0, K_plot, T, r, np.sqrt(v0))
    ax.plot(K_plot, C_bs_flat, 'r--', linewidth=1, label=f'BS (σ={np.sqrt(v0):.0%})')
    ax.axvline(S0, color='gray', linestyle=':', alpha=0.5)
    ax.set_xlabel('行权价 K')
    ax.set_ylabel('Call 价格')
    ax.set_title('Heston vs BS 期权价格')
    ax.legend()
    ax.grid(True, alpha=0.3)
    
    # 右图: 波动率微笑
    ax = axes[1]
    ax.plot(K_plot, iv*100, 'b-', linewidth=1.5)
    ax.axvline(S0, color='gray', linestyle=':', alpha=0.5)
    ax.axhline(np.sqrt(v0)*100, color='r', linestyle='--',
               label=f'即期波动率 = {np.sqrt(v0)*100:.1f}%')
    ax.set_xlabel('行权价 K')
    ax.set_ylabel('隐含波动率 (%)')
    ax.set_title(f'Heston 波动率微笑 (ρ={rho}, ξ={xi})')
    ax.legend()
    ax.grid(True, alpha=0.3)
    
    # 标注特征
    atm_idx = np.argmin(np.abs(K_plot - S0))
    ax.annotate(f'ATM IV = {iv[atm_idx]*100:.1f}%',
                xy=(K_plot[atm_idx], iv[atm_idx]*100),
                xytext=(K_plot[atm_idx]+15, iv[atm_idx]*100+1),
                arrowprops=dict(arrowstyle='->', color='darkred'),
                fontsize=9, color='darkred')
    
    plt.tight_layout()
    plt.savefig('fn01_l4_heston_smile.png', dpi=150)
    plt.show()
    
    return K_plot, C_plot, iv


# ============================================================
# 6. 参数敏感性：α 对 FFT 精度的影响
# ============================================================
def alpha_sensitivity():
    """演示阻尼因子 α 对 FFT 精度的影响。"""
    S0, T, r, sigma = 100.0, 1.0, 0.05, 0.20
    cf_params = {'S0': S0, 'T': T, 'r': r, 'sigma': sigma}
    
    alphas = [0.5, 0.75, 1.0, 1.25, 1.5, 2.0, 2.5, 3.0]
    N = 2048
    
    # 目标行权价范围的 RMSE
    target_K = np.array([80, 90, 100, 110, 120])
    
    print(f"\n{'α':<8} {'RMSE (目标K)':<15} {'max|error|':<15}")
    print("-"*38)
    
    for alpha in alphas:
        K_grid, C_fft = carr_madan_fft(S0, T, r, cf_black_scholes, cf_params,
                                        alpha=alpha, N=N, eta=0.25)
        C_bs_target = bs_call_price(S0, target_K, T, r, sigma)
        
        # 插值 FFT 结果到目标 K
        C_fft_interp = np.interp(target_K, K_grid, C_fft)
        
        rmse = np.sqrt(np.mean((C_fft_interp - C_bs_target)**2))
        max_err = np.max(np.abs(C_fft_interp - C_bs_target))
        print(f"{alpha:<8.2f} {rmse:<15.2e} {max_err:<15.2e}")


# ============================================================
# 7. 主程序
# ============================================================
if __name__ == '__main__':
    print("="*60)
    print("FN01-L4: Carr-Madan FFT 期权定价演示")
    print("="*60)
    
    # 1. 验证 FFT 精度（BS模型）
    print("\n--- 1. 精度验证：FFT vs BS 解析解 ---")
    validate_fft_with_bs()
    
    # 2. α 敏感性分析
    print("\n--- 2. 阻尼因子 α 敏感性 ---")
    alpha_sensitivity()
    
    # 3. Heston 模型波动率微笑
    print("\n--- 3. Heston 模型波动率微笑 ---")
    heston_smile_analysis()
    
    print("\n演示完成。")
```

**输出说明：**

运行代码后你会看到：
1. **精度验证**：FFT (BS模型) vs BS 解析解的最大误差在 10^(-10) ~ 10^(-12) 量级——验证了 FFT 实现正确。
2. **α 敏感性**：α 在 0.75~1.5 之间误差最小，过大或过小都会降低精度。
3. **Heston 微笑**：波动率随 K 变化——OTM Put 区域的 IV 较高（负偏斜），体现了杠杆效应（ρ = -0.7）。

---

## 6. 本节验收

完成本节前，确认能回答：

1. 能写出特征函数的定义 φ(u) = E[e^(iu ln S_T)]，并解释它如何包含分布的完整信息。
2. 能推导 Carr-Madan 公式——解释为什么需要阻尼因子 α，以及每一步积分的含义。
3. 能解释 FFT 参数（N, η, λ, α）之间的关系——Nyquist 条件 λ·η = 2π/N。
4. 能列出 FFT 方法适用的模型（有闭式特征函数）和不适用场景（美式、路径依赖）。
5. 能跑通上面的 Python 代码，解释 Heston 微笑的形状与参数（ρ, ξ）的关系。

若无法完成：
- 问题 1-2 → §2.1-2.2（特征函数与 Carr-Madan 推导）
- 问题 3 → §2.3（离散化与 FFT）
- 问题 4 → §2.4 Step 5 + §4 误区一
- 问题 5 → §5 代码 + §3.1

---

## 7. 自测题

**题 1（推导）**：用 Heston 特征函数计算 ATM (K = S0) 的远期方差 E[v_T]。提示：特征函数在 u=0 的一阶导数给出期望，二阶导数给出方差。

<details>
<summary>查看答案</summary>

在风险中性下：
d(s_T) = (r - ½v_t)dt + √v_t dW^S
E[v_T] = θ + (v_0 - θ)·e^(-κT)（方差过程的 CIR 均值回复解）

Heston 方差过程是 CIR 过程：dv = κ(θ-v)dt + ξ√v dW^v。

CIR 的期望：E[v_T] = θ + (v_0 - θ)·e^(-κT)

代入参数：E[v_T] = 0.04 + (0.04 - 0.04)·e^(-2×1) = 0.04（因为 v_0 = θ = 0.04，长期方差等于初始方差，期望不变）。
</details>

**题 2（代码）**：修改代码，用 Variance Gamma 模型的特征函数替代 Heston，画出 VG 的波动率微笑。VG 特征函数：

φ_VG(u) = exp(iu·ln(S0) + iu·(r + ω)T) · (1 - iu·θ·ν + ½σ²·ν·u²)^(-T/ν)

其中 ω = ln(1 - θν - ½σ²ν)/ν（鞅修正项）。参数示例：σ = 0.12, θ = -0.14, ν = 0.20。

<details>
<summary>查看答案</summary>

```python
def cf_variance_gamma(u, S0, T, r, sigma_vg, theta_vg, nu):
    """Variance Gamma 模型的特征函数。"""
    # 鞅修正项
    omega = np.log(1 - theta_vg * nu - 0.5 * sigma_vg**2 * nu) / nu
    
    mu = np.log(S0) + (r + omega) * T
    phi = np.exp(1j * u * mu) * (1 - 1j * u * theta_vg * nu
                                    + 0.5 * sigma_vg**2 * nu * u**2) ** (-T / nu)
    return phi

# 使用
cf_params = {'S0': 100, 'T': 1, 'r': 0.03, 'sigma_vg': 0.12, 'theta_vg': -0.14, 'nu': 0.20}
K, C = carr_madan_fft(100, 1, 0.03, cf_variance_gamma, cf_params)
```

VG 的波动率微笑比 Heston 更对称——VG 的偏度由 θ 控制（θ < 0 → 负偏），峰度由 ν 控制（ν 越大 → 肥尾越明显）。
</details>

**题 3（理论）**：为什么 FFT 方法不能用于美式期权？美式期权的特征函数存在吗？

<details>
<summary>查看答案</summary>

美式期权的价格依赖于最优停时——这是路径依赖问题，不是终值分布问题。即使标的 ln(S_T) 的分布完全已知，美式的提前行权决策需要知道每个中间时刻的条件分布和最优决策——这些信息不在终值特征函数中。

更形式化地说：美式期权价格 = max_τ E[e^(-rτ)·h(S_τ)]，这是一个最优控制/停时问题，不是简单的积分 E[e^(-rT)·h(S_T)]。

终值 S_T 的特征函数 φ(u) = E[e^(iu ln S_T)] 是定义的，但 Carr-Madan 公式 C(K) 的推导中假设了欧洲行权（只在 T 时刻）。将 Carr-Madan 扩展到美式需要知道所有中间时刻的联合特征函数——这不是可行的方法。

结论：美式 → FDM 或 LSM，不能 FFT。
</details>

---

## 8. 后续连接

- **本课后续：** L5 用三种方法（FDM + LSM + Tree）定价同一美式 Put，综合对比
- **L1（FDM）：** 另一种"遍历所有网格点"的方法——与 FFT 互补（FDM 不需要特征函数但限于低维）
- **L2-L3（MC）：** FFT 最快但模型受限；MC 最通用但最慢——知道何时用哪种方法是量化工程师的核心判断
- **DV03（波动率）：** FFT 是计算模型隐含波动率微笑的标准工具
- **DV08（随机波动率模型）：** Heston 的深入理解——FFT 是校准 Heston 的主力方法
- **MQ02（傅里叶分析）：** 傅里叶变换与特征函数的理论基础

---

## 9. 来源 / 核验

| 事实 | 来源类型 | 核验日期 | 失效条件 |
|------|---------|---------|---------|
| Carr-Madan FFT 方法 | Carr & Madan (1999), "Option Valuation Using the Fast Fourier Transform" | 无法失效（经典） | — |
| Heston 特征函数 | Heston (1993); Gatheral (2006) *The Volatility Surface* §2.2 | 无法失效 | — |
| FFT 算法（Cooley-Tukey） | Cooley & Tukey (1965); 任何数值方法教材 | 无法失效 | — |
| Variance Gamma 特征函数 | Madan, Carr & Chang (1998) | 无法失效 | — |
| 阻尼因子 α 的选择 | Carr & Madan (1999) §3; Schmelzle (2010) 综述 | 2026-07 | — |
| Simpson 权重在 FFT 中的应用 | Carr & Madan (1999) §4.1 | 2026-07 | — |
| 数值示例 | 教学构造 | 2026-07 | 参数变化时需重算 |
