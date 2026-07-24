---
course: XA01-估值调整
lesson: L4
title: 动手计算IRS组合的CVA——Monte Carlo + Wrong-Way Risk
status: active
source_validated_at: 2026-07
type: 代码
---

# Lesson 4：动手计算 IRS 组合的 CVA——Monte Carlo + Wrong-Way Risk

> 所属：[[XA01 估值调整]] ｜ 课时：约 3.5 学时
> 前置：XA01-L1（CVA 理论框架）、FN01（Monte Carlo 模拟）、DV04（IRS 定价）
> 本课工具：Python + NumPy + SciPy + Matplotlib
> **边界声明：本课聚焦于用 Hull-White 模型 + Monte Carlo 完整实现 CVA 计算全流程。CVA hedge 策略见 CD；更复杂的组合 netting、多币种、多对手方 CVA 见 XA02。**

---

## 0. 学完你必须能做到

- 能用 Python 从零实现 Hull-White 单因子利率模型的 Monte Carlo 模拟。
- 能在每条模拟路径上正确估值一笔利率互换（支付固定、收取浮动）。
- 能计算 EE(t) profile——在每个时间网格点上所有路径的正向价值平均。
- 能从对手方 CDS 曲线 bootstrap 风险率，计算累积违约概率 PD(t)。
- 能将 EE(t) 和 PD(t) 积分得到 CVA，并验证结果的合理性（CVA 在名义本金的 0.1-1% 范围内）。
- 能分析 EE profile 的形状——验证它是"先增后减"的，并解释原因。
- 能实现 Wrong-Way Risk 的简化模型，并对比有/无 Wrong-Way Risk 时的 CVA 差异。
- 能解释：当对手方的违约概率与利率高度相关时，CVA 的变化方向取决于头寸方向。

---

## 1. 问题引入

在前三节课中，我们学习了 CVA、DVA、FVA/KVA/MVA 的理论框架。现在把所有的理论变成一行行的代码——用完整的 Monte Carlo 模拟计算一笔 5 年期利率互换的 CVA。

**具体问题：**

你所在银行的交易台与一家 BBB 级企业客户做了一笔 5 年期利率互换。银行支付固定利率 3%（年化），收取浮动利率（SOFR）。名义本金 1 亿美元。

对手方的 CDS 曲线如下：
| 期限 | CDS Spread |
|:---:|:---:|
| 1Y | 50 bp |
| 3Y | 80 bp |
| 5Y | 120 bp |

回收率 R = 40%。

**你需要回答：**
1. 这笔互换的 EE(t) profile 是什么样的？峰值在哪里？峰值对应的 EE 占名义本金的百分比是多少？
2. CVA 是多少？（以美元计和以名义本金的 bp 计）
3. 如果对手方的违约与利率高度正相关（利率上升 → 对手方更可能违约，即 Wrong-Way Risk），CVA 会如何变化？
4. CVA 的时间贡献结构——哪些年份的 CVA 贡献最大？

**本课就是一步步带你从零完成这个计算。**

---

## 2. 核心概念

### 2.1 Hull-White 单因子利率模型——为什么用它？

对于 CVA 计算，我们需要模拟**整条利率路径**——不是单一的终端分布，而是在很多中间时点上衍生品的价值。Hull-White 模型（扩展 Vasicek 模型）是一个理想的选择，原因：

1. **均值回归：** 利率不会无限增长（不像几何布朗运动）。HW 模型捕捉了利率"回到均值"的经济直觉。
2. **解析 tractability：** HW 模型有闭式解的零息债券价格，这意味着我们可以在每条路径上高效地计算互换价值。
3. **校准容易：** HW 模型的两个参数（均值回归速度 a 和波动率 σ）可以从市场数据（swaption 价格或利率 cap/floor）中校准。

**Hull-White 模型公式（风险中性测度 Q 下）：**

```
dr(t) = a × [θ(t) - r(t)] × dt + σ × dW(t)
```

其中：
- r(t) 是短期利率（瞬时即期利率）。
- a 是均值回归速度（a > 0）。a 越大，利率越快地回到均值。a 的单位是 1/年。典型的 a 值在 0.01 到 0.10 之间。
- θ(t) 是时间依赖的均值回归水平——它被选择来精确匹配初始的利率期限结构。
- σ 是利率的波动率参数（常数）。典型的 σ 值在 0.005 到 0.02 之间（即 50-200 bp 的年化波动率）。
- dW(t) 是标准布朗运动。

**Hull-White 模型的闭式解零息债券价格：**

在时刻 t，到期日为 T 的零息债券价格（面值 1）为：

```
P(t, T) = A(t, T) × exp(-B(t, T) × r(t))
```

其中：
```
B(t, T) = [1 - exp(-a(T-t))] / a

A(t, T) = [P(0, T) / P(0, t)] × exp(B(t, T) × f(0, t) - σ² × (1 - exp(-2a t)) × B(t, T)² / (4a))
```

其中 f(0, t) 是时刻 0 观察的瞬时远期利率，P(0, t) 是时刻 0 的零息债券价格（即折现因子）。

---

### 2.2 CVA 计算的完整算法流程

```
[前置] 输入参数
  ├── 市场数据：初始利率期限结构（OIS 零息曲线）、对手方 CDS 曲线
  ├── HW 模型参数：均值回归速度 a、波动率 σ
  ├── 互换参数：名义本金 N、固定利率 K、支付频率、期限 T
  └── Monte Carlo 参数：路径数 M、时间步数 N_steps

[Step 1] CDS Bootstrap
  ├── 输入：对手方 CDS spread 期限结构、回收率 R
  ├── 输出：分段常数风险率 λ(t)、累积违约概率 PD(t)
  └── 方法：与 L1 相同

[Step 2] Hull-White Monte Carlo 模拟
  ├── 离散化 HW SDE，模拟 M 条利率路径 {r_j(t_i)}
  ├── 在每条路径 j 的每个时点 t_i：
  │   ├── 使用 HW 的零息债券公式计算 P_j(t_i, T_k)（各付息日的折现因子）
  │   └── 计算互换价值 V_j(t_i)
  ├── 输出：M × (N_steps+1) 的价值矩阵
  └── 验证：互换在 t=0 的估值应接近于 0（at-the-money）

[Step 3] EE Profile 计算
  ├── 在每个 t_i：EE(t_i) = (1/M) × Σ_{j=1}^{M} max(V_j(t_i), 0)
  ├── 检查 EE profile 形状：是否先增后减？
  └── 输出：EE(t) 表格和图表

[Step 4] CVA 积分
  ├── 对每个时间网格区间 (t_{i-1}, t_i]：
  │   ├── ΔPD_i = PD(t_i) - PD(t_{i-1})
  │   ├── EE_mid ≈ (EE(t_i) + EE(t_{i-1})) / 2
  │   └── CVA_i = (1-R) × DF(0, t_mid) × EE_mid × ΔPD_i
  ├── CVA = Σ CVA_i
  └── 输出：CVA 总量和逐年贡献

[Step 5] Wrong-Way Risk 分析
  ├── 修改模拟：使对手方违约概率与利率关联
  ├── 重新计算 CVA
  └── 对比：有无 WWR 的 CVA 差异
```

