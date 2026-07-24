---
course: DV06-奇异期权
lesson: L4
title: Cliquet（棘轮期权）与结构化常用奇异期权
status: active
source_validated_at: 2026-07
type: 概念+数学
---

# Lesson 4：Cliquet（棘轮期权）与其他结构化常用奇异期权

> 所属：[[DV06 奇异期权]] ｜ 课时：约 2 学时
> 前置：DV01（期权payoff与定价）、DV02（Greeks）、DV06-L1（Barrier）、DV06-L2（Digital）、DV06-L3（Asian/Lookback）
> 本课工具：纸笔推导 + Python 实现 + Monte Carlo
> **本课与 DV07（结构化产品构造）直接对接。**

---

## 0. 学完你必须能做到

- 能从 payoff 图出发，画出 Cliquet（棘轮期权）的收益锁定机制——"每年保底 3%，收益锁定，开启下一段"。
- 能将 Cliquet 分解为一系列 forward-start option 的串联，理解每一段的独立性。
- 能解释 forward-start option 的定价逻辑：它为什么比标准期权的 Vega 更高、Theta 衰减模式不同。
- 能用 Python 实现 Cliquet 定价（Monte Carlo），展示收益锁定机制如何影响总 payoff。
- 能分析 Cliquet 的 Greeks 特征——特别是 forward-start 的时间衰减模式和跨段 Vega 分布。
- 能识别结构化产品中最常见的嵌入式奇异期权类型：Cliquet、Autocallable、Range Accrual、Worst-of。
- 能说明这些奇异期权与 DV07 结构化产品构造逻辑的直接关系。

---

## 1. 问题引入

### 1.1 一个典型的结构化理财产品

你去银行，理财经理递给你一份产品说明书：

> **"中证 500 指数增强结构性存款，3 年期，每年观察一次。"**
>
> - 第 1 年：如果中证 500 涨幅 ≥ 0%，锁定收益 3%（保底），开启第 2 年。
> - 第 2 年：以第 1 年年末指数为基准，如果涨幅 ≥ 0%，再锁定 3%，否则保底 0%，开启第 3 年。
> - 第 3 年：同上。
> - 到期总收益 = 锁定的各年收益之和。

这就是一份 **Cliquet（棘轮期权/棘轮票息）**。

它的特征：
1. **每段独立重置：** 每年以新的基准（前一年年末价）重新开始。如果某年指数跌了，你不会亏——只是那一年没有收益（下限为 0）。
2. **收益锁定：** 一旦某年产生了收益，这个收益就被"锁死"——不会因为后面年份下跌而回吐。
3. **保底 + 参与：** 每年保底 0%（或固定票息如 3%），上行参与 100%。

### 1.2 从卖方的视角看 Cliquet

卖方卖出了这份产品后，他的 books 上是什么？

**一段一段地看：** 每年固定日期，卖方在当天 short 了一份 1 年到期的 ATM Call（执行价 = 当天的标的价格）。如果该年标的涨了，卖方要付涨幅给你；如果跌了，卖方不付（下限为 0）。

这就是一系列 **forward-start option**——从现在看，每个未来的执行价是"未知的"（将是当时的价格）。定价的挑战：你卖的不是一个期权，而是一串 start date 在未来、K 未知的期权。

**本章的核心问题：Cliquet 是怎么定价的？它的 Greeks 有什么独特之处？为什么它是结构化产品中最常见的嵌入期权？**

---

## 2. 核心概念

### 2.1 从 Payoff 图开始

#### 单段 Cliquet（一段的收益 = 一个 forward-start ATM Call）

```
到期 payoff ^
            |                  /
            |                /
            |              /
            |            /
            |          /
            |        /
            |      /
            |    /
          0 +━━━━━━━━━━━━━━━━━→ S_1 / S_0 - 1（相对收益）
                             0
```

对于单段 Cliquet（第 i 段），payoff = max(S_i - S_{i-1}, 0)，其中 S_i 是第 i 段结束时的价格，S_{i-1} 是第 i 段开始时的价格（也是上一段结束时）。

#### 多段 Cliquet 的累积收益

```
各段收益 ^
         |
         |     ▓   ▓   ▓    ← 锁定收益（不会回吐）
         |     ▓   ▓   ▓
         |  ░  ▓   ▓   ▓
         |  ░  ▓   ▓   ▓    ▓ = 正收益被锁定
         |  ░  ▓   ▓   ▓    ░ = 负收益被截断为 0
         +--+---+---+---+→ 时间
          t1  t2  t3  t4
```

关键机制：
- 第 i 段收益：max(S_i / S_{i-1} - 1, 0) 或 max(S_i / S_{i-1} - 1, floor)
- 每段收益独立计算、独立锁定
- 总收益 = 各段收益之和（或各段收益的某种组合）

#### Cliquet 的两种常见变体

| 类型 | 收益公式 | 典型应用 |
|------|---------|---------|
| 简单 Cliquet | Σ max(S_i/S_{i-1} - 1, 0) | 保本年化票息 |
| 带保底的 Cliquet | Σ max(S_i/S_{i-1} - 1, floor) | "每年至少 X%" |
| 带上限的 Cliquet | Σ min(max(S_i/S_{i-1} - 1, floor), cap) | 控制卖方风险 |
| 全局 floor | max(Σ period_returns, global_floor) | 整体保本 |

---

### 2.1B Cliquet 在结构化产品中的具体位置（来源类型：教学构造）

Cliquet 不是"另一种奇异期权"——它是 DV07 中所有"保底+锁利"类结构化产品的定价核心。理解它在产品中的位置，比会推导它的公式更重要。

**结构化产品中的 Cliquet 实例：**

| 产品类型 | Cliquet 的角色 | 参数化 |
|---------|---------------|--------|
| 保本年金产品 | 每年锁定收益，不会回吐 | 多段 Cliquet with floor=0% |
| "每年至少3%"理财产品 | 保底+上限的棘轮 | Cliquet with floor=3%, cap=12% |
| 雪球的票息结构 | 逐月锁利（每月一旦敲出，累计票息被"锁"） | Cliquet 的逐段观察模式 |
| 凤凰结构 | 逐月观察敲出+每月票息独立计算 | Cliquet 的离散化版本 |

**关键直觉——"这是一个 forward-start 期权的序列，不是单个期权"：**

普通期权：你今天买，到期日结算。一个 payoff 函数、一个定价公式。

Cliquet：你今天买的是一串期权——第1段从现在到 t₁，第2段从 t₁ 到 t₂，第3段从 t₂ 到 t₃……每一段在开始时才定 K（K = 当时的市价），每一段独立结算、独立锁定收益。定价 = Σ 每段的 forward-start option 价格。

为什么这个区分重要？因为它改变了 Greeks 的整个行为模式——下面详解。

### 2.1C Cliquet 的 Greeks 行为：Terminal Theta vs Running Theta

Cliquet 的 Greeks 和 vanilla 有根本性差异——理解这个差异是理解结构化产品 Greeks 的钥匙。

