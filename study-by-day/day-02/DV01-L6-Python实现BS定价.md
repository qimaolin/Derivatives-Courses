---
course: DV01-期权理论基础
lesson: L6
title: 动手：用 Python 实现 BS 定价
status: active
source_validated_at: 2026-07
type: 代码
---

# Lesson 6：动手——用 Python 实现 BS 定价

> 所属：[[DV01 期权理论基础]] ｜ 课时：约 2 学时
> 前置：L3（BS 公式推导）、L4（风险中性定价）
> 本课工具：Jupyter notebook + Python (NumPy, SciPy, Matplotlib)

---

## 0. 学完你必须能做到

- 能用 Python 从零实现 BS 定价器——支持 Call/Put、可调参数、输出全部中间变量。
- 能画出期权价格随 S、σ、T 变化的曲线，并解释每张图的金融直觉。
- 能用 Put-Call Parity 验证定价器的正确性。
- 能计算并输出所有一阶 Greeks（Delta, Gamma, Vega, Theta, Rho）。
- 能绘制期权的 payoff 图和 P/L 图。
- 能对照公开数据源（如 Yahoo Finance 或 CBOE 的期权链）验证定价器的大致范围。
- 能解释自己代码中每一行的金融含义——不是"调了个函数"，是"这行在算什么、为什么这样算"。

---

## 2. 核心概念

### 完整的 BS 定价器实现

打开 `notebooks/bs-pricing.ipynb`，跟着以下结构逐步实现。

#### Step 1：导入依赖并实现 BS 核心函数

```python
import numpy as np
from scipy.stats import norm
import matplotlib.pyplot as plt

def black_scholes(S, K, T, r, sigma, option_type='call'):
    """
    Black-Scholes 欧式期权定价。
    
    参数：
        S (float): 标的价格
        K (float): 执行价
        T (float): 到期时间（年）
        r (float): 无风险利率（连续复利）
        sigma (float): 波动率（年化）
        option_type (str): 'call' 或 'put'
    
    返回：
        dict: price, d1, d2, Nd1, Nd2, delta, gamma, vega, theta, rho
    
    假设：
        几何布朗运动、恒定波动率、连续交易、无摩擦、欧式。
        有股息时需将 S 替换为 S*exp(-q*T)。
    """
    # Step 1: 计算 d1 和 d2
    d1 = (np.log(S/K) + (r + sigma**2/2)*T) / (sigma*np.sqrt(T))
    d2 = d1 - sigma*np.sqrt(T)
    
    # Step 2: 计算 N(d1) 和 N(d2) —— 这是 Delta 和行权概率
    Nd1 = norm.cdf(d1)
    Nd2 = norm.cdf(d2)
    
    # Step 3: 计算期权价格
    if option_type == 'call':
        price = S * Nd1 - K * np.exp(-r*T) * Nd2
    elif option_type == 'put':
        price = K * np.exp(-r*T) * norm.cdf(-d2) - S * norm.cdf(-d1)
    else:
        raise ValueError("option_type must be 'call' or 'put'")
    
    # Step 4: 计算 Greeks（预习 DV02 的内容）
    # Delta: 期权价格对标的的一阶偏导
    if option_type == 'call':
        delta = Nd1
    else:
        delta = Nd1 - 1
    
    # Gamma: Delta 对标的的偏导（Call 和 Put 相同）
    gamma = norm.pdf(d1) / (S * sigma * np.sqrt(T))
    
    # Vega: 期权价格对波动率的偏导（除以 100 得到 σ 变动 1% 的影响）
    vega = S * np.sqrt(T) * norm.pdf(d1) / 100
    
    # Theta: 期权价格对时间的偏导（除以 365 得到每天的衰减）
    theta_call = (-S * norm.pdf(d1) * sigma / (2*np.sqrt(T)) 
                  - r * K * np.exp(-r*T) * Nd2)
    theta_put = (-S * norm.pdf(d1) * sigma / (2*np.sqrt(T)) 
                 + r * K * np.exp(-r*T) * norm.cdf(-d2))
    theta = theta_call if option_type == 'call' else theta_put
    theta = theta / 365  # 转换为每天
    
    # Rho: 期权价格对利率的偏导（除以 100 得到 r 变动 1% 的影响）
    if option_type == 'call':
        rho = K * T * np.exp(-r*T) * Nd2 / 100
    else:
        rho = -K * T * np.exp(-r*T) * norm.cdf(-d2) / 100
    
    return {
        'price': price,
        'd1': d1, 'd2': d2,
        'Nd1': Nd1, 'Nd2': Nd2,
        'delta': delta, 'gamma': gamma,
        'vega': vega, 'theta': theta, 'rho': rho
    }
```

