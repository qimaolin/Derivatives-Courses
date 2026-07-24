---
course: XA01-估值调整
lesson: L3
title: FVA/KVA/MVA：资金、资本、保证金的成本
status: active
source_validated_at: 2026-07
type: 概念
---

# Lesson 3：FVA/KVA/MVA——资金、资本、保证金的成本

> 所属：[[XA01 估值调整]] ｜ 课时：约 2.5 学时
> 前置：XA01-L1（CVA 定价框架）、DV04（IRS 定价与折现）
> 本课工具：纸笔推导 + Python 验证
> **边界声明：本课聚焦 FVA/KVA/MVA 的概念、来源和计算方法。FVA 与 DVA 的互动争议（FVA 中的 own-credit 成分）属于高阶专题，将在 XA02 中讨论。KVA 的监管资本计算细节（Basel III SA-CCR / IMM）也见 XA02。**

---

## 0. 学完你必须能做到

- 能解释为什么 2008 年后 LIBOR 不再是无风险利率的合理代理——OIS（隔夜指数互换）利率取代 LIBOR 作为折现曲线的根本原因。
- 能定义 FVA：衍生品交易需要融资——collateral posting 产生资金成本或收益，这个成本/收益的现值就是 FVA。
- 能定义 KVA：银行持有衍生品需要留存监管资本——这笔资本的机会成本在衍生品定价中必须被覆盖。
- 能定义 MVA：中央清算（CCP）要求 initial margin 和 variation margin——保证金的机会成本需要定价。
- 能区分"无担保衍生品的估值"和"有担保衍生品的估值"——两者的折现曲线、CVA 计算、和 XVA 结构完全不同。
- 能解释 XVA 的"堆叠"结构：V_final = V_riskfree - CVA + DVA - FVA - KVA - MVA（注意符号！每个 XVA 是加还是减取决于它代表的是成本还是收益）。
- 能在 Python 中实现：OIS 折现 vs LIBOR 折现对比、简化版 FVA 计算。

---

## 1. 问题引入

在 2008 年之前，衍生品定价的世界是简单的：估值使用 LIBOR 折现，唯一的"调整"是 CVA（且 CVA 当时还远未普及）。市场普遍认为 LIBOR 利率就是"无风险利率"的合理代理——毕竟 LIBOR 是银行间拆借利率，而全球顶级银行被认为"too big to fail"。

2008 年之后，这个简单世界被彻底摧毁了。

三个新现实浮出水面：

**现实一：LIBOR 不再是"无风险"的。** 2008 年危机期间，3 个月 LIBOR-OIS 利差（衡量银行间信用风险的指标）从正常的约 10 bp 扩大到 360 bp 以上。这说明 LIBOR 包含了显著且可变的银行信用风险溢价——它不能作为无风险折现率。隔夜指数互换（OIS）利率——基于隔夜无担保拆借利率（如 SOFR、SONIA、ESTR）——被认为更接近无风险利率。

**现实二：衍生品交易需要融资。** 如果你卖出了一个未担保的期权，你可能不需要立即支付初始保证金。但如果你和对手方之间有 CSA（信用支持附件），你需要每日根据 MtM 变动交换 collateral（variation margin）。投递 collateral 需要现金——这个现金有融资成本（你需要在市场上借钱来支付）。即使你不需要投递 collateral，交易台本身也需要从 treasury 获得资金分配——资金成本是真实的。

**现实三：所有大银行必须持有更多资本。** Basel III 大幅提高了资本充足率要求。银行每持有一美元的风险加权资产，就需要留存约 10-15 美分的监管资本。这笔资本不能用于其他更有收益的活动——这是机会成本。这个成本必须在衍生品定价中收回——否则银行就在做亏本生意。

这就引出了本课的三个"新"估值调整：FVA（资金估值调整）、KVA（资本估值调整）、MVA（保证金估值调整）。

---

## 2. 核心概念

### 2.1 2008 年前后——折现曲线的革命

#### **旧世界（2008 年前）：LIBOR 折现**

```
衍生品价值 = E^Q[payoff] 以 LIBOR 利率折现
```

在旧世界中，LIBOR 被同时用于两个目的：
1. **预测浮动利率现金流**（利率互换中浮动端的未来 LIBOR 利率）。
2. **折现所有现金流**（用 LIBOR 折现因子）。

这个"双重身份"依赖于一个核心假设：LIBOR 利率的信用风险可以忽略。

#### **新世界（2008 年后）：OIS 折现 + 多曲线框架**

```
衍生品价值 = E^Q[payoff] 以 OIS 利率折现
浮动利率预测：基于 LIBOR/projection curve
折现：基于 OIS discounting curve
```

**为什么必须用 OIS 折现？**

OIS 是隔夜利率的互换——它的信用风险极小（隔夜拆借的期限只有一天，违约概率极低）。因此 OIS 利率更接近真实的"无风险利率"。

**LIBOR-OIS 利差：** 这个利差反映了银行间市场的信用风险和流动性风险溢价。当这个利差扩大时（如 2008 年），用 LIBOR 折现和用 OIS 折现的差异会变得巨大——对于长期衍生品（如 30 年期互换），折现曲线的变化可能导致估值差异达到名义本金的几个百分点。

#### **对 CVA/FVA 的连锁影响**

折现曲线的分离产生了 FVA 的第一个来源：**collateral 的融资成本**。

在 CSA 协议下，当你向对手方投递 cash collateral 时，你通常需要支付 OIS 利率（或类似的隔夜利率）作为 collateral 的利息。但你自己的资金成本通常高于 OIS——可能是 LIBOR + spread。这个利差（你自己的融资利率 - OIS）乘以 collateral 金额，积分起来就是 FVA 的一个重要组成部分。

---

### 2.2 FVA——资金估值调整

#### **FVA 是什么？**

FVA（Funding Valuation Adjustment）衡量的是：衍生品交易周期中，因融资需要而产生的额外成本（或收益）。

**两种 FVA：**

1. **Funding Cost Adjustment (FCA)：** 当衍生品市值对你不利（V < 0，你欠对手方钱）时，你需要投递 collateral（现金）给对手方。这笔现金的来源是你的 treasury desk——你需要为这笔钱支付融资成本。你的融资利差（相对于 OIS）乘以投递的 collateral 金额 = 融资成本。

2. **Funding Benefit Adjustment (FBA)：** 当衍生品市值对你有利（V > 0，对手方欠你钱）时，你收到对手方投递的 collateral（现金）。你可以用这笔现金来减少你自己的融资需求——产生融资收益。你的融资利差乘以收到的 collateral 金额 = 融资收益。