**Terminal Theta（到期日效应）：**
普通 Call 的 Theta 随 T→0 加速衰减（最后一个月 Theta 最大的现象）。Cliquet 的每一段在接近段末时也有 Terminal Theta——每段最后几天的 Theta 衰减加速。

**Running Theta（段中衰减）：**
在每段的中间，Theta 的衰减速度约等于一个剩余期限 = (段长 - 已过时间) 的 vanilla ATM Call 的 Theta。相比同期限的 vanilla Call，Cliquet 的"平均 Theta"更小——因为每段开始时 Theta 被"重置"（新的一段 = 新的 ATM Call = Theta 回到初始值）。

**数值直觉（教学构造）：**
一份 3 年期 vanilla ATM Call (σ=20%, r=3%)，第一天 Theta ≈ -0.015/天。
一份 3 年期 3 段 Cliquet（每段 1 年），第一段第一天 Theta ≈ -0.015/天（同 vanilla），第 366 天（第二段第一天）Theta 又"跳回"-0.015/天。

→ Vanilla 的 Theta 在 3 年间逐渐加速；Cliquet 的 Theta 每年"归零"一次。

**卖方的对冲含义：**
- Vanilla 卖方：后段 Theta 收入大，但 Gamma 风险也大（临近到期 Gamma 爆炸）
- Cliquet 卖方：Theta 收入更均匀（每段重置），Gamma 风险被"分段控制"（每段到期前有 Gamma spike，但整体 Gamma 暴露比同期限 vanilla 更可控）
- 这就是为什么结构化产品偏好 Cliquet——卖方可以用更可预测的 Greeks 来管理风险

**与 DV07 的直接连接：**
当你拆解一份带"每年保底3%、锁定收益"的理财产品时，你实际上在拆解一个 Cliquet。你的 Greeks 分析——特别是 Theta 的锯齿形衰减模式——直接映射到卖方的对冲成本和对冲频率决策。

---

### 2.2 Forward-Start Option 的定价

#### 什么是 Forward-Start Option？

Forward-start option 是一个"在未来某日才开始"的期权。定义：
- **Grant date (t_0)：** 现在——你确定期权条款、付期权费。
- **Start date (T_1)：** 未来某日——期权从这天"开始存在"，执行价设定为当天的标的价格 S(T_1) * α（α 通常是 1，表示 ATM；或 0.9 表示 90% forward ATM）。
- **Maturity (T_2)：** 期权到期日。

在 start date，这个期权变成一份标准的 Vanilla 期权：标的价格 = S(T_1)，执行价 = α * S(T_1)（预先约定的比例），剩余时间 = T_2 - T_1。

#### BS 框架下的定价

在 BS 框架下，Forward-Start ATM Call 的价格有一个简洁的公式：

```
C_fs = S_0 × [N(d1) - α × e^{-r(T_2-T_1)} × N(d2)]

其中：
d1 = [ln(1/α) + (r + σ²/2)(T_2 - T_1)] / (σ √(T_2 - T_1))
d2 = d1 - σ √(T_2 - T_1)
```

对于 ATM Forward-Start（α = 1）：

```
C_fs = S_0 × [N(σ√(T_2-T_1)/2) - e^{-r(T_2-T_1)} × N(-σ√(T_2-T_1)/2)]
```

**关键的等价比例性质：** 在 BS 框架下（标的遵循 GBM，恒定波动率），一个 ATM Forward-Start Call 的价格 = S_0 ×（一个标准的 ATM Call 的价格除以 S_0）。换句话说，远期期权的价格与 S_0 成正比。

**推导直觉：** 由于 BS 模型的尺度不变性——log(S_T/S_0) 的分布不依赖于 S_0——ATM 期权的金钱性（moneyness = 1）保持不变。Forward-start ATM Call 在 t=0 的价格 = e^{-rT_1} × E^Q[C_BS(S(T_1), S(T_1), T_2-T_1)]，而 C_BS(S, S, τ) ∝ S（因为 BS 公式中 S 是线性同质的）。所以期望中的 S(T_1) 折现回来就是 S_0。

> **核心结论：** Forward-Start ATM Call 的价格 ≈ S_0 × σ√((T_2-T_1)/(2π)) × (1 - e^{-r(T_2-T_1)}) + ...（近似）。

#### 为什么 Forward-Start 的 Greeks 很特殊？

1. **Delta（关于 S_0）：** 虽然期权现在还没开始，但 S_0 的变动会影响 S(T_1) 的期望 → 进而影响期权价值。ATM Forward-Start Call 的 Delta ≈ C_fs / S_0（比例关系）。

2. **Vega：** Forward-Start Option 的 Vega 只对它存续期间的波动率敏感（T_1 到 T_2）。有趣的是：如果你在 T_1 之前就持有这个期权，你暴露于两段波动率——等待期的波动率（影响期权在 start date 的分布）和存续期的波动率（影响 payoff）。

3. **Theta：** Forward-Start 的 Theta 衰减模式不同于 Vanilla。在等待期（T_1 之前），Theta 相对平坦——因为期权还没"开始"。随着 start date 临近，Theta 开始加速。

---

### 2.3 Cliquet 的分解与定价

#### 结构化分解

一份 n 段的 Cliquet = n 个 forward-start ATM Call 的和，每段的 start date 不同、maturity 不同。

```
Cliquet Price = Σ_{i=1}^{n} FS_Call(S_0, T_i^start, T_i^end, α=1)
```

其中：
- T_i^start = T_{i-1}（上一段结束 = 下一段开始）
- T_i^end - T_i^start = 每段长度（如 1 年）

对于 ATM Cliquet：

```
每段价格 ≈ S_0 × σ√(ΔT/(2π))  （近似，忽略折现和漂移修正）
```

总价格 ≈ n × S_0 × σ√(ΔT/(2π))——每段贡献大约相等的价值。

#### 为什么 Cliquet 比单个长期 Call 贵？

对比：
- 1 个 3 年期 Call：1 次方向判断，价格 ≈ S_0 × σ√(3/(2π)) ≈ S_0 × σ × 0.69
- 3 个 1 年期 Cliquet：3 次独立的年度判断，价格 ≈ 3 × S_0 × σ√(1/(2π)) ≈ S_0 × σ × 1.20

Cliquet 更贵——因为你每一年都有一次"重新开始"的机会。如果第一年跌了，Vanilla Call 可能从此一蹶不振；但 Cliquet 在第二年"重置"——第二年的执行价降低了（跌了之后），你又有机会从低点涨回来。

**这就是"棘轮"的核心价值：它给了你多次"重新下注"的机会。** 每一次重置 = 一次新的 ATM Call。而 ATM Call 的期望价值是最高的（因对称性），所以多次重置累积的总期望价值高于一次性的长期期权。

---

### 2.4 Cliquet 的 Greeks 特征

#### Delta（关于 S_0）

```
Δ_Cliquet = Σ Δ_i
```

每段的 Delta 较小（因为每段都是 ATM forward-start，相当于"远期的 Delta"）。总 Delta 近似于各段 Delta 之和。临近期初时，第一段的 Delta ≈ N(d1)（类似 Vanilla）；后续段的 Delta 较小。

#### Time Decay 的结构

