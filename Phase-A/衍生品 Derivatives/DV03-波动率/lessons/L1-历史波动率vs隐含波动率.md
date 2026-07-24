---
course: DV03-波动率
lesson: L1
title: 历史波动率 vs 隐含波动率
status: active
source_validated_at: 2026-07
type: 概念
---

# Lesson 1：历史波动率 vs 隐含波动率

> 所属：[[DV03 波动率]] ｜ 课时：约 1.5 学时
> 前置：DV01（BS公式中的σ）、DV02（Vega）

---

## 0. 学完你必须能做到

- 能区分历史波动率（HV）和隐含波动率（IV）：一个向后看（已实现）、一个向前看（市场预期）。
- 能计算 HV：从历史价格序列计算对数收益率的标准差，并年化。
- 能解释为什么 IV > HV 在大部分时间成立——波动率风险溢价（VRP）。
- 能说明 VRP 作为交易信号的逻辑和肥尾风险。
- 能用 Python 计算 HV 并与市场 IV 对比。

---

## 1. 问题引入

你打开 Bloomberg，看到 AAPL 的 1 个月 ATM 期权 IV = 35%。你跑了过去 1 年的 AAPL 历史价格，算出来 HV = 22%。

**13 个百分点的差距。** 这期权是"太贵了"吗？你应该卖掉它，等 IV 回归 HV 吗？

这不是一个假设问题——这是每个波动率交易员每天早上问自己的第一个问题。这一节帮你建立回答这个问题的框架。

---

## 2. 核心概念

### 2.1 历史波动率（HV）：向后看

**HV = 已实现的价格波动——从历史价格序列计算出的统计量。**

计算步骤（以 20 个交易日 = 约 1 个月为例）：

1. 取过去 21 天的收盘价 S_0, S_1, ..., S_20
2. 计算每日对数收益率：r_i = ln(S_i / S_{i-1})
3. 计算 r_i 的标准差（无偏估计）：σ_daily = std(r_i)
4. 年化：σ_annual = σ_daily × √252

**Python 实现：**
```python
returns = np.log(prices[1:] / prices[:-1])
hv_daily = np.std(returns, ddof=1)  # ddof=1 for unbiased
hv_annual = hv_daily * np.sqrt(252)
```

> **核心结论：** HV 是一个统计量——它是"过去发生了什么"的描述。它不告诉你未来——但它提供了判断"市场对未来的定价是否合理"的基线。

**HV 的限制：**
- 向后看——过去 1 个月的平静不代表下个月不会有财报暴雷
- 对窗口长度敏感——20 天 vs 60 天可能给出完全不同的 HV
- 等权重所有历史观测——昨天的波动率和 20 天前的波动率权重相同（除非用 EWMA）

### 2.2 隐含波动率（IV）：向前看

**IV = 从期权市场价格反推的 σ——使 BS 公式算出的价格等于市场价格的波动率。**

BS 公式：C_market = BS(S, K, T, r, IV)。已知 C_market、S、K、T、r，反解 IV。

IV 不是"某人的预测"——IV 是**市场出清价格**。它是所有期权买方和卖方在那一刻达成的均衡。IV 包含了：
- 市场对未来实际波动的预期（理性预期部分）
- 卖方要求的风险溢价（VRP——因为卖方承担了肥尾风险）
- 供需关系（例如：财报前大量买 Put 保护 → OTM Put IV 上升）
- 流动性溢价

> **核心结论：** IV 不是"市场预测的真实波动率"。IV = 预期波动率 + 风险溢价 + 供需影响。就像债券收益率 ≠ 预期通胀——它包含了通胀预期 + 风险溢价 + 期限溢价。

### 2.3 波动率风险溢价（VRP）

**VRP = IV - 已实现波动率（RV）的长期平均**

