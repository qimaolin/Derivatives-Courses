---
course: DV02-Greeks体系
lesson: L5
title: 动手：计算期权组合的 Greeks 暴露并设计 delta-gamma hedge
status: active
source_validated_at: 2026-07
type: 代码
---

# Lesson 5：动手——计算期权组合的 Greeks 暴露并设计 delta-gamma hedge

> 所属：[[DV02 Greeks体系]] ｜ 课时：约 2.5 学时
> 前置：DV02 L1-L4（各 Greek 的公式和直觉）
> 本课工具：Jupyter notebook + Python (NumPy, SciPy, Matplotlib)

---

## 0. 学完你必须能做到

- 能对任意多期权组合计算净 Delta/Gamma/Vega/Theta/Rho 暴露矩阵。
- 能设计 delta hedge：选择标的数量消除组合的净 Delta。
- 能设计 delta-gamma hedge：用标的消除 Delta、用另一个期权消除 Gamma——两步解方程组。
- 能用 Monte Carlo 模拟 1000 条标的路径（1 天 horizon），比较对冲前后的 PnL 分布。
- 能解释对冲后残余风险的来源（离散对冲、Vega 暴露、跳空风险）。
- 能根据 Greeks 矩阵判断一个组合的"脆弱点"——哪个 Greek 是最大的风险源。

---

## 1. 问题引入

你是一家券商衍生品台的交易员。今天收盘后，你的期权组合长这样：

| 持仓 | 类型 | 数量 | K | T |
|------|------|------|---|---|
| Long | Call | +100 | 100 | 30天 |
| Short | Call | -50 | 105 | 30天 |
| Long | Put | +80 | 95 | 30天 |

标的 S=100, σ=20%, r=3%。

**你的老板问：** 这个组合明天会亏多少？如果标的跌 3%，你要不要调仓？怎么调？

这些问题的答案不在某一个希腊字母——在于**所有 Greeks 的联合暴露**。这一节教你把 L1-L4 的单一 Greek 知识组装成一份职业级的风险分析。

---

## 2. 核心概念

### 2.1 组合 Greeks 的线性叠加

期权组合的 Greeks 有一个简洁的性质：**它们是线性可加的。**

如果你持有 n 个期权部位，每个部位 i 有数量 q_i（正 = 买入，负 = 卖出），则组合的净暴露 = 各部位的加权和：

```
组合 Delta  = Σ q_i × Delta_i
组合 Gamma  = Σ q_i × Gamma_i
组合 Vega   = Σ q_i × Vega_i
组合 Theta  = Σ q_i × Theta_i
组合 Rho    = Σ q_i × Rho_i
```

**为什么可以这样加？** 因为 Greeks 是一阶/二阶偏导数——偏导数运算是线性的。∂/∂S (V1 + V2) = ∂V1/∂S + ∂V2/∂S。

> **核心结论：** Greeks 不是"每个期权看一眼然后凭感觉判断"。它们是数学上严格可加的暴露度量。一个组合的风险 = 各部位的 Greeks 加总——就像一个投资组合的风险 = 各持股的权重加总。

**限制：** 线性叠加仅在 Greeks 本身是线性时精确。但 Greeks 会随 S, σ, t 变化——这就是为什么对冲需要动态调整。

### 2.2 Delta Hedge 的设计

**问题：** 组合净 Delta = +45（等效持有 45 股标的）。你想消除方向风险——需要卖多少股标的？

**答案：** 卖 45 股。因为 1 股标的的 Delta = 1（标的对自身的偏导 = 1）。

```
对冲后组合 Delta = 原始 Delta + n_hedge × 1 = 0
→ n_hedge = -原始 Delta = -45
```

负号 = 卖出（做空）。对冲成本 = -n_hedge × S = 45 × 100 = 4,500 元（卖出标的收到的现金）。

> **核心结论：** Delta hedge 就是"用 Delta=1 的工具（标的本身）来抵消组合的非零 Delta"。这是最简单的对冲——但它只解决了 Delta，对 Gamma/Vega/Theta 没有影响（标的的 Gamma = Vega = Theta = 0）。

### 2.3 Delta-Gamma Hedge 的设计

Delta hedge 之后，组合 Gamma ≠ 0。标的再动一下，你的 Delta 就变了——你又有了净 Delta 暴露。

**解决方案：** 加入第二个对冲工具——另一个期权。它有非零的 Gamma，可以用来抵消组合的 Gamma。