Cliquet 的 Theta 非常不均匀：

```
时间段         | Theta 行为
---------------|------------------------------------------------
段开始前      | Theta ≈ 0（期权还没开始，时间流逝不消耗价值）
段中间        | Theta 最高（类 Vanilla ATM 衰减最快）
段末尾        | Theta 加速（时间价值快速归零）
到期          | Theta 归零 → 开始下一段的"等待期"→ Theta 又归零
```

**Cliquet 的 Theta 是一条锯齿状曲线——每段有独立的衰减峰值。** 这与 Vanilla 的平滑衰减完全不同。卖方在做对冲时，必须理解这种"脉冲式"的时间衰减。

#### Gamma

```
Γ_Cliquet = Σ Γ_i
```

Cliquet 的 Gamma 同样是分段集中的。当标的远离某段开始时设定的执行价后，该段的 Gamma 下降（类似 Vanilla 的 Gamma 在远离 ATM 后消失）。但随着 reset 发生，新的一段开始 → 新的 Gamma spike 在 ATM 处形成。

---

## 3. Python 实现：Cliquet 定价与 Greeks 分析

```python
import numpy as np
from scipy.stats import norm
import matplotlib.pyplot as plt
from matplotlib import rcParams

rcParams['font.size'] = 12
rcParams['figure.dpi'] = 120

# ============================================================
# 第一部分：Forward-Start Option 定价
# ============================================================

def forward_start_call(S0, T_start, T_end, r, sigma, alpha=1.0):
    """
    BS 框架下 Forward-Start Call 的解析定价。

    参数：
        S0: 当前标的价格
        T_start: start date（年）
        T_end: 到期日（年），T_end > T_start
        r: 无风险利率
        sigma: 波动率
        alpha: 执行价比例（K = alpha * S(T_start)），alpha=1 表示 ATM

    返回：
        dict: price, delta, gamma, vega
    """
    tau = T_end - T_start  # 期权的实际存续时间

    if tau <= 0:
        return {'price': 0.0, 'delta': 0.0, 'gamma': 0.0, 'vega': 0.0}

    # Forward-Start Option 的标准公式
    d1 = (np.log(1.0/alpha) + (r + sigma**2/2)*tau) / (sigma*np.sqrt(tau))
    d2 = d1 - sigma*np.sqrt(tau)

    # 价格 = S0 * [N(d1) - alpha * e^{-r*tau} * N(d2)]
    # 注意：这里没有 e^{-r*T_start} 因为在 BS 框架下 S(T_start) 的期望折现 = S0
    price = S0 * (norm.cdf(d1) - alpha * np.exp(-r*tau) * norm.cdf(d2))

    # Delta（关于 S0）
    delta = norm.cdf(d1) - alpha * np.exp(-r*tau) * norm.cdf(d2)

    # Gamma（关于 S0）
    gamma = norm.pdf(d1) / (S0 * sigma * np.sqrt(tau)) if S0 > 0 else 0

    # Vega（关于 sigma），除以 100
    vega = S0 * np.sqrt(tau) * norm.pdf(d1) / 100

    return {
        'price': price,
        'delta': delta,
        'gamma': gamma,
        'vega': vega,
        'd1': d1,
        'd2': d2
    }


# ============================================================
# 第二部分：Cliquet 定价
# ============================================================

def price_cliquet_analytic(S0, T_total, n_periods, r, sigma,
                           alpha=1.0, floor=0.0, cap=None, global_floor=0.0):
    """
    Cliquet 的解析定价（每段 = Forward-Start ATM Call）。

    参数：
        S0: 当前标的价格
        T_total: 总期限（年）
        n_periods: 段数
        r, sigma: 标准参数
        alpha: 每段执行价比例（默认 1.0 = ATM）
        floor: 每段收益下限（如 0.03 = 每年保底 3%）
        cap: 每段收益上限（如 0.15 = 每年最多 15%）
        global_floor: 全局收益下限

    返回：
        dict: 总价和逐段细节
    """
    dt = T_total / n_periods
    period_details = []
    total_price = 0.0

    for i in range(n_periods):
        T_start = i * dt
        T_end = (i + 1) * dt

        fs_res = forward_start_call(S0, T_start, T_end, r, sigma, alpha=alpha)

        # 每段的基础价格（forward-start call）
        base_price = fs_res['price']

        # 如果每段有 floor（保底收益），加入 floor 的定价
        # floor * S0 * e^{-r*T_end}（在到期时保底支付 floor * S0，折现到 t=0）
        if floor > 0:
            floor_component = floor * S0 * np.exp(-r * T_end)
        else:
            floor_component = 0.0

        # 如果每段有 cap，加入 cap 的影响（卖出 cap 以上的 call）
        if cap is not None and cap < float('inf'):
            # 卖出执行价为 alpha+cap 的 call（限制作废的上行）
            cap_res = forward_start_call(S0, T_start, T_end, r, sigma, alpha=alpha+cap)
            cap_cost = cap_res['price']
        else:
            cap_cost = 0.0

        segment_price = base_price + floor_component - cap_cost
        # 全局 floor 在此简化处理——只在总和上截断，且在完整体现中会略高于真实值
        total_price += segment_price

        period_details.append({
            'period': i + 1,
            'T_start': T_start,
            'T_end': T_end,
            'base_price': base_price,
            'floor_component': floor_component,
            'cap_deduction': cap_cost,
            'segment_price': segment_price,
            'fs_delta': fs_res['delta'],
            'fs_gamma': fs_res['gamma'],
            'fs_vega': fs_res['vega']
        })

    # 全局 floor 调整（简化：如果总和低于 global_floor*S0，差额为额外溢价）
    # 全局 floor 本质上是卖出总收益的 put，需要更复杂的建模（此处仅在最终总价处体现）
    if global_floor > 0:
        # 近似：全局 floor 的价值 = 总 Cliquet 价 + sell put on aggregate return
        # 此处简化——实际需要 Monte Carlo
        pass

    return {
        'total_price': total_price,
        'total_price_pct': total_price / S0 * 100,
        'period_details': period_details,
        'n_periods': n_periods,
        'T_total': T_total
    }


def price_cliquet_mc(S0, T_total, n_periods, r, sigma,
                     alpha=1.0, floor=0.0, cap=None,
                     global_floor=0.0, n_sims=50000, seed=42):
    """
    Cliquet 的 Monte Carlo 定价（更精确，支持全局 floor 和非线性条款）。

    参数：同 price_cliquet_analytic
    返回：dict with price, std_err, period_returns
    """
    np.random.seed(seed)
    dt = T_total / n_periods

    # 用对数收益生成路径（更高效）
    n_steps = n_periods
    drift = (r - sigma**2/2) * dt
    vol = sigma * np.sqrt(dt)

    # 生成所有段的收益率
    log_returns = np.random.normal(drift, vol, size=(n_sims, n_steps))
    period_returns = np.exp(log_returns) - 1  # 每段的简单收益率

    # 每段 payoff
    if cap is None:
        cap = float('inf')

    segment_payoffs = np.clip(period_returns, floor, cap)
    total_return_unfloored = np.sum(segment_payoffs, axis=1)

    # 全局 floor
    if global_floor > 0:
        total_return = np.maximum(total_return_unfloored, global_floor)
    else:
        total_return = total_return_unfloored

    # 定价（总收益 * S0 * 折现）
    df = np.exp(-r * T_total)
    payoffs = S0 * total_return
    price = df * np.mean(payoffs)
    std_err = df * np.std(payoffs) / np.sqrt(n_sims)

    return {
        'price': price,
        'price_pct': price / S0 * 100,
        'std_err': std_err,
        'std_err_pct': std_err / S0 * 100,
        'mean_return': np.mean(total_return) * 100,
        'mean_segment_returns': np.mean(segment_payoffs, axis=0),
        'total_return_unfloored_mean': np.mean(total_return_unfloored)
    }


# ============================================================
# 第三部分：Payoff 图
# ============================================================

def plot_cliquet_payoff_structure():
    """画出 Cliquet 的 payoff 结构和分解逻辑"""
    fig, axes = plt.subplots(2, 2, figsize=(15, 11))

    S0 = 100

    # ---- 子图 1：单段收益 vs 标的相对变化 ----
    ax = axes[0, 0]
    relative_return = np.linspace(-0.30, 0.30, 300)

    # 简单 Cliquet 单段
    simple_payoff = np.maximum(relative_return, 0)
    # 带保底 floor=3%
    floored_payoff = np.maximum(relative_return, 0.03)
    # 带保底+上限 cap=12%
    capped_payoff = np.clip(np.maximum(relative_return, 0.03), 0.0, 0.12)

    ax.plot(relative_return*100, simple_payoff*100, linewidth=2, color='#3498DB',
            label='基础：max(R, 0)')
    ax.plot(relative_return*100, floored_payoff*100, linewidth=2, color='#27AE60',
            label='带保底：max(R, 3%)')
    ax.plot(relative_return*100, capped_payoff*100, linewidth=2, color='#E74C3C',
            label='带保底+上限：clip(R, 3%, 12%)')

    ax.axhline(y=0, color='gray', linestyle='-', alpha=0.3)
    ax.axvline(x=0, color='gray', linestyle='--', alpha=0.3)
    ax.fill_between(relative_return*100, 0, simple_payoff*100, alpha=0.15, color='#3498DB')
    ax.set_xlabel('该段标的收益率 %')
    ax.set_ylabel('该段 payoff %')
    ax.set_title('单个 Cliquet 段的 payoff 结构')
    ax.legend(fontsize=8)
    ax.grid(True, alpha=0.3)
    ax.set_xlim(-30, 30)
    ax.set_ylim(-5, 20)

    # ---- 子图 2：多段累积 vs 一次性 ----
    ax = axes[0, 1]

    # 模拟一些情景
    np.random.seed(42)
    n_periods = 3
    sigma_year = 0.18
    r = 0.03
    scenarios = 20

    cliquet_returns = []
    vanilla_returns = []
    annual_returns_all = []

    for s in range(scenarios):
        period_rets = np.random.normal((r - sigma_year**2/2), sigma_year, n_periods)
        annual_returns_all.append(period_rets)
        cliquet_ret = np.sum(np.maximum(period_rets, 0))
        vanilla_ret = np.exp(np.cumsum(period_rets)[-1]) - 1  # 连续复利转简单收益
        cliquet_returns.append(cliquet_ret * 100)
        vanilla_returns.append(vanilla_ret * 100)

    x_pos = np.arange(scenarios)
    width = 0.35

    bars1 = ax.bar(x_pos - width/2, cliquet_returns, width, color='#27AE60',
                   alpha=0.8, label='Cliquet（3年锁利）')
    bars2 = ax.bar(x_pos + width/2, vanilla_returns, width, color='#3498DB',
                   alpha=0.8, label='Vanilla（一次性3年）')

    ax.axhline(y=0, color='gray', linestyle='-', alpha=0.3)
    ax.set_xlabel('情景编号')
    ax.set_ylabel('总收益 %')
    ax.set_title(f'Cliquet vs Vanilla 总收益对比\n({scenarios}种随机情景)')
    ax.legend(fontsize=9)
    ax.grid(True, alpha=0.3, axis='y')

    # ---- 子图 3：逐段保底/重置机制的直观展示 ----
    ax = axes[1, 0]
    np.random.seed(888)
    T = 3.0
    n = 252 * 3
    dt_viz = T / n
    path_viz = [S0]
    for _ in range(n):
        dW = np.random.normal(0, np.sqrt(dt_viz))
        dS = r * path_viz[-1] * dt_viz + sigma_year * path_viz[-1] * dW
        path_viz.append(path_viz[-1] + dS)
    path_viz = np.array(path_viz)
    time_axis = np.linspace(0, T, n + 1)

    # 标记每个年末
    ax.plot(time_axis, path_viz, color='#2C3E50', linewidth=1.5, label='标的价格路径')

    year_end_indices = [int(1*252), int(2*252), int(3*252)]
    year_labels = ['Year 1', 'Year 2', 'Year 3']
    colors_years = ['#E74C3C', '#27AE60', '#8E44AD']

    for idx, label, color in zip(year_end_indices, year_labels, colors_years):
        ax.axvline(x=time_axis[idx], color=color, linestyle='--', alpha=0.6, linewidth=1.2)
        ax.annotate(label, xy=(time_axis[idx], path_viz[idx]),
                    fontsize=10, color=color, fontweight='bold',
                    xytext=(10, 10), textcoords='offset points',
                    bbox=dict(boxstyle='round', facecolor='white', alpha=0.8))

    # 标记每段收益
    for i, idx in enumerate(year_end_indices):
        if i == 0:
            start_price = S0
            start_idx = 0
        else:
            start_price = path_viz[year_end_indices[i-1]]
            start_idx = year_end_indices[i-1]
        end_price = path_viz[idx]
        ret = (end_price / start_price - 1) * 100
        locked_ret = max(ret, 0)

        # 画每段的区间范围
        segment_times = time_axis[start_idx:idx+1]
        segment_prices = path_viz[start_idx:idx+1]
        ax.fill_between(segment_times, start_price, segment_prices,
                        alpha=0.15, color=colors_years[i])
        ax.annotate(f'{label}: {ret:+.1f}%\n锁利={locked_ret:+.1f}%',
                    xy=(time_axis[idx], path_viz[idx]),
                    fontsize=8, color=colors_years[i],
                    xytext=(0, -40), textcoords='offset points')

    ax.set_xlabel('时间（年）')
    ax.set_ylabel('标的价格')
    ax.set_title('Cliquet 逐段重置与收益锁定机制')
    ax.legend(fontsize=9, loc='upper left')
    ax.grid(True, alpha=0.3)

    # ---- 子图 4：各段 Greeks 随时间的分布 ----
    ax = axes[1, 1]
    periods_list = [1, 2, 3, 5, 10]
    sigma_val = 0.20

    for n_per in periods_list:
        cliquet_result = price_cliquet_analytic(S0, n_per, n_per, r=0.05, sigma=sigma_val,
                                                alpha=1.0, floor=0.0, cap=None)
        period_idx = np.arange(1, n_per + 1)
        prices_pct = [d['segment_price'] / S0 * 100 for d in cliquet_result['period_details']]
        ax.plot(period_idx, prices_pct, 'o-', markersize=4, linewidth=1.5,
                label=f'{n_per}段, 总价={cliquet_result["total_price_pct"]:.1f}%')

    ax.set_xlabel('段编号')
    ax.set_ylabel('该段价格（占 S0 的 %）')
    ax.set_title('不同段数下各段的定价分布\n（每段长度 = 1年）')
    ax.legend(fontsize=8)
    ax.grid(True, alpha=0.3)

    plt.suptitle('Cliquet 棘轮期权 Payoff 与结构', fontsize=14, fontweight='bold', y=1.01)
    plt.tight_layout()
    plt.savefig('cliquet_payoff_structure.png', dpi=150, bbox_inches='tight')
    plt.show()


# ============================================================
# 第四部分：Forward-Start Greeks 分析
# ============================================================

def analyze_forward_start_greeks():
    """
    分析 Forward-Start Option 的 Greeks 特征。
    展示 Theta 和 Vega 在不同时间段的分布。
    """
    S0 = 100.0
    r, sigma = 0.05, 0.20
    T_total = 2.0

    fig, axes = plt.subplots(2, 2, figsize=(15, 11))

    # ---- 子图 1：Theta 随时间的分段衰减 ----
    ax = axes[0, 0]
    time_grid = np.linspace(0.01, T_total - 0.01, 200)

    # 两个 forward-start call（start date 不同）
    # A: 立即开始 (T_start=0), T_end=1
    # B: 延迟开始 (T_start=1), T_end=2
    configs = [
        ('立即开始 (T_1=0, T_2=1)', 0.0, 1.0, '#E74C3C'),
        ('延迟开始 (T_1=1, T_2=2)', 1.0, 2.0, '#27AE60'),
        ('立即开始 (T_1=0, T_2=2)', 0.0, 2.0, '#3498DB'),
    ]

    for label, T_s, T_e, color in configs:
        prices = []
        for t in time_grid:
            if t > T_e:
                prices.append(0.0)
            elif t < T_s:
                # 还没开始，等待期
                remaining_wait = T_s - t
                remaining_active = T_e - T_s
                if remaining_wait > 0.001:
                    fs_res = forward_start_call(S0, remaining_wait,
                                                remaining_wait + remaining_active,
                                                r, sigma, alpha=1.0)
                else:
                    fs_res = forward_start_call(S0, 0.001, 0.001 + remaining_active,
                                                r, sigma, alpha=1.0)
                prices.append(fs_res['price'])
            else:
                # 期权已经开始
                remaining = T_e - t
                if remaining > 0.001:
                    # 已开始的期权 = 普通 Vanilla ATM
                    d1 = (np.log(1.0) + (r + sigma**2/2)*remaining) / (sigma*np.sqrt(remaining))
                    d2 = d1 - sigma*np.sqrt(remaining)
                    price_v = S0 * (norm.cdf(d1) - np.exp(-r*remaining)*norm.cdf(d2))
                else:
                    price_v = 0.0
                prices.append(price_v)

        prices = np.array(prices)
        # Theta = -dprice/dt（用数值差分近似）
        theta = -np.gradient(prices, time_grid[1] - time_grid[0]) * 365  # 转换为每天

        ax.plot(time_grid, theta, linewidth=2, color=color, label=label)

    ax.axhline(y=0, color='gray', linestyle='-', alpha=0.3)
    ax.set_xlabel('时间 t（从现在起）')
    ax.set_ylabel('Theta（每天衰减）')
    ax.set_title('Forward-Start Option 的 Theta 衰减模式\n等待期 Theta 平缓，活跃期 Theta 加速')
    ax.legend(fontsize=8)
    ax.grid(True, alpha=0.3)

    # ---- 子图 2：Vega 在不同时间段的分布 ----
    ax = axes[0, 1]
    t_points = np.linspace(0.0, 2.0, 100)
    active_length = 1.0  # 每段 1 年

    vega_profiles = {}
    for T_s in [0.0, 0.5, 1.0]:
        vegas_over_time = []
        for t in t_points:
            if t > T_s + active_length:
                vegas_over_time.append(0)
            else:
                remaining_wait = max(T_s - t, 0)
                remaining_active = active_length if t < T_s else (T_s + active_length - t)
                remaining_active = max(remaining_active, 0.01)
                fs_res = forward_start_call(S0, remaining_wait,
                                            remaining_wait + remaining_active,
                                            r, sigma, alpha=1.0)
                vegas_over_time.append(fs_res['vega'])
        vega_profiles[T_s] = np.array(vegas_over_time)

    colors = {0.0: '#E74C3C', 0.5: '#F39C12', 1.0: '#27AE60'}
    for T_s, vegas in vega_profiles.items():
        label = f'T_start={T_s}' + (' (立即开始)' if T_s == 0 else '')
        ax.plot(t_points, vegas, linewidth=2, color=colors[T_s], label=label)

    ax.set_xlabel('时间 t')
    ax.set_ylabel('Vega')
    ax.set_title('Forward-Start Option 的 Vega 时间剖面\n活跃期 Vega 高，等待期 Vega 低')
    ax.legend(fontsize=9)
    ax.grid(True, alpha=0.3)

    # ---- 子图 3：不同剩余时间对价格的影响 ----
    ax = axes[1, 0]
    tau_values = np.logspace(-2, 0.5, 50)  # 从 ~2.5天 到 ~3.2年
    sigma_values = [0.10, 0.20, 0.35]
    colors_s = ['#3498DB', '#27AE60', '#E74C3C']

    for sigma_v, color in zip(sigma_values, colors_s):
        prices_pct = []
        for tau in tau_values:
            fs_res = forward_start_call(S0, 0.0, tau, r, sigma_v, alpha=1.0)
            prices_pct.append(fs_res['price'] / S0 * 100)

        ax.plot(tau_values * 252, prices_pct, linewidth=2, color=color,
                label=f'σ={sigma_v*100:.0f}%')

    # 近似公式对比：price ≈ S0 * σ√(τ/(2π))
    tau_approx = tau_values
    approx_pct = sigma * np.sqrt(tau_approx / (2*np.pi)) * 100
    ax.plot(tau_values * 252, approx_pct, 'k--', linewidth=1, alpha=0.5,
            label=f'近似 σ√(τ/2π), σ=20%')

    ax.set_xscale('log')
    ax.set_xlabel('剩余存续时间 τ（交易日）')
    ax.set_ylabel('Forward-Start ATM Call 价格（% of S0）')
    ax.set_title('Forward-Start Call 价格 vs 存续时间')
    ax.legend(fontsize=8)
    ax.grid(True, alpha=0.3, which='both')

    # ---- 子图 4：Cliquet 总价 vs 段数 ----
    ax = axes[1, 1]
    n_periods_range = np.arange(1, 21)
    T_fixed = 3.0
    sigma_v2 = 0.20

    cliquet_prices = []
    per_period_prices = []
    vanilla_comparison = []

    for n_per in n_periods_range:
        result = price_cliquet_analytic(S0, T_fixed, n_per, r=0.05, sigma=sigma_v2,
                                        alpha=1.0, floor=0.0, cap=None)
        cliquet_prices.append(result['total_price_pct'])
        per_period_prices.append(result['total_price_pct'] / n_per)

        # 对比：一个 T_fixed 年的 Vanilla ATM Call
        T_t = T_fixed
        d1_v = (np.log(1.0) + (0.05 + sigma_v2**2/2)*T_t) / (sigma_v2*np.sqrt(T_t))
        d2_v = d1_v - sigma_v2*np.sqrt(T_t)
        v_price = S0 * (norm.cdf(d1_v) - np.exp(-0.05*T_t)*norm.cdf(d2_v))
        vanilla_comparison.append(v_price / S0 * 100)

    ax.plot(n_periods_range, cliquet_prices, 'o-', color='#E74C3C', linewidth=2,
            markersize=4, label='Cliquet 总价')
    ax.plot(n_periods_range, per_period_prices, 's-', color='#8E44AD', linewidth=1.5,
            markersize=3, label='Cliquet 均价/段')
    ax.axhline(y=vanilla_comparison[0], color='#3498DB', linestyle='--', linewidth=1.5,
               label=f'Vanilla {T_fixed}年 = {vanilla_comparison[0]:.1f}%')
    ax.set_xlabel('段数')
    ax.set_ylabel('价格（% of S0）')
    ax.set_title(f'Cliquet 总价随段数增加（总期限固定={T_fixed}年）')
    ax.legend(fontsize=8)
    ax.grid(True, alpha=0.3)

    plt.suptitle('Forward-Start & Cliquet Greeks 分析', fontsize=14, fontweight='bold', y=1.01)
    plt.tight_layout()
    plt.savefig('cliquet_greeks_analysis.png', dpi=150, bbox_inches='tight')
    plt.show()

    print(f"\n【Greeks 关键发现】")
    print(f"1. Forward-Start Theta 在等待期几乎为零，活跃期才加速——'脉冲式'时间衰减。")
    print(f"2. Vega 集中在活跃期内。等待期的 Vega 来自 S(T_start) 的分布。")
    print(f"3. Cliquet 段数越多 → 总价越高（因为 sqrt(Σ τ_i) > sqrt(Σ τ_i 之和)）。")
    print(f"4. 每增加一段 → 每段边际贡献递减（因为 √(T/n) 的增速低于 n 本身）。")


# ============================================================
# 第五部分：Monte Carlo 定价对比
# ============================================================

def analyze_cliquet_mc_vs_analytic():
    """验证 Monte Carlo 与解析定价的一致性"""
    S0 = 100.0
    r, sigma = 0.05, 0.20

    configs = [
        # (T_total, n_periods, floor, cap, label)
        (3.0, 3, 0.0, None, '3年3段 简单'),
        (3.0, 3, 0.03, None, '3年3段 保底3%'),
        (3.0, 3, 0.03, 0.12, '3年3段 保底3%+上限12%'),
        (5.0, 5, 0.0, None, '5年5段 简单'),
        (2.0, 2, 0.02, 0.10, '2年2段 保底2%+上限10%'),
    ]

    print(f"\n{'='*65}")
    print(f"{'配置':20s} {'解析':>8s} {'MC':>8s} {'MC 95%CI':>14s} {'差异':>8s}")
    print(f"{'='*65}")

    for T_total, n_per, floor, cap, label in configs:
        # 解析解
        res_analytic = price_cliquet_analytic(S0, T_total, n_per, r, sigma,
                                              alpha=1.0, floor=floor, cap=cap)
        price_a = res_analytic['total_price_pct']

        # MC
        res_mc = price_cliquet_mc(S0, T_total, n_per, r, sigma,
                                  alpha=1.0, floor=floor, cap=cap,
                                  global_floor=0.0, n_sims=50000, seed=42)
        price_m = res_mc['price_pct']
        ci_half = res_mc['std_err_pct'] * 1.96

        diff = price_a - price_m
        print(f"{label:20s} {price_a:8.3f}% {price_m:8.3f}% "
              f"[{price_m-ci_half:6.3f}, {price_m+ci_half:6.3f}] {diff:+8.4f}%")

    print(f"{'='*65}")


# ============================================================
# 第六部分：Cliquet 与结构化产品的对接
# ============================================================

def analyze_cliquet_in_structured_products():
    """
    展示 Cliquet 如何被嵌入结构化产品。
    模拟一个典型产品的 payoff 并做风险分析。
    """
    S0 = 100.0
    r, sigma = 0.05, 0.20
    T_total = 3.0
    n_periods = 3
    n_sims = 10000
    seed = 42

    np.random.seed(seed)

    # 产品条款：3年期、每年保底3%、上限12%、无全局保底
    floor = 0.03
    cap = 0.12
    dt = T_total / n_periods
    drift = (r - sigma**2/2) * dt
    vol = sigma * np.sqrt(dt)

    log_returns = np.random.normal(drift, vol, size=(n_sims, n_periods))
    period_returns = np.exp(log_returns) - 1

    # 每段 payoff
    segment_payoffs = np.clip(period_returns, floor, cap)

    # 总收益
    total_return = np.sum(segment_payoffs, axis=1)

    # 产品整体回报 = 本金 + 总收益
    investment = 100  # 投入 100 元
    final_value = investment * (1 + total_return)

    fig, axes = plt.subplots(2, 2, figsize=(15, 11))

    # ---- 子图 1：总收益分布 ----
    ax = axes[0, 0]
    ax.hist(total_return * 100, bins=60, density=True, alpha=0.7,
            color='#27AE60', edgecolor='white')
    ax.axvline(x=np.mean(total_return)*100, color='#E74C3C', linestyle='-',
               linewidth=2, label=f'期望收益={np.mean(total_return)*100:.1f}%')
    ax.axvline(x=np.median(total_return)*100, color='#3498DB', linestyle='--',
               linewidth=2, label=f'中位数={np.median(total_return)*100:.1f}%')
    ax.axvline(x=floor*n_periods*100, color='#F39C12', linestyle=':',
               linewidth=1.5, label=f'最小收益={floor*n_periods*100:.0f}%')

    ax.set_xlabel('总收益 %')
    ax.set_ylabel('概率密度')
    ax.set_title(f'3年期 Cliquet 产品总收益分布\n'
                 f'(每年保底{floor*100:.0f}%、上限{cap*100:.0f}%)')
    ax.legend(fontsize=8)
    ax.grid(True, alpha=0.3)

    # ---- 子图 2：各段收益的独立分布 ----
    ax = axes[1, 0]
    period_colors = ['#E74C3C', '#27AE60', '#8E44AD']
    for i in range(n_periods):
        ax.hist(segment_payoffs[:, i] * 100, bins=40, density=True, alpha=0.4,
                color=period_colors[i], label=f'第{i+1}段',
                edgecolor='white')
    ax.axvline(x=floor*100, color='#F39C12', linestyle='--', alpha=0.7,
               label=f'floor={floor*100:.0f}%')
    ax.axvline(x=cap*100, color='#E74C3C', linestyle='--', alpha=0.7,
               label=f'cap={cap*100:.0f}%')
    ax.set_xlabel('单段收益 %')
    ax.set_ylabel('概率密度')
    ax.set_title('各段收益分布完全独立且同分布')
    ax.legend(fontsize=8)
    ax.grid(True, alpha=0.3)

    # ---- 子图 3：Cliquet vs 直接投资标的 ----
    ax = axes[1, 1]
    # 直接投资标的 3 年后的总收益
    direct_log_return = np.sum(log_returns, axis=1)
    direct_total_return = np.exp(direct_log_return) - 1

    ax.scatter(direct_total_return * 100, total_return * 100,
               alpha=0.3, s=8, color='#2C3E50')
    ax.plot([-60, 80], [-60, 80], 'k--', linewidth=1, alpha=0.3)

    # 标注 Cliquet 的保底区
    min_cliquet = floor * n_periods * 100
    ax.axhline(y=min_cliquet, color='#27AE60', linestyle='--', linewidth=1.5,
               label=f'Cliquet 最低收益={min_cliquet:.0f}%')
    ax.axvline(x=0, color='#E74C3C', linestyle='--', linewidth=1, alpha=0.5)

    # 画非对称收益关系
    # Cliquet 亏不了的区域：direct < 0 但 cliquet > 0
    mask_protected = (direct_total_return < 0) & (total_return > min_cliquet)
    ax.scatter(direct_total_return[mask_protected]*100,
               total_return[mask_protected]*100,
               alpha=0.5, s=15, color='#27AE60', marker='^',
               label=f'Cliquet 保护区间\n({np.mean(mask_protected)*100:.0f}% of cases)')

    ax.set_xlabel('直接投资标的 3年总收益 %')
    ax.set_ylabel('Cliquet 产品总收益 %')
    ax.set_title('Cliquet vs 直接投资：收益关系\nCliquet 提供下行保护、上分参与')
    ax.legend(fontsize=7, loc='upper left')
    ax.grid(True, alpha=0.3)
    ax.set_xlim(-60, 80)
    ax.set_ylim(-10, 50)

    # ---- 子图 4：产品风险指标 ----
    ax = axes[0, 1]
    # 构建风险指标表
    risk_metrics = {
        '期望收益': f'{np.mean(total_return)*100:.2f}%',
        '标准差': f'{np.std(total_return)*100:.2f}%',
        '夏普比率': f'{(np.mean(total_return)-0.03)/(np.std(total_return)+0.0001):.2f}',
        '最小收益': f'{np.min(total_return)*100:.2f}%',
        '最大收益': f'{np.max(total_return)*100:.2f}%',
        '25分位数': f'{np.percentile(total_return, 25)*100:.2f}%',
        '50分位数': f'{np.percentile(total_return, 50)*100:.2f}%',
        '75分位数': f'{np.percentile(total_return, 75)*100:.2f}%',
        '正收益概率': f'{np.mean(total_return > 0)*100:.1f}%',
        '收益>保底概率': f'{np.mean(total_return > floor*n_periods)*100:.1f}%',
    }

    ax.axis('tight')
    ax.axis('off')
    table_data = [[k, v] for k, v in risk_metrics.items()]
    table = ax.table(cellText=table_data,
                     colLabels=['指标', '数值'],
                     cellLoc='center',
                     loc='center',
                     colWidths=[0.5, 0.3])
    table.auto_set_font_size(False)
    table.set_fontsize(11)
    table.scale(1.2, 1.6)
    ax.set_title('Cliquet 产品关键风险指标', fontsize=13, fontweight='bold', y=0.92)

    plt.suptitle('Cliquet 嵌入结构化产品的风险分析',
                 fontsize=14, fontweight='bold', y=1.01)
    plt.tight_layout()
    plt.savefig('cliquet_structured_product.png', dpi=150, bbox_inches='tight')
    plt.show()

    print(f"\n【Cliquet 结构化产品分析】")
    print(f"  产品条款：{T_total:.0f}年期, {n_periods}段, 保底{floor*100:.0f}%/段, 上限{cap*100:.0f}%/段")
    print(f"  期望收益：{np.mean(total_return)*100:.2f}%")
    print(f"  标准差：{np.std(total_return)*100:.2f}%")
    print(f"  正收益概率：{np.mean(total_return > 0)*100:.1f}%")
    print(f"  直接标的期望收益：{np.mean(direct_total_return)*100:.2f}%")
    print(f"  直接标的波动率：{sigma*np.sqrt(T_total)*100:.1f}% (理论)")
    print(f"  Cliquet 保留的上行参与：{np.mean(total_return[direct_total_return > 0])*100:.2f}% (条件均值)")
    print(f"  Cliquet 提供的下行保护：场景中 {np.mean(mask_protected)*100:.0f}% 受益于保底")


# ============================================================
# 运行所有分析
# ============================================================

if __name__ == '__main__':
    print("=" * 60)
    print("Cliquet 棘轮期权分析")
    print("=" * 60)

    # 基准定价：单段 Forward-Start
    print("\n【Forward-Start Option 基准定价】")
    fs_result = forward_start_call(100, 0.0, 1.0, r=0.05, sigma=0.20, alpha=1.0)
    print(f"1年期 Forward-Start ATM Call: {fs_result['price']:.4f} ({fs_result['price']/100*100:.2f}% of S0)")
    print(f"  Delta: {fs_result['delta']:.4f}, Gamma: {fs_result['gamma']:.6f}, Vega: {fs_result['vega']:.4f}")

    # 3段 Cliquet
    cliquet_result = price_cliquet_analytic(100, 3.0, 3, r=0.05, sigma=0.20,
                                            alpha=1.0, floor=0.0, cap=None)
    print(f"\n【3段 Cliquet (无保底无上限)】")
    print(f"  总价: {cliquet_result['total_price']:.4f} ({cliquet_result['total_price_pct']:.2f}% of S0)")
    for d in cliquet_result['period_details']:
        print(f"  第{d['period']}段: {d['segment_price']:.4f} ({d['segment_price']/100*100:.2f}%)")

    # 带条款的 Cliquet
    cliquet_floored = price_cliquet_analytic(100, 3.0, 3, r=0.05, sigma=0.20,
                                             alpha=1.0, floor=0.03, cap=0.12)
    print(f"\n【3段 Cliquet (保底3%, 上限12%)】")
    print(f"  总价: {cliquet_floored['total_price']:.4f} ({cliquet_floored['total_price_pct']:.2f}% of S0)")

    # 运行画图
    print("\n>> 生成 Payoff 结构图...")
    plot_cliquet_payoff_structure()

    print("\n>> 分析 Forward-Start Greeks...")
    analyze_forward_start_greeks()

    print("\n>> 验证 MC vs 解析定价...")
    analyze_cliquet_mc_vs_analytic()

    print("\n>> 分析 Cliquet 嵌入结构化产品...")
    analyze_cliquet_in_structured_products()

    print("\n" + "=" * 60)
    print("分析完成。")
    print("=" * 60)
```

