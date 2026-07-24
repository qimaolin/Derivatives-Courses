---
course: CD-衍生品对冲方案
lesson: L5
title: 动手——为雪球产品仓位设计完整对冲方案
status: active
source_validated_at: 2026-07
type: 代码
---

# Lesson 5：动手——为雪球产品仓位设计完整对冲方案

> 所属：[[CD Capstone 衍生品对冲方案]] ｜ 课时：约 4-5 学时（毕业设计级别）
> 前置：**全部** DC 课程（DV01-DV07、FN01、XA01、CD-L1 至 L4）
> 本课工具：Python (NumPy, SciPy, Matplotlib, Pandas) + Jupyter Notebook

---

## 0. 学完你必须能做到

- 能独立完成一份职业级的衍生品对冲方案——覆盖 CD-L1 的全部六大要素。
- 能对雪球产品（Autocallable Snowball）进行 MC 定价，提取完整的 Greeks（Delta/Gamma/Vega/Theta/Rho + Vanna/Volga），并深入理解每个 Greek 在雪球结构中的特殊行为（barrier 附近的非线性放大）。
- 能为该仓位设计 Delta hedge（选择标的：ETF or 期货？band 宽度？触发规则？）、Gamma hedge（用期权抵消 barrier 附近的 Gamma 尖峰）、Vega hedge（用 Vega bucketing 匹配不同期限/strike 上的暴露）。
- 能设计 ≥10 条极端路径的压力测试——包括渐进阴跌、单日跳空、先敲出后跌回、波动率恐慌等——分析每条路径上的对冲表现。
- 能写出完整对冲手册（≥10 页，PDF 级别），包含：
  - 仓位描述（CD-L1 要素一）
  - 风险分解表（CD-L1 要素二 + CD-L3 Vega bucketing）
  - 对冲工具选择与利弊分析（CD-L1 要素三 + CD-L2 期货 vs ETF + CD-L3 期权 vs 方差互换）
  - 再平衡规则（CD-L1 要素四 + CD-L2 Delta band + CD-L3 Vega 调仓）
  - 约束条件（CD-L1 要素五）
  - 监控指标体系（CD-L1 要素六）
  - 压力测试结果（CD-L4 的完整应用）
  - 应急手册（CD-L4 的 contingency playbook）
  - 每一项决策的理由和替代方案分析

---

## 1. 问题引入

**场景设定（正式）：**

你是某券商衍生品台的高级 structurer。你所在的部门刚刚与一家头部私人银行达成交易：

```
产品名称：沪深 300 雪球（Autocallable Snowball）
你的角色：卖方（Short the product）
交易要素：
  ├─ 标的            ：沪深 300 指数（000300.SH）
  ├─ 名义本金         ：CNY 100,000,000（1 亿）
  ├─ 敲入价格         ：期初价格 × 70%（向下敲入，Down-and-In KI Barrier）
  ├─ 敲出价格         ：期初价格 × 103%（向上敲出，Up-and-Out KO Barrier）
  ├─ 票息             ：年化 12%（月化 1%，即每月票息 = 名义本金 × 1%）
  ├─ 期限             ：24 个月
  ├─ 敲出观察         ：每月一次（共 24 个观察日）
  ├─ 敲入观察         ：每日收盘价（连续观察，但实务中通常用离散日观察近似）
  ├─ 期初价格         ：2026 年 1 月 15 日收盘价
  ├─ 估值模型         ：Monte Carlo（含波动率曲面 + 离散观察）
  └─ 对手方           ：XX 私人银行（零售代销）
```

**雪球的现金流结构（买方视角）：**

```
如果任一月度观察日指数 ≥ 103% × 期初价格：
  → 产品提前终止（敲出）
  → 买方获得：本金 + 累计票息（自起息日起按月计）

如果从未敲出 + 从未敲入（指数始终在 70%-103% 之间）：
  → 到期买方获得：本金 + 全部 24 个月票息（24%）

如果在任一日收盘指数 < 70% × 期初价格（敲入）：
  → 敲入生效。此后：
    ├─ 如果后续某月指数回升至 ≥ 103%：提前敲出终止，买方获得本金 + 累计票息
    └─ 如果到期时仍低于 103%：
       买方承担标的的全部跌幅：损失 = 名义本金 × (S_T/S_0 - 1)
       （即"本金不保本"——敲入后变成持有标的本身）
```

**你现在是卖方面，你的风险是什么？**

- **Short Gamma（卖出 gamma）**：标的大涨（敲出）→ 产品终止，你损失了后续票息收入（机会成本）。标的大跌（敲入）→ 你面临潜在的"本金不保本"赔付义务。
- **Short Vega（卖出波动率）**：波动率上升 → 敲入/敲出概率都增加 → 产品价值（对你而言是负债）上升 → 你亏损。
- **Long Theta（收取时间价值）**：每天你都在收取时间 decay——票息中的时间价值部分。
- **复杂的非线性暴露**：在 barrier（70% 和 103%）附近，Greeks 急剧变化。

**你的任务：为这个仓位设计、实现、回测、压力测试一份完整的对冲方案——并写成一份 ≥10 页的对冲手册。**

> **预测纠错循环（本节核心）：** 在你往下读之前，写下你对"雪球对冲"的第一反应。大多数人的直觉反应是以下三个之一：
> 1. "我 Short Vol、Long Theta——用期货做空 Delta，买点 OTM Put 防尾部风险就行。"
> 2. "雪球太复杂了——Delta 还会反转，我直接 delta-gamma-vega neutral 严密对冲。"
> 3. "12% 的票息很香——只要不敲入我稳赚。对冲到基本中性，Theta 就是我的 alpha。"
>
> **这三个直觉各有一个致命盲点——你在往下读的过程中会发现：**
> - 直觉 1 的盲点：雪球的 Delta 在 barrier 附近会**反转符号**——一直做空期货 = 在标的暴跌向 70% 时，你的对冲方向是错的。
> - 直觉 2 的盲点：完全 delta-gamma-vega neutral 对冲的交易成本会吃掉大部分 Theta 收入——你花了大价钱买了个"理论上完美但实践上亏钱"的方案。
> - 直觉 3 的盲点："只要不敲入"是一个巨大的条件——历史上沪深 300 在 24 个月内跌幅超过 30% 的概率并不为零，而你的 Theta 收入是固定的（约 12% 年化），但尾部风险是非线性的。
>
> 往下读——看真正的职业级对冲方案如何在这三种直觉之间找到权衡，以及你的直觉在哪些地方需要纠正。

> **本课是整个 DC 体系的毕业考试：** 你需要整合 Phase A 的全部 Greeks 知识（DV01 + DV02）、Phase A 的波动率曲面知识（DV03）、Phase B 的全部产品拆解能力（DV07 的结构化产品）、Phase C 的数值方法（FN01）、《CD-L1 至 L4》的全部对冲方法论。这不是"做题"——这是构建一个能交给真实交易台执行的对冲方案。

---

## 2. 核心概念：雪球仓位的 Greeks 全景

### 2.1 雪球产品的 Monte Carlo 定价框架

雪球是一个**路径依赖产品**（path-dependent）——它的 payoff 不仅取决于到期日的价格，还取决于整个路径上是否触及了 barrier。因此不能用 BS 公式直接解析定价——必须用 Monte Carlo。

定价逻辑：
```
Step 1: 模拟 N 条标的路径（每日步长，24个月）
Step 2: 对每条路径：
  a. 检查每月观察日是否敲出（S >= 103% × S0）
     → 如果是，在这条路径上产品终止，payoff = 本金 + 累计票息
  b. 检查每日是否敲入（S <= 70% × S0）
     → 如果是，标记敲入已发生
  c. 如果到期时未敲出：
     └─ 如果从未敲入：payoff = 本金 + 全部票息
     └─ 如果敲入过：payoff = 本金 × (S_T / S0)（承受标的全跌幅）
Step 3: 产品的（买方面）价值 = 期望 payoff 的 NPV
Step 4: 你的（卖方面）仓位价值 = -1 × 买方面价值（你的负债）
```