**问题：** 组合的 Delta = D_port, Gamma = G_port。你有一个对冲期权 H，它的 Delta = D_H, Gamma = G_H。你需要多少股标的（n_S）和多少份对冲期权（n_H）？

**解方程组：**

```
对冲后 Delta = D_port + n_S × 1 + n_H × D_H = 0
对冲后 Gamma = G_port + n_S × 0 + n_H × G_H = 0
```

标的的 Gamma = 0（标的对自身的二阶导 = 0）→ 第一行只涉及 n_S 和 n_H 的 Delta；第二行只涉及 n_H。

**推导步骤（每一步标注为什么成立）：**

1. 从第二行解 n_H：n_H = -G_port / G_H
   [这步成立因为标的的 Gamma=0，所以消除组合 Gamma 只能靠对冲期权的 Gamma]

2. 代入第一行：n_S = -(D_port + n_H × D_H)
   [这步成立因为标的的 Delta=1，所以剩余的 Delta 由标的来消除]

**具体计算示例：**

组合：D_port = +45, G_port = +0.08
对冲期权 H（ATM Call, T=30天）：D_H = 0.55, G_H = 0.04

```
n_H = -0.08 / 0.04 = -2  （卖出 2 份对冲期权）
n_S = -(45 + (-2) × 0.55) = -(45 - 1.1) = -43.9  （卖出 43.9 股标的）
```

对冲后：Delta = 45 + (-43.9) + (-2)×0.55 = 0 ✓；Gamma = 0.08 + 0 + (-2)×0.04 = 0 ✓。

> **核心结论：** Delta-gamma hedge 用两个工具（标的 + 一个期权）解决两个约束（Delta=0 + Gamma=0）。但对冲后你的 Vega 和 Theta 不为零——它们被对冲期权的 Vega/Theta 改变了。更复杂的对冲（delta-gamma-vega hedge）需要第三个工具——这超出了本课范围，但在 CD Capstone 中会涉及。

### 2.4 Monte Carlo 模拟对冲后的 PnL

对冲后组合的理论 Delta 和 Gamma 为零——但这是在"标的连续变动、你连续调仓"的假设下。真实世界中：
- 你只能在离散时间点调仓（如每天收盘）
- 标的在两次调仓之间可能移动
- 移动之后 Delta 已经不准了（Gamma 效应）

这就是**对冲误差（hedging error）**的来源。

**Monte Carlo 模拟方法（1天 horizon，1000条路径）：**

```
For 每条路径 i = 1 to 1000:
    1. 生成 1 天后的标的价格：S_T = S_0 × exp((r-σ²/2)/252 + σ×√(1/252)×Z)，Z ~ N(0,1)
    2. 计算 1 天后组合的价值 V(S_T, T-1/252)
    3. 计算对冲工具的价值变化
    4. PnL = (V_new - V_old) + 对冲工具的盈亏
```

比较三种情况：
- **无对冲**：裸组合的 PnL 分布——标的涨你就赚、跌你就亏
- **Delta hedge**：只消除 Delta——PnL 波动显著减小，但仍有残余（来自 Gamma）
- **Delta-gamma hedge**：消除 Delta 和 Gamma——PnL 波动进一步减小

> **核心结论：** 对冲不是消除风险——是**转化风险**。Delta hedge 把"方向风险"转化为"Gamma 风险"（标的动了之后 Delta 不准）。Delta-gamma hedge 把"Gamma 风险"转化为"Vega/Theta 风险"和"更高阶的风险"。完全的风险消除是不可能的——对冲的艺术在于把你不想要的风险转化为你能承受的风险。

---

## 3. 具体例子

### 完整示范：组合 Greeks 计算