```
FVA = FCA - FBA
```

> **预测纠错循环：** 很多初学者看到"FCA 和 FBA 应该大致抵消"时会得出结论"FVA ≈ 0，所以不用管它"。警惕！FCA 和 FBA 的抵消取决于你的融资利差是否对称（借入和贷出的利率是否相同），以及你的 EE 和 ENE profile 是否对称。在现实中，银行的融资利差是不对称的（借入利率 > 贷出利率），而且很多衍生品组合的 EE 和 ENE 不对称。

#### **FVA 的五步法推导**

**Step 1：问题**

已知：衍生品组合在时刻 t 的 MtM 为 V(t)，银行自身的融资利差为 s_F(t)（相对于 OIS），collateral 协议完美运作（variation margin 每日交换且无 threshold / minimum transfer amount）。

求：衍生品组合的 FVA。

**Step 2：示例**

银行 A 卖出了一笔 5 年期 at-the-money 利率互换。A 的融资利差 s_F = 50 bp（银行借入资金的成本 = OIS + 50 bp）。

在 CSA 下：
- 当互换对 A 有利时（V > 0，对手方欠 A 钱），A 收到 collateral 现金 → A 可以少借入等量的外部资金 → 节省融资成本 = s_F x collateral。
- 当互换对 A 不利时（V < 0，A 欠对手方钱），A 投递 collateral 现金 → A 需要额外借入等量的外部资金 → 产生融资成本 = s_F x collateral。

因为互换在起始时 at-the-money，V 在未来可能正也可能负。在独立性假设下，EE(t) 和 ENE(t) 的期望量级相近（对于 symmetric payoff 的衍生品）。如果融资利差对称，FCA ≈ FBA → FVA ≈ 0。但现实中融资利差不对称（借入利率更高）。

**Step 3：公式**

在连续时间框架下，FVA 的两部分可以写成：

```
FCA = ∫_0^T DF_OIS(0,t) x E^Q[s_F(t) x max(-V(t), 0)] x Q_self(t) dt

FBA = ∫_0^T DF_OIS(0,t) x E^Q[s_F(t) x max(V(t), 0)] x Q_self(t) dt
```

其中 Q_self(t) 是银行自身的生存概率（因为如果银行违约了，就不再需要融资了——有点讽刺）。

简化（忽略自身违约概率，因为融资是"银行在存活时"的成本）：

```
FCA ≈ ∫_0^T DF_OIS(0,t) x s_F(t) x ENE(t) dt
FBA ≈ ∫_0^T DF_OIS(0,t) x s_F(t) x EE(t) dt
```

在对称融资利差的情况下：FVA = ∫ DF x s_F x (ENE - EE) dt。如果 ENE ≈ EE，FVA ≈ 0。

**离散化到时间网格：**

```
FVA ≈ Σ_{i=1}^{N} DF_OIS(0,t_i) x s_F(t_i) x [ENE(t_i) - EE(t_i)] x Δt_i
```

**Step 4：推导（不跳步）**

**4.1 推导融资成本的基本逻辑：**

在每个无穷小时间区间 [t, t+dt]：
- 期末 collateral balance = -V(t)（假设 CSA 完美运作）。如果 V(t) < 0，你欠对手方 |V(t)|，你需要投递 |V(t)| 的 collateral → 你需要融资 |V(t)|。如果 V(t) > 0，对手方欠你 |V(t)|，你收到 |V(t)| 的 collateral → 你有多余现金。
- 融资成本/收益 = s_F(t) x collateral balance x dt（符号：投递 collateral = 成本，收到 collateral = 收益）

所以 financing cost/benefit at t = s_F(t) x [-V(t)] x dt（注意：V(t) 可正可负。如果 V(t) < 0，-V(t) > 0 → 投递 collateral → 成本；如果 V(t) > 0，-V(t) < 0 → 收到 collateral → 收益（减少成本））。

期望融资成本/收益在 t 时刻 = s_F(t) x E[-V(t)] x dt = s_F(t) x (ENE(t) - EE(t)) x dt。

**4.2 FVA 与 DVA 的关系——一个重要的区别：**

FVA 和 DVA 都涉及银行自身的信用——但它们衡量的是不同的东西：

- **DVA**：银行违约时，负债"减值"带来的"收益"。基于 PD。
- **FVA**：银行存活时需要支付的融资成本。基于融资利差（相对于 OIS）。

两者都依赖于银行的信用质量（CDS spread 和融资利差通常高度相关——但并不完全一致，尤其是在危机期间市场压力下）。

**4.3 为什么 FVA 使用 OIS 折现？**

FVA 涉及的实际现金流动（投递/收到 collateral）与 OIS 利率挂钩（因为 collateral 通常支付 OIS 利率）。因此 FVA 的折现曲线是 OIS，不是 LIBOR。

**Step 5：含义与限制**

1. FVA 与 collateral 协议的细节高度相关——是否每日交换、是否有 threshold、collateral 的形式（现金 vs 债券）都会影响 FVA。
2. FVA 是"真实成本"——它是 treasury desk 必须实际支付的融资费用。不像 DVA 是"纸上收益"。
3. FVA 的争议在于：是否应该将自身的融资利差计算在内？如果银行自身的融资利差扩大（信用恶化），FVA 会增加（因为融资成本上升 → FCA 增加）。这似乎合理（你的融资确实更贵了）。但也有人主张应该用一个"平均的"或"行业标准"的融资利差，而不是银行自身的融资利差——这类似于 DVA 的争议（是否应让自身的信用风险影响定价）。

---

### 2.3 KVA——资本估值调整

#### **KVA 是什么？**

KVA（Capital Valuation Adjustment，也称为 K-VA 或 CVA with K）衡量的是：银行因为持有衍生品而需要留存的监管资本的机会成本。

**基本逻辑：**
1. Basel III 要求银行对衍生品交易持有监管资本（以吸收潜在的信用风险和市场风险损失）。
2. 这笔资本不能用于其他有利可图的业务——银行失去了将这笔钱投资于其他项目或返还给股东的机会。
3. 这个"机会成本"应该作为衍生品定价的一部分收回——否则银行的股东就在补贴衍生品交易对手。

#### **KVA 的计算公式：**

```
KVA = ∫_0^T DF(0,t) x E[K(t)] x CC x dt
```

其中：
- K(t) = 在时刻 t 需要的监管资本金额。这取决于该时刻的衍生品组合的风险特征——对于 CVA 资本，K(t) 取决于对手方的信用质量和衍生品的暴露。
- CC (Cost of Capital) = 银行的资本成本率（通常为 8-15%，即银行的 ROE 目标）。
- DF(0,t) 是折现因子。