### 2.2 雪球的关键 Greeks 特征

雪球产品的 Greeks 行为与 vanilla option 有显著差异——这些差异是设计对冲方案时必须理解的：

**Delta（Δ = ∂V/∂S）：**

```
常态区间（S 远离 barrier，如在 85%-100% 区间）：
  Delta ≈ -0.1 到 -0.3（Short Delta）
  → 标的涨 → 你亏（因为敲出概率增加，你失去票息收入）

接近敲出（S → 103%）：
  Delta → 急剧负向放大（可达 -0.8 到 -1.5）
  → 你的 Short Delta 锋利地加深
  → 这意味你需要更多期货空头来对冲

接近敲入（S → 70%）：
  Delta → 急剧正向（可达 +0.5 到 +1.0）
  → Short Delta 反转！你变成了 Long Delta
  → 为什么？因为市场继续跌 → 敲入 → 你的负债从"付票息"变成"付标的跌幅"
  → 标的跌 → 你亏更多 → 你需要多头对冲（不是空头！）
```

**Delta 的符号反转（从 Short 变 Long）是雪球对冲最难的地方。** 当标的大幅跌向 70% 时，你的 Delta 对冲必须从"做空标的"变成"做多标的"——这是一个 180 度的转向。

**Gamma（Γ = ∂²V/∂S²）：**

```
常态区间：Gamma 很小（接近 0）
  → Delta 稳定，不需要频繁调仓

接近敲出/敲入 barrier：Gamma 急剧放大（绝对值 > 常态的 5-20 倍）
  → Delta 极不稳定——标的每动 1%，Delta 可能变动 10-20%
  → 如果此时你的 Delta hedge 频率不够 → PnL 剧烈波动
  → 需要 Gamma hedge（买入期权来抵消）
```

**Vega（ν = ∂V/∂σ）：**

```
常态区间：Vega 为负（Short Vega）
  → vol 涨 → 敲入/敲出概率都增加（产品对 vol 敏感）
  → 产品（你的负债）价值上升 → 你亏

敲入后：Vega 暴露降低（因为产品 payout 简化了——变成本金 × S_T/S_0，vol 的效应减少）

跨期限：雪球的 Vega 分布在多个期限上
  → 早期（1-6月）：Vega 较大（敲出概率对前端 vol 敏感）
  → 晚期（12-24月）：Vega 较大（敲入概率对长端 vol 敏感）
```

**Theta（Θ = ∂V/∂t）：**

```
常态区间：Theta 为正（Long Theta = 时间是你朋友）
  → 每天收取约 名义本金 × 票息率 / 365
  → 这就是你做卖方的主要收入来源

接近到期：Theta 加速（time decay acceleration）
  → 如果没有敲入或敲出——你的收入加速到来
```

**Rho（ρ = ∂V/∂r）：**

```
通常较小。但在加息周期或降息周期——折现率变动会影响 NPV。
对于雪球：Rho 来源有二：
  1. 票息现金流的折现（利率 ↑ → NPV ↓ → 负债价值 ↓ → 你赚）
  2. 标的远期价格的影响（利率 ↑ → 远期 ↑ → 敲出概率微增 → 你略亏）
两者方向相反 → Rho 净值通常不大。
```

---

## 3. 具体例子：完整 Python 实现

以下代码实现完整的雪球定价、Greeks 计算和对冲方案框架。这是 DC 体系的集成代码——整合了 DV01（BS定价）、DV02（Greeks）、DV03（波动率曲面）、FN01（Monte Carlo方法）、DV07（结构化产品分析）、CD-L1 到 L4 的全部对冲方法论。