```python
import numpy as np
from scipy.stats import norm

def bs_greeks(S, K, T, r, sigma, opt_type='call'):
    """计算单一期权的价格和全部 Greeks"""
    d1 = (np.log(S/K) + (r + sigma**2/2)*T) / (sigma*np.sqrt(T))
    d2 = d1 - sigma*np.sqrt(T)
    
    Nd1, Nd2 = norm.cdf(d1), norm.cdf(d2)
    phi_d1 = norm.pdf(d1)
    discount = np.exp(-r*T)
    
    if opt_type == 'call':
        price = S*Nd1 - K*discount*Nd2
        delta = Nd1
        theta = (-S*phi_d1*sigma/(2*np.sqrt(T)) - r*K*discount*Nd2) / 365
    else:
        price = K*discount*norm.cdf(-d2) - S*norm.cdf(-d1)
        delta = Nd1 - 1
        theta = (-S*phi_d1*sigma/(2*np.sqrt(T)) + r*K*discount*norm.cdf(-d2)) / 365
    
    gamma = phi_d1 / (S*sigma*np.sqrt(T))
    vega = S*np.sqrt(T)*phi_d1 / 100
    rho = (K*T*discount*Nd2/100) if opt_type=='call' else (-K*T*discount*norm.cdf(-d2)/100)
    
    return {'price':price, 'delta':delta, 'gamma':gamma, 'vega':vega, 'theta':theta, 'rho':rho}

# 组合定义: [数量, 类型, K, T(年)]
S, sigma, r = 100, 0.20, 0.03
portfolio = [
    (+100, 'call', 100, 30/365),   # Long 100 ATM Call
    (-50,  'call', 105, 30/365),   # Short 50 OTM Call
    (+80,  'put',   95, 30/365),   # Long 80 OTM Put
]

# 计算组合 Greeks
greek_names = ['delta', 'gamma', 'vega', 'theta', 'rho']
port_greeks = {g: 0 for g in greek_names}
details = []

for qty, opt_type, K_val, T_val in portfolio:
    g = bs_greeks(S, K_val, T_val, r, sigma, opt_type)
    details.append({'qty': qty, 'K': K_val, 'type': opt_type, **g})
    for gn in greek_names:
        port_greeks[gn] += qty * g[gn]

print("组合 Greeks 暴露:")
for gn in greek_names:
    print(f"  {gn.capitalize():8s}: {port_greeks[gn]:+.4f}")
```

---

### 你的任务（fading 变式）

修改组合：把 Short Call (K=105) 的数量从 -50 改成 -120。重新计算：
1. 新的净 Delta——比原来大还是小？方向对吗？
2. 净 Gamma 的符号——你是 long gamma 还是 short gamma？
3. 设计 delta-gamma hedge：需要多少股标的 + 多少份 ATM Call？

<details>
<summary>查看答案</summary>

1. 卖出更多 Call → 更负的 Delta → 净 Delta 应该变小（更接近 0 或变负）
2. 卖出 Call = Short Gamma → 更多 Short Call → 净 Gamma 应该变得更负（或从正变负）
3. 用上面的公式解 n_S 和 n_H（对冲期权用 ATM Call, K=100）

具体数字取决于 BS 计算的精度。定性方向：卖出更多 Call = 组合从"净 Long"变成"净 Short"各个 Greek。
</details>

---

## 4. 常见误区

**误区一："Delta hedge 之后组合就没有风险了。"**

**错误来源：** 把 Delta=0 等价为"无风险"——混淆了一阶风险和全部风险。

**实际情况：** Delta hedge 只消除了方向性（一阶）风险。残余风险包括：Gamma（标的动了之后 Delta 不准）、Vega（波动率变了）、Theta（时间过了）、以及更高阶的风险。真正无风险的只有在连续对冲 + BS 全部假设成立的幻想世界中。真实世界里，Delta=0 只是"第一层风险被对冲了"。

---

**误区二："对冲就是买一个相反的期权。"**

**错误来源：** 用"方向相反"的直觉代替了"Greeks 抵消"的数学。

**实际情况：** "买相反的期权"可能在某些 Greeks 上对冲了，在另一些 Greeks 上却加倍了。比如：你 Long ATM Call (Delta≈0.5, Gamma>0, Vega>0)，然后 Short ITM Call (Delta≈0.9, Gamma≈0, Vega≈0) 来对冲 Delta——对冲后你的 Gamma 和 Vega 几乎没变。正确的对冲是**Greeks 匹配**——用对冲工具的 Greeks 来抵消组合的 Greeks，而不是用"方向"。

---

## 5. 动手任务

打开 `notebooks/greeks-hedging.ipynb`，完成以下步骤：

1. **组合 Greeks 计算**：实现上面的 `bs_greeks()` 函数，计算组合的净暴露
2. **Delta hedge 设计**：计算需要的标的数量
3. **Delta-gamma hedge 设计**：解方程组，输出 n_S 和 n_H
4. **Monte Carlo PnL 模拟**：
   - 生成 1000 条标的 1 天路径（252 个交易日/年）
   - 比较三种情况的 PnL 分布：无对冲 / Delta hedge / Delta-gamma hedge
   - 画出直方图，标注标准差
