---
course: DV03-波动率
lesson: L4
title: VIX：构造、交易、VIX futures 的升水结构
status: active
source_validated_at: 2026-07
type: 概念+数学
---

# Lesson 4：VIX——构造、交易、VIX futures 的升水结构

> 所属：[[DV03 波动率]] ｜ 课时：约 2 学时
> 前置：L1（IV概念）、L2（波动率微笑）、DV01（BS公式）

---

## 0. 学完你必须能做到

- 能从 CBOE 的公式推导 VIX 的计算逻辑——VIX 是 SPX 30 天期权的加权 IV，权重与 1/K² 成正比。
- 能解释为什么 VIX futures 长期处于 contango（升水）——结构性原因而非市场错误。
- 能计算 VIX ETF/ETN（如 VXX）因 roll cost 导致的长期衰减。
- 能区分 VIX（30 天隐含波动率指数）和 VIX futures（对未来 VIX 水平的赌注）——两者是不同的东西。
- 能说明为什么"VIX 是恐慌指数"是一个不完整的描述。

---

## 1. 问题引入

你打开财经新闻："VIX 飙升至 35——市场恐慌情绪蔓延。"

VIX 被媒体简化为"恐慌指数"——VIX 高 = 市场在怕，VIX 低 = 市场很安逸。这个描述没有错，但它漏掉了 VIX 最重要的特征：**VIX 不是一个抽象的"情绪"指标——它是从 SPX 期权价格精确计算出来的数字。** 你可以复制它的计算。你可以交易它。它的期货有一个结构性的 contango 在侵蚀所有做多 VIX 的产品。

---

## 2. 核心概念

### 2.1 VIX 是什么——精确定义

**VIX = SPX 30 天期权价格中隐含的"预期波动率"，按 CBOE 的公式计算。**

VIX 不是一个期权的 IV——它是**一整篮 SPX 期权的加权组合**。计算 VIX 需要所有可用 strike 的 OTM SPX 期权（Call 和 Put）的报价。

**VIX² 的计算公式（CBOE, 2019）：**

```
VIX² = (2/T) × Σ_i (ΔK_i / K_i²) × e^(rT) × Q(K_i) - (1/T) × (F/K_0 - 1)²
```

符号含义：
- **T**：到期时间（30 天，年化）
- **K_i**：第 i 个期权的执行价
- **ΔK_i**：K_i 附近的执行价间距（通常 = (K_{i+1} - K_{i-1})/2）
- **Q(K_i)**：执行价 K_i 的 OTM 期权的 bid-ask 中间价
- **r**：无风险利率
- **F**：从 Put-Call Parity 得出的远期价格
- **K_0**：第一个低于 F 的执行价

**关键观察：权重 ∝ 1/K_i²**

每个期权在 VIX 计算中的权重与 1/K_i² 成正比。这意味著：
- **低 K 的 OTM Put 权重极大**（K 越小 → 1/K² 越大）
- 高 K 的 OTM Call 权重较小
- VIX 天然对下行风险（OTM Put）更敏感——这就是为什么 VIX 在市场暴跌时飙升、在市场上涨时通常下跌或不动

> **核心结论：** VIX 的公式不是任意的——1/K² 加权的数学基础来自 variance swap 的静态复制（L5 详解）。VIX 本质上是一个"可交易的 30 天 variance swap 行权价"。

### 2.2 VIX futures 的 contango

**VIX futures 的价格 ≠ VIX 现货。** VIX futures 是对未来某个日期的 VIX 水平的赌注。

**Contango（升水）= VIX futures 价格 > VIX 现货。** 这是 VIX futures 市场的**常态**——大部分时间期货曲线是向上的。

**为什么常态是 contango？**
- VIX 有均值回复性——长期均值约 19-20。当 VIX 在 15 时，市场预期它会回升到 20 左右 → futures > spot
- 卖方要求溢价——卖出 VIX futures 的人承担了"VIX 可能暴涨"的风险（这个风险在压力时期是巨大的）
- 保险买方结构性需求——大量机构持续滚动买入 VIX 期货做尾部对冲 → 结构性推高期货价格