---

## 4. 直觉检验与总结

### 4.1 Cliquet 的三层次理解

**层次 1（payoff）：** Cliquet = 一串独立的年化收益锁定的组合。每年你有一个"新的 ATM Call"，收益锁定、下一段重启。这是结构化产品中"每年保底 X%"的数学实现。

**层次 2（定价）：** Cliquet = Σ Forward-Start ATM Call。每段的价格因 √τ 缩放而递减（第一段 τ=1 年最贵，最后一段 τ=1 年和第一段一样贵——注意，如果每段长度相同，每段价格相同！这在 BS 尺度不变性下成立）。

**层次 3（Greeks）：** Cliquet 的 Greeks 是各段之和。但关键在 Theta 的"锯齿形"——每段有自己的衰减周期。对于做市商，这意味着你不能用一个统一的 Theta 来管理风险；你必须跟踪每段的时间衰减阶段。

### 4.2 Cliquet vs Vanilla 的定价对比

| 特征 | Vanilla (3年期) | Cliquet (3段x1年) |
|------|-----------------|-------------------|
| 总价格 | ∼S0×σ×√(3/(2π)) ≈ 0.69×σ×S0 | ∼3×S0×σ×√(1/(2π)) ≈ 1.20×σ×S0 |
| 为什么贵？ | 只有1次判断 | 3次独立判断——多给你的机会 |
| 下行风险 | S_T < K → payoff = 0 | 每段保底（floor）→ 至少得到 n×floor |
| Theta 衰减 | 平滑，到期加速 | 分段锯齿，每段独立脉冲 |