为什么 VRP 通常为正（IV > RV）？
- 卖方承担肥尾风险：期权卖方在 95% 的日子里赚钱，但在 2008/2020 这样的年份可能亏掉过去所有的盈利
- 卖方要求补偿：这个补偿就是 VRP——就像保险公司的保费高于预期理赔
- 结构性失衡：市场上结构性需求偏向买方（hedgers buy protection → demand for options > supply → IV bid up）

**VRP 作为交易信号：**
- 卖出波动率（short vol）长期赚取 VRP——这不是免费午餐，是"捡硬币、躲压路机"
- 2018 年 2 月（XIV 清盘）就是压路机开过的时刻——VIX 一天翻倍，short vol 策略一天亏掉多年收益
- 肥尾事件的频率被大多数模型低估——因为你用正态分布去评估一个肥尾分布的风险

> **核心结论：** IV > HV 不是期权"被高估"的信号——它是风险溢价的体现。只有在你能分解 IV 的构成（VRP + 事件风险 + 定价偏差）之后，你才能判断是否存在真正的定价偏差。没有分解的"IV 高就卖"是赌方向，不是交易波动率。

### 2.4 实盘如何交易 VRP（来源类型：教学构造）

#### 2.4.1 用什么工具卖方差互换

在实盘中，做空波动率（Short Volatility / Short Variance）并非只能通过方差互换这一种工具。交易员手中有三种主流选择，各有优劣：

**选择一：OTC 方差互换（Variance Swap）**

这是最"纯粹"的工具——payoff 直接线性于实现方差与行权方差之间的差异。

- **优点：** 暴露最纯粹，没有 vega 非线性问题，无需动态对冲，定制灵活（可指定任意标的、任意期限、任意 strike）
- **缺点：** ① OTC 产品，存在对手方风险——你的收益取决于对手方的信用状况（2008 年 Lehman 破产时，其对手方的 OTC 衍生品合约大幅贬值）；② 门槛极高——通常最小名义本金在数百万美元级别，仅机构可参与；③ 流动性集中在主要指数（SPX、Euro Stoxx 50），个股方差互换流动性极差
- **来源类型：** 市场公开信息——OTC variance swap 的做市主要由大型银行（Goldman、JPM、Barclays 等）的 volatility desk 提供

**选择二：上市 VIX 期货（VIX Futures）**

VIX futures 在 CBOE 交易所交易，是做空 SPX 波动率的最便捷工具。

- **优点：** ① 交易所交易——无对手方风险，标准化合约，流动性极好（日均成交量数十万张）；② 入市门槛低——一张 VIX futures 的名义 vega 约 $1,000（VIX 在 20 时），个人投资者也可参与
- **缺点：** ① Contango / Backwardation 问题——VIX futures 的期限结构在正常情况下是 contango（远月 > 近月），做空 VIX futures 时你不仅需要对波动率方向判断正确，还需要支付"roll cost"（每月向前滚动时在 contango 中低卖高买）。这个 roll cost 在 2011-2017 年每年侵蚀约 5-10% 的收益；② 标的错配——VIX 是 30 天隐含波动率指数，与你实际想对冲的波动率敞口可能不完全匹配
- **来源类型：** 市场公开信息——CBOE 公开交易数据、VIX futures 规格

**选择三：期权组合——Short Straddle / Short Strangle**

通过卖出 ATM Straddle（同时卖出 ATM Call + ATM Put）或卖出 OTM Strangle（卖出 OTM Call + OTM Put），可以在交易所内构建做空波动率的仓位。

- **优点：** ① 可在任何流动性好的期权市场执行（SPX、个股、ETF），无需 OTC 渠道；② 灵活——可精确控制 strike 和到期日
- **缺点：** ① Vega 非线性——期权组合的 vega 随标的价和 IV 本身变化：标的价偏离 strike 时 vega 下降（gamma 效应），IV 大幅上升时 vega 也会变化（volga 效应）；② Gamma 风险——Short straddle 是 short gamma 的——标的大幅波动时不仅亏波动率方向，还亏 gamma（方向性损失因为 delta 随之变化）；③ 需要动态对冲——与方差互换不同，期权组合需要持续调整 delta 对冲，产生交易成本和滑点
- **来源类型：** 市场公开信息——期权组合的交易机制在公开交易所执行