**简化理解：**

```
KVA ≈ K_avg × CC × Duration
```

如果一笔衍生品在整个生命周期中平均需要留存 100 万的监管资本，银行的资本成本率是 10%，衍生品期限是 5 年：
KVA ≈ 100 万 × 10% × 5 = 50 万。

**KVA 与 CVA Capital Charge 的区别：**

- **CVA Capital Charge**（Basel III CVA risk capital）：监管要求——银行必须持有资本来吸收 CVA 的波动（即 CVA 本身的市场风险）。
- **KVA**：银行内部定价调整——将满足监管资本要求的机会成本转嫁给交易对手。

两者相关但因为一个衡量的是"监管要求"，另一个衡量的是"银行内部定价"。

#### **KVA 的五步法理解**

**Step 1：问题**

银行持有一笔衍生品，在时刻 t 需要持有监管资本 K(t)。银行的机会成本率（目标 ROE）为 CC。衍生品的 KVA 是多少？

**Step 2：示例**

一笔 5 年期 IRS，名义本金 1 亿。对手方为 BBB 级企业。

使用 Basel III SA-CCR（标准法交易对手信用风险）计算 K(t)：
- 在起始时，EAD（违约风险暴露）≈ 名义本金的 1-3% = 200 万（包括 add-on）。
- 风险权重（BBB 级对手方）≈ 100%。
- RWA（风险加权资产）= EAD × 风险权重 = 200 万 × 100% = 200 万。
- 资本要求率 8% → K ≈ 200 万 × 8% = 16 万。

银行的资本成本 CC = 10%。
期限 = 5 年。

简化 KVA ≈ K × CC × Duration ≈ 16 万 × 10% × 5 = 8 万 = 名义本金的 0.08% = 8 bp。

**Step 3：公式（见上方）**

**Step 4：推导**

K(t) 在衍生品生命周期中不是常数——它随 EAD 变化。EAD 取决于衍生品的 MtM 和 add-on（潜在未来暴露）。对于 at-the-money swap，EAD 通常先增加（扩散效应）后减少（摊销效应），类似于 EE profile 的形状但量级更大（因为 EAD 包括 add-on）。

KVA 的推导路径：
1. 在每个时点 t，根据监管公式计算 EAD(t)（= max(V(t), 0) + AddOn(t)）。
2. K(t) = EAD(t) × RiskWeight × CapitalRatio（如 8%）。
3. KVA = CC × ∫ DF(t) × E[K(t)] dt。

**Step 5：含义与限制**

1. KVA 高度依赖于监管框架——Basel III 的标准法（SA-CCR）和内部模型法（IMM）对 EAD 的计算有显著差异。
2. KVA 是银行内部定价的工具，不是监管要求——监管要求银行*持有*资本，但监管不要求银行将资本成本*转嫁给*交易对手。这是银行的商业决策。
3. KVA 的机会成本率 CC 是一个有争议的参数——用银行的整体 ROE 目标还是用边际资本成本？不同银行可能使用不同的 CC，导致在同一笔交易上报价不同。

---

### 2.4 MVA——保证金估值调整

#### **MVA 是什么？**

MVA（Margin Valuation Adjustment）衡量的是：中央清算（CCP，如 LCH、CME Clearing）要求投递 initial margin 和 variation margin 所产生的资金成本。

**Initial Margin (IM)：** 在交易开始时，CCP 要求双方都投递初始保证金——这是对未来潜在暴露的一种"缓冲"。IM 的计算通常使用历史模拟 VaR 或类似方法。IM 在整个交易生命周期中都保持投递状态（定期重新计算）。

**Variation Margin (VM)：** 每日根据 MtM 变化的保证金交换（与 bilateral CSA 的 VM 类似）。

**MVA 的来源：** IM 需要被融资——你投递给 CCP 的现金（或高质量债券）有融资成本。这个成本的现值就是 MVA。

#### **MVA 的计算公式：**

```
MVA = ∫_0^T DF(0,t) x s_F(t) x E[IM(t)] x dt
```

其中：
- IM(t) 是时刻 t 的初始保证金金额。
- s_F(t) 是融资利差（相对于 OIS，或相对于 collateral 的收益利率）。

实务简化：
```
MVA ≈ s_F × IM_avg × Duration
```

**IM 的量级参考：** 对于一笔 5 年期 at-the-money IRS（名义本金 1 亿），双向 IM 约在名义本金的 0.5-2%（即 50-200 万）。一周期的 MVA（s_F = 50 bp，Duration ≈ 5）≈ 50 bp × 100 万 × 5 = 2.5 万。

#### **MVA 与 FVA 的关系**

| 维度 | FVA | MVA |
|------|-----|-----|
| 保证金类型 | Variation Margin | Initial Margin |
| 触发条件 | MtM 变化 | 交易存续期间持续 |
| 金额量级 | 依赖于 MtM 分布 | 依赖于风险模型（VaR/ES） |
| 对方 | 双边 CSA 对手方 | CCP |
| 可预测性 | 不确定（依赖 MtM） | 相对确定（IM 定期重算） |

两者都衡量"融资成本"，但 MVA 专注 IM 的融资成本，FVA 专注 VM（或 collateral）的融资成本。

---

### 2.5 XVA 的"堆叠"结构——全貌

把所有 XVA 拼在一起，一笔衍生品的"真实"公允价值为：

```
V_risky = V_riskfree - CVA + DVA - FVA - KVA - MVA
```

**符号的含义（重要——不要搞反）：**

| 调整项 | 符号 | 经济逻辑 |
|--------|------|---------|
| CVA | **减** （-CVA） | 对手方违约风险减值资产 → 价值减少 |
| DVA | **加** （+DVA） | 自身违约风险减值负债 → 价值增加 |
| FVA | **减** （-FVA） | 融资成本 → 价值减少 |
| KVA | **减** （-KVA） | 资本的机会成本 → 价值减少 |
| MVA | **减** （-MVA） | 保证金的融资成本 → 价值减少 |

> **预测纠错循环：** 很多学生会混淆 DVA 的符号——"DVA 是收益，所以符号是 +"。正确理解：CVA 使资产减值（减），DVA 使负债减值（加——对于有负债的一方，负债减值 = 收益）。FVA/KVA/MVA 都是成本（减）。

#### **XVA 各成分的量级比较（量级参考）**

