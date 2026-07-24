---
course: CD-衍生品对冲方案
lesson: L4
title: 压力测试——极端行情下你的对冲方案还活着吗
status: active
source_validated_at: 2026-07
type: 概念+代码
---

# Lesson 4：压力测试——极端行情下你的对冲方案还活着吗

> 所属：[[CD Capstone 衍生品对冲方案]] ｜ 课时：约 3 学时
> 前置：CD-L1（对冲方案结构）、CD-L2（Delta Hedge）、CD-L3（Vega Hedge）、DV02 全部（Greeks）、DV03 全部（波动率）
> 本课工具：Python (Monte Carlo + 历史回测) + 历史市场数据

---

## 0. 学完你必须能做到

- 能区分"温和压力测试"（假设最坏一天）和"系统性压力测试"（设计市场断裂）——后者才是保险公司、监管机构和职业交易台真正做的。
- 能从历史中找到至少 4 个压力模板（1987 股灾、2008 雷曼、2015 瑞郎脱钩、2020 年 3 月 COVID crash），提取每个事件的核心冲击（标的幅度、波动率变动、流动性收缩、相关性断裂），并将它们参数化。
- 能在这些压力情景下**重新计算**你的组合的 Greeks——不是简单地把 S 下调 20% 再算一遍，而是在波动率曲面扭曲、bid-ask spread 拉宽、部分工具停牌的全系统加总压力下，判断你的对冲是否仍然有效。
- 能量化压力情景下的三类致命失败：Greeks 失效（Gamma 假设崩塌）、保证金不足（追加保证金压力）、流动性枯竭（无法按计划调仓）。
- 能设计至少 5 个"逆向压力测试"（reverse stress test）——从"你破产了"倒推"市场需要发生什么"。
- 能在对冲方案中加入"应急手册"（contingency playbook）——每个压力情景对应一套明确的行动预案，而不是"到时候再说"。

---

## 1. 问题引入

你在 L2 中设计了一个 Delta band。在 L3 中你做了 Vega bucketing。你的对冲方案在正常市场下看起来很好——PnL 稳定、成本可控、Greeks 在目标范围内。

**然后 2020 年 3 月来了。**

- 3 月 9 日：S&P 500 跌 7.6%（触发熔断）——你的 Delta hedge 反应过来了吗？
- 3 月 12 日：S&P 500 再跌 9.5%——VIX 从 30 飙到 75。你的 Vega hedge 怎么样？
- 3 月 16 日：S&P 500 跌 12%——bid-ask spread 扩大 10 倍。你还能按照你的 band 规则调仓吗？
- 3 月 18 日：S&P 500 再跌 5%——部分 ETF 和期货的流动性几乎蒸发。你敢下手吗？
- 整个 3 月：你在 band 内一天调了 5 次仓，交易成本是正常月份的 20 倍。

**事后回顾：你的对冲方案在 2020 年 3 月还活着吗？**

大多数"纸面对冲方案"在极端行情下失败的原因不是数学错了——是设计者在设计方案时，假设市场是"正常市场变坏了一点"。但真正的极端行情不是"正常市场变坏"——它是**市场结构的断裂**：流动性蒸发、相关性爆炸、模型假设坍塌。

**本课的目标：教你设计一种压力测试，它不问你"如果标的大跌 20% 会怎样"——它问你"如果你在 1987 年 10 月 19 日、2008 年 9 月 15 日、2015 年 1 月 15 日、2020 年 3 月 16 日会怎样"——然后把你的对冲方案放到这些真实的历史断层中，看它是否还站得住。**

> **预测纠错循环：** 在你往下读之前，用 30 秒写下你对"压力测试"的理解。如果你写的是"假设标的价格跌 X%，看看 Greeks 怎么变"——那你和 2008 年之前大多数银行的风险管理部门在同一个水平线上。2008 年之后，业界学到的最惨烈的一课是：压力测试必须同时冲击**多个相关变量的一致情景**——而不是"标的价格跌一跌，其他东西不变"。往下读，看看你的测试遗漏了什么。

---

## 2. 核心概念

### 2.1 什么是"真正的"压力测试

**传统压力测试（传统 = 2008 年前）：**

```
"假设标的价格下跌 10%/20%/30%，重新计算组合价值。"
```

**问题：** 这个方法隐含的假设是——其他一切不变：
- 波动率不变
- 利率不变
- 相关性不变
- 流动性不变
- 你可以在这个跌了 30% 的价格上交易

这些假设在真正的极端行情中没有一个成立。

**系统性压力测试（2008 年后、FRTB/Basel III 的要求）：**

系统性压力测试设计的是一个**自洽的、多维度的市场断裂情景**。在设定的情景中：

- 标的跳空 → Delta 和 Gamma 同时冲击
- 波动率曲面扭曲 → Vega bucketing 失效
- bid-ask spread 急剧扩大 → 交易成本变为正常水平的 5-20 倍
- 相关性趋近于 1 → 分散化失效
- 部分工具无法交易 → 你的对冲工具选择受限
- 流动性阶梯差异 → 你不能"统一"地调仓——有些工具还有流动性，有些已经没有了
- 对手方风险 → 场外合约的可能违约（如果你在用方差互换对冲）

**压力测试不是"换个数字再算一遍"——它是"设计一个自洽的末日场景，然后模拟你在那个末日场景下的全部决策序列"**

> **核心结论：** 一个好的压力测试不仅告诉你"你会亏多少钱"——更重要的是它告诉你**你会死在哪个环节**。是 Greeks 失效？是保证金不够？是流动性蒸发让你无法调仓？还是模型假设在极端情景下不再成立？知道"怎么死的"比知道"死多少"更重要——因为"怎么死的"告诉你要准备什么防御措施。

---

### 2.2 四个历史压力模板：参数化提取

#### 模板 A：1987 年 10 月 19 日——"黑色星期一"