**关键代码解读：**

- **`norm.cdf(d1)`**：标准正态分布的累积分布函数。N(d1) 在 [0,1] 之间，给出了 Call Delta。
- **`norm.pdf(d1)`**：标准正态分布的概率密度函数 φ(d1) = (1/√(2π))·e^(-d1²/2)。出现在 Gamma、Vega、Theta 的公式中。
- **`np.exp(-r*T)`**：连续复利折现因子。将到期日的 K 折现到今天。
- **Vega 除以 100**：Vega 是 σ 每变动 1 单位（如从 20% 到 21%）的价格变化。÷100 后是 σ 变动 1 个百分点的变化。
- **Theta 除以 365**：公式给出的是年化 Theta。÷365 后是每天的 theta decay。

---

## 3. 具体例子

### 完整运行和验证

```python
# 基础参数
S, K, T, r, sigma = 100, 100, 1.0, 0.05, 0.20

# 计算 Call
call = black_scholes(S, K, T, r, sigma, 'call')
print("=" * 50)
print("BLACK-SCHOLES 期权定价结果")
print("=" * 50)
print(f"标的 S:      {S:.2f}")
print(f"执行价 K:    {K:.2f}")
print(f"到期 T:      {T:.2f} 年")
print(f"利率 r:      {r*100:.2f}%")
print(f"波动率 σ:    {sigma*100:.2f}%")
print("-" * 50)
print(f"Call 价格:   {call['price']:.4f}")
print(f"  d1:        {call['d1']:.4f}   ← ln(S/K) 偏离中心的标准差数")
print(f"  d2:        {call['d2']:.4f}   ← d1 - σ√T")
print(f"  N(d1):     {call['Nd1']:.4f}   ← Delta = 等效股票仓位")
print(f"  N(d2):     {call['Nd2']:.4f}   ← 风险中性下行权概率")
print("-" * 50)
print(f"  Delta:     {call['delta']:.4f}   ← 标的+1, 期权约+Delta")
print(f"  Gamma:     {call['gamma']:.4f}   ← 标的+1, Delta约+Gamma")
print(f"  Vega:      {call['vega']:.4f}   ← σ+1%, 期权约+Vega")
print(f"  Theta:     {call['theta']:.4f}   ← 每过1天, 期权约-Theta")
print(f"  Rho:       {call['rho']:.4f}   ← r+1%, 期权约+Rho")

# 计算 Put 并验证 Put-Call Parity
put = black_scholes(S, K, T, r, sigma, 'put')
parity_lhs = call['price'] - put['price']
parity_rhs = S - K * np.exp(-r * T)
print("-" * 50)
print(f"Put 价格:    {put['price']:.4f}")
print(f"C - P =      {parity_lhs:.6f}")
print(f"S - Ke^-rT = {parity_rhs:.6f}")
print(f"Parity OK:   {abs(parity_lhs - parity_rhs) < 1e-10}")
```

**预期输出：**
```
Call 价格:   10.4506
Put 价格:    5.5735
C - P =      4.8771
S - Ke^-rT = 4.8771
Parity OK:   True
```

### 绘制期权价格曲面