| XVA | 量级（名义本金的 %） | 主要驱动因素 | 是否可对冲 |
|-----|-------------------|-------------|-----------|
| CVA | 0.1% - 1.0% | 对手方 CDS + EE | 是（CDS） |
| DVA | 0.05% - 0.5% | 自身 CDS + ENE | 否 |
| FVA | 0.02% - 0.2% | 融资利差 + EE/ENE 差 | 部分 |
| KVA | 0.05% - 0.3% | 监管资本 + 资本成本率 | 否 |
| MVA | 0.01% - 0.1% | IM + 融资利差 | 否 |

**注：** 这些量级是典型的香草利率互换的量级。对于深度虚值期权、长期交叉货币互换、或高度结构化的产品，XVA 的成分会显著不同。

---

## 3. 具体例子

### 3.1 完整示范：OIS vs LIBOR 折现对比

**场景：** 一笔 5 年期固定利率债券，面值 100，票息 3%（年付），无信用风险。

**参数：**
- OIS 零息利率曲线：平坦在 2.5%（连续复利）。
- LIBOR 零息利率曲线：平坦在 3.0%（连续复利）。
- LIBOR-OIS 利差 = 50 bp。

**任务：** 分别用 OIS 和 LIBOR 折现计算债券的 PV，并分析差异的来源和金融含义。

**解：**

**OIS 折现下的债券 PV：**

```
PV_OIS = Σ_{t=1}^{5} 3 × e^{-0.025×t} + 100 × e^{-0.025×5}
```

| t | 现金流 | DF_OIS | PV_OIS |
|:---:|:---:|:---:|:---:|
| 1 | 3 | e^{-0.025} = 0.9753 | 2.926 |
| 2 | 3 | e^{-0.050} = 0.9512 | 2.854 |
| 3 | 3 | e^{-0.075} = 0.9277 | 2.783 |
| 4 | 3 | e^{-0.100} = 0.9048 | 2.714 |
| 5 | 103 | e^{-0.125} = 0.8825 | 90.897 |

```
PV_OIS = 2.926 + 2.854 + 2.783 + 2.714 + 90.897 = 102.174
```

**LIBOR 折现下的债券 PV：**

| t | 现金流 | DF_LIBOR | PV_LIBOR |
|:---:|:---:|:---:|:---:|
| 1 | 3 | e^{-0.030} = 0.9704 | 2.911 |
| 2 | 3 | e^{-0.060} = 0.9418 | 2.825 |
| 3 | 3 | e^{-0.090} = 0.9139 | 2.742 |
| 4 | 3 | e^{-0.120} = 0.8869 | 2.661 |
| 5 | 103 | e^{-0.150} = 0.8607 | 88.652 |

```
PV_LIBOR = 2.911 + 2.825 + 2.742 + 2.661 + 88.652 = 99.791
```

**差异：** PV_OIS - PV_LIBOR = 102.174 - 99.791 = 2.383 ≈ 面值的 2.38%。

**金融含义：**
- 50 bp 的 LIBOR-OIS 利差，在 5 年期的债券上产生了 2.38% 的估值差异。
- 如果你是交易员，你的 book 中有数十亿的长期衍生品，用错折现曲线会导致数千万的估值偏差。
- 这就是为什么 2008 年后行业统一转向 OIS 折现——LIBOR 不再是"无风险利率"的合理代理。

---

### 3.2 你的任务一（fading 变式——FVA 计算）

**场景：** 银行 A 持有一笔 5 年期利率互换（支付固定 3%，收取浮动），名义本金 1 亿。在起始时 at-the-money，所以 V(0) ≈ 0。简化 ENE 和 EE profile 如下（单位：百万）：

| t | EE(t) | ENE(t) |
|:---:|:---:|:---:|
| 1 | 0.5 | 0.2 |
| 2 | 1.0 | 0.4 |
| 3 | 1.2 | 0.5 |
| 4 | 0.8 | 0.3 |
| 5 | 0.3 | 0.1 |

银行融资利差 s_F = 80 bp。OIS 折现率 = 2.5%（连续复利）。忽略银行自身的违约概率（假设银行信用极好）。

**任务：** 计算这笔互换的 FVA。

<details>
<summary>查看答案</summary>

**FVA = FCA - FBA**

FCA = Σ s_F × ENE(t_i) × DF(t_i) × Δt（Δt = 1 年，用年度中点近似）
FBA = Σ s_F × EE(t_i) × DF(t_i) × Δt

| t | DF | EE | ENE | FBA_contrib (=s_F×EE×DF) | FCA_contrib (=s_F×ENE×DF) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | e^{-0.025×1} = 0.9753 | 0.5M | 0.2M | 0.008×0.5M×0.9753 = 3,901 | 0.008×0.2M×0.9753 = 1,560 |
| 2 | e^{-0.025×2} = 0.9512 | 1.0M | 0.4M | 7,610 | 3,044 |
| 3 | e^{-0.025×3} = 0.9277 | 1.2M | 0.5M | 8,906 | 3,711 |
| 4 | e^{-0.025×4} = 0.9048 | 0.8M | 0.3M | 5,791 | 2,172 |
| 5 | e^{-0.025×5} = 0.8825 | 0.3M | 0.1M | 2,118 | 706 |

FBA = 3,901 + 7,610 + 8,906 + 5,791 + 2,118 = 28,326
FCA = 1,560 + 3,044 + 3,711 + 2,172 + 706 = 11,193

**FVA = FCA - FBA = 11,193 - 28,326 = -17,133 美元**

等等——为什么 FVA 是负的？因为在这个例子中，EE（正向暴露）远大于 ENE（负向暴露），所以 FBA（融资收益——收到 collateral 时节省的融资成本）大于 FCA（融资成本——投递 collateral 时产生的融资成本）。这意味着从融资角度看，这笔交易是**有利可图**的——银行收到了更多的 collateral 现金（当交易对银行有利时），从而减少了向外融资的需求。

**但这里有一个隐含假设：** 银行的融资利差是对称的（借入和贷出的利率相同，都是 OIS + 80 bp）。在现实中，融资利差通常不对称——银行借入资金的成本高于将富余资金贷出的收益。在这种情况下，FBA 应该使用贷出利率（较低），FCA 应该使用借入利率（较高），FVA 的量级可能会不同。

**修正（不对称融资利差）：**
假设借入利差 = 80 bp，贷出利差 = 20 bp。
FCA_new = 借入利差 × Σ ENE(t_i) × DF(t_i) = 11,193（与上面相同，因为 FCA 基于借入）
FBA_new = 贷出利差 × Σ EE(t_i) × DF(t_i) = 0.002 × 3,541,000 = 7,082