### 4.3 与 DV07 结构化产品的直接关系

Cliquet 是结构化产品中最重要的嵌入期权之一。在 DV07 中你会学到：

- **雪球产品（Snowball/Autocallable）：** 每次敲出观察日的票息累积，类似 Cliquet 的"段收益锁定"——但加入了 barrier 元素（如果标的跌破某水平则敲入）。
- **保本型结构化票据：** 零息债 + Cliquet——"每年享受上行、本金保证返还"。
- **收益增强型产品：** 你卖出 Cliquet-like 的结构给投资者，自己赚取"锁定的收益"和"实际市场收益"之间的差价。

**DV07 的核心结论在此处可以预演：** 结构化产品的设计不是凭空创造 payoff——而是**把标准期权（Vanilla、Digital、Barrier、Cliquet）按照特定规则串联起来**，形成一个新的 payoff 形状。理解了 Cliquet 的定价和 Greeks，你就理解了结构化的核心构件。

### 4.4 实际交易中的注意事项

1. **"段收益"不一定独立：** BS 框架下每段收益是独立同分布的（GBM 的增量独立）。但在现实中，波动率聚集（volatility clustering）可能使各段之间存在相关性——这会影响定价和 hedging。

2. **波动率微笑的影响：** Forward-Start Option 的定价强烈依赖远期隐含波动率（forward vol）。在实际中，卖 Cliquet 的做市商需要用 vol surface 的 forward vol 来定价——而非简单地用常数 σ。