---

### 2.3 Wrong-Way Risk (WWR)——定义与建模

**Wrong-Way Risk（错向风险）：** 对手方的违约概率与衍生品的正向暴露（EE）之间存在正相关。即：当衍生品对公司 A 最有价值时（V 最大 → EE 最大），对手方也最可能违约（PD 最高）。这是一种"祸不单行"的效应。

**Right-Way Risk（顺向风险）：** 负相关——当衍生品对公司 A 最有价值时，对手方最不可能违约。这是一种"天然的 hedge"。

**WWR 的来源（以本课的 IRS 为例）：**

- 银行支付固定利率、收取浮动利率 → 当利率上升时，银行的互换价值增加（收取的浮动利率增加了）→ V > 0。
- 如果对手方是一个高度依赖浮动利率债务融资的企业（如杠杆收购后的公司），当利率上升时，其偿债压力增加 → 违约概率上升。
- 这就产生了 WWR：银行的头寸最赚钱的时候（利率上升 → V > 0），恰好是对手方最可能违约的时候。

**WWR 的简化建模方法（本课采用）：**

我们不让 λ 常数，而是让它依赖于利率水平：

```
λ(t, r) = λ_base(t) × exp(β × (r(t) - r_0))
```

其中：
- λ_base(t) 是从 CDS 曲线 bootstrap 得到的基准风险率（无 WWR）。
- β 是 WWR 参数：β > 0 表示当利率高于初始水平时，对手方违约概率上升（WWR）；β < 0 表示 Right-Way Risk。
- r(t) 是模拟的短期利率。

然后在每条路径上计算"条件违约概率"——把 λ 变成了路径依赖的。

---

## 3. 具体例子

### 3.1 完整示范：Hull-White Monte Carlo + CVA 计算

由于代码是整个 L4 的核心，我们将完整的 Python 实现放在 §5 动手任务中。本节概述解决过程的关键步骤和预期结果，让你在跑代码前先有准确的预期。

**参数设定：**

| 参数 | 数值 |
|:---|:---|
| 名义本金 | $100,000,000 |
| 互换期限 | 5 年 |
| 固定利率 | 3.0%（年化，半年付） |
| 浮动利率 | SOFR（用 simulation 的短期利率近似） |
| 初始短期利率 r_0 | 2.5% |
| Hull-White a（均值回归速度） | 0.03 |
| Hull-White σ（波动率） | 0.01 |
| Monte Carlo 路径数 | 10,000 |
| 时间步长 | 每月（60 步） |
| 对手方回收率 R | 40% |
| 对手方 CDS 曲线 | [50, 80, 120] bp at [1Y, 3Y, 5Y] |

**预期结果（运行代码前就应有的量级直觉）：**

1. **EE profile：** 从 0 开始，在 1.5-2.5 年达到峰值（约名义本金的 1-3%），然后逐渐衰减到 0。峰值形状取决于 Hull-White 的均值回归速度和波动率。

2. **CVA 量级：** 名义本金的 0.05-0.5%（5-50 bp）。对 1 亿的名义本金，CVA 约为 5-50 万美元。

3. **WWR 效应：** β = 1 的 WWR 场景下，CVA 通常比基准（β = 0）高出 20-50%。β 越大，CVA 增幅越大。

4. **CVA 时间贡献：** CVA 贡献的峰值通常出现在 EE 峰值之后的 1-2 年——因为虽然 EE 在早期达到峰值，但早期违约概率很低，PD 的积累需要时间。

---

## 4. 常见误区

**误区一："Hull-White 模型中的 σ 参数和 Black-Scholes 的 σ 是一个概念——都是波动率，值差不多。"**

**错误来源：** 两者都叫"波动率参数 σ"。

**实际情况：** Hull-White 的 σ 是**短期利率的波动率**（量级通常在 0.005-0.02，即年化 50-200 bp），而 Black-Scholes 的 σ 是**股票收益率的波动率**（量级通常在 0.15-0.40，即 15-40%）。两者的量级差 10-50 倍。混淆它们会导致严重的参数误设。

**同时注意：** HW 模型中的 σ 参数不是 swaption 的 implied volatility——它是模型的"基础波动率"。swaption 的 implied vol 是 HW 模型的输出，不是输入。

---

**误区二："在 Monte Carlo 模拟中，我只需要在路径终点（T）计算 payoff 并折现——因为 CVA 是期望损失，不需要中间时点的信息。"**

**错误来源：** 将 CVA 误认为是一个"欧式期权"（payoff 只在到期日决定）。

**实际情况：** CVA 取决于对手方在整个生命周期 [0, T] 中**任何时候**违约的可能性。你需要知道在每个可能违约的时点，衍生品的价值分布。这和你需要整条路径的信息。

在 L1 中我们强调的是"CVA = ∫ EE(t) × dPD(t)"——这个积分需要 EE(t) 在所有 t 上的值，而不仅仅是 T。

---

**误区三："Wrong-Way Risk 只会增加 CVA——你只需要在 CVA 后面乘一个 WWR multiplier（比如 1.5x）就行了。"**

**错误来源：** 将 WWR 简化为一个固定乘数。

**实际情况：** WWR 的影响不是常数乘数——它取决于：
1. 相关性的符号和强度（β 参数）。
2. 衍生品的类型和方向（对于某些头寸，可能存在 Right-Way Risk——这会使 CVA 减少）。
3. 违约风险的期限结构（WWR 在长期可能比短期更显著）。