| 工具 | 波动率暴露纯度 | 对手方风险 | 流动性 | 入市门槛 | 是否需要动态对冲 |
|------|:---:|:---:|:---:|:---:|:---:|
| OTC Variance Swap | 最高（线性于 σ²） | 有 | 低（仅机构） | 极高（$M+） | 否 |
| VIX Futures | 中等（含 roll cost） | 无 | 高 | 中 | 否 |
| Short Straddle/Strangle | 中等（Vega非线性） | 无 | 高 | 低 | 是 |

#### 2.4.2 仓位大小怎么定：Vega Notional vs Variance Notional

方差互换和期权交易中，描述仓位大小有两种不同但可互相转换的单位：

- **Vega Notional（维加名义本金）：** 波动率每变动 1 个百分点（1 vol point），你的 PnL 变动多少美元。这是期权交易员最自然的单位——因为期权的 Vega 直接告诉你 σ 上升 1% 时的 PnL 变化。
- **Variance Notional（方差名义本金）：** 实现方差每变动 1 个方差点（1 variance point），你的 PnL 变动多少美元。这是方差互换合约中直接使用的单位。

两者之间的换算公式：

```
Variance Notional = Vega Notional / (2 × K_var)
```

其中 K_var 是方差互换的行权波动率（volatility strike，以小数表示，例如 20% = 0.20）。

**公式推导直觉：** 方差互换的 payoff = N_var × (σ²_realized - K²_var)。当 σ 变动一个小量 dσ，d(σ²) ≈ 2σ·dσ。因此 1% 波动率变化对应约 2×K_var 个方差点的变化。要让 PnL 每 1% 波动率变化 = Vega Notional 美元，你需要 Variance Notional = Vega Notional / (2×K_var)。

**具体数字示例：**

假设你判断当前 SPX 隐含波动率过高，想做空波动率。你希望每 1 个 vol point 下跌赚 $50,000。

- Vega Notional = $50,000（目标：σ ↓ 1% → PnL +$50K）
- K_var = 20%（当前 1-month variance swap strike）
- Variance Notional = $50,000 / (2 × 0.20) = $50,000 / 0.40 = **$125,000 per variance point**

这意味着：如果实现方差比行权方差低 1 个方差点（例如 σ_realized ≈ 19.97%，即略低于 20%），你赚 $125,000。如果 σ_realized = 15%（方差 = 225），理论盈利 = $125,000 × (400 - 225) = $21,875,000。但 σ_realized = 15% 在现实中极为罕见。

> **重要提示：** Variance Notional 远大于 Vega Notional——以上例而言是 2.5 倍。新手常犯的错误是混淆两个单位，导致仓位远大于预期。始终以 Vega Notional 作为"你的真实风险暴露"来衡量仓位，Variance Notional 只是合约层面的技术参数。

#### 2.4.3 怎么止损：VRP 策略的风险管理

做空波动率策略的风险管理**不是**传统意义上的"止损"——这和其他交易策略有本质区别：

**为什么不设紧止损？**

1. **波动率有均值回复性：** 与股票价格不同，波动率不是一个随机游走。IV 飙升后几乎总是会回落——恐慌消退后 VIX 从 40 回到 15-20 是历史上反复发生的模式。如果在 IV 尖峰处止损，你卖在了最不该卖的地方。
2. **VRP 本身是对承受 IV 波动的补偿：** 如果你每次 IV 跳升 5% 就止损，你就放弃了 VRP 策略的核心逻辑——你用容忍短期 IV 波动来换取长期 VRP 收入。

**那怎么做风险管理？——"压力止损"规则**

不做紧止损不意味不设风控。实盘中 VRP 策略的风控是"压力测试 + 阈值触发"：