等等，先算 Σ EE(t_i) × DF(t_i)：
= 0.5M × 0.9753 + 1.0M × 0.9512 + 1.2M × 0.9277 + 0.8M × 0.9048 + 0.3M × 0.8825
= 0.4877M + 0.9512M + 1.1132M + 0.7238M + 0.2648M
= 3,540,700

FBA_new = 0.20% × 3,540,700 = 7,081

FVA_new = 11,193 - 7,081 = 4,112 美元

现在 FVA 是正的（4,112 美元 = 名义本金的 0.004% = 0.41 bp）——对于这笔交易而言 FVA 很小。但这个量级高度依赖于 EE/ENE 的不对称性和融资利差的不对称性。

</details>

---

## 4. 常见误区

**误区一："OIS 折现和 LIBOR 折现的区别只对长期衍生品有影响——对短期产品（如 6 个月）可以忽略。"**

**错误来源：** "期限越长折现差异越大"的直觉——这在数学上是对的，但在金融上不够全面。

**实际情况：** 对于短期衍生品，LIBOR-OIS 利差对折现的影响确实较小，但你不能"忽略"OIS 折现——因为在标准市场惯例中，**所有**有担保的衍生品都按 OIS 折现定价。如果你所在的银行的系统用 LIBOR 折现而市场用 OIS，你的 MtM 与市场不一致——这会产生套利风险（别人可以和你交易，利用你的错误定价）。

---

**误区二："FVA 只是 treasury 的成本——交易台不应该关心。"**

**错误来源：** 交易台和 treasury 的传统分工——交易台负责市场风险，treasury 负责融资。

**实际情况：** 在 2008 年后的世界里，衍生品定价必须反映**整个银行**的成本结构——包括融资成本。如果交易台按 V_riskfree 定价，银行作为一个整体可能在做亏本生意——交易台报告的利润不足以覆盖 treasury 为支持这些交易而产生的融资成本。

**核心纠正：** XVA 的核心哲学之一：**定价必须从"交易台的视角"升级到"银行的视角"（或"股东的视角"）。** 交易台的利润可以很高，但如果减去 FVA/KVA 后银行整体的净现值是负的，银行就在摧毁股东价值。

---

**误区三："只要把所有的 XVA 都算出来并存起来就行了——XVAs 是相互独立的。"**

**错误来源：** 每个 XVA 的理论通常被单独讨论（CVA 一章、FVA 一章...），给人它们是"可加性调整"的印象。

**实际情况：** XVAs 之间不是独立的——它们之间有重叠和互动：
1. **FVA 和 DVA：** 两者都涉及自身信用，在某些情况下有重叠。如果将 DVA 和 FVA 都全额计入，可能存在"重复计算"。
2. **CVA 和 KVA：** KVA 涉及的监管资本是 CVA 资本——即 CVA 的波动需要资本来缓冲。两者是嵌套关系（KVA 在某种程度上依赖于 CVA 的量级）。
3. **MVA 和 FVA：** 对于双边 CSA 交易，VM 的融资已计入 FVA。对于 CCP 清算交易，IM 的融资计入 MVA，VM 的融资也计入 FVA。

**核心纠正：** XVAs 的"可加性"是一个简化的假设——实务中需要检查是否存在重叠或互动效应。例如，如果一家银行将 DVA"实现"（收回）用于支付 FVA（融资成本），两者相互抵消。重叠的程度取决于具体的交易结构、collateral 协议和会计处理。

---

## 5. 动手任务

用 Python 实现 OIS vs LIBOR 折现对比和简化 FVA 计算。