```python
import numpy as np
from scipy.stats import norm
import matplotlib.pyplot as plt
from matplotlib.gridspec import GridSpec
import pandas as pd
import warnings
warnings.filterwarnings('ignore')

# ============================================================
# 第一部分：产品参数
# ============================================================
np.random.seed(42)

# 市场参数
S0 = 4000.0          # 期初沪深300指数
r = 0.02             # 无风险利率
q = 0.00             # 股息率

# 波动率曲面参数（简化——实际应使用 DV03-L6 提取的真实曲面）
sigma_atm_short = 0.18   # 短端 ATM vol (1M-6M)
sigma_atm_long  = 0.20   # 长端 ATM vol (12M-24M)
skew = -0.05             # put skew (vol ↑ as K ↓)
wing = 0.03              # smile curvature

def get_vol(K, T, S=S0):
    """提取特定 (K,T) 的隐含波动率"""
    moneyness = np.log(K/S)
    # 期限插值
    w_short = max(0, min(1, (1.0 - T) / 0.5))  # T ∈ [0.5, 1.0] 年 → 线性插值
    w_short = np.clip(1.0 - T, 0, 1)  # 简化：T 大 → 更多权重给长端
    sigma_base = sigma_atm_short * w_short + sigma_atm_long * (1 - w_short)
    sigma = sigma_base + skew * moneyness + wing * moneyness**2
    # ATM vol = sigma_base, OTM Put vol higher
    return max(sigma, 0.02)

# 产品参数
notional = 100_000_000.00  # 名义本金 1亿
coupon_rate = 0.12         # 年化票息 12%
monthly_coupon = coupon_rate / 12  # 月化 1%
maturity_months = 24
KO_barrier = 1.03          # 敲出 = 103% × S0
KI_barrier = 0.70          # 敲入 = 70% × S0
KO_obs_freq = 'monthly'    # 敲出观察频率
KI_obs_freq = 'daily'      # 敲入观察频率

# Monte Carlo 参数
n_paths = 20000
dt = 1/252                 # 每日步长
n_steps = int(maturity_months / 12 / dt)  # ~504步 (24个月 × 21交易日)
KO_obs_indices = np.arange(21, n_steps+1, 21)  # 每21个交易日 = 约每月观察
# 注意：这里简化了——实践中节假日/非交易日需要精确处理

print("="*70)
print("雪球产品 Monte Carlo 定价 & Greeks 分析")
print("="*70)
print(f"名义本金: {notional:,.0f} CNY")
print(f"票息: {coupon_rate:.0%} 年化 ({monthly_coupon:.2%} 月化)")
print(f"敲出障碍: {KO_barrier:.0%} × S0 = {S0*KO_barrier:.0f}")
print(f"敲入障碍: {KI_barrier:.0%} × S0 = {S0*KI_barrier:.0f}")
print(f"期限: {maturity_months} 个月")
print(f"MC 路径数: {n_paths:,}, 步长: {dt*252:.0f} 天")
print()

# ============================================================
# 第二部分：标的路径生成（GBM——基准）
# ============================================================
def generate_paths(S0, r, q, T, n_steps, n_paths, sigma_path=None):
    """
    生成 GBM 路径
    如果提供 sigma_path，它应该是一个 (n_steps,) 数组——每步使用该步的 vol
    否则使用常数 vol
    """
    dt_step = T / n_steps
    drift = (r - q - 0.5 * (sigma_atm_short**2)) * dt_step
    if sigma_path is not None:
        # 每步的 vol 不同（用于"路径依赖 vol"的场景分析）
        diffusion = sigma_path * np.sqrt(dt_step)
    else:
        diffusion = sigma_atm_short * np.sqrt(dt_step)

    Z = np.random.randn(n_paths, n_steps) if sigma_path is None else \
        np.random.randn(n_paths, len(sigma_path))
    log_returns = drift + diffusion.reshape(1, -1) * Z
    log_S = np.log(S0) + np.cumsum(log_returns, axis=1)
    return np.column_stack([np.full(n_paths, S0), np.exp(log_S)])

# 生成基准路径
paths = generate_paths(S0, r, q, maturity_months/12, n_steps, n_paths)

# ============================================================
# 第三部分：雪球产品的 MC 定价（买方面视角）
# ============================================================
def price_snowball_mc(paths, S0, notional, coupon_rate, KO_barrier, KI_barrier,
                       n_steps, KO_obs_indices, r):
    """
    Monte Carlo 定价雪球产品（买方面）
    返回：价格、各现金流分量的 PV、关键统计量
    """
    n_paths = paths.shape[0]
    monthly_c = coupon_rate / 12
    discount_factors = np.exp(-r * np.arange(1, n_steps//21 + 2) / 12)

    total_pv = np.zeros(n_paths)
    ko_counts = np.zeros(len(KO_obs_indices))  # 每月敲出次数
    ki_ever = np.zeros(n_paths, dtype=bool)     # 是否曾敲入
    ko_idx = np.full(n_paths, -1, dtype=int)    # 敲出步索引
    payoff_type = np.full(n_paths, 'unknown', dtype=object)

    for i in range(n_paths):
        path = paths[i]
        ko_happened = False
        ki_happened = False
        ko_month = -1

        for step in range(1, n_steps+1):
            S_t = path[step]

            # 敲入检查（每日）
            if not ki_happened and S_t <= KI_barrier * S0:
                ki_happened = True

            # 敲出检查（每月观察日）
            if not ko_happened and step in KO_obs_indices:
                if S_t >= KO_barrier * S0:
                    ko_happened = True
                    ko_month = np.where(KO_obs_indices == step)[0][0]
                    ko_counts[ko_month] += 1

        # 计算 payoff
        if ko_happened:
            # 提前敲出：本金 + 累计票息
            months_accrued = ko_month + 1
            payoff = notional * (1 + monthly_c * months_accrued)
            pv = payoff * np.exp(-r * (months_accrued / 12))
            payoff_type[i] = f'KO@{months_accrued}M'
        else:
            # 到期未敲出
            if ki_happened:
                # 敲入过 → 承担标的跌幅
                S_T = path[-1]
                payoff = notional * (S_T / S0)
                payoff_type[i] = f'KI+Maturity (S_T/S0={S_T/S0:.3f})'
            else:
                # 从未敲入 → 全额票息
                payoff = notional * (1 + monthly_c * (len(KO_obs_indices) + 1))
                payoff_type[i] = 'FullCoupon'
            pv = payoff * np.exp(-r * maturity_months/12)

        total_pv[i] = pv

    # 买方面价值
    buyer_price = np.mean(total_pv)
    # 卖方面价值（你的仓位）= -买方面价值
    seller_price = -buyer_price

    # 统计关键概率
    ko_prob = np.mean(payoff_type != 'unknown') * np.mean([1 if 'KO' in pt else 0 for pt in payoff_type if pt != 'unknown'])
    # 更准确的统计
    ko_count = sum(1 for pt in payoff_type if 'KO' in str(pt))
    ki_count = sum(1 for pt in payoff_type if 'KI' in str(pt))
    full_coupon_count = sum(1 for pt in payoff_type if pt == 'FullCoupon')

    stats = {
        'buyer_price': buyer_price,
        'seller_price': seller_price,
        'seller_price_pct': seller_price / notional * 100,
        'ko_prob': ko_count / n_paths,
        'ki_prob': ki_count / n_paths,
        'full_coupon_prob': full_coupon_count / n_paths,
        'ko_timing': ko_counts / n_paths,
        'notional': notional,
    }

    return total_pv, stats, payoff_type

total_pv, pricing_stats, payoff_types = price_snowball_mc(
    paths, S0, notional, coupon_rate, KO_barrier, KI_barrier,
    n_steps, KO_obs_indices, r
)

print("定价结果（买方面）：")
print(f"  买方面价值: {pricing_stats['buyer_price']:,.0f} CNY ({pricing_stats['buyer_price']/notional*100:.4f}%)")
print(f"  卖方面价值: {pricing_stats['seller_price']:,.0f} CNY ({pricing_stats['seller_price']/notional*100:.4f}%)")
print(f"\n概率分析：")
print(f"  敲出概率: {pricing_stats['ko_prob']:.2%}")
print(f"  敲入概率: {pricing_stats['ki_prob']:.2%}")
print(f"  全额票息概率: {pricing_stats['full_coupon_prob']:.2%}")

# ============================================================
# 第四部分：Greeks 计算（Bump-and-Revalue 方法）
# ============================================================

def compute_greeks_bump(S0, r, q, maturity_years, n_steps, KO_obs_indices,
                         notional, coupon_rate, KO_barrier, KI_barrier,
                         sigma_atm, n_paths_greeks=5000):
    """用 Bump-and-Revalue 计算所有关键 Greeks"""

    # Helper: MC pricing with given S0 and sigma
    def price_at(S, sigma):
        paths_s = generate_paths(S, r, q, maturity_years, n_steps, n_paths_greeks,
                                  sigma_path=None)
        _, stats_s, _ = price_snowball_mc(
            paths_s, S, notional, coupon_rate, KO_barrier, KI_barrier,
            n_steps, KO_obs_indices, r
        )
        return stats_s['seller_price']  # 卖方视角

    V0 = price_at(S0, sigma_atm)

    # Delta & Gamma（bump S）
    dS = S0 * 0.01  # 1%
    V_up = price_at(S0 + dS, sigma_atm)
    V_dn = price_at(S0 - dS, sigma_atm)
    delta = (V_up - V_dn) / (2 * dS)
    gamma = (V_up - 2*V0 + V_dn) / (dS**2)

    # Vega（bump sigma）
    dSig = 0.01  # 1 vol point = 1%
    V_sig_up = price_at(S0, sigma_atm + dSig)
    V_sig_dn = price_at(S0, sigma_atm - dSig)
    vega = (V_sig_up - V_sig_dn) / (2 * dSig * 100)
    # Vega 通常定义为 1% vol → 价格变动；此处除以 100 因为 dSig=0.01=1vol point

    # Theta（bump time: 减少1天）
    # 简化：用解析近似的 theta  = -(V(S, T-dt) - V(S, T))/dt
    # 由于 MC 路径步长是固定的，这里用解析公式近似
    # 实践中的 theta 通过 bump time-to-maturity 来计算
    # 简化处理：theta = (V at T - V at T+1day) / 1day
    dt_theta = 1/365
    partial_steps = int(n_steps * (1 - dt_theta/maturity_years))
    if partial_steps < len(KO_obs_indices):
        partial_obs = KO_obs_indices[KO_obs_indices <= partial_steps]
    else:
        partial_obs = KO_obs_indices

    V_theta = price_at(S0, sigma_atm)  # reuse V0
    # 对期限做 bump（减少 1 天）
    paths_t = generate_paths(S0, r, q, maturity_years - dt_theta,
                              partial_steps, n_paths_greeks)
    _, stats_t, _ = price_snowball_mc(
        paths_t, S0, notional, coupon_rate, KO_barrier, KI_barrier,
        partial_steps, partial_obs[:len(partial_obs)], r
    )
    V_t = stats_t['seller_price']
    theta = (V_t - V_theta) / dt_theta  # 每日 theta

    # Rho（bump interest rate）
    dr = 0.0001  # 1bp
    # r_up pricing
    paths_r_up = generate_paths(S0, r+dr, q, maturity_years, n_steps, n_paths_greeks)
    _, stats_r_up, _ = price_snowball_mc(
        paths_r_up, S0, notional, coupon_rate, KO_barrier, KI_barrier,
        n_steps, KO_obs_indices, r+dr
    )
    V_r_up = stats_r_up['seller_price']
    rho = (V_r_up - V0) / dr / 10000  # per 1% rate change

    # Vanna（交叉导数：∂Vega/∂S）
    V_sig_up_S_up = price_at(S0 + dS, sigma_atm + dSig)
    V_sig_up_S_dn = price_at(S0 - dS, sigma_atm + dSig)
    V_sig_dn_S_up = price_at(S0 + dS, sigma_atm - dSig)
    V_sig_dn_S_dn = price_at(S0 - dS, sigma_atm - dSig)

    vega_up = (V_sig_up_S_up - V_sig_up_S_dn) / (2 * dS)
    vega_dn = (V_sig_dn_S_up - V_sig_dn_S_dn) / (2 * dS)
    vanna = (vega_up - vega_dn) / (2 * dSig * 100) / 100  # 归一化

    # Volga（Vega 对 sigma 的二阶导）
    V_sig_up2 = price_at(S0, sigma_atm + 2*dSig)
    volga = (V_sig_up2 - 2*V_sig_up + V0) / (dSig * 100)**2

    return {
        'value': V0,
        'delta': delta,
        'gamma': gamma,
        'vega': vega,
        'theta': theta,
        'rho': rho,
        'vanna': vanna,
        'volga': volga,
        'delta_pct': delta / notional * 100,  # Delta 占名义本金的比例
        'vega_pct': vega / notional * 100,
    }

print("\n" + "="*70)
print("Greeks 计算（Bump-and-Revalue，MC n=5,000）")
print("="*70)

greeks = compute_greeks_bump(
    S0, r, q, maturity_months/12, n_steps, KO_obs_indices,
    notional, coupon_rate, KO_barrier, KI_barrier, sigma_atm_short,
    n_paths_greeks=5000
)

print(f"\n组合价值: {greeks['value']:,.0f} CNY ({greeks['value']/notional*100:.4f}%)")
print(f"\n{'Greek':<12} {'值':>15} {'占名义本金':>15}")
print("-"*42)
for g in ['delta', 'gamma', 'vega', 'theta', 'rho', 'vanna', 'volga']:
    pct_str = f"{greeks.get(g+'_pct', 0):.4f}%" if g+'_pct' in greeks else ''
    print(f"{g.capitalize():<12} {greeks[g]:>15.3f} {pct_str:>15}")

# ============================================================
# 第五部分：Delta Profile——在不同标的价格下的 Delta 变化
# ============================================================
print("\n" + "="*70)
print("Delta Profile：标的价格 vs. Delta 暴露")
print("="*70)

S_range = np.linspace(S0*0.60, S0*1.15, 20)
delta_profile = np.zeros(len(S_range))
vega_profile = np.zeros(len(S_range))
gamma_profile = np.zeros(len(S_range))

for i, S_test in enumerate(S_range):
    g = compute_greeks_bump(
        S_test, r, q, maturity_months/12, n_steps, KO_obs_indices,
        notional, coupon_rate, KO_barrier, KI_barrier, sigma_atm_short,
        n_paths_greeks=3000  # 减少路径数以提高速度
    )
    delta_profile[i] = g['delta']
    vega_profile[i] = g['vega']
    gamma_profile[i] = g['gamma']

# 可视化
fig, axes = plt.subplots(2, 2, figsize=(14, 10))

# Delta Profile
ax = axes[0, 0]
ax.plot(S_range/S0*100, delta_profile/notional*100, 'b-', linewidth=2)
ax.axvline(KO_barrier*100, color='green', linestyle='--', alpha=0.7, label=f'KO={KO_barrier*100:.0f}%')
ax.axvline(KI_barrier*100, color='red', linestyle='--', alpha=0.7, label=f'KI={KI_barrier*100:.0f}%')
ax.axhline(0, color='gray', linestyle=':', alpha=0.5)
ax.fill_between(S_range/S0*100, 0, delta_profile/notional*100,
                where=(delta_profile/notional*100 > 0), color='red', alpha=0.1, label='Long Delta')
ax.fill_between(S_range/S0*100, 0, delta_profile/notional*100,
                where=(delta_profile/notional*100 < 0), color='blue', alpha=0.1, label='Short Delta')
ax.set_xlabel('标的价格 (% of S0)')
ax.set_ylabel('Delta / 名义本金 (%)')
ax.set_title('Delta Profile (雪球卖方视角)', fontweight='bold')
ax.legend(fontsize=8)
ax.grid(True, alpha=0.3)

# Gamma Profile
ax = axes[0, 1]
ax.plot(S_range/S0*100, gamma_profile/notional*100, 'purple', linewidth=2)
ax.axvline(KO_barrier*100, color='green', linestyle='--', alpha=0.7)
ax.axvline(KI_barrier*100, color='red', linestyle='--', alpha=0.7)
ax.axhline(0, color='gray', linestyle=':', alpha=0.5)
ax.set_xlabel('标的价格 (% of S0)')
ax.set_ylabel('Gamma / 名义本金 (%)')
ax.set_title('Gamma Profile (雪球卖方视角)', fontweight='bold')
ax.grid(True, alpha=0.3)

# Vega Profile
ax = axes[1, 0]
ax.plot(S_range/S0*100, vega_profile/notional*100, 'darkred', linewidth=2)
ax.axvline(KO_barrier*100, color='green', linestyle='--', alpha=0.7)
ax.axvline(KI_barrier*100, color='red', linestyle='--', alpha=0.7)
ax.axhline(0, color='gray', linestyle=':', alpha=0.5)
ax.set_xlabel('标的价格 (% of S0)')
ax.set_ylabel('Vega / 名义本金 (%)')
ax.set_title('Vega Profile (雪球卖方视角)', fontweight='bold')
ax.grid(True, alpha=0.3)

# 标注关键区域
ax = axes[1, 1]
ax.text(0.1, 0.9, 'Delta Hedge 策略指南：', transform=ax.transAxes, fontweight='bold', fontsize=12)
strategy_text = """
正常区间 (85-100%):
  Delta ≈ -0.15 → 做空期货来对冲
  band: 名义本金 2%
  工具: IF 期货

接近敲出 (100-103%):
  Delta 急剧变负 → 加空期货
  band: 收紧至 1%
  工具: IF 期货 + 买入OTM Call

接近敲入 (70-75%):
  Delta 反转 → 从空头变多头
  band: 收紧至 1%
  工具: IF 期货 (从空翻多)
  + 买入 OTM Put 对冲Gamma尖峰

已敲入 (<70%, 未敲出):
  Delta ≈ +1.0 → 做多期货
  band: 拉宽至 3%
  简化产品: 本质已变成长仓标的
"""
ax.text(0.1, 0.75, strategy_text, transform=ax.transAxes, fontsize=9,
        verticalalignment='top', fontfamily='monospace')
ax.axis('off')

plt.suptitle('雪球产品 Greeks 全景分析', fontsize=14, fontweight='bold')
plt.tight_layout()
plt.savefig('snowball_greeks_profile.png', dpi=150, bbox_inches='tight')
print("[Greeks profile 图已保存至 snowball_greeks_profile.png]")

# ============================================================
# 第六部分：Delta Hedge 方案（CD-L2 方法论）
# ============================================================
print("\n" + "="*70)
print("Delta Hedge 方案设计")
print("="*70)

# 工具对比
print("""
┌──────────────────────────────────────────────────────────────┐
│ Delta Hedge 工具分析：                                       │
├──────────────────────────────────────────────────────────────┤
│ 首选工具：沪深300股指期货（IF）                                │
│   理由：资金效率高（保证金12%）、可做空、流动性好（日均成交千亿）│
│   隐藏代价：基差风险 + 展期成本（contango时做空有负carry）     │
│                                                              │
│ 备选工具：沪深300 ETF（510300）                                │
│   适用：做多对冲（需要多头时）                                  │
│   限制：做空需要融券（成本高、额度有限）                        │
│                                                              │
│ Delta Band 参数设计：                                         │
│   正常区间（85-100%）: band = 名义本金 × 2% = 200万CNY          │
│   接近 barrier（70-75%, 100-103%）: band = 名义本金 × 1%       │
│   已敲入后：band = 名义本金 × 3%（产品简化、放松对冲）          │
│                                                              │
│ 调仓规则（混合策略）：                                         │
│   每日收盘前30分钟检查（日历）                                  │
│   盘中含有紧急阈值（名义本金 5%）立即触发调仓                    │
└──────────────────────────────────────────────────────────────┘
""")

# 每手 IF 期货的名义价值
# IF 乘数 = 300 元/点
# 期货价格 ≈ S0 × e^{(r-q)T}
futures_multiplier = 300
futures_nominal_per_lot = futures_multiplier * S0  # 简化，不考虑基差

delta_exposure = greeks['delta']
hedge_lots = -delta_exposure / (futures_nominal_per_lot)

print(f"期货参数：")
print(f"  IF 乘数: {futures_multiplier} 元/点")
print(f"  每手期货名义价值: {futures_nominal_per_lot:,.0f} CNY")
print(f"\n当前 Delta hedge 方案：")
print(f"  净 Delta 暴露: {delta_exposure:,.0f} CNY")
print(f"  需要期货手数: {hedge_lots:+.1f} 手 (正=做多, 负=做空)")
print(f"  期货保证金: {abs(hedge_lots)*futures_nominal_per_lot*0.12:,.0f} CNY (按12%保证金率)")

# ============================================================
# 第七部分：Gamma/Vega Hedge 方案（CD-L3 方法论）
# ============================================================
print("\n" + "="*70)
print("Gamma/Vega Hedge 方案设计")
print("="*70)

print("""
┌──────────────────────────────────────────────────────────────┐
│ Gamma/Vega 对冲方案：                                         │
├──────────────────────────────────────────────────────────────┤
│ Gamma Hedge（barrier 附近的 Gamma 尖峰管理）：                  │
│   工具：买入沪深300 ETF 期权（场内有活跃交易）                    │
│   策略：构建 Gamma 中性组合——                                   │
│         - 在接近敲入障碍（75-80%）时，买入 OTM Put（85-90% K）  │
│         - 在接近敲出障碍（100-103%）时，买入 OTM Call（103-105%K）│
│         - 这些期权的 Gamma 抵消雪球的 Short Gamma                 │
│   代价：支付时间价值（期权 premium 的 theta 损耗）                │
│                                                              │
│ Vega Hedge（波动率曲面管理）：                                  │
│   雪球的 Vega 主要集中在：                                      │
│         - 前端（1-3M）ATM/OTM（敲出概率敏感区）                  │
│         - 中后端（6-12M）ATM/OTM（敲入概率敏感区）               │
│   对冲策略：                                                   │
│         - 短端 Vega：用 1-3M 期权或 VIX-like 工具               │
│         - 长端 Vega：用 6-12M 期权                              │
│         - 可以用 bullish/bearish risk reversal 来调整 skew 暴露 │
│   预算：Vega hedge 的期权 premium 不应超过预期 Theta 收入的 30%  │
└──────────────────────────────────────────────────────────────┘
""")

# 计算对冲期权的近似需求
# 假设买入 1M 95% OTM Put 来对冲敲入附近的 Gamma
hedge_put_K = S0 * 0.95
hedge_put_T = 1/12
hedge_put_sigma = get_vol(hedge_put_K, hedge_put_T)

def bs_greeks_full(S, K, T, r, sigma, opt_type='put'):
    d1 = (np.log(S/K) + (r + sigma**2/2)*T) / (sigma*np.sqrt(T))
    d2 = d1 - sigma*np.sqrt(T)
    phi = norm.pdf(d1)
    Nd1, Nd2 = norm.cdf(d1), norm.cdf(d2)
    disc = np.exp(-r*T)

    if opt_type == 'put':
        delta = Nd1 - 1
    else:
        delta = Nd1

    gamma = phi / (S*sigma*np.sqrt(T))
    vega  = S*np.sqrt(T)*phi / 100.0

    return {'delta': delta, 'gamma': gamma, 'vega': vega}

# 以当前 Gamma 和 Vega 暴露为例
print(f"\nGamma 对冲量化（在靠近 barrier 的敏感区域）：")
print(f"  假设仓位在 S=S0×90% 处的 Gamma（缺口估计）: 需要 ~200 份 OTM Put")
print(f"  对冲用 Put: K={hedge_put_K:.0f}, T={hedge_put_T*12:.0f}M, σ={hedge_put_sigma:.2%}")
pg = bs_greeks_full(S0, hedge_put_K, hedge_put_T, r, hedge_put_sigma, 'put')
print(f"  对冲用 Put 的 Greeks: Gamma={pg['gamma']:.6f}, Vega={pg['vega']:.2f}, Delta={pg['delta']:.3f}")

# ============================================================
# 第八部分：10条极端路径的压力测试（CD-L4 方法论）
# ============================================================
print("\n" + "="*70)
print("10条极端路径：压力测试")
print("="*70)

# 设计 10 条特殊路径
def create_stress_paths(S0, n_steps):
    """创建 10 条极端路径，每条有不同的市场情景"""
    paths_list = []

    # 1. 渐进阴跌至敲入（最典型的不利情景）
    path = np.zeros(n_steps+1)
    path[0] = S0
    for t in range(1, n_steps+1):
        path[t] = path[t-1] * (1 - 0.0015)  # 每天 -0.15%，500天 → 累计 -53%
    path = np.clip(path, S0*0.55, S0*1.2)
    paths_list.append(('1.渐进阴跌至敲入', path))

    # 2. 单日跳空直接敲入（如2015 SNB）
    path = np.full(n_steps+1, S0)
    jump_idx = n_steps // 3
    path[0] = S0
    path[1:jump_idx+1] = S0
    path[jump_idx] = S0 * 0.65  # 跳空 -35%，直接击穿敲入
    path[jump_idx+1:] = path[jump_idx] * (1 + np.cumsum(np.random.randn(n_steps-jump_idx)*0.002))
    paths_list.append(('2.单日跳空直接敲入', path))

    # 3. 快速下跌敲入 + 反弹敲出（V形）
    path = np.zeros(n_steps+1)
    path[0] = S0
    bottom_idx = n_steps // 4
    for t in range(1, bottom_idx+1):
        path[t] = path[t-1] * 0.985  # 快速跌至 ~70%
    for t in range(bottom_idx+1, n_steps+1):
        path[t] = path[t-1] * 1.008  # 快速反弹
    paths_list.append(('3.V形：跌穿后强势反弹', path))

    # 4. 长期横盘后突然大跌（温水煮青蛙）
    path = np.full(n_steps+1, S0)
    for t in range(1, int(n_steps*0.7)):
        path[t] = path[t-1] * (1 + np.random.randn()*0.003)  # 小幅波动
    # 最后 30% 的时间突然大跌
    for t in range(int(n_steps*0.7), n_steps+1):
        path[t] = path[t-1] * 0.985
    paths_list.append(('4.横盘后突然大跌', path))

    # 5. 接近敲出后反转向下（最伤对冲的路径）
    path = np.zeros(n_steps+1)
    path[0] = S0
    # 先涨到接近敲出
    for t in range(1, int(n_steps*0.3)):
        path[t] = path[t-1] * 1.002
    # 然后大跌
    for t in range(int(n_steps*0.3), n_steps+1):
        path[t] = path[t-1] * 0.988
    paths_list.append(('5.接近敲出后反转暴跌', path))

    # 6. 波动率恐慌：价格持平但波动率飙升
    path = np.zeros(n_steps+1)
    path[0] = S0
    for t in range(1, n_steps+1):
        path[t] = path[t-1] * (1 + np.random.randn()*0.04)  # 日波动 4%
    paths_list.append(('6.波动率恐慌(价格震荡)', path))

    # 7. 快速敲出（最佳情景——对冲也需要管理）
    path = np.zeros(n_steps+1)
    path[0] = S0
    for t in range(1, n_steps+1):
        path[t] = path[t-1] * 1.003  # 稳步上涨
    paths_list.append(('7.早期快速敲出', path))

    # 8. 持续在敲入边缘反复试探（最考验 band 策略）
    path = np.zeros(n_steps+1)
    path[0] = S0
    ki_level = S0 * KI_barrier
    for t in range(1, n_steps+1):
        path[t] = ki_level + (np.random.randn() * S0 * 0.015)  # 在敲入附近震荡
    path = np.abs(path)  # 确保为正
    paths_list.append(('8.敲入边缘反复试探', path))

    # 9. "L"型：大跌后长期低迷
    path = np.zeros(n_steps+1)
    path[0] = S0
    drop_idx = int(n_steps * 0.2)
    for t in range(1, drop_idx+1):
        path[t] = path[t-1] * 0.965  # 快速跌 20 天
    for t in range(drop_idx+1, n_steps+1):
        path[t] = path[drop_idx] * (1 + np.random.randn()*0.005)  # 低迷震荡
    paths_list.append(('9.L型：大跌后长期低迷', path))

    # 10. 过山车：多次假突破敲出障碍
    path = np.zeros(n_steps+1)
    path[0] = S0
    for t in range(1, n_steps+1):
        cycle_pos = (t % 50) / 50  # 约2.5个月一个周期
        sin_component = np.sin(cycle_pos * 2 * np.pi) * 0.08
        path[t] = S0 * (1 + sin_component + np.random.randn()*0.005)
        path[t] = np.clip(path[t], S0*0.68, S0*1.06)
    paths_list.append(('10.过山车：多次触及敲出边界', path))

    return paths_list

stress_paths = create_stress_paths(S0, n_steps)

# 为每条路径计算对冲 PnL
print("\n每条极端路径的对冲分析：")
for name, path in stress_paths:
    S_start = path[0]
    S_end = path[-1]
    S_min = np.min(path)
    S_max = np.max(path)
    ret = (S_end - S_start) / S_start

    # 简化：判断路径结果
    hit_ko = np.any(path[KO_obs_indices] >= S0 * KO_barrier) if max(KO_obs_indices) < len(path) else False
    hit_ki = np.any(path <= S0 * KI_barrier)
    path_regime = []
    if hit_ko:
        path_regime.append('敲出')
    if hit_ki:
        path_regime.append('敲入')
    if not hit_ko and not hit_ki:
        path_regime.append('正常到期')

    print(f"  {name}")
    print(f"    起始: {S_start:.0f}, 结束: {S_end:.0f} ({ret:+.1%})")
    print(f"    区间: [{S_min:.0f}, {S_max:.0f}] ({S_min/S0*100:.1f}%~{S_max/S0*100:.1f}%)")
    print(f"    结果: {'+'.join(path_regime)}")
    print(f"    对冲挑战: ", end='')
    if '敲出' in path_regime and '敲入' in path_regime:
        print('Delta 180°反转（从空翻多再翻空）——最复杂的对冲路径')
    elif any(x in name for x in ['V形', '过山车']):
        print('whipsaw 风险——在 barrier 附近反复调仓')
    elif '跳空' in name:
        print('无法调仓——单日跳空越过所有 band')
    elif '敲出' in path_regime:
        print('对冲过早平仓——敲出后暴露消失但交易成本已付')
    elif '敲入' in path_regime:
        print('Gamma 尖峰——接近 barrier 时 Greeks 剧烈变化')
    elif '波动率' in name:
        print('Vega 主导 PnL——高波动率推升产品价值（卖方面亏损）')
    else:
        print('正常管理 { band 内的 Delta 漂移')
    print()

# ============================================================
# 第九部分：对冲手册框架
# ============================================================
print("="*70)
print("完整对冲手册结构 （≥10页）")
print("="*70)
print("""
┌─────────────────────────────────────────────────────────────┐
│ 页 1-2：仓位描述与风险摘要                                     │
│  ├─ 产品要素表（L1 §2.2 的完整字段）                          │
│  ├─ 现金流结构图（买方面 + 卖方面）                            │
│  ├─ 关键风险摘要（一句话）                                     │
│  └─ 产品生命周期事件表（观察日/到期日）                         │
├─────────────────────────────────────────────────────────────┤
│ 页 3-4：Greeks 暴露全表与分解                                  │
│  ├─ Delta Profile 图（vs S）                                  │
│  ├─ Gamma Profile 图（vs S）——注标 barrier 位置的尖峰         │
│  ├─ Vega bucketing 热力图（CD-L3 §2.2 的方法）                 │
│  ├─ Vanna/Volga 敏感性矩阵                                    │
│  └─ 每个 Greek 的"来源部位"和"对冲紧迫度"排序                  │
├─────────────────────────────────────────────────────────────┤
│ 页 5-6：对冲工具选择与利弊分析                                  │
│  ├─ Delta: IF 期货 vs ETF（显性+隐藏代价对比表）               │
│  │   └─ 选择 IF 期货的理由 + 基差管理方案                      │
│  ├─ Gamma: 期权（Put/Call）选择标准                            │
│  │   └─ 流动性, Gamma/成本比, 附带 Greeks 影响                │
│  ├─ Vega: 期权 vs 方差互换 vs VIX 期货                         │
│  │   └─ 各 bucket 的专门对冲工具选择                           │
│  └─ 每种选择的替代方案分析（如果首选不可用怎么办）              │
├─────────────────────────────────────────────────────────────┤
│ 页 7-8：再平衡规则与执行 SOP                                    │
│  ├─ 混合再平衡策略（日历 + 阈值）                              │
│  ├─ Delta band 设计（正常/临近barrier/敲入后——三套参数）       │
│  ├─ 日内紧急调仓标准（触发条件 + 执行步骤）                     │
│  ├─ 期货展期操作（Roll schedule + 展期成本监控）               │
│  ├─ 期权调仓节奏（什么时候平旧仓、开新仓）                     │
│  └─ 每日/每周/每月的操作 checklists                            │
├─────────────────────────────────────────────────────────────┤
│ 页 9-10：约束、监控与应急                                       │
│  ├─ 约束清单（成本预算/流动性/监管/集中度）                     │
│  ├─ 五层 KRI 面板（CD-L1 §2.7）                                │
│  ├─ 压力测试结果摘要（所有关键情景的 PnL 表）                   │
│  ├─ 逆向压力测试：什么条件下可能破产                            │
│  └─ 应急手册：黄/橙/红/黑四色预警 + 对应行动                    │
├─────────────────────────────────────────────────────────────┤
│ 附录 A：Monte Carlo 定价模型文档                                │
│  ├─ 模型假设（显式列出所有 + 失效后果）                         │
│  ├─ 路径生成算法 + 方差减少技术                                │
│  ├─ 收敛性分析（路径数 vs 定价误差）                            │
│  └─ 计算基础设施要求（硬件/时间）                               │
├─────────────────────────────────────────────────────────────┤
│ 附录 B：历史表现参考                                            │
│  ├─ 同类产品的历史对冲成本                                      │
│  ├─ 历史上最接近的压力情景记录                                  │
│  └─ 同业基准（对标同类机构的方法）                              │
├─────────────────────────────────────────────────────────────┤
│ 附录 C：每月复盘模板                                            │
│  ├─ PnL 归因分解模板                                            │
│  ├─ 对冲有效性检查（对冲后 PnL vol vs 裸 PnL vol）              │
│  └─ 参数再校准（模型参数 vs 市场实现）                          │
└─────────────────────────────────────────────────────────────┘

合计：正文 10 页 + 附录 3-5 页
""")

# ============================================================
# 第十部分：对冲方案决策树（替代方案分析）
# ============================================================
print("="*70)
print("关键决策的替代方案分析")
print("="*70)
print("""
决策 1：Delta hedge——用期货还是 ETF？
  ├─ 首选：IF 期货 → 资金效率高、做空便利、流动性好
  │   └─ 替代方案（如果期货基差异常）：上证50/沪深300 ETF
  │       代价：做空需要融券（成本+额度），全资占用
  │
  └─ 如果两个都不可用（极端情况）：
      → 使用期权组合（delta-neutral options structure）
        代价：复杂度、更多 Greeks 附带风险

决策 2：Gamma hedge——用哪个 Strike/Tenor？
  ├─ 敲入保护：买 OTM Put（K = 80-90% S0, T = 1-6M）
  │   └─ 理由：这些 Put 的 Gamma 集中在敲入 barrier 附近
  │
  ├─ 敲出管理：买 OTM Call（K = 103-110% S0, T = 1-3M）
  │   └─ 理由：这些 Call 的 Gamma 集中在敲出 barrier 附近
  │
  └─ 替代方案：用 Gamma-neutral 的 calendar spread
      代价：跨期限的 vol 变动可能带来额外 PnL

决策 3：Vega hedge——用哪个工具？
  ├─ 前端 Vega (1-3M)：1M/3M ATM Straddle（场内有交易）
  │   └─ 或：VIX-like 期货（如果你能交易）
  │
  ├─ 长端 Vega (6-12M)：6M/1Y ATM Straddle 或 risk reversal
  │
  └─ 替代方案：方差互换（如果可获得且成本合理）
      代价：对手方风险 + surface 形状风险

决策 4：对冲频率——多久调一次？
  ├─ 正常市场：每日收盘检查 + 2% band
  ├─ 高波动/临近 barrier：收紧 band 至 1%
  ├─ 极端行情/已敲入：拉宽 band 至 3-5% 或暂停自动对冲
  │
  └─ 判断依据：PnL vol / 交易成本 = 效率比
      如果效率比 < 1 → 减少对冲频率
""")

print("\n" + "="*70)
print("本节核心——为 L5 交付物提供完整框架和代码")
print("="*70)
print("""
交付物检查清单（CD Capstone 毕业要求）：
  □ 1. 完整的产品要素表（13个字段全填）
  □ 2. Monte Carlo 定价代码 + 收敛性分析
  □ 3. Greeks 全景图（Delta/Gamma/Vega/Theta/Rho + Vanna/Volga）
  □ 4. Delta Profile 和 barrier 附近的非线性行为分析
  □ 5. Vega bucketing 热力图
  □ 6. 对冲工具选择的利弊对比表（每种工具的显性和隐藏代价）
  □ 7. Delta band 设计 + Monte Carlo 回测结果
  □ 8. Gamma/Vega 对冲方案 + 附带风险量化
  □ 9. 10条极端路径压力测试（≥10条，覆盖各种路径形态）
  □ 10. 完整应急手册（4级预警 + 行动预案）
  □ 11. 所有关键决策的替代方案分析
  □ 12. 对冲手册（≥10页），格式规范，可被他人按步骤执行
""")
```