```
规则一：实现波动率阈值止损
如果 5 天实现波动率 > 2 × K_var（行权波动率），平掉 50% 仓位。
直觉：当实际市场的波动已经远超你卖出时的定价——"压路机已经在眼前了"。
例如：K_var = 20%，当 5 天 RV 达到 40% → 触发。

规则二：单日损失上限止损
如果组合单日损失超过总组合的 X%（典型值：X = 5-10%），平掉全部 VRP 仓位。
直觉：不管什么原因，一天亏掉超过你愿意承受的——先出来再说。

规则三：总回撤止损
如果 VRP 策略从高点的累计回撤 > Y%（典型值：Y = 15-25%），暂停策略直到波动率环境正常化。
```

**具体止损规则示例（以 $10M 组合为例，分配 20% 给 VRP 策略 = $2M）：**

| 止损类型 | 触发条件 | 动作 |
|---------|---------|------|
| RV 阈值 | 5天 RV > 2×K_var（即 > 40%） | 平仓 50% |
| 单日损失 | VRP 子组合单日 PnL < -$200K（-10%） | 全部平仓 |
| 总回撤 | VRP 子组合从高点回撤 > $500K（-25%） | 暂停策略 |

> **核心结论：** VRP 策略不是靠止损来"截断亏损"——是靠仓位控制和压力测试来"确保你能活到波动率均值回复的那一天"。2018 年 2 月 XIV 清盘的人不是没设止损——是他们的止损在市场 freeze 时无法执行。

#### 2.4.4 Python 示例：模拟 Variance Swap 滚动策略的 PnL

以下代码模拟了过去 5 年每月 roll 一个 1-month variance swap 的累积 PnL（做卖方）：

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# 模拟参数
np.random.seed(42)
n_months = 60  # 5年

# 模拟 SPX 月度实现波动率 (含肥尾和波动率聚集)
# 基础 vol ~17%，但偶尔跳到 30-50%
base_vol = 0.17
shocks = np.random.standard_t(df=4, size=n_months) * 0.03  # t分布模拟肥尾
rv_series = np.clip(base_vol + shocks, 0.05, 0.65)  # 范围 5%-65%

# 模拟方差互换的 strike（市场隐含波动率通常高于实现波动率 = VRP）
vrp = 0.03  # 3 个 vol point 的 VRP
iv_series = rv_series + vrp + np.random.normal(0, 0.01, n_months)
iv_series = np.clip(iv_series, 0.08, 0.70)

# 方差互换参数
vega_notional = 100_000  # 每个合约 $100K vega notional
# 每月以不同 strike 卖出新的 1-month variance swap
pnl_series = []
cumulative_pnl = 0

for month in range(n_months):
    K_var = iv_series[month]  # 当月的方差互换 strike（波动率）
    rv = rv_series[month]      # 当月实际实现的波动率
    
    # 换算 variance notional
    var_notional = vega_notional / (2 * K_var)
    
    # 卖方的 PnL = Var_Notional × (K_var² - RV²)
    monthly_pnl = var_notional * (K_var**2 - rv**2)
    cumulative_pnl += monthly_pnl
    pnl_series.append(cumulative_pnl)

# 可视化
fig, axes = plt.subplots(2, 1, figsize=(12, 8), sharex=True)

axes[0].plot(range(n_months), [v*100 for v in rv_series], 
             label='Realized Vol (RV)', color='red', alpha=0.7)
axes[0].plot(range(n_months), [v*100 for v in iv_series], 
             label='Implied Vol (Strike)', color='blue', alpha=0.7)
axes[0].fill_between(range(n_months), 
                     [v*100 for v in rv_series], 
                     [v*100 for v in iv_series],
                     alpha=0.15, color='green', label='VRP (IV-RV)')