```
时间线：1987年10月19日（周一）
核心冲击：
  ├─ 标的：S&P 500 单日跌 20.5%（有史以来最大单日跌幅）
  ├─ 波动率：VIX（1987年尚无，但隐含vol估算）从 ~20 飙升至 ~150
  ├─ 流动性：期货和期权市场在盘中多次接近停摆
  ├─ 相关性：全球股市同步暴跌（分散化完全失效）
  └─ 模型失败：portfolio insurance 的机械式卖出放大了瀑布效应
               ——这正是"离散Delta hedge在极端行情下自毁"的经典案例

参数化提取（用于压力情景设计）：
  - ΔS: -20.5%（单日）
  - Δσ_ATM: +100% 到 +150%（所有期限）
  - Skew: OTM Put vol 结构严重扭曲（相对于 ATM vol 的溢价 > 30 个vol点）
  - 流动性乘数: bid-ask spread × 10
  - 相关性: 跨资产相关性 → 1.0
  - 特殊: 期货和现货之间的arbitrage link temporary breakdown（基差异常大）
```

**为什么 1987 对 Delta hedge 是教科书级的失败：** portfolio insurance 策略（卖出期货来对冲股票下跌）触发了一个正反馈循环：跌 → 卖期货 → 期货跌更多 → 触发更多卖出 → ... → 单日跌 20%。这正是我们 L2 中讨论的离散 Delta hedge 在极端行情下的"自毁"机制——当所有人都在同一方向调仓时，流动性崩溃、价格跳空、你的对冲跟不上。

#### 模板 B：2008 年 9 月 15 日——雷曼破产

```
时间线：2008年9月15日（周一）—雷曼兄弟申请破产保护
核心冲击：
  ├─ 标的：S&P 500 当日跌 4.7%，但当周累计跌 ~9%
  ├─ 波动率：VIX 从 ~25 飙升至 ~80（9月-11月维持在 50-80 区间）
  ├─ 信用：CDS spread 爆炸（交易对手风险从"理论"变成"现实"）
  ├─ 流动性：回购市场冻结——即使是国债做抵押也借不到钱
  ├─ 资金成本：LIBOR-OIS spread 从 ~10bp 扩大到 ~360bp
  ├─ 波动率曲面：term structure 深度倒挂（前端vol >> 长端vol）
  └─ 场外衍生品：对手方风险暴露 → ISDA协议的close-out条款被广泛触发

参数化提取：
  - ΔS: -4.7%（单日），累计 -20%+（周级别）
  - Δσ_ATM: 短端 +50 个vol点（1M），长端 +20 个vol点（1Y）→ term structure inversion
  - 信用 spread: CDS × 5-10
  - 利率: 隔夜拆借利率飙升（资金面断裂）
  - 对手方: 场外衍生品的主要对手方可能default
  - 流动性: 回购市场流动性冻结
  - 特殊: 波动率曲面term structure倒挂——这是"正常的vol surface模型"无法描述的
```

**为什么 2008 对 Vega hedge 是教科书级的挑战：** 2008 年的波动率变动不是"平行上移"——它是 term structure 的剧烈扭曲（前端 vol >> 长端 vol）。一个只在"净 Vega = 0"意义上对冲的仓位——如果它的短端 Vega 和长端 Vega 不平衡——在 2008 年会遭受巨大的 PnL 波动。此外，场外衍生品的对手方风险从"尾部风险"变成了"中心情景"——你的方差互换对冲的对手方可能在你最需要对冲的时候违约。

#### 模板 C：2015 年 1 月 15 日——瑞郎脱钩

```
时间线：2015年1月15日—瑞士央行（SNB）意外取消 EUR/CHF 1.20 汇率下限
核心冲击：
  ├─ 标的：EUR/CHF 从 1.20 暴跌至 ~0.85（单日跌 ~30%）
  ├─ 波动率：FX vol 飙升（EUR/CHF 1M ATM vol 从 ~8 飙升至 ~50+）
  ├─ 流动性：多个做市商停止报价——"市场消失了"
  ├─ 对手方：多家零售外汇经纪商破产（Alpari UK, FXCM 紧急救助）
  └─ 模型失败：所有基于"汇率有下限"的定价模型同时失效

参数化提取（适用于任何有"地板/天花板"的市场）：
  - ΔS: -30%（单日，跳空——不是渐变）
  - Δσ: ATM vol × 5-6 倍
  - 流动性: **市场消失**——不仅仅是 spread 宽，而是没有报价
  - 特殊1: 障碍（barrier）被瞬间击穿——所有barrier-dependent产品的定价崩溃
  - 特殊2: 某些货币对无法结算——CLS和非CLS货币的结算风险暴露
```

**为什么 2015 a SNB 对"障碍/敲入敲出"产品是噩梦：** 雪球和其他 barrier-dependent 产品的风险假设是"标的不会在一瞬间跳过 barrier"——但在 2015 年 1 月 15 日，EUR/CHF 在一瞬间跳过了 1.20 的下限。所有基于"连续观察"或"缓慢接近 barrier"的 Greeks 计算在这一天都失效了。如果你在做类似产品的对冲（雪球的敲入观察），你需要问自己：如果标的单日跳空 15%——直接跳进敲入区间——你的对冲方案是什么？

#### 模板 D：2020 年 3 月——COVID Crash

```
时间线：2020年3月9日-23日——全球COVID恐慌 + 流动性危机
核心冲击：
  ├─ 标的：S&P 500 从 3386 跌至 2237（-34%，仅16个交易日）
  ├─ 单日最大跌幅: -12%（3月16日）
  ├─ 波动率：VIX 从 ~20 飙升至 82.69（3月16日，历史最高）
  ├─ 熔断：3月内发生4次熔断（Level 1 market-wide circuit breaker）
  ├─ 流动性：即使是美国国债市场也出现了流动性问题（bid-ask spread × 5-10）
  ├─ 基差：股指期货相对于现货出现异常深度的贴水（futures << spot）
  ├─ 信用：Investment grade CDS spread 爆炸
  ├─ 相关性：几乎所有资产类别都跌（股票、信用、商品）→ 分散化绝对失效
  ├─ 期权市场：OTM Put 的 bid-ask spread 在几天内从 3% 扩大到 20-30%
  └─ 波动率曲面：term structure 严重倒挂 + wing 极度膨胀

参数化提取：
  - ΔS: -34%（16天），单日最大 -12%
  - Δσ_ATM: 短端 +60 vol点，长端 +25 vol点 → term structure inversion
  - Wing: OTM Put vol 从 ~25 涨至 ~60（25Δ Put wing）
  - 流动性乘数: bid-ask spread × 5-10（上市期权）; × 10-20（场外）
  - 基差异常: 期货 - 现货 basis × 3-5 sigma
  - 熔断: 交易暂停 15 分钟（总交易时间减少）→ 你可以在熔断期间做什么？
  - 对手方: 即使是A级对手方的CDS spread也显著扩大
```