```python
# 期权价格随 S 和 T 的变化
S_range = np.linspace(70, 130, 100)
T_range = np.array([0.1, 0.25, 0.5, 1.0])

fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(14, 5))

# 左图：价格 vs S，不同 T
for T_val in T_range:
    prices = [black_scholes(s, K, T_val, r, sigma)['price'] for s in S_range]
    ax1.plot(S_range, prices, label=f'T={T_val:.2f}')
ax1.axvline(x=K, color='gray', linestyle='--', alpha=0.5, label=f'K={K}')
ax1.set_xlabel('标的价格 S')
ax1.set_ylabel('Call 价格')
ax1.set_title('BS Call 价格：不同到期时间')
ax1.legend()
ax1.grid(True, alpha=0.3)

# 右图：Delta vs S
for T_val in T_range:
    deltas = [black_scholes(s, K, T_val, r, sigma)['delta'] for s in S_range]
    ax2.plot(S_range, deltas, label=f'T={T_val:.2f}')
ax2.axvline(x=K, color='gray', linestyle='--', alpha=0.5)
ax2.axhline(y=0.5, color='red', linestyle=':', alpha=0.5, label='Δ=0.5')
ax2.set_xlabel('标的价格 S')
ax2.set_ylabel('Delta')
ax2.set_title('BS Call Delta：不同到期时间')
ax2.legend()
ax2.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('bs-price-delta.png', dpi=100)
plt.show()
```

**观察要点：**
- 价格曲线在 K 处"拐弯"——payoff 的非线性被时间价值平滑了
- T 越小，曲线越接近折线（payoff 的形状）
- Delta 从 0 → 1，T 越短过渡越陡峭——这是 Gamma 在起作用

### 绘制 Payoff 图 vs P/L 图

```python
S_T_range = np.linspace(60, 140, 200)

# 计算 Call 的 payoff 和 P/L
C_premium = call['price']
payoff_call = np.maximum(S_T_range - K, 0)
pl_call = payoff_call - C_premium

fig, ax = plt.subplots(figsize=(10, 6))
ax.plot(S_T_range, payoff_call, 'b-', linewidth=2, label='Payoff = max(S_T-K, 0)')
ax.plot(S_T_range, pl_call, 'b--', linewidth=2, label=f'P/L (premium={C_premium:.2f})')
ax.axhline(y=0, color='gray', linestyle='-', alpha=0.3)
ax.axvline(x=K, color='gray', linestyle='--', alpha=0.5, label=f'K={K}')
ax.axvline(x=K + C_premium, color='green', linestyle=':', alpha=0.7, 
           label=f'盈亏平衡点={K+C_premium:.2f}')
ax.fill_between(S_T_range, 0, -C_premium, where=(S_T_range <= K), 
                color='red', alpha=0.1, label='最大亏损区域')
ax.set_xlabel('到期标的价格 S_T')
ax.set_ylabel('Payoff / P&L')
ax.set_title('Long Call: Payoff 图 vs P/L 图')
ax.legend()
ax.grid(True, alpha=0.3)
plt.tight_layout()
plt.show()
```

---

## 4. 常见误区

**误区一："我用 `scipy.stats.norm.cdf` 算 N(d1)，不需要理解这个函数在干什么。"**

**错误来源：** 把 BS 的实现当成了"填参数、跑函数、看结果"的黑箱。

**实际情况：** `norm.cdf(d1)` 的逻辑是：给定一个值 d1，计算标准正态分布中随机抽取的值 ≤ d1 的概率。N(d1) = 0.64 意味着"在正态分布中，随机抽一个数，有 64% 的概率它小于或等于 0.35"。这个解释映射到期权定价：Delta = 0.64 意味着"在风险中性世界中，到期时期权实值的概率调整后的"——不是直接的概率，是通过了对数正态变换后的。

---

**误区二："Python 算出来的 BS 价格和 Bloomberg 上的价格不一样——说明我的代码有 bug。"**

**错误来源：** 认为 BS 公式应该精确复现市场价格。

**实际情况：** BS 价格 ≠ 市场价格——这是**预期之内**的。BS 价格只是你在"波动率恒定"的假设下算出来的理论值。市场价格包含了波动率微笑、供需关系、流动性溢价。差值 = 市场对 BS 假设偏差的定价。你后面在 DV03 中会学到：**这个差值就是 IV 和输入 σ 的差——你输入一个 σ，BS 给你价格；你输入市场价格，反解出来的是 IV。两者不同是市场特征，不是代码错误。**

---

## 5. 动手任务

本节的核心任务在 notebook 中完成。关键步骤：

1. **实现 `black_scholes()` 函数**——从零写，不调第三方期权库
2. **验证 Put-Call Parity**——C - P = S - K·e^(-rT)
3. **Greeks 敏感性分析**：
   - 画出 Delta、Gamma、Vega、Theta 随 S 的变化曲线
   - 标注每个 Greek 的最大值位置和含义