axes[0].set_ylabel('Volatility (%)')
axes[0].set_title('Short Variance Swap: Monthly Roll Strategy (5-Year Simulation)')
axes[0].legend(loc='upper left')
axes[0].axhline(y=17, color='gray', linestyle='--', alpha=0.5, label='LT avg')
axes[0].grid(True, alpha=0.3)

axes[1].plot(range(n_months), [p/1e6 for p in pnl_series], 
             color='green' if cumulative_pnl > 0 else 'red', linewidth=1.5)
axes[1].fill_between(range(n_months), 0, [p/1e6 for p in pnl_series], 
                     alpha=0.2, color='green' if cumulative_pnl > 0 else 'red')
axes[1].set_xlabel('Month')
axes[1].set_ylabel('Cumulative PnL ($M)')
axes[1].set_title('Cumulative PnL (Vega Notional = $100K per contract)')
axes[1].grid(True, alpha=0.3)
axes[1].axhline(y=0, color='black', linewidth=0.5)

# 标记最大回撤
cum_pnl_arr = np.array(pnl_series)
peak = np.maximum.accumulate(cum_pnl_arr)
drawdown = (cum_pnl_arr - peak) / 1e6
max_dd_idx = np.argmin(drawdown)
axes[1].annotate(f'Max DD: ${drawdown[max_dd_idx]:.2f}M',
                 xy=(max_dd_idx, cum_pnl_arr[max_dd_idx]/1e6),
                 xytext=(max_dd_idx+5, cum_pnl_arr[max_dd_idx]/1e6 + 0.5),
                 arrowprops=dict(arrowstyle='->', color='red'),
                 color='red', fontsize=11)

plt.tight_layout()
plt.show()

# 金融含义注释：
# 1. 上图为 IV 与 RV 的时间序列——VRP（绿区）= IV - RV，多数月份为正
# 2. 下图为累计 PnL——长期趋势向上（赚取 VRP），但伴随显著的阶段性回撤
# 3. 标注了最大回撤——这些回撤对应 RV 飙升的月份（如模拟的肥尾事件）
# 4. 该策略的收益分布高度负偏——大部分月份小赚，少数月份大亏
```

> **执行为何和理论不同：** 上面的回测假设你可以在每个月的方差互换到期时按理论 payoff 结算。实盘中：① OTC 方差互换不可提前平仓（需和对手方协商反向交易）；② 极端波动时流动性枯竭——bid-ask 从 0.5 vol point 扩大到 5+ vol points；③ 保证金追缴（margin call）可能在你"正确"之前强制平仓。这些摩擦成本使实盘 VRP 策略的收益通常远低于理论回测。来源类型：教学构造。

---

## 3. 具体例子

### 完整示范：计算 AAPL 的 HV 并与 IV 对比

假设我们有 AAPL 过去 30 天的收盘价。Python 计算 HV 并与某个期权的 IV 比较：

```python
import numpy as np
# 模拟 30 天价格 (从 150 开始，随机游走)
np.random.seed(42)
returns_sim = np.random.normal(0, 0.02, 30)  # 日均 std 2%
prices = 150 * np.cumprod(1 + returns_sim)   # 从150开始

log_returns = np.log(prices[1:] / prices[:-1])
hv_daily = np.std(log_returns, ddof=1)
hv_annual = hv_daily * np.sqrt(252)

print(f"HV (年化): {hv_annual*100:.1f}%")