**2020 年 3 月 vs 之前三次危机的独特之处：**
- **速度和广度并重**：1987 是单日暴跌、2008 是系统性信用危机、2015 SNB 是单一货币对的跳空。2020 年 3 月是所有资产类别、全球范围内、一次性同步崩盘。
- **波动率曲面史无前例的扭曲**：VIX 82.69 是历史最高——没有任何隐含波动率曲面的参数模型被校准来匹配这种环境。
- **熔断机制的影响**：市场在盘中多次停摆——你的"盘中实时监控 + 紧急调仓"策略在停摆期间无法执行。

---

### 2.3 三维压力情景设计框架

基于以上四个历史模板，我们提取出一个通用的压力情景设计框架。一个情景必须指定**三个维度**的冲击：

```
维度 1：价格冲击（Price Shock）
  ┌─ 标的价格: ΔS = ？(方向 + 幅度 + 速度——是跳空还是渐变？)
  ├─ 波动率曲面: 平行移动量 + skew变动 + term structure变动 + wing变动
  ├─ 利率: Δr = ？
  ├─ 信用 spread: ΔCDS = ？
  └─ 相关性: 跨资产相关性的变动方向（→ 1 or → 0？）

维度 2：流动性冲击（Liquidity Shock）
  ┌─ bid-ask spread 乘数: × ？(正常水平的多少倍)
  ├─ 市场深度: 你能交易的最大量减少到正常水平的？%
  ├─ 停牌/停市: 哪些工具在什么条件下可能暂停交易？
  ├─ 熔断: 在什么价格区间会触发熔断？熔断期间你无法执行对冲
  └─ 场外: 对手方可能停止做市（"I'm not making a market right now"）

维度 3：基础设施冲击（Infrastructure Shock）
  ┌─ 保证金/抵押品: 追加保证金通知的频率和金额（你手头有多少现金？）
  ├─ 对手方风险: 你的场外对手方的信用质量恶化了多少？
  ├─ 模型风险: 你的 Greeks 计算基于哪些假设——这些假设在压力下成立吗？
  ├─ 操作风险: 你的系统能处理 × 10 的正常交易量吗？
  └─ 人员风险: 你的 trader 在连续几天高压下还能做出理性的再平衡决策吗？
```

**设计原则：三要素必须自洽**

一个"标的大跌-20% 但波动率只涨了 2 个点"的压力情景是**不自洽**的——如果你不能在现实中找到一个相似的例子，这个情景是"设计出来的"而不是"可能发生的"。自洽性检查：你设计的情景是否有历史参照物？如果有，参数是否在历史的量级范围内？如果没有——你需要一个理论解释为什么这次会不同于历史。

> **核心结论：** 压力测试不是"把数字改一改再算一遍"——它是设计一个**自洽的、多维度的、有历史或理论支撑的末日情景**，然后在那个情景下模拟你的全部操作序列——从 risk 评估、到对冲执行、到资金调配。

---

### 2.4 压力情景下对冲方案的三种致命失败

#### 失败模式一：Greeks 失效

**什么会失效：** 你的所有 Greeks——Delta、Gamma、Vega、Theta——都是基于"当前市场状态下的局部近似"。在极端行情中，这些局部近似会崩溃。

**具体机制：**
- **Delta 不再是线性近似：** 标的跳空 -15% → 你的期权从 ATM 跳到 deep OTM/ITM → Delta 的变化量远大于 Gamma 的预测（Gamma 本身也变了——这是 Speed = ∂Γ/∂S 的效应）
- **Vega 不再可靠：** 波动率飙升至历史上从未有过的水平 → BS 对 Vega 的公式（基于"vol 小变动"的局部导数）严重低估了 vol 从 18 到 60 对期权价格的影响
- **Vanna 爆炸：** S 和 σ 同时大幅变动 → cross-gamma 效应从三阶小量变成一阶主导项

**如何测试：** 在压力情景下，不只用 BS Greeks 做一阶近似——用完全的期权重定价（full revaluation）来计算实际 PnL，然后和 Greeks 近似的 PnL 对比。差异 = 模型风险的量化。

```
模型风险 PnL = Full_reval_PnL - Greeks_approx_PnL
```

#### 失败模式二：保证金不足

**什么会失效：** 你的对冲工具需要保证金。在极端行情下，不仅你原始仓位的保证金要求增加了，你对冲仓位的保证金也在涨——而你的现金/抵押品是有限的。

**具体机制：**
- 期货保证金：交易所通常在市场波动加剧时上调保证金比例（如从 12% 上调到 15-20%）
- 期权保证金：OTM 期权的保证金基于"最坏情景"计算——在 vol 飙升时，最坏情景的覆盖范围急剧变大
- 场外衍生品抵押品：CSA 协议下你需要向对手方追加抵押品（variation margin + initial margin）
- 资金链断裂：你的 treasury desk 可能无法在短时间内筹集到足够的现金

**如何测试：** 计算压力情景下每一天的保证金要求总额。与你的可用流动性对比。如果任何一天的保证金缺口 > 可用流动性 → 你在这个情景下"破产"。

#### 失败模式三：流动性枯竭——无法执行对冲

**什么会失效：** 你的对冲方案假设你可以在 band 触发时按市场价调仓。但如果你无法交易——因为 bid-ask spread 太宽、市场深度太浅、或市场暂停——你的对冲方案就死了。

**具体机制：**
- **冲击成本爆炸：** 你调仓需要 200 手期货——但在正常市场深度只有 50 手的极端行情下，你的冲击成本是天文数字
- **做空限制：** 在某些市场（如中国 A 股），大跌时融券做空会被暂停或限制
- **熔断：** 市场暂停交易期间，你被困在过时的 Greeks 和无法调整的对冲上
- **对手方停止做市：** 场外市场可能完全关闭——"I'm not making a market right now, call me tomorrow"意味着你的方差互换或场外期权对冲无法操作

**如何测试：** 在压力情景中加入"流动性阶梯"——把市场深度和 bid-ask spread 作为价格的函数。计算你在每个调整点的实际可执行量。如果在某个调整点，你需要的调仓量 > 市场可支持的交易量 → 执行不完整的对冲 = 残留风险。

---

### 2.5 Reverse Stress Testing：从"你破产了"倒推市场需要发生什么