**Contango 对 VIX ETF/ETN（如 VXX, UVXY）的影响：**
- 这些产品持有 VIX futures 并每天"滚仓"（卖出近月、买入次月）
- 当市场处于 contango 时，每天滚仓 = 低卖高买 → **持续的 roll cost**
- Roll cost 以每月 5-15% 的速度侵蚀产品净值（取决于 contango 的陡峭程度）
- 这就是为什么 VXX 从 2009 年发行以来跌了 99.9%+——不是因为 VIX "不准"，是因为结构性 contango 在每天侵蚀它

> **核心结论：** 长期持有 VIX ETF 是**结构性亏损**策略——不是因为你的方向判断错了，而是因为你每天都在付 contango 的 rolling cost。VIX ETF 是短期对冲工具，不是长期投资仓位。

### 2.3 什么时候 contango 变 backwardation

少数情况下，VIX futures 曲线会反转——**backwardation（现货升水）= VIX futures < VIX spot**。

Backwardation 出现在市场极度恐慌时（VIX > 30）：
- 现货 VIX 大涨（当前极度恐慌）
- 远期 VIX futures 也涨了但没现货那么多（市场预期恐慌会消退，VIX 会均值回复）
- 曲线倒挂 → 滚仓变成"高卖低买" → VIX ETF 短期内可以大涨

---

## 3. 具体例子

### 完整示范：计算 VIX 的 1/K² 权重

```python
import numpy as np
import matplotlib.pyplot as plt

# 示范 1/K² 的权重衰减
K_range = np.linspace(50, 200, 200)
weights = 1 / K_range**2
weights = weights / weights.sum()  # 归一化

plt.figure(figsize=(10, 5))
plt.plot(K_range, weights * 100, 'b-', linewidth=2)
plt.axvline(x=100, color='gray', linestyle='--', label='ATM')
plt.xlabel('执行价 K'); plt.ylabel('权重 (%)')
plt.title('VIX 计算中的 1/K² 权重')
plt.legend(); plt.grid(True, alpha=0.3)
plt.show()

print("K=50  (deep OTM Put):  权重 ≈ 4× K=100")
print("K=150 (deep OTM Call): 权重 ≈ 0.44× K=100")
print("→ VIX 天然偏重下行风险定价")
```

### 你的任务

计算：如果 VIX futures 曲线每个月 contango 为 5%（次月 - 近月 = 1.5 点），持有 VXX 一年（每月滚仓一次）的预期 roll cost 是多少？

<details>
<summary>查看答案</summary>
每月 roll cost ≈ 1.5 点 / VIX 水平 ≈ 1.5/20 = 7.5%（假设 VIX≈20）。
年化 roll cost ≈ 7.5% × 12 ≈ 90%。实际年化侵蚀取决于 contango 的变化（有时更陡、有时更平），但长期年化 decay 在 50-100% 的范围内是常态。
</details>

---

## 4. 常见误区

**误区一："VIX 是恐慌指数——它高了我就买、低了我就卖。"**

VIX 不是一个均值回复到固定数字的平稳时间序列。它可以在低位（10-12）停留数年，然后在几天内飙到 80+。单纯根据 VIX 水平做交易而没有结构（期权日历价差、波动率曲面）会暴露于极端的路径依赖风险。

**误区二："VIX futures 的 contango 意味著市场预期未来波动率会上升。"**

不完全是。Contango 部分反映预期、部分反映风险溢价。即使市场预期未来波动率不变，卖方要求的风险溢价也会造成 contango。你不能直接把 (F - S) 当成 E[ΔVIX]。

**误区三："VIX ETF（VXX）可以长期持有作为尾部对冲。"**

VXX 每天 roll 成本在 contango 环境下是结构性失血。长期持有 VXX = 每天付 5-15% 月化的保险费，几年下来即使 VIX 不变你的仓位也几乎归零。尾部对冲应该用期权（直接买 SPX Put）而不是持续滚仓的 VIX ETF。

---

## 5. 动手任务

1. 用 Python 从 SPX 期权链数据（教学构造）计算 VIX——实现 CBOE 公式
2. 画出 VIX futures 的 term structure 图（spot + 近月 + 次月 + 远月）
3. 计算在不同 contango 假设下 VXX 的滚仓成本

---

## 6. 本节验收

- 能解释 VIX 的 1/K² 加权逻辑
- 能说明 contango 的结构性原因
- 能解释为什么 VIX ETF 长期必然衰减
- 能区分 VIX spot、VIX futures 和 VIX ETF 三者的关系

---

## 7. 自测题

**题 1（概念）**：为什么 VIX 在市场暴跌时飙升、但在市场上涨时不怎么动？