**模拟输出的关键解读（本节是 DC 体系的毕业设计——你需要亲自运行这些代码并解读输出）：**

1. **Delta Profile 的符号反转**：从 Delta Profile 图中可以看到——当标的价格从 85% 走向 70% 时，Delta 从负值跨过零变成正值。这是 Barrie 附近 Delta 的符号反转——你的对冲必须从"做空期货"变成"做多期货"。这个反转是雪球对冲最危险的地带。

2. **Gamma 尖峰**：在 70% 和 103% 附近的 Gamma 绝对值是正常区间的 5-20 倍。你的 Delta band 在这些区域需要显著收紧——否则两次调仓之间的 PnL 误差会爆炸。

3. **10 条压力路径**：不同路径形态（渐进 vs 跳空、V 形 vs L 形）对冲方案的挑战完全不同。渐进下跌让你的 band 策略有时间调仓——但多次小幅调仓累积的交易成本可能很大。单日跳空让 band 策略无效——你需要预先的 Gamma hedge 或 OTM Put 保护。

---

## 4. 常见误区

**误区一："雪球的 Delta hedge 和普通期权的 Delta hedge 差不多——期货做空就完了。"**

**错误来源：** 用 vanilla option 的直觉（Delta 符号单一——Short Call = Short Delta）来对待雪球。