逆向压力测试（FRTB 要求）翻转了传统压力测试的逻辑：

**传统：** "假设市场这样变 → 你会亏多少？"
**逆向：** "假设你亏了 X（比如亏掉全部资本金） → 市场需要发生什么？"

**为什么要做逆向测试？** 因为它帮你发现你**没有意识到的脆弱点**。如果你发现只需要一个"2-sigma"级别的市场变动就能让你破产——你对风险的认知就有严重缺陷。

**逆向测试的步骤：**

```
Step 1：设定失败标准：PnL ≤ -30% × 资本金（或 -100%，或任何你的容忍极限）

Step 2：在"市场参数空间"中搜索：什么组合的 S, σ, T, ... 变动能产生 ≥ 失败标准的 PnL？
        - 方法 A：网格搜索（在 S × σ 的网格上计算 PnL，找到 PnL ≤ 阈值的区域）
        - 方法 B：优化搜索（用数值方法找到导致破产的最小市场变动）
        - 方法 C：历史外推（把历史最坏情景再"加码"50%——你还能活吗？）

Step 3：对找到的"致命市场条件"做真实性检验：
        - 这个条件在历史上有没有接近发生过？（如果有——高严重度；如果没有——问为什么）
        - 这个条件在理论上是否自洽？（标的大跌 + vol大涨 = 自洽；标的大跌 + vol大跌 = 不自洽）

Step 4：对每个"真实可能的"致命条件，设计防御措施：
        - 事前：减少暴露、调整对冲、增加保证金缓冲
        - 事中：应急行动计划
        - 事后：恢复和复盘
```

> **核心结论：** 逆向压力测试回答的问题是："还有什么我们没想过会出问题？"它的价值不在于"算出一个数字"——而在于**驱动你事前思考和讨论那些你从未认真想过的最坏情况**。

---

## 3. 具体例子：压力测试的完整实现

以下代码实现一个完整的压力测试框架，包含：
(A) 四个历史模板的参数化
(B) 在压力情景下运行对冲模拟
(C) 逆向压力测试的网格搜索