用一个固定的 multiplier 会掩盖这些 nuance——在某些头寸中这可能保守，在另一些头寸中可能低估。

---

## 5. 动手任务

以下是完整的 Python 实现——从 Hull-White 模拟到 CVA 计算到 WWR 分析。

```python
import numpy as np
from scipy.optimize import bisect
import matplotlib.pyplot as plt
from matplotlib import cm

# ============================================================
# 全局参数设置
# ============================================================
np.random.seed(42)

# 市场参数
NOTIONAL = 100_000_000        # 名义本金 1 亿
MATURITY = 5.0                # 5 年期
FIXED_RATE = 0.03             # 固定利率 3%（年化）
PAYMENT_FREQ = 2              # 固定腿半年付一次
R0 = 0.025                    # 初始短期利率 2.5%

# Hull-White 参数
HW_A = 0.03                   # 均值回归速度
HW_SIGMA = 0.01               # 利率波动率

# Monte Carlo 参数
N_PATHS = 10_000              # 路径数
N_STEPS = 60                  # 时间步数（月度）
TIMES = np.linspace(0, MATURITY, N_STEPS + 1)
DT = MATURITY / N_STEPS

# 对手方信用参数
RECOVERY = 0.40
CDS_MATURITIES = [1.0, 3.0, 5.0]
CDS_SPREADS_BP = [50, 80, 120]
CDS_SPREADS = [s / 10000.0 for s in CDS_SPREADS_BP]
R_DISCOUNT = R0                # 无风险折现率 = 初始短期利率（简化）

# Wrong-Way Risk 参数
WWR_BETA = 1.0                 # β > 0 = WWR, β < 0 = RWR, β = 0 = 独立

print("=" * 70)
print("CVA 全流程计算：Hull-White Monte Carlo + Wrong-Way Risk")
print("=" * 70)
print(f"名义本金: ${NOTIONAL:,.0f}")
print(f"互换: 支付固定 {FIXED_RATE*100:.1f}%, 收取浮动, 期限 {MATURITY}年")
print(f"Hull-White: a={HW_A}, σ={HW_SIGMA}")
print(f"Monte Carlo: {N_PATHS} 路径 × {N_STEPS} 步")
print(f"对手方 CDS: {CDS_SPREADS_BP} bp at {CDS_MATURITIES}Y")
print(f"回收率: {RECOVERY*100:.0f}%")
print()

# ============================================================
# Step 1: CDS Bootstrap → 风险率 λ(t) 和 PD(t)
# ============================================================

def annuity_factor(r, lam, T):
    rate = r + lam
    if abs(rate) < 1e-12:
        return T
    return (1.0 - np.exp(-rate * T)) / rate

def cds_spread_from_hazards(r, R, maturities, hazards):
    prem_pv = 0.0
    prot_pv = 0.0
    survival = 1.0
    t_start = 0.0
    for i, T in enumerate(maturities):
        lam = hazards[i]
        dt = T - t_start
        ann = annuity_factor(r, lam, dt)
        prem_pv += survival * ann
        prot_pv += survival * lam * ann
        survival *= np.exp(-lam * dt)
        t_start = T
    return (1.0 - R) * prot_pv / prem_pv

def bootstrap_hazards(r, R, maturities, spreads):
    hazards = []
    for j, (T_j, s_j) in enumerate(zip(maturities, spreads)):
        def obj(lam_j):
            test = hazards + [lam_j]
            return cds_spread_from_hazards(r, R, maturities[:j+1], test) - s_j
        lam_j = bisect(obj, 0.0001, 0.50, xtol=1e-8)
        hazards.append(lam_j)
    return hazards

def cumulative_pd(hazards, maturities, t):
    """计算累积违约概率 PD(t) = 1 - exp(-∫λ(u)du)"""
    cumulative_hazard = 0.0
    t_start = 0.0
    for i, T in enumerate(maturities):
        lam = hazards[i]
        if t <= T:
            cumulative_hazard += lam * (t - t_start)
            return 1.0 - np.exp(-cumulative_hazard)
        else:
            cumulative_hazard += lam * (T - t_start)
            t_start = T
    return 1.0 - np.exp(-cumulative_hazard)

hazards = bootstrap_hazards(R_DISCOUNT, RECOVERY, CDS_MATURITIES, CDS_SPREADS)

print("--- Step 1: CDS Bootstrap 结果 ---")
for T, s_bp, lam in zip(CDS_MATURITIES, CDS_SPREADS_BP, hazards):
    print(f"  T={T:.0f}Y: CDS={s_bp} bp  →  λ={lam*10000:.1f} bp")
print(f"  5Y 累积违约概率: {cumulative_pd(hazards, CDS_MATURITIES, 5.0)*100:.2f}%")
print()

# ============================================================
# Step 2: Hull-White 模型 Monte Carlo 模拟
# ============================================================

def hull_white_simulate(r0, a, sigma, times, n_paths, seed=42):
    """
    Hull-White 模型的 Euler-Maruyama 离散化模拟。

    动态: dr = a*(θ(t) - r)*dt + σ*dW

    为了简化，我们使用一个近似：假设 θ(t) 匹配初始期限结构，
    使得 E[r(t)] ≈ f(0,t)（初始瞬时远期利率）。
    对于本课的教学目的，我们使用 θ ≈ f(0,t) + σ²*(1-exp(-2at))/(2a²)。

    简化实现：直接用闭式解的分布性质模拟 r(t)。
    r(t) 在 HW 模型下的分布是正态的：
    E[r(t)] = r0*exp(-a*t) + ∫_0^t exp(-a(t-u))*a*θ(u)*du
    当 θ 精确匹配初始期限结构时，E[r(t)] = f(0,t) + σ²*(1-exp(-a*t))²/(2a²)。

    对于本教学示例，使用简化 θ(t) = r0（常数均值），这样：
    r(t+dt) = r(t) + a*(r0 - r(t))*dt + σ*sqrt(dt)*Z
    """
    np.random.seed(seed)
    n_steps = len(times) - 1
    dt = times[1] - times[0]

    # 使用精确的 Hull-White 闭式解递推
    # r(t+dt) = r(t)*exp(-a*dt) + θ*(1-exp(-a*dt)) + σ*sqrt((1-exp(-2a*dt))/(2a))*Z
    # 其中 θ = r0（常数均值回归水平——简化）
    rates = np.zeros((n_paths, n_steps + 1))
    rates[:, 0] = r0

    exp_adt = np.exp(-a * dt)
    vol_term = sigma * np.sqrt((1.0 - np.exp(-2.0 * a * dt)) / (2.0 * a))
    theta_term = r0 * (1.0 - exp_adt)

    for i in range(1, n_steps + 1):
        Z = np.random.randn(n_paths)
        rates[:, i] = rates[:, i-1] * exp_adt + theta_term + vol_term * Z
        # 防止负利率（简化处理）
        rates[:, i] = np.maximum(rates[:, i], -0.05)

    return rates

print("--- Step 2: Hull-White Monte Carlo 模拟 ---")
rates = hull_white_simulate(R0, HW_A, HW_SIGMA, TIMES, N_PATHS)
print(f"  模拟完成: {N_PATHS} 条利率路径, 每路径 {N_STEPS+1} 个时点")
print(f"  初始利率 r(0) = {R0*100:.2f}%")
print(f"  终端利率 r(T) 均值 = {np.mean(rates[:, -1])*100:.2f}%")
print(f"  终端利率 r(T) 标准差 = {np.std(rates[:, -1])*100:.2f}%")
print()

# ============================================================
# Step 3: 每条路径上计算互换价值
# ============================================================

def swap_value_on_path(rate_path, times, fixed_rate, freq, notional, a, sigma):
    """
    在一条利率路径上，计算每个时点的互换价值。

    互换：银行支付固定利率、收取浮动利率。

    方法：在每个时点 t_i，互换的剩余价值 = 剩余浮动腿的 PV - 剩余固定腿的 PV。

    使用 Hull-White 模型的零息债券公式：
    P(t, T) = A(t, T) * exp(-B(t, T) * r(t))

    浮动腿 PV（重置日之后）= notional * (P(t, t_next_reset) - P(t, T_final))
    固定腿 PV = notional * fixed_rate/freq * Σ P(t, T_k)
    """
    n_total = len(rate_path)
    swap_values = np.zeros(n_total)

    for i in range(n_total):
        t = times[i]
        ri = rate_path[i]
        remaining = times[-1] - t

        if remaining < 1e-10:
            swap_values[i] = 0.0
            continue

        # 确定剩余付息日
        # 从 t 到 T（到期），按半年的间隔
        n_remain = int(np.ceil(remaining * freq))
        if n_remain <= 0:
            swap_values[i] = 0.0
            continue

        payment_times = np.array([t + k/freq for k in range(1, n_remain + 1)])
        payment_times = payment_times[payment_times <= times[-1]]

        if len(payment_times) == 0:
            swap_values[i] = 0.0
            continue

        # 使用 HW 零息债券公式
        # B(tau) = (1 - exp(-a*tau)) / a
        taus = payment_times - t
        B_vals = (1.0 - np.exp(-a * taus)) / a

        # 简化：对教学目的，使用近似 A(t,T) ≈ exp(-r0*(T-t))
        # 完整的 A(t,T) 需要初始期限结构——这里我们做简化
        # 折现因子 P(t,T) ≈ exp(-B*ri) * exp(-r0*tau + B*f(0,t)) ≈ exp(-B*ri) * DF_mkt(T)/DF_mkt(t)
        # 进一步简化为: P(t,T) ≈ exp(-(r0 + B*(ri-r0))*tau)

        # 简化折现因子（用于教学）
        zero_prices = np.exp(-B_vals * ri - R0 * (taus - B_vals))

        # 固定腿 PV
        fixed_pv = notional * (fixed_rate / freq) * np.sum(zero_prices)

        # 浮动腿 PV: 简化 = notional * (P(t, t+0.5) - P(t, T_final)) 对所有剩余期
        # 更精确: notional * (1 - P(t, T_final)) 对于刚重置后的swap
        # 再简化：浮动腿 PV ≈ notional * (1 - zero_prices[-1])（假设浮动利率与折现率一致时的简化）
        # 对于真实教学，使用更准确的公式
        float_pv = notional * (1.0 - zero_prices[-1])

        # 银行支付固定、收取浮动 → swap_value = float_pv - fixed_pv
        swap_values[i] = float_pv - fixed_pv

    return swap_values

# 为了计算效率，对所有路径同时计算
# 简化：先分配数组
swap_value_matrix = np.zeros((N_PATHS, N_STEPS + 1))

print("--- Step 3: 计算每条路径上的互换价值 ---")
print("  正在计算...", end="", flush=True)

for p in range(N_PATHS):
    swap_value_matrix[p, :] = swap_value_on_path(
        rates[p, :], TIMES, FIXED_RATE, PAYMENT_FREQ, NOTIONAL, HW_A, HW_SIGMA
    )

print(" 完成")
print(f"  初始互换价值 (mean) = ${np.mean(swap_value_matrix[:, 0]):,.0f}")
print(f"  初始互换价值 (std)  = ${np.std(swap_value_matrix[:, 0]):,.0f}")
print(f"  终端互换价值 (all)   = 0（到期确定）")
print()

# ============================================================
# Step 4: EE Profile 计算
# ============================================================

ee_profile = np.zeros(N_STEPS + 1)
for i in range(N_STEPS + 1):
    positive_exposures = np.maximum(swap_value_matrix[:, i], 0)
    ee_profile[i] = np.mean(positive_exposures)

# ENE profile（用于参考）
ene_profile = np.zeros(N_STEPS + 1)
for i in range(N_STEPS + 1):
    negative_exposures = np.maximum(-swap_value_matrix[:, i], 0)
    ene_profile[i] = np.mean(negative_exposures)

print("--- Step 4: EE Profile ---")
print(f"  {'Time':>6s}  {'EE ($)':>14s}  {'EE/Notional':>12s}")
print(f"  {'-'*40}")
for yr in [0.0, 0.5, 1.0, 1.5, 2.0, 2.5, 3.0, 4.0, 5.0]:
    idx = np.argmin(np.abs(TIMES - yr))
    print(f"  {yr:4.1f}Y  ${ee_profile[idx]:12,.0f}  {ee_profile[idx]/NOTIONAL*100:10.2f}%")

# 找到峰值
peak_idx = np.argmax(ee_profile)
print(f"\n  EE 峰值: t={TIMES[peak_idx]:.2f}Y, EE=${ee_profile[peak_idx]:,.0f} "
      f"({ee_profile[peak_idx]/NOTIONAL*100:.2f}% of notional)")
print()

# ============================================================
# Step 5: CVA 积分（无 WWR 基准情景）
# ============================================================

def compute_cva(times, ee, hazards, cds_maturities, recovery, r):
    """计算 CVA = LGD × Σ DF(t_mid) × EE_mid × ΔPD"""
    LGD = 1.0 - recovery
    cva = 0.0
    cva_by_interval = []

    for i in range(1, len(times)):
        t_mid = (times[i-1] + times[i]) / 2.0
        ee_mid = (ee[i-1] + ee[i]) / 2.0
        pd_prev = cumulative_pd(hazards, cds_maturities, times[i-1])
        pd_curr = cumulative_pd(hazards, cds_maturities, times[i])
        delta_pd = pd_curr - pd_prev
        df = np.exp(-r * t_mid)
        contrib = LGD * df * ee_mid * delta_pd
        cva += contrib
        cva_by_interval.append((t_mid, contrib))

    return cva, cva_by_interval

cva_base, cva_contrib_base = compute_cva(
    TIMES, ee_profile, hazards, CDS_MATURITIES, RECOVERY, R_DISCOUNT
)

print("--- Step 5: CVA 积分（无 WWR 基准） ---")
print(f"  CVA (基准) = ${cva_base:,.0f}")
print(f"  CVA / Notional = {cva_base/NOTIONAL*100:.4f}% = {cva_base/NOTIONAL*10000:.2f} bp")

# CVA 验证：应在 notional 的 0.1-1% 范围内
if 0.001 <= cva_base/NOTIONAL <= 0.01:
    print("  验证通过: CVA 在 notional 的 0.1-1% 范围内")
else:
    print(f"  注意: CVA = {cva_base/NOTIONAL*100:.2f}% of notional，检查参数")

print()

# ============================================================
# Step 6: Wrong-Way Risk 分析
# ============================================================

def compute_cva_with_wwr(rates, times, swap_values, hazards, cds_maturities,
                          recovery, r, wwr_beta, r0):
    """
    Wrong-Way Risk CVA 计算。

    方法：在每条路径上，利率水平影响违约概率。
    λ_adj(t, r) = λ_base(t) × exp(β × (r(t) - r0))
    然后计算每条路径的条件生存概率和违约概率。
    """
    LGD = 1.0 - recovery
    n_paths = rates.shape[0]
    n_steps = len(times) - 1

    cva_total = 0.0
    cva_contrib_wwr = []

    for i in range(1, n_steps + 1):
        t_mid = (times[i-1] + times[i]) / 2.0
        df = np.exp(-r * t_mid)
        dt = times[i] - times[i-1]

        # 对每条路径，计算该区间内的条件违约概率
        ee_sum = 0.0
        for p in range(n_paths):
            # 路径 p 在 t_{i-1} 到 t_i 的平均利率
            r_avg = (rates[p, i-1] + rates[p, i]) / 2.0

            # WWR 调整的风险率
            lam_wwr_factor = np.exp(wwr_beta * (r_avg - r0))
            # 使用第一段风险率的基准（简化）
            lam_base = hazards[0] if times[i-1] < cds_maturities[0] else (
                hazards[1] if times[i-1] < cds_maturities[1] else hazards[2]
            )
            lam_adj = lam_base * lam_wwr_factor

            # 该区间违约概率（简化，使用调整后的 λ）
            # 需要累积到 t_{i-1} 的生存概率...
            # 简化：只用当前区间的近似
            delta_pd_adj = 1.0 - np.exp(-lam_adj * dt)

            # 仅当互换有正价值时才计入
            v_pos = max(swap_values[p, i-1], 0)  # 使用区间开头的暴露（简化）
            ee_p = v_pos

            ee_sum += ee_p * delta_pd_adj

        ee_avg_weighted = ee_sum / n_paths
        contrib = LGD * df * ee_avg_weighted
        cva_total += contrib
        cva_contrib_wwr.append((t_mid, contrib))

    return cva_total, cva_contrib_wwr

print("--- Step 6: Wrong-Way Risk 分析 ---")
betas = [-1.0, -0.5, 0.0, 0.5, 1.0, 2.0]
wwr_results = {}

for beta in betas:
    if beta == 0.0:
        cva_val, _ = cva_base, cva_contrib_base
    else:
        cva_val, _ = compute_cva_with_wwr(
            rates, TIMES, swap_value_matrix, hazards, CDS_MATURITIES,
            RECOVERY, R_DISCOUNT, beta, R0
        )
    wwr_results[beta] = cva_val
    label = "RWR" if beta < 0 else ("WWR" if beta > 0 else "基准(独立)")
    print(f"  β={beta:+.1f} ({label:>12s}): CVA=${cva_val:,.0f} "
          f"({cva_val/cva_base*100:.0f}% of base case)")
print()

# ============================================================
# 可视化
# ============================================================
print("生成可视化图表...")

fig = plt.figure(figsize=(20, 14))

# ---- 1. 利率路径（前50条） ----
ax1 = fig.add_subplot(3, 3, 1)
for p in range(min(50, N_PATHS)):
    ax1.plot(TIMES, rates[p, :] * 100, alpha=0.15, color='blue', linewidth=0.5)
mean_rate = np.mean(rates, axis=0) * 100
ax1.plot(TIMES, mean_rate, 'r-', linewidth=2, label='Mean rate')
ax1.axhline(y=R0*100, color='gray', linestyle='--', alpha=0.5, label=f'r0={R0*100:.1f}%')
ax1.set_xlabel('Time (years)')
ax1.set_ylabel('Short Rate (%)')
ax1.set_title('Hull-White Simulated Rate Paths (first 50)')
ax1.legend(fontsize=7)
ax1.grid(True, alpha=0.3)

# ---- 2. 互换价值路径（前50条） ----
ax2 = fig.add_subplot(3, 3, 2)
for p in range(min(50, N_PATHS)):
    ax2.plot(TIMES, swap_value_matrix[p, :] / 1e6, alpha=0.12, color='green', linewidth=0.5)
ax2.axhline(y=0, color='black', linestyle='-', linewidth=0.8)
ax2.set_xlabel('Time (years)')
ax2.set_ylabel('Swap Value (百万美元)')
ax2.set_title('Swap Value Paths (first 50, pay fixed 3%)')
ax2.grid(True, alpha=0.3)

# ---- 3. EE 与 ENE Profile ----
ax3 = fig.add_subplot(3, 3, 3)
ax3.fill_between(TIMES, ee_profile/1e6, alpha=0.3, color='blue', label='EE')
ax3.plot(TIMES, ee_profile/1e6, 'b-', linewidth=2)
ax3.fill_between(TIMES, ene_profile/1e6, alpha=0.3, color='red', label='ENE')
ax3.plot(TIMES, ene_profile/1e6, 'r-', linewidth=2)
ax3.set_xlabel('Time (years)')
ax3.set_ylabel('Exposure (百万美元)')
ax3.set_title('EE and ENE Profiles')
ax3.legend()
ax3.grid(True, alpha=0.3)
ax3.axhline(y=0, color='gray', linestyle=':', alpha=0.5)

# ---- 4. EE 占名义本金百分比 ----
ax4 = fig.add_subplot(3, 3, 4)
ax4.plot(TIMES, ee_profile/NOTIONAL*100, 'b-', linewidth=2)
ax4.fill_between(TIMES, 0, ee_profile/NOTIONAL*100, alpha=0.2, color='blue')
ax4.set_xlabel('Time (years)')
ax4.set_ylabel('EE (% of Notional)')
ax4.set_title('EE as % of Notional')
ax4.grid(True, alpha=0.3)
# 标注峰值
peak_y = ee_profile[peak_idx]/NOTIONAL*100
ax4.annotate(f'Peak: {TIMES[peak_idx]:.1f}Y, {peak_y:.2f}%',
             xy=(TIMES[peak_idx], peak_y),
             xytext=(TIMES[peak_idx]+1, peak_y+0.3),
             arrowprops=dict(arrowstyle='->', color='red'),
             fontsize=9, color='red')

# ---- 5. 违约概率 ----
ax5 = fig.add_subplot(3, 3, 5)
t_fine = np.linspace(0.05, MATURITY, 100)
pd_fine = [cumulative_pd(hazards, CDS_MATURITIES, t)*100 for t in t_fine]
pd_marginal = np.diff([0] + pd_fine)
ax5.bar(t_fine[1:], pd_marginal, width=0.05, alpha=0.7, color='red')
ax5.set_xlabel('Time (years)')
ax5.set_ylabel('Marginal PD (%)')
ax5.set_title('Marginal Default Probability (from CDS curve)')
ax5.grid(True, alpha=0.3)

# ---- 6. CVA 逐年贡献 ----
ax6 = fig.add_subplot(3, 3, 6)
contrib_times = [c[0] for c in cva_contrib_base]
contrib_vals = np.array([c[1] for c in cva_contrib_base])
ax6.bar(contrib_times, contrib_vals/1e3, width=0.08, alpha=0.7, color='orange')
ax6.set_xlabel('Time (years)')
ax6.set_ylabel('CVA Contribution (千美元)')
ax6.set_title('CVA Contribution by Time Bucket (Base)')
ax6.grid(True, alpha=0.3)

# ---- 7. 累计 CVA ----
ax7 = fig.add_subplot(3, 3, 7)
cumsum_cva = np.cumsum(contrib_vals)
ax7.plot(contrib_times, cumsum_cva/1e3, 'r-', linewidth=2)
ax7.fill_between(contrib_times, 0, cumsum_cva/1e3, alpha=0.2, color='red')
ax7.set_xlabel('Time (years)')
ax7.set_ylabel('Cumulative CVA (千美元)')
ax7.set_title('Cumulative CVA Over Time')
ax7.grid(True, alpha=0.3)

# ---- 8. Wrong-Way Risk 对比 ----
ax8 = fig.add_subplot(3, 3, 8)
betas_plot = sorted(wwr_results.keys())
cvas_plot = [wwr_results[b] for b in betas_plot]
colors_wwr = ['green' if b < 0 else ('blue' if b == 0 else 'red') for b in betas_plot]
ax8.bar(range(len(betas_plot)), [c/1e3 for c in cvas_plot],
        color=colors_wwr, edgecolor='black', alpha=0.8)
ax8.set_xticks(range(len(betas_plot)))
ax8.set_xticklabels([f'β={b}' for b in betas_plot], fontsize=8)
ax8.set_ylabel('CVA (千美元)')
ax8.set_title('Wrong-Way Risk: CVA vs β')
ax8.grid(True, alpha=0.3, axis='y')

# ---- 9. WWR CVA Ratio ----
ax9 = fig.add_subplot(3, 3, 9)
cva_ratios = [c/cva_base for c in cvas_plot]
ax9.plot(betas_plot, cva_ratios, 'o-', color='purple', linewidth=2, markersize=10)
ax9.axhline(y=1.0, color='gray', linestyle='--', alpha=0.5, label='Base case')
ax9.axvline(x=0, color='black', linestyle=':', alpha=0.3)
ax9.set_xlabel('WWR β parameter')
ax9.set_ylabel('CVA / CVA_base')
ax9.set_title('WWR Impact: CVA Ratio vs β')
ax9.legend(fontsize=8)
ax9.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('cva_full_calculation.png', dpi=150, bbox_inches='tight')
plt.show()

# ============================================================
# 结果汇总
# ============================================================
print()
print("=" * 70)
print("最终结果汇总")
print("=" * 70)
print(f"1. 互换估值（t=0 均值）: ${np.mean(swap_value_matrix[:, 0]):,.0f}")
print(f"2. EE 峰值: t={TIMES[peak_idx]:.1f}Y, EE=${ee_profile[peak_idx]:,.0f} "
      f"({ee_profile[peak_idx]/NOTIONAL*100:.2f}% of notional)")
print(f"3. CVA (基准, β=0): ${cva_base:,.0f} ({cva_base/NOTIONAL*10000:.2f} bp)")
print(f"4. CVA (WWR, β={WWR_BETA}): ${wwr_results[WWR_BETA]:,.0f} "
      f"({wwr_results[WWR_BETA]/cva_base*100:.1f}% of base)")
print(f"5. WWR 影响: +${wwr_results[WWR_BETA] - cva_base:,.0f} "
      f"(+{(wwr_results[WWR_BETA]/cva_base - 1)*100:.1f}%)")

# 验证 EE profile 形状
ee_increasing = np.all(np.diff(ee_profile[:peak_idx+1]) >= -1)  # 允许小噪音
ee_decreasing = np.all(np.diff(ee_profile[peak_idx:]) <= 1)
if ee_increasing and ee_decreasing:
    print(f"6. EE profile 形状验证: 通过（先增后减，峰值在 t={TIMES[peak_idx]:.1f}Y）")
else:
    print(f"6. EE profile 形状验证: 注意——形状可能不是严格的先增后减")

# 验证 CVA 量级
pct = cva_base / NOTIONAL * 100
if 0.01 <= pct <= 1.0:
    print(f"7. CVA 量级验证: 通过（{pct:.3f}% of notional，在 0.01-1% 范围内）")
else:
    print(f"7. CVA 量级验证: {pct:.3f}% of notional（可能在典型范围边缘）")

print()
print("=" * 70)
print("计算完成。所有图表已保存。")
print("=" * 70)

# ============================================================
# 补充分析：CVA 对 Hull-White 参数的敏感度
# ============================================================
print()
print("--- 补充：CVA 对 Hull-White 参数的敏感度 ---")
print(f"{'a':>6s}  {'σ':>6s}  {'CVA ($)':>12s}  {'CVA (bp)':>10s}")
print("-" * 45)

for a_test in [0.01, 0.03, 0.05]:
    for sig_test in [0.005, 0.01, 0.015]:
        rates_test = hull_white_simulate(R0, a_test, sig_test, TIMES, 2000, seed=99)
        sw_mtx_test = np.zeros((2000, N_STEPS + 1))
        for p in range(2000):
            sw_mtx_test[p, :] = swap_value_on_path(
                rates_test[p, :], TIMES, FIXED_RATE, PAYMENT_FREQ, NOTIONAL, a_test, sig_test
            )
        ee_test = np.array([np.mean(np.maximum(sw_mtx_test[:, i], 0)) for i in range(N_STEPS+1)])
        cva_test, _ = compute_cva(TIMES, ee_test, hazards, CDS_MATURITIES, RECOVERY, R_DISCOUNT)
        print(f"  {a_test:4.2f}  {sig_test:4.3f}  ${cva_test:10,.0f}  {cva_test/NOTIONAL*10000:8.2f} bp")

print()
print("分析：")
print("  - a（均值回归速度）↑ → 利率波动受控 → EE ↓ → CVA ↓")
print("  - σ（波动率）↑ → 利率波动加剧 → EE ↑ → CVA ↑")
```