4. **Payoff 图绘制**——四种基本位置 + P/L
5. **（可选进阶）与 Yahoo Finance 数据对照**——抓取 AAPL 的期权链，比较 BS 价格和市场价格

---

## 6. 本节验收

完成本节前，确认：

1. `black_scholes()` 函数支持 Call 和 Put，接受 S/K/T/r/σ 五个参数。
2. Put-Call Parity 验证通过（差值 < 1e-10）。
3. 能画出并解释：价格 vs S 的曲线（不同 T）、Delta vs S（不同 T）、Theta vs S（不同 T）。
4. 能手算一个 BS 价格（用 Python 但理解每一步），并解释 d1、d2、N(d1)、N(d2) 的金融含义。
5. 知道 BS 的 8 条假设和每条失效的后果。

---

## 7. 自测题

**题 1（代码）**：修改参数 S=120, K=100（ITM Call）。预测：d1 应该 > 0 还是 < 0？Delta 应该接近 0、0.5 还是 1？用代码验证。

<details>
<summary>查看答案</summary>

S > K → ln(S/K) > 0 → d1 很大 → Delta ≈ 1。这符合直觉：深度 ITM 的 Call 几乎等价于持有标的本身。

```python
r = black_scholes(S=120, K=100, T=0.5, r=0.05, sigma=0.20)
print(f"d1={r['d1']:.2f}, Delta={r['delta']:.4f}")  # d1≈1.99, Delta≈0.977
```
</details>

**题 2（推导）**：从你的代码出发，验证：当 σ → 0 时，Call 价格 → max(S - K·e^(-rT), 0)。

<details>
<summary>查看答案</summary>

当 σ → 0 时，d1 和 d2 → +∞（如果 S > K·e^(-rT)）或 → -∞（如果 S < K·e^(-rT)）。
N(+∞) = 1, N(-∞) = 0。

如果 S > K·e^(-rT) → Call = S×1 - K·e^(-rT)×1 = S - K·e^(-rT)
如果 S < K·e^(-rT) → Call = S×0 - K·e^(-rT)×0 = 0

所以 C → max(S - K·e^(-rT), 0)。当 σ=0 时没有不确定性——期权的价值就是它的"确定性等价"（折现后的内在价值）。

用代码验证：sigma=0.001 时，price ≈ max(S - K*exp(-rT), 0)。
</details>

**题 3（综合）**：抓取一组 AAPL 期权的市场数据（从 Yahoo Finance 或其他免费源），提取 bid-ask 中间价。固定 r=5%（估计），用你的 BS 定价器反推每个期权的 IV。不同 K 的 IV 相同吗？如果不同，这是为什么？

<details>
<summary>查看答案</summary>

不同 K 的 IV 通常不同——这就是波动率微笑（DV03-L2）。ATM 的 IV 通常最低，OTM Put 的 IV 最高。

反推 IV 需要用 Newton-Raphson 方法（在 DV03-L6 中实现）：
```python
from scipy.optimize import brentq
def implied_vol(price, S, K, T, r, opt_type='call'):
    f = lambda s: black_scholes(S, K, T, r, s, opt_type)['price'] - price
    return brentq(f, 0.001, 5.0)
```
</details>

---

## 8. 后续连接

- **直接后续：DV02（Greeks）**——本课的 Delta/Gamma/Vega/Theta/Rho 输出是 DV02 的起点
- **DV03（波动率）**——本课的定价器是 IV 反推的基础
- **FN01（数值方法）**——当解析解不存在时（美式、障碍、Asian），用 FDM/MC/LSM 替代 BS
- **与 QC MQ01/MQ02 的连接：** 本课的 `norm.cdf`、`norm.pdf` 和 Greeks 推导建立在 MQ01/MQ02 的概率和微积分基础之上

---

## 9. 来源 / 核验

| 事实 | 来源类型 | 核验日期 | 失效条件 |
|------|---------|---------|---------|
| BS 定价 + Greeks 公式 | Hull §15, §19 | 无需核验 | 教材新版修订 |
| `scipy.stats.norm` 精度 | SciPy 文档 | 2026-07 | SciPy 版本升级 |
| Put-Call Parity | Hull §11.5 | 无需核验 | — |
| 参数 S=100, K=100 数值 | 教学构造 | 2026-07 | — |