```python
import numpy as np
import matplotlib.pyplot as plt

# ============================================================
# Part 1: OIS vs LIBOR 折现对比
# ============================================================

def pv_swap(notional, fixed_rate, maturity, discount_rate, payment_freq=1):
    """
    计算利率互换的 PV（简化版）。

    假设：收取固定利率 fixed_rate 的现金流（收固定、付浮动的简化）。
    固定腿的 PV = notional × Σ fix_rate × DF(t)
    浮动腿的 PV ≈ notional × (1 - DF(T))（假设利率与折现率相同）
    互换 PV（收固定）= fix_PV - float_PV
    """
    n_payments = int(maturity * payment_freq)
    dt = 1.0 / payment_freq
    df = lambda t: np.exp(-discount_rate * t)

    fix_pv = 0.0
    for i in range(1, n_payments + 1):
        t = i * dt
        fix_pv += notional * fixed_rate * dt * df(t)

    # 浮动腿简化：假设折现率 = 浮动利率
    float_pv = notional * (1.0 - df(maturity))

    return fix_pv - float_pv


print("=" * 65)
print("Part 1: OIS vs LIBOR 折现对比")
print("=" * 65)

maturities = [1, 2, 3, 5, 7, 10, 20, 30]
ois_rates = {t: 0.025 for t in maturities}    # 平坦 OIS 2.5%
libor_rates = {t: 0.030 for t in maturities}   # 平坦 LIBOR 3.0%

print(f"{'期限':>5s}  {'OIS PV':>12s}  {'LIBOR PV':>12s}  {'差异':>12s}  {'差异%':>10s}")
print("-" * 60)
for T in maturities:
    pv_ois = pv_swap(100.0, 0.03, T, 0.025)  # 收固定 3%，OIS 折现
    pv_libor = pv_swap(100.0, 0.03, T, 0.030)  # 收固定 3%，LIBOR 折现
    diff = pv_ois - pv_libor
    diff_pct = diff / 100.0 * 100
    print(f"  {T:2d}Y  {pv_ois:10.3f}   {pv_libor:10.3f}   {diff:10.3f}   {diff_pct:8.2f}%")

# 可视化 OIS vs LIBOR 折现差异
fig, axes = plt.subplots(1, 3, figsize=(16, 5))

# 1. 折现因子对比
ax = axes[0]
t_grid = np.linspace(0, 30, 100)
df_ois = np.exp(-0.025 * t_grid)
df_libor = np.exp(-0.030 * t_grid)
ax.plot(t_grid, df_ois, 'b-', linewidth=2, label='OIS Discount Factor (2.5%)')
ax.plot(t_grid, df_libor, 'r--', linewidth=2, label='LIBOR Discount Factor (3.0%)')
ax.fill_between(t_grid, df_ois, df_libor, alpha=0.15, color='gray')
ax.set_xlabel('Time (years)')
ax.set_ylabel('Discount Factor')
ax.set_title('OIS vs LIBOR Discount Factors')
ax.legend(fontsize=9)
ax.grid(True, alpha=0.3)

# 2. 估值差异 vs 期限
ax = axes[1]
diff_values = []
for T in maturities:
    pv_o = pv_swap(100.0, 0.03, T, 0.025)
    pv_l = pv_swap(100.0, 0.03, T, 0.030)
    diff_values.append(abs(pv_o - pv_l))
ax.plot(maturities, diff_values, 'o-', color='purple', linewidth=2, markersize=8)
ax.set_xlabel('Maturity (years)')
ax.set_ylabel('PV Difference (absolute)')
ax.set_title('Valuation Difference: OIS vs LIBOR\n(Fixed-for-floating swap, 100 notional)')
ax.grid(True, alpha=0.3)

# 3. 利差敏感性
ax = axes[2]
spreads = np.linspace(0, 200, 50)  # 利差 0-200 bp
pv_5y_ois = pv_swap(100.0, 0.03, 5, 0.025)
diffs = []
for spread_bp in spreads:
    libor = 0.025 + spread_bp/10000
    pv_l = pv_swap(100.0, 0.03, 5, libor)
    diffs.append(abs(pv_5y_ois - pv_l))
ax.plot(spreads, diffs, 'g-', linewidth=2)
ax.set_xlabel('LIBOR-OIS Spread (bp)')
ax.set_ylabel('Valuation Difference (5Y swap, 100 notional)')
ax.set_title('Valuation Sensitivity to LIBOR-OIS Spread')
ax.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('ois_vs_libor_demo.png', dpi=150, bbox_inches='tight')
plt.show()

print()

# ============================================================
# Part 2: 简化 FVA 计算
# ============================================================

print("=" * 65)
print("Part 2: FVA 计算")
print("=" * 65)

def compute_fva(notional, maturity, r_ois, funding_spread_borrow, funding_spread_lend,
                ee_profile, ene_profile):
    """
    计算 FVA = FCA - FBA。

    参数:
        funding_spread_borrow: 银行借入资金的利差（相对于 OIS）
        funding_spread_lend: 银行贷出资金的利差（相对于 OIS）
        ee_profile: dict {t: ee_value}
        ene_profile: dict {t: ene_value}
    """
    times = sorted(set(list(ee_profile.keys()) + list(ene_profile.keys())))
    fca = 0.0
    fba = 0.0
    breakdown = []

    for i, t in enumerate(times):
        t_prev = times[i-1] if i > 0 else 0.0
        dt = t - t_prev

        df = np.exp(-r_ois * t)
        ee_t = ee_profile.get(t, 0.0)
        ene_t = ene_profile.get(t, 0.0)

        fca_contrib = funding_spread_borrow * ene_t * df * dt
        fba_contrib = funding_spread_lend * ee_t * df * dt

        fca += fca_contrib
        fba += fba_contrib

        breakdown.append((t, fca_contrib, fba_contrib, fca_contrib - fba_contrib))

    fva = fca - fba
    return fva, fca, fba, breakdown


# 示例参数
notional = 100_000_000
maturity = 5.0
r_ois = 0.025
funding_spread_borrow = 0.0080  # 80 bp（借入）
funding_spread_lend = 0.0020    # 20 bp（贷出）

ee_profile = {1.0: 0.5e6, 2.0: 1.0e6, 3.0: 1.2e6, 4.0: 0.8e6, 5.0: 0.3e6}
ene_profile = {1.0: 0.2e6, 2.0: 0.4e6, 3.0: 0.5e6, 4.0: 0.3e6, 5.0: 0.1e6}

fva, fca, fba, breakdown = compute_fva(
    notional, maturity, r_ois, funding_spread_borrow, funding_spread_lend,
    ee_profile, ene_profile
)

print(f"融资利差: 借入={funding_spread_borrow*10000:.0f}bp, 贷出={funding_spread_lend*10000:.0f}bp")
print(f"FCA (融资成本) = ${fca:,.0f}")
print(f"FBA (融资收益) = ${fba:,.0f}")
print(f"FVA = FCA - FBA = ${fva:,.0f}")
print(f"FVA / Notional = {fva/notional*10000:.2f} bp")
print()

print("逐年 FVA 明细：")
print(f"{'年份':>5s}  {'FCA贡献':>12s}  {'FBA贡献':>12s}  {'净FVA':>12s}")
for t, fca_c, fba_c, net in breakdown:
    print(f"  {t:3.0f}Y  {fca_c:10,.0f}   {fba_c:10,.0f}   {net:10,.0f}")

print()

# FVA 对融资利差的敏感度分析
print("FVA 敏感度分析（对称融资利差假设）：")
for spread_bp in [20, 50, 100, 150]:
    s = spread_bp / 10000.0
    fva_sym, _, _, _ = compute_fva(
        notional, maturity, r_ois, s, s, ee_profile, ene_profile
    )
    print(f"  对称利差 {spread_bp:3d}bp: FVA = ${fva_sym:,.0f}  ({fva_sym/notional*10000:.2f} bp)")

print()

# FVA 对 EE/ENE 不对称性的敏感度
print("FVA 对 EE/ENE 不对称的敏感度：")
# 原始
orig_fva, _, _, _ = compute_fva(
    notional, maturity, r_ois, funding_spread_borrow, funding_spread_lend,
    ee_profile, ene_profile
)
print(f"  原始 (EE > ENE): FVA = ${orig_fva:,.0f}")

# 对称
sym_ene = {t: ee_profile[t] for t in ee_profile}  # ENE = EE
sym_fva, _, _, _ = compute_fva(
    notional, maturity, r_ois, funding_spread_borrow, funding_spread_lend,
    ee_profile, sym_ene
)
print(f"  对称 (EE = ENE): FVA = ${sym_fva:,.0f}")

# ENE > EE
big_ene = {t: ee_profile[t] * 1.5 for t in ee_profile}
big_fva, _, _, _ = compute_fva(
    notional, maturity, r_ois, funding_spread_borrow, funding_spread_lend,
    ee_profile, big_ene
)
print(f"  ENE > EE (×1.5): FVA = ${big_fva:,.0f}")

# ============================================================
# Part 3: FVA vs KVA vs MVA 量级对比
# ============================================================

print()
print("=" * 65)
print("Part 3: XVA 量级对比")
print("=" * 65)

# 参数
notional_2 = 100_000_000
maturity_2 = 5.0
r = 0.025
recovery = 0.40
cpty_cds_mean = 0.012  # 120 bp 平均 CDS
bank_funding_spread = 0.0050  # 50 bp
cost_of_capital = 0.10  # 10% ROE
im_avg = 0.01 * notional_2  # IM = 1% of notional

# EE 和 ENE 简化
avg_ee = 0.02 * notional_2
avg_ene = 0.015 * notional_2
avg_epe = avg_ee  # Expected Positive Exposure

# CVA
lam_cpty = cpty_cds_mean / (1 - recovery)
pd_5y = 1 - np.exp(-lam_cpty * maturity_2)
cva_est = (1 - recovery) * avg_ee * pd_5y * np.exp(-r * maturity_2/2)

# DVA（假设银行 CDS = 80 bp）
bank_cds_mean = 0.008
lam_bank = bank_cds_mean / (1 - recovery)
pd_bank_5y = 1 - np.exp(-lam_bank * maturity_2)
dva_est = (1 - recovery) * avg_ene * pd_bank_5y * np.exp(-r * maturity_2/2)

# FVA
fva_est = bank_funding_spread * (avg_ene - avg_ee) * maturity_2 * np.exp(-r * maturity_2/2)

# KVA
ead_avg = avg_ee + 0.01 * notional_2  # EAD ≈ EE + AddOn
risk_weight = 1.0
capital_ratio = 0.08
k_avg = ead_avg * risk_weight * capital_ratio
kva_est = cost_of_capital * k_avg * maturity_2 * np.exp(-r * maturity_2/2)

# MVA
mva_est = bank_funding_spread * im_avg * maturity_2 * np.exp(-r * maturity_2/2)

print(f"{'XVA':>6s}  {'金额 ($)':>14s}  {'% of Notional':>14s}  {'占CVA的%':>10s}")
print("-" * 50)
for name, val in [('CVA', cva_est), ('DVA', dva_est), ('FVA', fva_est),
                   ('KVA', kva_est), ('MVA', mva_est)]:
    pct_notional = val / notional_2 * 100
    pct_cva = abs(val) / abs(cva_est) * 100 if abs(cva_est) > 0 else 0
    print(f"  {name:4s}  ${val:12,.0f}  {pct_notional:12.4f}%  {pct_cva:9.1f}%")

print()
print("（注意：以上为简化估算，实际量级依赖于具体的产品、对手方和市况。）")

# 可视化
fig2, axes2 = plt.subplots(1, 2, figsize=(12, 5))

# XVA 量级瀑布图
xva_names = ['Risk-Free\nValue', 'CVA\n(cost)', 'DVA\n(benefit)', 'FVA\n(cost)',
             'KVA\n(cost)', 'MVA\n(cost)', 'Final\nValue']
xva_values = [0, -cva_est/1e6, dva_est/1e6, -fva_est/1e6, -kva_est/1e6, -mva_est/1e6]
final_val = sum(xva_values)

ax = axes2[0]
colors = ['gray', 'red', 'green', 'orange', 'purple', 'brown', 'blue']
bars = ax.bar(range(len(xva_names)-1), xva_values[:-1], color=colors[:-1], edgecolor='black')
ax.set_xticks(range(len(xva_names)-1))
ax.set_xticklabels(xva_names[:-1], fontsize=8)
ax.set_ylabel('Value Impact (百万美元)')
ax.set_title('XVA "瀑布": 从无风险价值到最终价值')
ax.axhline(y=0, color='black', linewidth=0.5)
ax.grid(True, alpha=0.3, axis='y')

# 量级对比图
ax = axes2[1]
names_abs = ['CVA', 'DVA', 'FVA', 'KVA', 'MVA']
values_abs = [abs(cva_est)/1e6, abs(dva_est)/1e6, abs(fva_est)/1e6,
              abs(kva_est)/1e6, abs(mva_est)/1e6]
bar_colors = ['red', 'green', 'orange', 'purple', 'brown']
ax.barh(names_abs, values_abs, color=bar_colors, edgecolor='black')
ax.set_xlabel('Absolute Value (百万美元)')
ax.set_title('XVA 各成分量级对比')
ax.grid(True, alpha=0.3, axis='x')

plt.tight_layout()
plt.savefig('xva_comparison_demo.png', dpi=150, bbox_inches='tight')
plt.show()

print()
print("=" * 65)
print("关键总结")
print("=" * 65)
print("1. OIS 折现取代 LIBOR 折现——2008 年后的行业标准")
print("2. FVA = 融资成本 - 融资收益（不对称融资利差下通常为正）")
print("3. KVA = 监管资本的机会成本（银行定价工具，非监管要求）")
print("4. MVA = 初始保证金的融资成本（CCP 清算交易独有）")
print("5. V_final = V_rf - CVA + DVA - FVA - KVA - MVA")
print("6. XVA 各成分量级：CVA > DVA > KVA > FVA > MVA（典型香草IRS）")
```