3. **离散对冲的陷阱：** Cliquet 每段到期日前后的 Delta 会剧烈变化（reset effect）。如果卖方在 reset date 附近没有精细调仓，可能承受较大的 PnL 波动。

---

## 5. 关键公式速查

| 量 | 公式 |
|---|------|
| Forward-Start ATM Call | C_fs = S_0 × [N(σ√τ/2) - e^{-rτ} × N(-σ√τ/2)] |
| Cliquet 总价 | Σ_i C_fs(S_0, T_i, T_{i+1}) |
| Cliquet 近似总价 (n段等长) | ≈ n × S_0 × σ √(ΔT/(2π)) |
| 每段 floor 定价 | S_0 × floor × e^{-rT_end} |
| 每段 cap 定价 | 卖出 α+cap 为执行价的 Forward-Start Call |
| Forward-Start Delta (ATM) | ≈ σ√(τ/(2π)) (近似) |

---

## 6. 课后练习

1. **Forward-Start 定价推导：** 从 BS 公式出发，证明 ATM Forward-Start Call 的价格 = S_0 × [N(σ√τ/2) - e^{-rτ} × N(-σ√τ/2)]。提示：使用风险中性定价，利用 C_BS(S, S, τ) ∝ S 的齐次性。

2. **段数效应：** 固定总期限为 3 年，分别计算 1 段、3 段、12 段（月度）Cliquet 的价格。观察总价是否随段数增加而增加 —— 并解释直觉。