---

## 6. 本节验收

完成本节前，确认能回答：

1. 能从零编写 Hull-White 模型的 Euler 离散化代码，模拟 10,000 条利率路径。
2. 能在每条路径上计算互换的价值，并验证初始价值接近于 0（at-the-money 条件）。
3. 能计算 EE(t) profile，验证其"先增后减"的形状，并找到峰值位置和量级。
4. 能使用 CDS bootstrap 得到的 PD(t) 与 EE(t) 积分得到 CVA，并验证 CVA 在合理的量级范围内。
5. 能实现 Wrong-Way Risk 的简化模型（β 参数），并解释当 β > 0（利率上升增加违约概率）时，CVA 为什么会增加。
6. 能解释：如果头寸方向是"收取固定、支付浮动"，WWR 的方向会如何变化。

若无法完成：
- 问题 1 → §5 代码中的 `hull_white_simulate` 函数
- 问题 2 → §5 代码中的 `swap_value_on_path` 函数 + Step 3 输出验证
- 问题 3 → §3.1 的预期结果 + 可视化图 3/4
- 问题 4 → §5 代码中的 `compute_cva` 函数 + Step 5 输出验证
- 问题 5 → §5 代码中的 `compute_cva_with_wwr` 函数 + Step 6 的对比输出
- 问题 6 → §2.3 的 WWR 来源分析（方向取决于头和方和对手方的风险暴露）