---

## 6. 本节验收

完成本节前，确认能回答：

1. 能解释为什么 2008 年后 OIS 取代 LIBOR 作为折现曲线——LIBOR-OIS 利差代表了什么。
2. 能写出 FVA = FCA - FBA，并解释 FCA（融资成本）和 FBA（融资收益）各自的来源。
3. 能解释 KVA 的定义：资本的机会成本，以及为什么银行需要把 KVA 计入衍生品定价。
4. 能区分 MVA 和 FVA——MVA 针对 IM，FVA 针对 VM/collateral。
5. 能画出 XVA 的"堆叠"结构（V_rf → 减去各 XVA → V_final），并解释每个 XVA 的符号方向。
6. 能在 Python 中演示 OIS vs LIBOR 折现的差异，并解释差异随期限增加的原因。

若无法完成：
- 问题 1 → §2.1（折现曲线的革命）
- 问题 2 → §2.2（FVA 的五步法推导）
- 问题 3 → §2.3（KVA）
- 问题 4 → §2.4（MVA vs FVA 对比表）
- 问题 5 → §2.5（XVA 堆叠结构）
- 问题 6 → §3.1（OIS vs LIBOR 对比示例）

---

## 7. 自测题

**题 1（概念）**：如果 LIBOR-OIS 利差从 50 bp 缩小到 10 bp（如 2014-2015 年美联储 QE 期间的正常化），对银行衍生品 book 的估值有什么影响？

<details>
<summary>查看答案</summary>

LIBOR-OIS 利差缩小意味着用 OIS 折现和用 LIBOR 折现的差异变小。

对于一家使用 OIS 折现的银行：
- 如果银行的 legacy book 仍在 LIBOR 折现下定价，利差缩小会减少 LIBOR 和 OIS 估值的差异——两者的 MtM 趋于一致。
- 对银行利润表的影响：取决于银行具体头寸的方向。如果银行持有收固定利率的互换（正的 DV01），LIBOR 折现下的 PV 高于 OIS 折现下的 PV（因为 LIBOR 折现率更高 → 未来固定现金流的现值更高）。利差缩小 → LIBOR 估值向 OIS 估值靠拢 → 收固定互换头寸的估值下降（损失）。