```python
import numpy as np
from scipy.stats import norm
import matplotlib.pyplot as plt

# ============================================================
# 模块 0：基础设定
# ============================================================
np.random.seed(42)

S0 = 4000.0
r = 0.02
capital = 200_000_000  # 2亿资本金

# 仓位：复用 L3 的复合期权组合（简化版）
positions = [
    (-1000, 'call', 4000, 1/12),      # Short 1M ATM Call
    (-800,  'put',  3400, 3/12),      # Short 3M 85% Put
    (-500,  'call', 4200, 6/12),      # Short 6M 105% Call
    (+600,  'put',  4000, 1/12),      # Long 1M ATM Put
    (+300,  'call', 4000, 6/12),      # Long 6M ATM Call
]

# Greeks 函数（包含高阶 Greeks）
def bs_all_greeks(S, K, T, r, sigma):
    """返回价格和所有关键的 Greeks"""
    if T <= 1e-8:
        iv = max(S - K, 0) if opt_type == 'call' else max(K - S, 0)
        return {'price': iv, 'delta': 0.0, 'gamma': 0.0, 'vega': 0.0,
                'theta': 0.0, 'vanna': 0.0, 'volga': 0.0}

    d1 = (np.log(S/K) + (r + sigma**2/2)*T) / (sigma*np.sqrt(T))
    d2 = d1 - sigma*np.sqrt(T)
    Nd1, Nd2 = norm.cdf(d1), norm.cdf(d2)
    phi = norm.pdf(d1)
    disc = np.exp(-r*T)

    delta = Nd1
    gamma = phi / (S*sigma*np.sqrt(T))
    vega  = S*np.sqrt(T)*phi / 100.0
    theta = (-S*phi*sigma/(2*np.sqrt(T)) - r*K*disc*Nd2) / 365.0

    # 高阶 Greeks
    vanna = -phi * d2 / sigma / 100.0
    volga = vega * d1 * d2 / sigma

    # Call 价格
    price = S*Nd1 - K*disc*Nd2
    return {'price': price, 'delta': delta, 'gamma': gamma, 'vega': vega,
            'theta': theta, 'vanna': vanna, 'volga': volga}

def bs_put_greeks(S, K, T, r, sigma):
    """Put 的 Greeks——通过 put-call parity 推导"""
    c = bs_all_greeks(S, K, T, r, sigma)
    disc = np.exp(-r*T)
    return {
        'price': c['price'] - S + K*disc,
        'delta': c['delta'] - 1.0,
        'gamma': c['gamma'],            # Put Gamma = Call Gamma
        'vega':  c['vega'],             # Put Vega  = Call Vega
        'theta': c['theta'] + r*K*disc/365.0,  # 调整
        'vanna': c['vanna'] + norm.pdf(d1)/(S*sigma*np.sqrt(T))/100.0 if False else c['vanna'],
        'volga': c['volga'],
    }

# 更简洁的 Put Greeks（使用 put-call parity 严格推导）
def get_greeks(S, K, T, r, sigma, opt_type='call'):
    d1 = (np.log(S/K) + (r + sigma**2/2)*T) / (sigma*np.sqrt(T))
    d2 = d1 - sigma*np.sqrt(T)
    Nd1, Nd2 = norm.cdf(d1), norm.cdf(d2)
    phi = norm.pdf(d1)
    disc = np.exp(-r*T)

    if opt_type == 'call':
        price = S*Nd1 - K*disc*Nd2
        delta = Nd1
    else:
        price = K*disc*(1-Nd2) - S*(1-Nd1)
        delta = Nd1 - 1

    gamma = phi / (S*sigma*np.sqrt(T))
    vega  = S*np.sqrt(T)*phi / 100.0
    theta = (-S*phi*sigma/(2*np.sqrt(T))
             + (-r*K*disc*Nd2 if opt_type=='call' else r*K*disc*(1-Nd2))) / 365.0
    vanna = -phi * d2 / sigma / 100.0
    volga = vega * d1 * d2 / sigma

    return {'price': price, 'delta': delta, 'gamma': gamma, 'vega': vega,
            'theta': theta, 'vanna': vanna, 'volga': volga}

def portfolio_value_and_greeks(S, sigma_atm, positions, r):
    """计算仓位在当前 S 和 sigma_atm 下的价值和 Greeks"""
    totals = {'price': 0, 'delta': 0, 'gamma': 0, 'vega': 0,
              'theta': 0, 'vanna': 0, 'volga': 0}
    for qty, opt_type, K, T in positions:
        g = get_greeks(S, K, T, r, sigma_atm, opt_type)
        for key in totals:
            totals[key] += qty * g[key]
    return totals

# ============================================================
# 模块 A：四个历史压力模板
# ============================================================
stress_scenarios = {
    '1987_Black_Monday': {
        'name': '1987 黑色星期一',
        'delta_S': -0.205,      # 单日 -20.5%
        'delta_sigma': 1.30,    # vol 从 0.18 → 0.18 + 1.30 = 1.48 (148%)
        'liq_multiplier': 10,   # bid-ask spread × 10
        'correlation': 1.0,     # 所有资产相关性 → 1
        'depth_fraction': 0.05, # 市场深度降至正常的 5%
        'description': 'S&P 500单日跌20.5%，波动率从~20飙至~150，portfolio insurance机械式卖出引发的正反馈循环'
    },
    '2008_Lehman': {
        'name': '2008 雷曼破产',
        'delta_S': -0.047,      # 单日 -4.7%（但连续多日）
        'delta_sigma': 0.50,    # 短端vol +50，长端+20 → term structure inversion
        'liq_multiplier': 8,
        'correlation': 0.95,
        'depth_fraction': 0.10,
        'description': '雷曼破产引发系统性信用危机。回购市场冻结。波动率期限结构倒挂。'
    },
    '2015_SNB': {
        'name': '2015 瑞郎脱钩',
        'delta_S': -0.30,       # EUR/CHF 单日 -30%（跳空）
        'delta_sigma': 0.42,    # vol × 5-6倍
        'liq_multiplier': 100,  # 市场消失——spread无限大
        'correlation': 1.0,     # 所有CHF相关资产同步崩
        'depth_fraction': 0.00, # 无流动性（多个做市商停止报价）
        'description': 'SNB意外取消EUR/CHF汇率下限。barrier被瞬间击穿。市场消失。'
    },
    '2020_COVID': {
        'name': '2020年3月 COVID崩溃',
        'delta_S': -0.12,       # 单日 -12%（3月16日）
        'delta_sigma': 0.60,    # VIX从20→82，+62 vol点
        'liq_multiplier': 10,
        'correlation': 0.98,
        'depth_fraction': 0.05,
        'description': 'COVID全球恐慌+流动性危机。VIX创历史新高82.69。四次熔断。'
    },
}

# ============================================================
# 模块 B：运行压力测试
# ============================================================
print("="*70)
print("压力测试：你的对冲方案在 4 个历史情景下还活着吗？")
print("="*70)

# 基准：正常市场
base = portfolio_value_and_greeks(S0, 0.18, positions, r)
print(f"\n基准情景（Normal Market）：")
print(f"  组合价值: {base['price']:,.0f} CNY")
print(f"  Delta: {base['delta']:,.1f}")
print(f"  Gamma: {base['gamma']:,.3f}")
print(f"  Vega:  {base['vega']:,.1f}")
print(f"  Theta: {base['theta']:,.1f}/天")
print(f"  Vanna: {base['vanna']:,.3f}")
print(f"  Volga: {base['volga']:,.3f}")

# 对每个压力情景
results = {}
for key, sc in stress_scenarios.items():
    S_shocked = S0 * (1 + sc['delta_S'])
    sigma_shocked = 0.18 + sc['delta_sigma']
    sigma_shocked = min(sigma_shocked, 1.50)  # cap at 150% — 1987 levels

    shocked = portfolio_value_and_greeks(S_shocked, sigma_shocked, positions, r)

    # PnL 分解
    pnl_total = shocked['price'] - base['price']

    # Greeks 近似 PnL（和full reval对比 → 模型风险量化）
    dS = S_shocked - S0
    dSig = sigma_shocked - 0.18
    pnl_greeks_approx = (base['delta'] * dS
                         + 0.5 * base['gamma'] * dS**2
                         + base['vega'] * (dSig * 100)  # vega是1%变动
                         + base['vanna'] * dS * (dSig * 100))
    model_risk_pnl = pnl_total - pnl_greeks_approx

    # 保证金估算（简化：买入仓位需全额，卖出期权需保证金额）
    margin_estimate = abs(shocked['delta']) * S_shocked * 0.15  # 15% 保证金率（简化）
    margin_utilization = margin_estimate / capital

    # 流动性检查
    can_execute = sc['depth_fraction'] > 0.01  # 至少还有1%的正常深度

    results[key] = {
        'scenario': sc,
        'pnl_total': pnl_total,
        'pnl_greeks_approx': pnl_greeks_approx,
        'model_risk_pnl': model_risk_pnl,
        'margin_est': margin_estimate,
        'margin_util': margin_utilization,
        'can_execute': can_execute,
        'shocked_greeks': shocked,
        'S_shocked': S_shocked,
        'sigma_shocked': sigma_shocked,
    }

    print(f"\n{'─'*50}")
    print(f"情景：{sc['name']}")
    print(f"  市场冲击：S {S0:.0f} → {S_shocked:.0f} ({sc['delta_S']:+.1%}), "
          f"σ 18% → {sigma_shocked:.1%}")
    print(f"  组合价值变化（Full Reval）：{pnl_total:+,.0f} CNY")
    print(f"  组合价值变化（Greeks 近似）：{pnl_greeks_approx:+,.0f} CNY")
    print(f"  **模型风险 PnL（近似-实际）**：{model_risk_pnl:+,.0f} CNY "
          f"({'模型风险显著！' if abs(model_risk_pnl) > abs(pnl_total)*0.2 else '模型风险可控'})")
    print(f"  保证金使用率：{margin_utilization:.1%} ({margin_estimate:,.0f} / {capital:,.0f})")
    print(f"  保证金状态：{'危险！超资本金' if margin_utilization > 1.0 else '警告！>80%' if margin_utilization > 0.8 else '安全'}")
    print(f"  流动性状态：{'可执行对冲' if can_execute else '**流动性枯竭——无法执行对冲！**'}")
    print(f"  情景描述：{sc['description']}")
    print(f"  冲击后 Greeks：Delta={shocked['delta']:.1f}, Gamma={shocked['gamma']:.3f}, "
          f"Vega={shocked['vega']:.1f}, Vanna={shocked['vanna']:.3f}")

# ============================================================
# 模块 C：逆向压力测试
# ============================================================
print("\n" + "="*70)
print("逆向压力测试：在什么市场条件下你会破产（PnL ≤ -30% × 资本金）？")
print("="*70)

pnl_limit = -0.30 * capital  # 亏损30%资本金视为"破产"

# 网格搜索：S 变动 (-50% 到 +50%) × σ 变动 (0% 到 +100 vol点)
S_changes = np.linspace(-0.50, 0.50, 51)
sigma_changes = np.linspace(0, 1.00, 51)

pnl_grid = np.zeros((len(sigma_changes), len(S_changes)))
margin_grid = np.zeros_like(pnl_grid)

for i_sig, dsig in enumerate(sigma_changes):
    sigma_s = 0.18 + dsig
    for i_s, ds in enumerate(S_changes):
        S_s = S0 * (1 + ds)
        g = portfolio_value_and_greeks(S_s, sigma_s, positions, r)
        pnl = g['price'] - base['price']
        pnl_grid[i_sig, i_s] = pnl
        margin_grid[i_sig, i_s] = abs(g['delta']) * S_s * 0.15

# 找到破产区域
bankrupt_region = pnl_grid <= pnl_limit
bankrupt_fraction = bankrupt_region.sum() / bankrupt_region.size
print(f"\n在 (ΔS, Δσ) 参数空间中：")
print(f"  破产区域（PnL ≤ {pnl_limit:,.0f} = -30%资本金）占比：{bankrupt_fraction:.1%}")

# 找到最小的"致命"市场变动
fatal_mask = pnl_grid <= pnl_limit
if fatal_mask.any():
    fatal_indices = np.argwhere(fatal_mask)
    # 找到最接近原点的致命点
    distances = np.sqrt(S_changes[fatal_indices[:, 1]]**2 + sigma_changes[fatal_indices[:, 0]]**2)
    closest = fatal_indices[distances.argmin()]
    print(f"  最小的'致命'市场变动：")
    print(f"    ΔS = {S_changes[closest[1]]:+.1%}")
    print(f"    Δσ = {sigma_changes[closest[0]]*100:.0f} vol 点")
    print(f"    这个变动的'距离'：√((ΔS)² + (Δσ)²) = {distances.min():.2f}")

# 可视化
fig, axes = plt.subplots(1, 2, figsize=(14, 6))

# PnL 热力图
im0 = axes[0].contourf(S_changes*100, sigma_changes*100, pnl_grid/1e6,
                        levels=20, cmap='RdYlGn')
axes[0].set_xlabel('标的价格变动 (%)')
axes[0].set_ylabel('波动率变动 (vol点)')
axes[0].set_title('压力PnL热力图 (百万元)\n绿色=盈利, 红色=亏损', fontweight='bold')
plt.colorbar(im0, ax=axes[0], label='PnL (百万CNY)')

# 破产边界线
cs = axes[0].contour(S_changes*100, sigma_changes*100, pnl_grid/1e6,
                      levels=[pnl_limit/1e6], colors='black', linewidths=2.5)
axes[0].clabel(cs, fmt='破产边界：PnL=%.0fM', fontsize=10)

# 标记历史情景
scenario_markers = {
    '1987': (-20.5, 130),
    '2008': (-4.7, 50),
    '2020': (-12, 60),
    'SNB':  (-30, 42),
}
for name, (s_ch, sig_ch) in scenario_markers.items():
    axes[0].plot(s_ch, sig_ch, 'ko', markersize=8)
    axes[0].annotate(name, (s_ch, sig_ch), fontsize=9, fontweight='bold',
                     xytext=(5, 5), textcoords='offset points')

# 保证金使用率热力图
im1 = axes[1].contourf(S_changes*100, sigma_changes*100, margin_grid/capital*100,
                        levels=[0, 20, 40, 60, 80, 100, 150, 200],
                        cmap='YlOrRd')
axes[1].set_xlabel('标的价格变动 (%)')
axes[1].set_ylabel('波动率变动 (vol点)')
axes[1].set_title('保证金使用率 (%)\n红色>100% = 保证金不足', fontweight='bold')
plt.colorbar(im1, ax=axes[1], label='保证金/资本金 (%)')

plt.suptitle('逆向压力测试：仓位脆弱性全景图', fontsize=14, fontweight='bold')
plt.tight_layout()
plt.savefig('reverse_stress_test.png', dpi=150, bbox_inches='tight')
print("\n[逆向压力测试图已保存至 reverse_stress_test.png]")

# ============================================================
# 模块 D：应急手册框架
# ============================================================
print("\n" + "="*70)
print("应急手册（Contingency Playbook）框架")
print("="*70)
print("""
┌─────────────────────────────────────────────────────────┐
│ 情景判别                    │ 行动预案                   │
├─────────────────────────────────────────────────────────┤
│ 黄色预警：|ΔS| > 3%,         │ 收紧 Delta band 至 50%     │
│ σ变动 < 5 vol点              │ 增加保证金现金缓冲          │
├─────────────────────────────────────────────────────────┤
│ 橙色预警：|ΔS| > 7%,         │ 启动 TWAP 调仓             │
│ σ变动 > 10 vol点             │ 暂停所有非紧急的自营交易    │
│ 部分工具 spread ×3           │ 检查对手方授信额度          │
├─────────────────────────────────────────────────────────┤
│ 红色预警：|ΔS| > 15%         │ 停止所有 Delta band 自动化  │
│ σ变动 > 30 vol点             │ 全部对冲切换到手工审批      │
│ 部分工具暂停交易              │ 优先平仓（de-risk）而非    │
│                              │ 精调（rebalance）          │
│                              │ 通知 Risk Manager + MD      │
├─────────────────────────────────────────────────────────┤
│ 黑色预警：市场消失            │ 如果无法交易 → 接受残留    │
│ （如2015 SNB）               │ 风险，不做"任何价位都卖"    │
│                              │ 的恐慌对冲                 │
│                              │ 启动危机沟通（监管/对手方） │
└─────────────────────────────────────────────────────────┘
""")

print("\n关键原则：")
print("1. 越是极端行情，越要"降级"操作——从精调到保命")
print("2. 无法交易时，不做交易——在流动性枯竭时强行对冲 = 给别人送钱")
print("3. 保证金和流动性规划必须事前做，不能靠"到时候再想办法"")
print("4. 每个预警级别必须有明确的决策人（不是委员会——委员会在危机中太慢了）")
```