---

## 7. 自测题

**题 1（概念）**：你在 EE profile 图中观察到：对于同一笔互换，当 Hull-White 的均值回归速度 a 增加时，EE 峰值下降了。解释这个现象。

<details>
<summary>查看答案</summary>

Hull-White 模型中的 a 控制均值回归的速度。a 越大，利率被"拉回"均值的力度越大。这导致两个效应：

1. **利率的长期方差减小：** 在 HW 模型下，r(t) 的方差为 σ² × (1 - exp(-2at)) / (2a)。当 a → ∞ 时，方差 → σ²/(2a)（常数，很小）。当 a → 0 时（无均值回归，接近随机游走），方差 ≈ σ² × t（随时间线性增长）。所以 a 越大，利率的长期不确定性越小。

2. **互换价值的方差减小：** 互换价值取决于未来利率的预期路径。利率的不确定性越小 → 互换价值的分布越窄 → max(V, 0) 的期望值（即 EE）越小。

**金融直觉：** 均值回归速度代表了货币政策或经济基本面对利率的"锚定"效果。a 大 → 央行对利率的控制力强 → 市场对长期利率的预期更窄 → 衍生品的远期暴露更小 → CVA 更低。a 小 → 利率可能漂移到很远 → 尾部风险更大 → EE 和 CVA 更高。