更宏观地说：2014-2015 年 LIBOR-OIS 利差回到低位意味着银行间信贷市场的正常化——市场不再为银行间交易要求高额风险溢价。这是信贷市场健康恢复的标志。

</details>

**题 2（计算）**：一家银行有一笔 5 年期、名义本金 1 亿的 IRS。银行的 CVA 计算显示 CVA = $150,000。如果银行的目标 ROE 是 12%、CVA 资本要求是 CVA 的 8 倍（即 CVA 资本 = 8 × CVA），估算这笔交易的 KVA。

<details>
<summary>查看答案</summary>

给定：CVA = $150,000。
CVA 资本 ≈ 8 × CVA = $1,200,000（这是 Basel III 下 CVA 资本要求的简化代表——SA-CVA 或 BA-CVA 的计算更复杂）。

但在 Basel III 框架中，KVA 的资本基数 K 不是直接取 8 × CVA。让我们分两步：

**理解 CVA Capital Charge：** Basel III 的 CVA 资本要求本质上是计算 CVA 的波动性——"如果对手方信用利差变化了，CVA 会变化多少"。这个波动性用 VaR/ES 来度量，然后乘以 8% 的资本充足率。

简化估算：如果 CVA 的"风险权重"类似市场风险 VaR，保守估计 CVA 资本的基数 ≈ CVA × (某乘数)。实务中的近似可能在 2-10 倍 CVA 之间。

**KVA 计算：**
K_avg ≈ 1,200,000（假设平均资本基数为常量）。
KVA = CC × K_avg × Duration ≈ 12% × $1,200,000 × 5 ≈ $720,000。

KVA 占名义本金的 0.72%（72 bp）——这看起来很大！但这个数字高度依赖于"CVA 资本 = 8 × CVA"这个假设是否合理。在采用高级内部模型法（IMM）的大银行中，资本乘数可能远低于 8。

**关键直觉：** KVA 可能非常大——大于 CVA 本身！但这取决于监管框架的具体参数。这也是为什么业内对 KVA 的量级和方法存在持续争议的原因之一。

</details>

**题 3（综合）**：设计一个场景，说明：为什么一家资金成本低的银行（如大型 G-SIB）在衍生品业务上对一家资金成本高的银行（如小型区域银行）有竞争优势？

<details>
<summary>查看答案</summary>

**场景：** 两家银行同时竞标一笔与某企业客户（AA 级）的 10 年期交叉货币互换，名义本金 1 亿美元。

**大型 G-SIB（银行 L）：**
- CVA（对手方是 AA 级企业）：低，因为对手方信用好。
- FVA：融资利差 20 bp（L 的信用极好，可以以 OIS + 20 bp 融资）。
- KVA：资本成本 8%（L 的股东要求的回报率较低——因为业务分散且稳定）。
- MVA：有利——L 可以通过 netting 和 netting set 优势降低 IM。

总 XVA 成本低。

**小型区域银行（银行 S）：**
- CVA：与 L 相同（同一个对手方）。
- FVA：融资利差 150 bp（S 的信用较差，融资成本高）。
- KVA：资本成本 15%（S 的股东要求更高回报——业务集中且风险更高）。
- MVA：较高——S 没有多边 netting 的优势。

总 XVA 成本高得多——可能比 L 高出数倍。

**竞争结果：** L 可以报出更有竞争力的价格，因为它的 XVA 成本低。客户倾向于选择 L（价格更低）。这是一种"强者恒强"的效应——信用质量好的大银行在衍生品市场上享受结构性成本优势。

**监管启示：** 这引发了一个问题：XVA 是否在系统性鼓励市场集中？如果只有最大的银行能承受 XVA 的全部影响（通过规模经济、netting 规模和融资优势），小型竞争者是否会被挤出市场？这是 XVA 框架的一个"副作用"——它可能无意中加剧了"too big to fail"的问题。

</details>

---

## 8. 后续连接

- **XA01-L4（动手计算 CVA）：** 在 L1 的 CVA 基础上，L4 用 Hull-White Monte Carlo 完整实现 CVA 计算——L3 的 FVA 可以作为自然扩展加入。
- **XA02（高级 XVA / 监管资本）：** KVA 的监管资本计算细节（SA-CCR vs IMM）、FVA 与 DVA 的互动争议、MVA 的 CCP 风险管理高级内容——所有 L3 的进阶专题都在 XA02。
- **CD（衍生品对冲方案）：** CVA desk / XVA desk 如何管理 XVA 的市场风险——CVA hedge（CDS）、FVA hedge、KVA 管理策略。
- **与 DV04 的连接：** 多曲线框架（OIS discounting + LIBOR projection）是现代利率衍生品定价的基础——L3 讲了"为什么需要 OIS 折现"，DV04 讲"如何在多曲线框架下定价利率衍生品"。
- **与 Basel III 监管框架的连接：** KVA 的"资本"来自监管要求——理解 Basel III 的资本层级、CVA 资本 charge、SA-CCR 方法是理解 KVA 量级的关键。
- **与银行 treasury / ALM 的连接：** FVA 和 MVA 的核心是融资——融资成本是银行 treasury 管理的核心职能。衍生品交易不是孤岛——它嵌入了银行的整体资产负债表管理框架。

---

## 9. 来源 / 核验

| 事实 | 来源类型 | 核验日期 | 失效条件 |
|------|---------|---------|---------|
| OIS 折现取代 LIBOR 折现 | Piterbarg (2010). "Funding beyond discounting". *Risk* magazine; Hull §9.6 | 无需核验 | 市场惯例变化（已基本固化） |
| FVA 定义与公式 | Burgard & Kjaer (2011). "Partial differential equation representations of derivatives with bilateral counterparty risk and funding costs". *Journal of Credit Risk* | 无需核验 | — |
| KVA 概念 | Green, Kenyon & Dennis (2014). "KVA: Capital Valuation Adjustment". *Risk* magazine | 无需核验 | 监管框架更新 |
| MVA 概念 | Green & Kenyon (2015). "MVA: Initial margin valuation adjustment". *Risk* magazine | 2026-07 | CCP 规则变化 |
| Basel III CVA 资本要求 | Basel III: Finalising post-crisis reforms (2017), MAR50 | 2026-07 | 监管框架更新 |
| LIBOR-OIS 利差的历史数据 | Federal Reserve Economic Data (FRED) | 2026-07 | 利差持续变动 |
| 数值示例 | 教学构造 | 2026-07 | — |