**模拟输出的关键解读：**

从压力测试结果中，你应该关注的核心问题：
1. **模型风险 PnL**：在一阶 Greeks 近似和完全重定价之间有多大的差异？在 1987 和 SNB 情景下，这个差异通常是最大的——因为市场变动量级远超 Greeks 的"局部近似"有效范围。
2. **保证金使用率**：在哪些情景下，保证金要求超过了你的资本金？2020 年 3 月和 1987 年通常是保证金压力最大的情景。
3. **流动性状态**：SNB 情景下市场深度 = 0%（市场消失）——这意味着即使你知道"应该"怎么对冲，你也执行不了。

---

## 4. 常见误区

**误区一："压力测试就是假设标的最坏的一天——如果最坏的一天我能活，我就能活。"**

**错误来源：** 只考虑价格维度的冲击，忽略流动性、对手方和基础设施的共发性故障。

**实际情况：** 你可以承受单日跌 20% 的价格冲击——但如果同时 bid-ask spread 扩大 10 倍、你的场外对手方违约、交易所上调保证金要求——你能活吗？**极端日不是"标的大跌"——而是"好几个东西同时坏了"**。

**修正方法：** 设计至少一个"两维度同时极端"的情景（价格 + 流动性同时冲击）和一个"三维度同时极端"的情景（价格 + 流动性 + 基础设施一起崩）。