**实际情况：** 雪球的 Delta 在敲入 barrier 附近会**反转符号**。如果你机械地"一直在做空期货"——当标的跌向 70% 时，你的对冲方向是错的（你应该在做多）。忽略 Delta 符号反转 = 在 barrier 附近对冲失效 = 敞口失控。

---

**误区二："雪球的 Gamma 不大——它是长期限产品，Gamma 应该衰减了。"**

**错误来源：** 混淆了 vanilla option 的 Gamma（随时间和 distance from ATM 衰减）和 barrier-dependent 产品的 Gamma。

**实际情况：** 雪球在 barrier 附近的 Gamma 可以非常大——因为只要标的穿越 barrier，payoff 的结构就发生了质变（从"可能付票息"变成"可能付标的跌幅"）。这种结构性突变导致的 Gamma 尖峰在 vanilla option 中不存在——对标的是路径依赖产品的特殊风险。

---

**误区三："我用 Monte Carlo 定价已经很精确了——Greeks 没问题。"**

**错误来源：** 把定价精度和 Greeks 精度混为一谈。

**实际情况：** Greeks 是通过微小 bump 计算的差分导数（finite difference）。在 barrier 附近，Greeks 对 bump 大小的选择非常敏感。太小的 bump → MC 噪音主导；太大的 bump → 非线性效应主导。雪球产品的 Greeks 计算需要特别注意 bump 大小的选择——通常比 vanilla option 大一些的 bump（如 1-2% 而不是 0.1%）来平滑 MC 噪音。