<details>
<summary>查看答案</summary>
因为 1/K² 加权：暴跌时 OTM Put 的 IV 和价格都暴涨（crash premium），这些低 K 的 Put 权重极大 → VIX 暴涨。上涨时 OTM Call 的 IV 也会升但幅度小得多，且高 K 的权重小 → VIX 反应有限。VIX 的设计天然不对称——这反映了市场最关心下行风险。
</details>

**题 2（推导）**：证明：VIX futures 在 contango 时，一个每日滚仓的 ETF 的预期日收益率 < 0（不考虑 VIX 本身变动）。

<details>
<summary>查看答案</summary>
设近月期货 F1、次月期货 F2，F1 < F2（contango）。ETF 每日卖出部分 F1、买入部分 F2。假设曲线平行（F1 和 F2 的差保持不变），F1 随时间接近到期而向 spot 收敛。如果 VIX spot 不变：F1 价格不变 → 卖出 F1 无盈亏；F2 随时间变成新的 F1 → F2 价格下降（向 spot 收敛）→ 买入 F2 亏损。净效果：每日支付滚仓成本。
</details>

---

### VIX 期货的 Term Structure 交易策略（来源类型：市场公开信息）

VIX futures 曲线不是静态的——它在 contango 和 backwardation 之间摆动，这本身就是一个交易机会。

**策略一：Contango Roll Down**
当 VIX 处于低位（<15）且期货曲线处于 contango 时：卖出近月 VIX futures、买入次月 VIX futures → 赚取 roll yield。原理：近月期货随到期日临近而向 spot VIX 收敛（价格不变或下降），次月期货变成新的近月（价格下降更多）。两条腿的价差随时间收窄 → 盈利。这是专业 vol 交易员最常做的低风险策略之一。

**策略二：Backwardation 时的反向操作**
当 VIX 飙升（>30）且曲线转为 backwardation：买入近月 VIX futures、卖出次月 VIX futures → 赚取 roll yield 的反向。原理：backwardation 中近月 > 次月，但随着恐慌消退，近月向 spot 收敛（下降）、次月可能保持不变 → 价差收窄。

**策略三：VIX 曲线斜率作为市场情绪指标**
Curve slope = VIX(front month) - VIX(spot)。当 slope 为正且增大→市场预期未来波动率上升→"正常"的保险定价。当 slope 为负→市场在恐慌中→"现在比未来更危险"→ backwardation 通常伴随市场底部。

**Python 示例：计算 VIX 期货曲线的 contango 程度**
```python
# VIX futures prices (教学构造)
vix_spot = 18.5
futures = {'M1': 19.2, 'M2': 19.8, 'M3': 20.5, 'M6': 21.8}
# Contango斜率 (月化)
contango_slope = (futures['M3'] - futures['M1']) / 2  # M1到M3跨2个月
print(f"Contango slope: {contango_slope:.2f} points/month")
# Roll yield (简化为M1-M2的月化差)
roll_yield = (futures['M1'] - vix_spot) / vix_spot * 100
print(f"Roll yield (M1 vs Spot): {roll_yield:.1f}%")
```

## 8. 后续连接

- DV03-L5：方差互换——VIX² 和 variance swap 的关系
- CD-L3/L4：VIX futures 和 VIX 期权作为 Vega 对冲工具

---

### VIX 与 SPX 的负相关不对称性（来源类型：市场公开信息）

VIX和SPX的负相关是金融市场最稳定的统计规律之一（相关系数约-0.7到-0.8），但这个关系是**不对称的**：

- SPX跌1% → VIX涨约3-5%（恐慌程度远超跌幅比例）
- SPX涨1% → VIX跌约0.5-1%（上涨时恐慌消退较慢）
- SPX跌2%+ → VIX可能涨15-30%（非线性放大）
- SPX涨2%+ → VIX通常跌不到同比例

**为什么不对称？** 市场下跌比上涨更快、更猛烈（恐惧传播快于贪婪）。下跌时所有相关性和波动率同时上升→VIX出现"跳跃"而非平滑上升。上涨时波动率缓慢消退（需要一个过程来确认"危机真的过去了"）。

**交易含义：** VIX期权有极高的vol-of-vol——VIX本身的波动率（约80-100%年化）是SPX波动率（15-20%）的4-5倍。VIX期权卖家收到的期权费极高，但承担的是"VIX可能在一天内翻倍"的风险。VIX期权的定价模型需要stochastic vol-of-vol——不能简单套用BS。