# 假设市场 IV = 28%
iv = 0.28
print(f"IV:        {iv*100:.1f}%")
print(f"VRP:       {(iv - hv_annual)*100:.1f}%")
print(f"解读: IV > HV {(iv/hv_annual - 1)*100:.0f}%——这是正常的风险溢价结构")
```

---

### 你的任务（fading 变式）

1. 修改上面的代码：用 60 天窗口计算 HV。HV 变大了还是变小了？为什么窗口长度影响结果？
2. 假设 AAPL 下周有财报。你会如何调整对 VRP 的分解？（提示：财报前的 IV 上升中，多少是事件风险、多少是常规 VRP？）

<details>
<summary>查看答案</summary>

1. 窗口越长，HV 对近期波动变化越不敏感。如果近期波动加剧，20 天 HV > 60 天 HV。如果近期市场平静，反之。

2. 财报前的 IV 溢价可以分解为：正常 VRP（~5-8%）+ 财报事件风险（~10-15% 取决于预期波动）。财报后事件风险消失 → IV 会"跳水"（vol crush）。如果没有分解，你会误以为财报后的 IV 下降是你"预测对了"——其实只是事件过去了。
</details>

---

## 4. 常见误区

**误区一："IV 高于 HV → 期权被高估 → 应该卖。"**

不重复 WRITING-PATTERNS 中的完整示例，但核心纠正：IV > HV 是常态（80% 的时间）。VRP 是卖方承担肥尾风险的合理补偿。没有分解的"高就卖" = 赌方向。

**误区二："HV 是 σ 的最佳估计——BS 公式应该用 HV。"**

如果用 HV 定价，你在说"未来的波动率等于过去的波动率"。财报前一天的 HV 完全忽略了未来 24 小时的事件风险。BS 公式的交易员用 IV——不是因为 IV"对"，是因为 IV 包含了市场对未来的全部信息（包括已知事件）。

**误区三："我可以通过卖出 IV > HV 的期权来套利。"**

这不是套利——这是承担风险来赚取风险溢价。"套利"意味著无风险——卖出波动率远非无风险（肥尾）。这是风险溢价捕获（risk premium harvesting），不是套利。

---

## 5. 动手任务

1. 从 Yahoo Finance 下载任意股票的 1 年历史价格，计算 20 天滚动 HV
2. 画出 HV 的时间序列图，标注财报日期前后 HV 的变化
3. 比较 20 天 HV 和 60 天 HV——在财报季两者的关系如何？

---

## 6. 本节验收

- 能区分 HV 和 IV：各自从哪来、代表什么、谁向后看向前看
- 能解释为什么大部分时间 IV > HV——不是"市场错了"
- 能分解 IV：VRP + 事件风险 + 供需 + 定价偏差

---

## 7. 自测题

**题 1（概念）**：IV=35%, HV=22%。列举至少三种可能导致这个差距的原因——不是"期权太贵了"。

<details>
<summary>查看答案</summary>
1. VRP（波动率风险溢价）：卖方要求的常规补偿，约 5-8%
2. 已知事件风险：财报、FDA、监管决定等
3. 供需失衡：大量买方hedging需求推高IV（如市场下跌时Put需求激增）
4. 肥尾溢价：市场对极端事件的定价（即使概率低，影响大）
</details>

**题 2（代码）**：用 Python 实现滚动 HV 计算函数。输入价格序列和窗口，输出 HV 序列。

<details>
<summary>查看答案</summary>

```python
def rolling_hv(prices, window=20):
    log_returns = np.log(prices[1:] / prices[:-1])
    hv_series = []
    for i in range(window, len(log_returns)+1):
        hv_daily = np.std(log_returns[i-window:i], ddof=1)
        hv_series.append(hv_daily * np.sqrt(252))
    return np.array(hv_series)
```
</details>

---

## 8. 后续连接

- DV03-L2：波动率微笑——为什么不同 K 的 IV 不同（L1 只看了 ATM IV）
- DV03-L4：VIX 是 SPX 期权的加权 IV——L1 的 IV 概念的指数级应用
- DV03-L5：方差互换——把 IV>HV 的观察变成可执行的仓位

---

## 9. 来源 / 核验

| 事实 | 来源 | 核验日期 |
|------|------|---------|
| VRP 概念与实证 | Sinclair (2010) Ch.8; Bollen & Whaley (2004) JOF | 无需核验 |
| HV 计算方法 | Hull §15.4 | 无需核验 |
| 教学示例 | 教学构造 | 2026-07 |