---

**误区二："我用 Monte Carlo 生成了 100 万条路径——任何极端情景我都覆盖了。"**

**错误来源：** 把 Monte Carlo 当成"所有可能性都考虑到了"——忽略了模型假设本身就是限制。

**实际情况：** Monte Carlo 模拟只能生成你**假设的分布**中的路径。如果你的分布假设是 GBM（正态收益）——你永远不会生成 1987 年 10 月 19 日（-20.5% 的单日收益在 GBM 中是 20+ sigma 的事件——"理论上可能但永远不会在模拟中出现"）。同样地，如果你的 vol surface 模型假设 smooth interpolation——你永远不会生成 2020 年 3 月的 vol surface 形状。

**修正方法：** 确定性的压力情景（§2.2 的历史模板）+ Monte Carlo（统计分布）= 两个互补的工具。压力情景捕捉"分布外的可能性"；Monte Carlo 捕捉"分布内的变化幅度"。

---

**误区三："如果我的对冲方案通过了 1987/2008/2015/2020 四个模板，我就安全了。"**

**错误来源：** "为上一场战争做准备"——假设下一次危机和上一次差不多。

**实际情况：** 下一次危机的特征可能和以往任何一次都不同。新的风险源：清算所集中度风险（中央对手方自身的安全）、被动投资/ETF 的流动性幻觉、数字货币市场的关联性蔓延、AI/算法交易的同步性风险——这些在 2008 年时都不存在或不显著。

**修正方法：** 逆向压力测试（§2.5）+ 不依赖"历史模板"的前瞻性情景设计（如"ETF 大规模赎回引发的流动性危机"、"所有主要做市商同时算法失效"）。

---

## 5. 动手任务

### 任务 1：压力测试复现
运行 §3 的完整代码，验证你能复现所有四个压力情景的结果。修改仓位参数（如增加 Short Vega 暴露）后，重新运行——是否某些情景下你"活不了"了？

### 任务 2：新增一个自定义压力情景
设计一个新情景："中国 A 股的 2015 年股灾重现"（2015 年 6-8 月，上证综指从 5178 跌至 2850）。
- 提取参数：ΔS（累计）、单日最大 ΔS、波动率变动、流动性变化、特殊约束（如限制做空）
- 把它加入到 §3 的 `stress_scenarios` 中
- 分析你的对冲方案在这个情景下的表现

### 任务 3：完整的逆向压力测试
用 §3 模块 C 的方法，搜索导致你组合"破产"（PnL ≤ -30% × 资本金）的最恶劣 (ΔS, Δσ) 组合。然后：
1. 检查这个组合在历史上是否接近发生——如果历史上发生过，你的风险暴露很严重
2. 设计应对这个情景的预防措施（减少仓位、调整对冲结构、增加保证金缓冲）

### 任务 4：为 L5 的雪球仓位做压力测试
雪球产品的压力测试需要特别注意**敲入路径**——不是"终点 S 在哪"，而是"S 怎么到那儿的"。一个缓慢下跌到 70% 的路径和一个单日跳空到 70% 的路径——对敲入概率的影响完全不一样，Greeks 的动态也完全不同。设计 5 条"敲入路径"——每条有不同的路径形态（渐近 vs 跳空 vs 震荡）——分析概率和 Greeks 变化。

---

## 6. 本节验收

完成本节前，确认能回答：

1. "假设标的价格跌 X%"的传统压力测试和系统性压力测试的根本区别是什么？
2. 四个历史模板（1987、2008、2015 SNB、2020 COVID）的核心参数是什么？你的对冲方案分别在哪个环节最容易出问题？
3. 三维压力情景设计框架（价格/流动性/基础设施）的每个维度分别包含哪些因素？
4. 压力情景下的三种致命失败（Greeks 失效/保证金不足/流动性枯竭）各自的发生机制是什么？
5. 逆向压力测试翻转了什么逻辑？它的核心价值是什么？
6. 应急手册应该包含哪些预警级别和对应的行动预案？

若无法完成：问题 1 → §2.1；问题 2 → §2.2；问题 3 → §2.3；问题 4 → §2.4；问题 5 → §2.5；问题 6 → §3 模块 D。

---

## 7. 自测题

**题 1（概念）**：你在 2020 年 3 月 12 日早晨做压力测试：假设 S&P 跌 10%，VIX 涨到 60。结果你的 PnL -800 万（在容忍范围内）。当天实际：S&P 跌 9.5%，VIX 涨到 75——你的实际 PnL 是 -2500 万。为什么你的压力测试低估了亏损？

<details>
<summary>查看答案</summary>