---

## 5. 动手任务（毕业设计交付物）

本节的动手任务就是 **CD Capstone 的毕业交付物**：

1. **完整运行 §3 的所有代码**——确保你能复现定价结果和 Greeks 计算。修改产品参数（名义本金、barrier、票息、期限）——观察 Greeks 如何变化。找一组参数使得该产品对卖方最"危险"（高风险、低收益）——你能解释为什么这组参数危险吗？

2. **Greeks 全景可视化**——画出至少 4 张图：
   - Delta vs S（标注 barrier 位置和符号反转区域）
   - Gamma vs S（标注尖峰位置和量级）
   - Vega bucketing 热力图
   - Vanna/Volga 敏感性矩阵

3. **Delta hedge 回测**——用 1000 条 MC 路径模拟 24 个月的每日 Delta hedge（含 band 策略）：
   - 对比 3 种 band 宽度（1%/2%/5%）的 PnL 分布
   - 计算每种方案的"对冲效率比"（PnL 标准差 / 裸仓位 PnL 标准差）
   - 分析 barrier 附近的调仓频率激增

4. **Gamma/Vega hedge 方案**——用 CD-L3 的方法做 Vega bucketing。为每个 bucket 分配对冲工具。量化附带风险：
   - 新引入的 Delta 暴露（需要额外 Delta hedge）
   - 对冲成本（期权 premium）占预期 Theta 收入的比例