</details>

**题 2（计算）**：在 CVA 的时间贡献图中，你观察到最大贡献出现在约 2-3 年。但 EE 峰值出现在约 1.5-2 年。为什么 CVA 贡献峰值晚于 EE 峰值？

<details>
<summary>查看答案</summary>

CVA 贡献 = LGD × DF × EE(t) × ΔPD(t)。

两个时间依赖的因子在竞争：
- **EE(t)：** 在 1.5-2 年达到峰值，然后衰减。
- **ΔPD(t)：** 边际违约概率。在常数风险率下，ΔPD = λ × exp(-λt) × Δt——它在早期是最大的（因为生存概率高，但生存概率 × 风险率 = 违约密度在 t=0 时 = λ）。等等，边际违约概率密度 f_τ(t) = λ × exp(-λt) 在 t=0 时最大！但这是因为 exp(-λt) 衰减了...

实际上 f_τ(t) = λ × exp(-λt)，它的形状是指数衰减——在 t=0 时最大！那为什么 CVA 贡献峰值比 EE 峰值晚？

让我们更仔细地看：CVA 贡献 ∝ EE(t) × λ × exp(-λt)。这相当于两个因子的乘积：
- EE(t)：先增后减，峰值在 ~1.5-2Y。
- exp(-λt)：指数衰减，从 1 开始单调递减。