至少三个原因：
1. **VIX 低估**：你假设 VIX 涨到 60，实际涨到 75。这 15 个 VIX 点的差异不是线性的——在 vol 已经很高的情况下，额外 15 个点的冲击对期权价格的影响远大于从 18 涨到 33 的 15 个点（因为 Vega 的 Volga——Vega 自身对 vol 的敏感度）。
2. **曲面扭曲**：你假设的是"平行上移"，但 2020 年 3 月 12 日，前端 1M vol 涨了 ~50 个点，6M vol "只"涨了 ~15 个点——term structure 深度倒挂。如果你的仓位有短端 Vega 暴露——你的 Greeks 近似大幅低估了实际 PnL。
3. **流动性溢价**：你的 PnL 计算假设按"模型价格"估值。但在极端行情下，你的仓位的实际 exit price（如果你需要平仓）会有巨大的流动性折扣（liquidity haircut）——模型价格和实际可执行价格之间的差距可能非常大（特别是对于非线性和路径依赖产品）。
</details>

**题 2（推导）**：从组合 PnL 的 Greeks 近似：PnL_approx = Δ·dS + 1/2 Γ·(dS)² + ν·dσ。推导"模型风险"PnL_model_risk = PnL_full - PnL_approx 的主导项。提示：回想期权价格在 S 和 σ 上的二阶 Taylor 展开——哪些交差项被忽略了？

<details>
<summary>查看答案</summary>

完整的 Taylor 展开到二阶（忽略 Theta 和时间相关的项，在瞬时压力下时间效应可以忽略）：

PnL_full ≈ Δ·dS + 1/2 Γ·(dS)² + ν·dσ + 1/2 Volga·(dσ)² + Vanna·(dS)(dσ)

PnL_approx 只取了前三项（= 一阶 Greeks 近似）。缺失的项是：

模型风险 PnL ≈ 1/2 Volga·(dσ)² + Vanna·(dS)(dσ) + 高阶项

在"大 S 变动 + 大 σ 变动同时发生"的极端情景下：
- **Volga 项：** Volga = ν × d1 × d2 / σ。在 dσ = +50 vol点时，(dσ)² = 2500 → Volga 项可以非常大（因为它是平方项）
- **Vanna 项：** Vanna 量化了 S 和 σ 的交叉效应。当 dS = -15% 且 dσ = +50 vol点时，交叉项是负数 × 正数 → 绝对值非常大

**关键发现：** 在极端行情中，模型风险 PnL 的"被忽略的交叉项"可以从二阶小量变成一阶主导量——因为 dS 和 dσ 都不再是"小量"。
</details>

**题 3（代码）**：在 §3 的压力测试代码中，加入一项新的输出：计算每个情景下，你需要多少额外的现金来满足保证金要求（相对于你的现有现金缓冲）。如果在某个情景下你的缺口 > 0——你在这个情景下"资金面死亡"。

<details>
<summary>查看答案</summary>

在模块 B 的结果分析中，加入：

```python
cash_buffer = 50_000_000  # 5000万现金缓冲

for key, res in results.items():
    margin_shortfall = res['margin_est'] - (capital * 0.5 + cash_buffer)
    # 假设你已经用了资本金的50%作为保证金，剩余保证金需求来自现金缓冲

    if margin_shortfall > 0:
        time_to_cover = margin_shortfall / (cash_buffer / 2)  # 假设最多能用一半现金
        print(f"  **保证金缺口**：{margin_shortfall:,.0f} CNY ——"
              f"需要约 {time_to_cover:.1f} 倍的现金缓冲来覆盖")
    else:
        print(f"  保证金充足：现金缓冲足够覆盖（剩余{cash_buffer - max(0, res['margin_est'] - capital*0.5):,.0f}）")
```

完整的保证金压力测试还需要考虑：
- 交易所可能上调保证金比例（从 12% → 15% 或更高）
- 同时使用多种工具（期货 + 期权）→ 保证金可能相互抵消也可能叠加（portfolio margining）
- 场外 CSA 的 initial margin 和 variation margin（特别是对非 clearing 的 OTC 产品）
</details>

---

## 8. 后续连接

- **直接后续：L5（动手完整对冲方案）**——把本节的四个历史压力模板和逆向压力测试应用到雪球仓位。特别关注雪球在接近和击穿 barrier 时的非线性行为。
- **与 CD-L1 的连接**：L1 的要素六（监控指标体系/KRI）的压力值和预警阈值应该从本节的测试结果中推导。
- **与 CD-L2 的连接**：L2 的离散 Delta hedge 在跳跃和 gap 风险下的自毁机制——本节的压力情景提供了真实的测试环境。
- **与 CD-L3 的连接**：L3 的 Vega bucketing 在波动率曲面扭曲情景下的有效程度——本节的 2008 和 2020 年情景是天然的测试。
- **与 FN01 的连接**：跳跃扩散模型的路径生成、极端情景的方差减少技术（importance sampling）需要 FN01 的高级 Monte Carlo 方法。
- **与 XA01 的连接**：对手方风险（CVA/DVA）在压力情景下的加成——场外衍生品的对手方违约概率在系统性危机中急剧上升。

---

## 9. 来源 / 核验

| 事实 | 来源类型 | 核验日期 | 失效条件 |
|------|---------|---------|---------|
| 1987 年 Black Monday 参数（S&P -20.5%, VIX ~150） | 历史市场数据; CFTC/SEC 事后报告 | 历史事实 | — |
| 2008 年 Lehman 破产参数（VIX 25→80, LIBOR-OIS 360bp） | 历史市场数据; Fed/ECB 事后分析 | 历史事实 | — |
| 2015 年 SNB 脱钩参数（EUR/CHF 1.20→0.85, 市场消失） | BIS 季度回顾 2015Q1; 行业事后分析 | 历史事实 | — |
| 2020 年 COVID crash 参数（VIX 82.69, 4次熔断） | CBOE VIX 历史数据; NYSE 熔断记录 | 历史事实 | — |
| 逆向压力测试方法论（FRTB） | Basel Committee (2019) *Minimum capital requirements for market risk* §MAR30-33 | 2026-07 | 监管框架更新 |
| 三维压力情景设计框架 | 教学综合 + FRTB 情景设计原则 + 卖方风险管理实务 | 2026-07 | — |
| 保证金计算简化方法 | CME SPAN 方法论 + 中金所保证金规则 | 2026-07 | 交易所调整保证金体系 |
| Contingency Playbook 框架 | 卖方衍生品台风险管理手册（行业实践） | 2026-07 | — |