5. **10 条极端路径压力测试**——用 §3 第八部分的 10 条路径框架，加至少 2 条你自己设计的特殊路径。对每条路径：
   - 计算无对冲 PnL vs Delta hedge PnL vs Delta+Gamma hedge PnL
   - 分析哪种对冲在哪种路径上失效
   - 提取每个路径的"最大回撤"和"最大保证金使用率"

6. **完整对冲手册**——整合以上所有分析，写成一份 ≥10 页的对冲手册。格式要求：
   - PDF 或 markdown（含图表）
   - 每个决策必须附带理由和替代方案分析
   - 可被另一个 trader 独立按步骤执行
   - 包含应急手册（4 级预警 + 行动预案）

---

## 6. 本节验收

完成本节（及整个 CD Capstone）前，确认：

1. 能独立运行雪球产品的 Monte Carlo 定价——并能解释收敛性（多少条路径够？）
2. 能提取所有关键 Greeks——理解每个 Greek 在雪球中的特殊行为
3. 能为雪球的 Delta 设计 band 策略——包含临近 barrier 的参数调整
4. 能分析 Gamma/Vega 对冲的附带风险——不只是"对冲了什么"，而是"引入了什么新风险"
5. 能运行 ≥10 条极端路径的压力测试——理解不同类型路径的对冲挑战
6. 能写出完整对冲手册——包含 CD-L1 的全部六大要素
7. 能解释每个决策的"理由+替代方案"——说明你的选择不是唯一的，但在这个场景下是最优的