乘积的峰值取决于两个因子的相对强度。在常数 λ 下：
CVA contrib(t) = const × EE(t) × λ × exp(-λt)

对较小的 λ（如 λ = 0.02），exp(-λt) 衰减很慢（5 年后 exp(-0.1) ≈ 0.90，仍然接近 1）。所以 CVA 贡献的时间形状主要由 EE(t) 决定——峰值与 EE 峰值接近但不完全相同。

但在本课的 case 中（λ_1 = 83 bp，λ_2 = 150 bp，λ_3 = 200 bp），λ 在后期更大。这带来了两个效应：
1. 早期的 exp(-λ_1 t) 衰减慢。
2. 后期的 ΔPD 更大（因为后期 λ_3 更大，且生存概率仍然较高）。

综合起来：虽然边际违约密度在早期较高，但 EE 在早期很低（从 0 开始增长）。CVA 贡献的峰值是 EE 增长和 ΔPD 衰减的交点——通常在 EE 峰值后 0.5-1 年。

具体验证（用 §5 代码的数值）：如果 λ 分段且后期更大，CVA 贡献峰值可能显著晚于 EE 峰值。

</details>

**题 3（综合）**：假设你是 CVA desk 的交易员。你观察到本课计算出的 CVA 为 $200,000。你如何对冲这个 CVA？列出对冲方案的步骤，并说明对冲的最大挑战是什么。