5. **分析**：对冲后 PnL 标准差应显著下降。残余的 PnL 波动从哪来？

---

## 6. 本节验收

完成本节前，确认能回答：

1. 能计算任意组合的净 Greeks 暴露——不只是加总数字，而是理解哪个部位贡献了哪个 Greek。
2. 能解 delta-gamma hedge 的方程组——手工推导每一步。
3. 能解释 Monte Carlo 模拟的结果：为什么对冲后 PnL 仍有波动？
4. 能判断：给定组合的 Greeks，应该优先对冲哪个 Greek？为什么？

若无法完成：问题 1-2 → §2.1-2.3；问题 3 → §2.4；问题 4 → §2.3-2.4。

---

## 7. 自测题

**题 1（概念）**：组合 Delta = 0, Gamma = +0.10。标的明天涨 1%。你的 PnL 大约是多少？方向是赚还是亏？

<details>
<summary>查看答案</summary>

Delta=0 所以一阶 PnL ≈ 0。但 Gamma=+0.10（正）→ 标的动了之后 PnL ≈ ½ × Gamma × (ΔS)² = 0.5 × 0.10 × 1² = +0.05。Long Gamma → 标的波动你赚钱（无论涨跌）。

这就是为什么 Gamma 重要：Delta=0 不代表你对标的变动没有 PnL——你只是对小变动的一阶敏感度为零。二阶效应仍然存在。
</details>

**题 2（推导）**：从 BS PDE 出发：Θ + ½σ²S²Γ + rSΔ - rV = 0。如果组合 Delta=0（delta-neutral），且忽略利率项（假设 r≈0），推导 Theta 和 Gamma 的关系。如果组合是 Short Gamma（Γ<0），Theta 的符号是什么？

<details>
<summary>查看答案</summary>

Delta=0 + r≈0：Θ + ½σ²S²Γ - rV ≈ Θ + ½σ²S²Γ - 0 = Θ + ½σ²S²Γ = 0
→ Θ = -½σ²S²Γ

如果 Γ < 0（Short Gamma）：Θ = -½σ²S² × (负数) = 正数。
→ Short Gamma = Long Theta = 你在收时间价值。

但代价是：标的大波动时 Gamma 会让你亏大钱。Short Gamma 策略的 PnL 分布是"经常小赚、偶尔大亏"——这是典型的"捡硬币、躲压路机"策略。
</details>

**题 3（代码）**：修改组合参数，使得组合的净 Vega 为零但 Gamma 不为零。提示：你需要至少两个期权，它们的 Vega 符号相反但 Gamma 符号不同（或量级不同）。

<details>
<summary>查看答案</summary>

由于 Call 和 Put 的 Vega 总是正的，要达到 Vega=0 需要 Long 和 Short 的部位。但 Call/Put 的 Gamma 也总是正的——所以任何"Long 一个期权 + Short 另一个期权"的组合，Vega 和 Gamma 通常同号。

要使 Vega=0 但 Gamma≠0，你需要不同到期日的期权（Gamma 和 Vega 对 T 的敏感度不同）。例如：
- Long 1份 ATM Call (T=1年)：Vega 大、Gamma 小
- Short 2份 ATM Call (T=1月)：Vega 小（每份）、Gamma 大（每份）

通过调整数量比例，可以让 Vega 抵消（Long Vega ≈ Short Vega）但 Gamma 不抵消（Short Gamma > Long Gamma，净 Gamma < 0）。

这正是 dispersion trading 中出现的结构——不同期限的 Vega/Gamma 比率不同。
</details>

---

## 8. 后续连接

- **直接后续：DV03（波动率）**——Vega 暴露是 DV03 波动率交易的风险度量
- **DV07（结构化产品）**——L5 的组合 Greeks 计算是结构化产品对冲的基础
- **CD（Capstone）**——整个对冲方案的框架从 DV02-L5 的双工具对冲扩展到多工具、多约束
- **与 QC QF04 的连接**：Delta hedging 的滑点和交易成本分析需要 QF04 的微观结构知识

---

## 9. 来源 / 核验

| 事实 | 来源类型 | 核验日期 | 失效条件 |
|------|---------|---------|---------|
| Greeks 线性叠加性质 | Hull §19.3 | 无需核验（偏导数线性性） | — |
| Delta-Gamma Hedge 方程组 | Hull §19.6 | 无需核验 | — |
| Monte Carlo 对冲误差模拟方法 | 教学构造 | 2026-07 | — |