3. **Floor 和 Cap 的权衡：** 对于 3 段 Cliquet（σ=20%, r=5%），分别画出 floor=0%、2%、5% 和 cap=10%、15%、无穷大 的定价表格。解释 floor 的成本和 cap 带来的折扣。

4. **Theta 锯齿验证：** 用 MC 验证：对于 3 段 Cliquet，Theta 在每段中间的衰减速度是否约等于 Vanilla ATM Call 在相同阶段的 Theta。

5. **结构化产品拆解：** 找一份真实的雪球产品说明书，拆解其嵌入的期权结构，判断其中是否有 Cliquet-like 的收益锁定机制，并与本课的 Cliquet 结构做对比。

---

> **下一课：** [[DV07 L1]] 结构化产品构造逻辑。

## 7. 自测答案

<details>
<summary>题1：Forward-Start 性质证明</summary>

BS Call价格 = S*N(d1) - K*e^(-rτ)*N(d2)。Forward-start在t₁设定K=S₁→等价于ATM option→K/S₁=1。比例关系：C(S₁, K=S₁)/S₁ = C(1,1)/1 → 与S₁无关 → forward-start价格 = S₀ * 常数。
</details>

<details>
<summary>题2：Cliquet解析验证</summary>

3段Cliquet = Σ forward-start ATM Call。每段价格 = S₀*BS(1,1,τ,σ)*e^(-r*tᵢ)。MC结果应在解析解±0.5%内（95%CI）。差距主要来自MC的离散误差。
</details>

<details>
<summary>题3：Floor和Cap的权衡</summary>

Floor↑→产品更贵（你买入了下行保护）。Cap↓→产品更便宜（你卖出了上行）。无Floor无Cap时Cliquet价格约为Σ forward-start ATM prices。floor=2%时价格约+25%，cap=10%时价格约-20%。
</details>

<details>
<summary>题4：Theta锯齿</summary>

每段Theta锯齿：段初Theta≈standard ATM Theta(T=τ)；段中Theta逐渐衰减；段末Theta→重置。Cliquet的"平均Theta"小于同期限Vanilla的Theta（因为每个重置日Theta被"拉回"→theta不累积）。
</details>

<details>
<summary>题5：结构化产品拆解</summary>

雪球产品的"逐月观察敲出+票息锁定"机制类似于Cliquet的"逐段锁利"。关键差异：雪球的敲出观察是被动的（标的需要涨到KO），Cliquet的锁利是主动的（每段结束自动锁）。雪球=Down-and-In Put+Coupon；Cliquet=Σ Forward-Start Calls。嵌入逻辑不同。
</details>