<details>
<summary>查看答案</summary>

**CVA 对冲方案：**

1. **信用风险对冲（Credit hedge）：** 购买对手方的 CDS 保护。
   - 名义本金：$200,000 / (LGD × 平均 DF × EE_avg) ≈ 需要计算最合适的名义本金使得 CDS 保护的 DV01 匹配 CVA 的信用敏感度（CVA CS01）。
   - 期限：匹配 CVA 的风险期限结构。可能需要买多个期限的 CDS（如 1Y、3Y、5Y）。
   - 挑战：单名 CDS 流动性差（尤其是对于非主流对手方）。如果对手方没有交易的 CDS，需要使用指数（CDX/iTraxx）或代理对冲。

2. **利率风险对冲（IR hedge）：** 用利率互换或债券期货对冲 EE 对利率的敏感度（CVA Delta/Gamma）。
   - CVA 对利率的敏感度取决于：
     (a) EE 对利率的敏感度（互换本身的 Delta）。
     (b) 折现因子对利率的敏感度。
     (c) （在 WWR 下）违约概率对利率的敏感度。
   - 对冲工具：利率互换（匹配 DV01）、swaption（匹配 Gamma）。
   - 挑战：CVA 的利率敏感度是随时间变化的——需要动态调整对冲比率。

3. **交叉 Greeks 和对冲组合管理：**
   - 同时管理信用 Greeks（CS01）和利率 Greeks（DV01、Gamma）。
   - 监控 CDS-利率的相关性（cross gamma）——在危机中这种相关性会急剧上升（WWR 本身就是一个交叉效应）。

**最大挑战：**

1. **CVA 对冲的"鸡和蛋"问题：** 你对冲 CVA 的行为本身会影响衍生品组合的 EE profile（特别是你用利率互换对冲时，新增的交易改变了组合的 EE）。这是一个递归问题。
2. **单名 CDS 的流动性和基差风险：** 很多 CVA 的目标对手方没有流动的 CDS 市场。使用代理对冲（如 CDX 指数）会引入基差风险（代理和实际对手方的信用利差变动可能不完美相关）。
3. **WWR 使对冲复杂化：** 如果存在 WWR，CVA 对利率和信用的联合变动更敏感——需要对冲交叉 Greeks，而这在流动性不足的市场中极为困难。

</details>

---

## 8. 后续连接

- **CD（衍生品对冲方案）：** L4 让你学会了"如何计算 CVA"，CD 让你实践"如何对冲 CVA"——从识别 Greeks（CVA Delta、CVA Gamma、CVA Vega、CS01）到执行对冲交易到监控对冲效果。
- **XA02（高级 XVA / 监管资本）：** CVA 计算的进阶内容——多对手方 + netting 组合层面的 CVA、用 American Monte Carlo（Longstaff-Schwartz）处理可提前行权的衍生品、使用 copula 方法处理 WWR 的完整建模。
- **FN01（数值方法）：** 提升 Monte Carlo 的效率——方差缩减技术（antithetic variates、control variates、importance sampling）可以将 CVA 的收敛速度提高 2-10 倍。对于需要每天计算的 CVA，效率至关重要。
- **与 DV04 的连接：** 本课的互换估值使用了简化版 Hull-White 的零息债券公式。在真实的利率衍生品定价中，你需要完整的多曲线框架——OIS 折现 + LIBOR projection + basis swap 调整。
- **与 DV05 的连接：** CDS bootstrap 是 CVA 信用端的核心——L1 的 bootstrap 方法直接应用于本课。对手方的信用质量越复杂（如有 CDS 期权结构的信用），CDS 曲线的解释越需要高阶工具。

---

## 9. 来源 / 核验

| 事实 | 来源类型 | 核验日期 | 失效条件 |
|------|---------|---------|---------|
| Hull-White 模型公式与零息债券定价 | Hull & White (1990). "Pricing Interest-Rate Derivative Securities". *Review of Financial Studies*; Brigo & Mercurio (2006) *Interest Rate Models*, Ch.3 | 无需核验 | — |
| CVA 的 Monte Carlo 计算方法 | Gregory (2010). *Counterparty Credit Risk*, Ch.9 | 无需核验 | — |
| EE Profile 的形状特征 | Pykhtin & Zhu (2007). *A Guide to Modelling Counterparty Credit Risk* | 无需核验 | — |
| Wrong-Way Risk 建模方法 | Hull §24.5; Gregory Ch.15; Rosen & Saunders (2012). "CVA the Wrong Way". *Journal of Credit Risk* | 无需核验 | — |
| CDS Bootstrap 方法 | O'Kane (2008). *Modelling Single-name and Multi-name Credit Derivatives*, Ch.6 | 无需核验 | ISDA 模型更新 |
| Hull-White 典型参数范围 | 市场惯例（a: 0.01-0.10, σ: 0.005-0.02） | 2026-07 | 市场条件变化 |
| 数值示例 | 教学构造 | 2026-07 | — |