| 事实 | 来源 | 核验日期 |
|------|------|---------|
| VIX 计算公式 | CBOE VIX White Paper 2019 | 2026-07 |
| VIX futures contango 实证 | Eraker & Yang (2022); Bekaert & Hoerova (2014) | 无需核验 |

### VIX 产品的演化——从 VIX 指数到可交易工具（来源类型：市场公开信息）

VIX 本身只是一个指数（1993年CBOE推出）。它变成可交易资产经历了漫长的演化：

| 年份 | 里程碑 | 意义 |
|------|--------|------|
| 1993 | CBOE推出VIX（原基于OEX，2003年改为SPX） | 波动率第一次有了"价格" |
| 2004 | CBOE推出VIX Futures | 可以直接赌未来VIX水平 |
| 2006 | CBOE推出VIX Options | 可以对VIX本身做期权策略 |
| 2009 | VXX（iPath VIX ETN）上市 | 散户可以买VIX了——但被contango侵蚀 |
| 2018 | XIV清盘 | 反向VIX产品的风险暴露——一堂$3B的课 |
| 2020 | VIX在COVID期间达到82 | 史上最高——超过2008年 |

**VIX产品的分类与风险特征：**

| 产品类型 | 代表 | 跟踪标的 | 适合持有期 | 核心风险 |
|---------|------|---------|-----------|---------|
| VIX期货 | VX futures | 未来某月的VIX | 几周-几月 | Contango/Backwardation |
| VIX期权 | VIX options | VIX期货的期权 | 几天-几周 | 波动率的波动率（vol-of-vol）极高 |
| Long VIX ETF | VXX, VIXY | 滚动持有VIX期货 | **几天**（不超1月） | 长期contango侵蚀，年化decay 50-100% |
| Inverse VIX ETF | SVXY（幸存者） | 反向VIX期货 | 几周-几月 | 2018式崩盘——单日亏90%+ |

**为什么Long VIX ETF不能长期持有：** VXX从2009年$100,000（reverse split adjusted）跌到2024年约$15。15年亏损99.985%。这不是因为"VIX一直在跌"——VIX均值~19没变。是因为contango的roll cost以每月5-15%的速度复利侵蚀净值。持有VXX 1个月 = 支付5-15%的保险成本。这是设计特征，不是bug。

> **核心结论：** VIX产品不是"投资"VIX——是"租用"VIX期货的暴露。租金就是contango的roll cost。短期租用（对冲尾部风险）合理，长期租用（希望VIX涨）是给做市商送钱。

### 用 VIX 期货做 Vega Hedge 的实务考量（来源类型：教学构造）

在CD-L3中你会学到：持有期权组合的Vega暴露时，VIX futures可以作为一种对冲工具。但VIX futures和你的期权组合之间有重要的错配：

**标的错配：** VIX是SPX的30天隐含波动率。你在对冲的可能是一个中证500雪球的Vega（中国股票指数）。两者相关性约0.4-0.6（显著但远非完美）。用VIX futures对冲A股波动率→交叉对冲（cross-hedge）→对冲比率需要用回归估计（hedge ratio = β from regression of your vol vs VIX changes）。

**期限错配：** 你的期权组合的Vega可能在3-6个月的tenor上，而VIX futures是30天。当VIX term structure变化时（contango变平或变陡），你的对冲会失效——即使VIX的spot不变，你的期权组合的Vega和VIX futures价格之间的差距也在变化。

**实际操作：** 用VIX futures做Vega hedge时，hedge ratio = (你的组合Vega × 你的标的与SPX的β) / (VIX futures的Vega × 100)。举例：你的雪球组合Vega = -$50,000（Short Vega），中证500与SPX的β=0.5，VIX futures的Vega ≈ $1,000 per contract → 你需要short约25张VIX futures。每周review一次hedge ratio（因为β和你的Vega都在变）。

**VIX hedge的监控指标：** ①Hedge effectiveness（对冲后组合Vega的剩余量，目标<10%原有Vega）、②Cross-gamma（VIX本身变动时，你的对冲比率如何变化——这是二阶风险）、③Correlation breakdown（在极端市场中β可能失效——2020年3月中证500与SPX的相关性瞬间升到接近1，导致你的hedge ratio需要紧急调整）。