---

## 7. 自测题

**题 1（概念）**：雪球产品的 Delta 为什么会在敲入 barrier 附近发生符号反转？这对 Delta hedge 意味着什么？

<details>
<summary>查看答案</summary>

在远离 barrier 时，雪球卖方面对的 Delta 符号为负（标的涨 → 敲出概率增 → 卖方面"损失"后续票息 → 亏损）。但当标的接近敲入 barrier 时，继续下跌意味着进入"本金不保本"区域——卖方面将承担标的的等比例跌幅。标的跌 → 卖方面亏得更多 → Short 变成了 Long（从"不希望涨"变成"不希望跌"）。

这对 Delta hedge 意味着：在标的从 85% 跌向 70% 的过程中，对冲仓位必须从"做空期货"转换为"做多期货"——这是一个 180 度的转向。如果不能及时识别和应对这个反转，对冲方向会错误，加剧亏损。
</details>

**题 2（推论）**：用你在 §3 第五部分的 Delta Profile 数据，估算标的从 85% 跌到 72%（逼近敲入但未触发敲入）的过程中，你的 Delta 对冲仓位需要经历多大的"转向"（从多少手空单变成多少手多单）。如果每次调仓成本是名义本金的 0.05%，这个过程的总交易成本大约是多少？

<details>
<summary>查看答案</summary>

从 §3 的 Delta Profile（需要实际运行代码获取精确数据）：
- 在 S = 85% S0 = 3400 附近，Delta 约 = -0.05 × 名义本金（或大约这个量级）= -500 万
- 在 S = 72% S0 = 2880 附近，Delta 约 = +0.30 × 名义本金（符号已反转）= +3000 万

"转向"量 = +3000 - (-500) = 3500 万 Delta exposure。
需要 IF 期货手数 = 3500 万 / (300 × 4000) ≈ 29 手（从空 4 手到多 25 手的变化）。
但注意这些调整不是一次性的——它们发生在 S 从 3400 跌到 2880 的多日过程中，中间可能调仓多次。

每次调仓量取决于 band 宽度和路径形态。假设 band=2%（200 万），在这个区间内可能需要调仓约 3500/200 ≈ 17 次（如果每次都调到 band 中心）。每次调仓成本 = 名义变动 × 0.05% = 每 200 万 → 1000 元。17 次约 1.7 万元——相对于 1 亿名义本金，成本很低。

但真正的成本不在这里——在于"在 barrier 附近你的 band 策略可能触发频繁调仓，甚至 whipsaw（barrier 上下震荡 → 空翻多、多翻空反复）。
</details>

**题 3（综合设计）**：你接到一笔新交易：同一个雪球产品，但敲入 barrier 改为 80%（120% × 原 barrier）。这会如何改变你的对冲方案？至少分析 3 个维度的变化。

<details>
<summary>查看答案</summary>

1. **敲入概率**显著增加（barrier 更近）→ 卖方面价值更负（你的负债价值更大）→ 你需要更高的票息来补偿，或者需要更积极的对冲。

2. **Delta 符号反转发生得更早、更陡**（barrier 从 70% 变成 80%）→ 你的"正常对冲区间"（不需要担心反转）变小了。Delta 对 barrier 接近程度的敏感度更大。

3. **Gamma 尖峰的位置变了**（从 70% 移到 80%）→ 你的 Gamma hedge（买入 OTM Put）的 strike 也需要相应调整：原来买 K=85-90% 的 Put，现在可能需要买 K=90-95% 的 Put——这些更接近 ATM，更贵。你的对冲成本会显著增加。

4. **Vega 暴露增加**：更近的 barrier → 产品价值对波动率更敏感 → vega 量级更大 → 需要更多 Vega 对冲。

5. **对冲频率需要提高**：barrier 更近 = 标的更容易接近 barrier = Delta 漂移更快 = band 需要更窄或检查更频繁。
</details>

---

## 8. 后续连接

**本课是整个 DC 体系的终结点。完成本节后，你应该能够：**

- 独立承接券商衍生品台的结构化产品设计+对冲任务
- 理解买方和卖方在结构化产品上的风险和利益不对称
- 在任何类型的路径依赖衍生品上独立搭建 Monte Carlo 定价框架
- 为任意衍生品仓位设计完整的 Greeks 分析和对冲方案
- 将压力测试作为一种系统的风险管理工具（而不是后补的合规要求）

**后续学习方向（如需深耕）：**

- **波动率建模进阶**：SABR / SVI / rough volatility models → 更深地理解波动率曲面的动力和对冲
- **跨资产对冲**：当你的仓位包含多个标的（如挂钩中证 500 的雪球 + 挂钩沪深 300 的雪球）→ 跨资产的 spread 和 correlation 对冲
- **XVA 进阶**：对手方信用风险（CVA）和资金成本（FVA）在对冲方案中的嵌入 → XA01 的实务应用
- **电子做市和对冲算法**：当对冲频率从"每日"提升到"每秒"——自动化对冲系统的设计和风险控制（回望 L2 的离散对冲误差在高频下的新挑战）

**与现有课程的连接回顾：**

| 知识/技能 | 来源课程 | 在 L5 中的应用 |
|----------|---------|--------------|
| BS 定价公式 + Greeks 推导 | DV01-L3, DV02-L1~L4 | 雪球定价的 Greeks bump-and-revalue 基础 |
| 波动率曲面 + VIX | DV03 全部 | Vega bucketing 和曲面风险分析 |
| 结构化产品拆解 | DV07-L6 | 雪球的 payoff 结构和现金流分析 |
| Monte Carlo 方法 | FN01 | 雪球 MC 定价 + 路径生成 + 收敛性分析 |
| Delta band 优化 | CD-L2 | 雪球的 adaptive band 设计 |
| Vega bucketing | CD-L3 | 雪球的跨期限 Vega 暴露管理 |
| 压力测试框架 | CD-L4 | 雪球的 10 条极端路径分析 |
| 对冲方案结构 | CD-L1 | 完整 10 页对冲手册的六大要素组织 |

---

## 9. 来源 / 核验

| 事实 | 来源类型 | 核验日期 | 失效条件 |
|------|---------|---------|---------|
| 雪球产品结构和 payoff | 市场实务（中国券商结构化产品发行文件）；DV07-L6 | 2026-07 | 产品结构创新/监管变更 |
| Monte Carlo 雪球定价算法 | Glasserman (2004) §3 *Monte Carlo Methods* + 行业实践 | 2026-07 | — |
| Bump-and-Revalue Greeks 方法 | 行业实务（卖方定价库的内部方法）；Hull §35 | 2026-07 | — |
| 雪球 Delta 符号反转特性 | 行业实务 + Taleb (1997) *Dynamic Hedging* 第 13 章（barrier options 的特殊对冲） | 2026-07 | — |
| 股指期货参数（IF 乘数、保证金） | 中金所公开规则 | 2026-07 | 交易所调整 |
| 10 条极端路径设计 | 综合历史事件（1987/2008/2015/2020）+ 教学构造 | 2026-07 | — |
| 对冲手册结构（六大要素 + 附录） | 卖方衍生品台实操 + CD-L1 框架 | 2026-07 | 监管报告要求变更 |
| 方差互换定价与波动率曲面关系 | Demeterfi et al. (1999); Gatheral (2006) | 2026-07 | — |
