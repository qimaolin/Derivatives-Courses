---
course: XA01-估值调整
lesson: L2
title: DVA：自身信用风险的争议
status: active
source_validated_at: 2026-07
type: 概念+讨论
---

# Lesson 2：DVA——自身信用风险的争议

> 所属：[[XA01 估值调整]] ｜ 课时：约 2.5 学时
> 前置：XA01-L1（CVA 定价框架）
> 本课工具：纸笔推导 + Python 验证
> **边界声明：本课聚焦 DVA 的概念、公式推导和争议讨论。DVA 的会计处理细节（IFRS 13 vs FAS 157）和监管资本影响见 XA02。FVA（funding valuation adjustment）与 DVA 的互动见 L3。**

---

## 0. 学完你必须能做到

- 能用一句话定义 DVA：**DVA 是自身信用风险导致的负债减计——"如果我自己可能违约，我的负债对我而言价值更低"。**
- 能写出 DVA 公式，并解释它为什么是 CVA 的镜像。
- 能用自己的话解释"DVA 悖论"：当银行的信用恶化时，它的衍生品负债减值，导致利润**增加**——这在直觉上极度反常识。
- 能独立分析：DVA 是会计套利还是真实的经济收益？它能否通过对冲实现？
- 能解释 Basel III 为什么要求从资本中剔除 DVA——监管的逻辑是什么？
- 能区分 bilateral CVA（BCVA = CVA - DVA）和 unilateral CVA（只看对手方风险）——并理解在什么场景下应该用哪一种。
- 能在 Python 中计算 BCVA，展示信用恶化导致 PnL 增加的"悖论"效应。

---

## 1. 问题引入

2011 年第三季度，摩根大通公布了一份引发市场哗然的财报：该季度净利润中包含 **19 亿美元**来自所谓"DVA 收益"——因为摩根大通自身的信用利差在欧债危机期间扩大，导致其衍生品负债的公允价值下降。按会计准则，负债价值的下降等于利润的增加。

市场反应强烈。批评者指出：摩根大通的财务状况其实在**恶化**（至少市场是这么定价的——CDS spread 扩大意味着违约风险上升），但会计准则却允许它把这个"恶化"记录为**利润**。这难道不是荒谬的吗？

另一方的辩护者认为：从经济实质上看，如果你欠别人 100 元，而你的违约概率上升了，这 100 元的债务确实变得"不那么值钱"了（因为对方只可能在你还活着时收到全额，在你违约时只能收到部分）。这种"负债减值"是真实的经济现象——它只是反直觉而已。

**这就引出了本课的核心争论：**

- DVA 是对经济现实的诚实反映，还是会计师的数学魔术？
- 如果你是银行的股东，银行信用恶化带来的 DVA 收益——你该为此感到高兴吗？
- 监管者（Basel III）说："CVA 必须计入监管资本，但 DVA 必须剔除。"——为什么不对称？

本课的任务不是给出一个"正确答案"——学术界和业界至今仍在争论——而是给你一套完整的分析框架，让你能独立判断。

---

## 2. 核心概念

### 2.1 DVA 是 CVA 的镜像——推导

回顾 L1 中 CVA 的逻辑：

- **CVA**：从银行 A 的角度，对手方 B 可能违约 → A 的应收款项（V > 0 的部分）面临信用损失 → A 的资产减值 = CVA。
- **DVA**：从银行 A 的角度，A 自身可能违约 → A 的应付款项（V < 0 的部分）变得"不值钱"了（因为对手方 B 只能作为 A 的债权人参与破产清算）→ A 的负债减值 = DVA。

类比理解：你欠朋友 100 元。如果你是一个信用极好的借款人（违约概率 ≈ 0），你的这笔负债公允价值就是 100 元。如果你突然变得可能违约（比如 PD = 50%，回收率 40%），从朋友的角度，这笔应收款只值 100 x (1 - 0.50 x 0.60) = 70 元（这就是朋友视角的 CVA）。从你的角度，这笔负债只值 70 元——你凭空获得了 30 元的"收益"（负债减值）。这就是 DVA。

#### **DVA 的五步法推导**

**Step 1：问题**

已知：银行 A 持有一笔衍生品，从 A 的视角价值为 V(t)（可正可负）。A 自身的违约时间 τ_A，风险率 λ_A(t)，回收率 R_A（A 违约时对手方能收回的比例）。

求：从 A 的角度，自身信用风险对衍生品价值的影响——DVA。

**Step 2：示例**

银行 A 与对手方 B 做了一笔 5 年期利率互换。当前时刻，利率移动对 B 有利——从 A 的视角，V ≈ -500 万（A 欠 B 500 万）。

A 的 CDS spread = 200 bp（A 的信用质量一般），R_A = 40%，r = 3%。

如果 A 违约：
- B 只能从 A 的破产财产中收回 R_A x 500 万 = 200 万（假设 V 被计为无担保债权）。
- A 的"实际还款"从 500 万变成了 200 万——A 节省了 300 万。

这个小例子说明 DVA 的核心逻辑。

**Step 3：公式**

DVA 是 CVA 的镜像——交换"银行"和"对手方"的角色，并注意 V(t) 的符号反转。

在离散时间网格上：

```
DVA = (1-R_A) x Σ_{i=1}^{N} DF(0,t_i) x ENE(t_i) x ΔPD_A(i)
```

其中：
- R_A 是银行自身的回收率（即银行违约时，对手方能收回的比例）。
- ENE(t_i) = Expected Negative Exposure = E^Q[max(-V(t_i), 0)]。注意：从银行的角度，V < 0 意味着银行欠对手方钱。max(-V, 0) 是银行欠款的金额（正值）。这个"欠款"在银行违约时会减值。所以 ENE 是负向暴露的期望正值。
- PD_A(t) 是银行自身的违约概率，从银行自身的 CDS 曲线 bootstrap 得到（注意：实务中很难有银行"自身"的 CDS 曲线——一般用同评级发行人的 CDS 作为代理，或从债券利差反推）。
- DF(0,t) 是无风险折现因子。

在独立性假设（银行违约独立于衍生品价值）下：

```
DVA = E^Q[DF(0,τ_A) x (1-R_A) x max(-V(τ_A), 0) x 1_{τ_A ≤ T}]
```

**Step 4：推导步骤（不跳步）**

DVA 的推导路径与 CVA 完全对称：

**4.1 DVA 的经济逻辑**：考虑银行 A 和对手方 B 之间的一笔衍生品，在时刻 t 的价值为 V(t)（A 的视角）。

在无违约的世界中，如果 V(t) < 0（A 欠 B 钱），A 需要支付 |V(t)| 给 B。在有 A 违约风险的世界中：如果 A 违约，B 只能收回 R_A x |V(t)|，所以 A 实际只需"支付" R_A x |V(t)|（通过破产程序），比无违约世界少付了 (1-R_A) x |V(t)|。

这个"少付"的金额，对 A 来说是一种收益（A 的负债减值了）。

**4.2 形式化**：

假设违约时间 τ_A 的密度为 f_A(t) = λ_A(t) x Q_A(t)，其中 Q_A(t) = exp(-∫_0^t λ_A(u) du)。

在每个无穷小时间区间 [t, t+dt]：
- 如果 A 还活着（概率 Q_A(t)），A 可能在这个区间违约（概率 λ_A(t) x dt）。
- 如果 A 在这个区间违约，且此时 V(t) < 0，A 的负债减值 = (1-R_A) x |V(t)| = (1-R_A) x max(-V(t), 0)。
- 这个减值的期望现值（折现到 t=0）= DF(0,t) x (1-R_A) x E^Q[max(-V(t), 0) | τ_A = t]。

在独立性假设下：
E^Q[max(-V(t), 0) | τ_A = t] = E^Q[max(-V(t), 0)] = ENE(t)。

所以：
```
DVA = ∫_0^T DF(0,t) x (1-R_A) x ENE(t) x f_A(t) dt
    = (1-R_A) x ∫_0^T DF(0,t) x ENE(t) x dPD_A(t)
```

**4.3 BCVA（Bilateral CVA）——双向信用调整**：

如果同时考虑双方的违约风险，双边 CVA 为：

```
BCVA = CVA - DVA
```

也就是：V_risky = V_riskfree - CVA + DVA。

CVA 扣减价值（对手方可能违约使我受损），DVA 增加价值（我可能违约使我获益——负债减值）。

**Step 5：含义与限制**

**DVA 的金融含义：**

1. DVA 是"负债的公允价值应反映自身信用风险"这一会计原则（IFRS 13 / ASC 820）的直接体现。
2. DVA 和 CVA 的符号相反——这在实际交易中意味着，如果双方的信用质量相当，BCVA 可能接近于 0。
3. DVA 收益是不可对冲的——你不能买自己的 CDS 保护来对冲自己的违约（这有道德风险和法律障碍）。这个"不可对冲"性质是 DVA 争议的核心。

---

### 2.2 DVA 悖论——详细拆解

**悖论陈述：** 当银行的信用质量恶化（CDS spread 扩大），其衍生品负债的公允价值下降，按会计准则，这产生一笔"DVA 收益"，计入当期利润。

**拆解——为什么直觉上是错误的：**

1. **银行在变得更"穷"：** 信用恶化意味着银行的实际融资成本上升，市场认为它违约的概率增加。这在所有实际意义上都是坏消息——融资成本上升、交易对手可能削减敞口、评级下调触发 collateral call。

2. **但利润表在变得更"富"：** 同一事件在利润表中显示为一笔正收益。银行的股东看到了利润增加，但这是由"银行本身变得更危险"这个事实驱动的。

3. **股东不能"花"DVA 收益：** DVA 收益是未实现的、不可对冲的、不能产生现金流的会计调整。它只存在于资产负债表的负债重估中。当银行真的违约时，DVA 就"实现"了——但此时股东已经血本无归。换言之，DVA 是一种你只有在毁灭时才能真正"拿到手"的收益。

**拆解——为什么在逻辑上它是自洽的：**

1. **对称性原则：** 如果你接受 CVA（对手方的信用风险减值我的资产），逻辑一致性要求你也接受 DVA（我的信用风险减值我的负债）。反对 DVA 但支持 CVA 在逻辑上是不对称的。

2. **经济现实：** 如果你发行了 100 元的无担保债券，而你的违约概率上升了，这 100 元的债券在二级市场上的交易价格确实会下跌。新的买家会以更低的价格买入（因为他们面临更高的违约风险）。作为发行人，你已经锁定了融资成本（你按面值 100 元发行，拿到了 100 元现金），但你的剩余负债在市场上的公允价值确实下降了——这个经济现象是真实的。

3. **Merton 模型的类比：** 在 Merton (1974) 的结构化信用模型中，公司权益 = 公司资产的看涨期权。当资产波动率上升（公司变得更"危险"）时，权益价值上升——因为看涨期权的 Vega 是正的。DVA 的"悖论"实际上是同一个机制在公司负债端的表现——只不过在衍生品估值的语境下更加反直觉。

---

### 2.3 监管的态度——Basel III 为什么剔除 DVA

Basel III 明确要求：CVA 的信用风险必须计入监管资本（CVA capital charge），但 DVA 必须从核心一级资本（CET1）中剔除。

**监管立场的原因（不是"监管是错的"或"监管是对的"——而是理解监管的逻辑）：**

1. **保守性原则：** 监管资本的存在目的是吸收损失。DVA 收益在银行真的违约前是无法实现的——它不能在银行需要时吸收损失。而 CVA 损失（对手方违约时银行遭受的损失）是真实的、需要资本来吸收的。

2. **顺周期性担忧：** DVA 在信用恶化时产生收益，在信用改善时产生损失。这意味着在金融危机中（所有人的信用都在恶化），整个银行体系会集体报告 DVA 收益——这在宏观审慎角度上是危险的（它掩盖了危机的严重性）。

3. **可操作性问题：** CVA 可以通过购买 CDS 保护来对冲。DVA 无法被对冲——你不能合法地购买自己的 CDS。无法对冲的风险不应影响监管资本的"吸收损失"能力。

4. **退出价值 vs 持有价值：** 监管资本关心的是银行的"gone concern"价值（如果银行被迫退出，资产在有序处置中值多少钱），而不是"going concern"价值（银行继续经营时的公允价值）。从 gone concern 的角度，DVA 收益在退出时无法实现。

| 维度 | CVA 的监管处理 | DVA 的监管处理 |
|------|--------------|--------------|
| Basel III 资本要求 | 计入 CVA 资本 charge | **从 CET1 中剔除** |
| 可对冲性 | 可通过 CDS 对冲 | 不可对冲 |
| 顺周期性 | 有（信用恶化时 CVA 上升） | 有（信用恶化时 DVA 收益） |
| 退出时能否实现 | 能（对手方违约时的真实损失） | 否（除非银行真的违约） |
| 监管态度 | "这是真风险，必须资本化" | "这是纸上收益，不算资本" |

---

### 2.4 DVA 能否"实现"——退出和 novation 场景

批评者常说 DVA 是"纸上利润"。但有两个场景中，DVA 的某些成分确实可以"实现"：

**场景一：提前终止 / novation**

假设银行 A 有一笔对 B 的负债（从 A 的角度 V < 0）。A 找到 C，提出以"退出价格"将这笔衍生品转让给 C（novation）。退出价格 = V_riskfree - CVA_B（CVA 是 B 的，即从 C 的角度，B 可能违约的风险）。

但 A 自身的风险也会体现在价格中——C 在定价时会问："我和 A 做的这笔交易，A 的信用风险是什么？"如果 A 的信用较差，C 会要求一个 DVA 折扣——即 C 愿意支付的价格是 V_riskfree - CVA_B - DVA_A。

A 在 novation 中实际收到的现金 = 退出价格，其中 DVA_A 部分确实被"实现"了（A 收到的现金少于 V_riskfree - CVA_B 的部分，恰好等于 DVA_A）。

**这个实现**和持有至到期时的 DVA"实现"不同——在 novation 中，A 收到了真实的现金流入减少，这是可以量化的。

**场景二：买入自己的债券**

如果银行以低于面值的价格买回自己发行的债券，差额计入利润——这是 DVA 在债券端的对应物（own credit adjustment on liabilities）。这个收益是实实在在的现金节省。

---

## 3. 具体例子

### 3.1 完整示范：DVA 计算

**场景：** 银行 A 卖出了一份 3 年期利率互换（支付固定、收取浮动）给对手方 B，名义本金 N = 1 亿。

当前市场利率上升，导致从 A 的视角：V ≈ -300 万（A 欠 B 300 万——因为 A 支付固定利率，利率上升意味着固定利率支付的现值下降，但幅度不够抵消散口...简化来说，A 在水下）。

| 参数 | 银行 A（自身） | 对手方 B |
|:---|:---:|:---:|
| CDS spread（5Y） | 150 bp | 100 bp |
| 回收率 R | 40% | 40% |
| 名义本金 | N = 1 亿 | —|

**任务：计算 BCVA = CVA - DVA。**

**解（简化计算，年度网格）：**

**第一步：从 CDS spread 反推风险率和违约概率。**

使用常数风险率近似：λ = s/(1-R)。

```
λ_A = 0.015 / 0.60 = 0.025 = 250 bp  （银行自身）
λ_B = 0.010 / 0.60 = 0.01667 = 166.7 bp  （对手方）
```

逐年违约概率（离散化近似，不考虑折现的精度损失）：

| 年份 | Q_A(t) = e^{-λ_A t} | PD_A(t) = 1 - Q_A(t) | Q_B(t) | PD_B(t) |
|:---:|:---:|:---:|:---:|:---:|
| 1 | 0.9753 | 0.0247 | 0.9835 | 0.0165 |
| 2 | 0.9512 | 0.0488 | 0.9672 | 0.0328 |
| 3 | 0.9277 | 0.0723 | 0.9512 | 0.0488 |

**第二步：EE 和 ENE 的估算（简化——假设互换的暴露随剩余期限线性衰减）。**

近似建模：EE(t) 和 ENE(t) 取决于利率走向和互换的剩余价值。在这个简化中，我们假设 A 始终在水下（V < 0，欠 B 钱），所以 ENE(t) > 0，EE(t) ≈ 0（A 几乎没有正向暴露，因为 A 欠 B 钱）。

更准确地说：因为 A 在水下（V < 0），从 A 的角度 EE = E[max(V, 0)] ≈ 0（因为 V 是负的，max(V, 0) 几乎总是 0），而 ENE = E[max(-V, 0)] > 0。对于 300 万的水下头寸，假设未来利率变动可能使水更深或者浮出水面，但平均而言 ENE 的量级约在 200-400 万之间。

假设 ENE profile（简化为常数，用于演示）：ENE(1) = 350 万，ENE(2) = 250 万，ENE(3) = 150 万。
EE profile：EE ≈ 0（因为 A 整体在水下，正向暴露概率低）。

**第三步：CVA 计算（对手方 B 违约对 A 的损失）。**

由于 A 在水下（V < 0），A 的正向暴露 EE ≈ 0 → **CVA ≈ 0**。

这符合直觉：如果你欠对手方钱，对手方违约对你来说是好事（你的债务被"赖掉"了），而不是风险。

**第四步：DVA 计算（A 自身违约的"收益"）。**

```
DVA = (1-R_A) x Σ DF(0,t_i) x ENE(t_i) x ΔPD_A(i)
```

折现因子（r = 3%）：DF(0,1) = e^{-0.03} = 0.9704, DF(0,2) = e^{-0.06} = 0.9418, DF(0,3) = e^{-0.09} = 0.9139。

| i | t_i | ENE(t_i) (万) | DF | ΔPD_A(i) | DVA 贡献 (万) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | 1 | 350 | 0.9704 | 0.0247 | 0.60 x 350 x 0.9704 x 0.0247 = 5.04 |
| 2 | 2 | 250 | 0.9418 | 0.0241 | 0.60 x 250 x 0.9418 x 0.0241 = 3.40 |
| 3 | 3 | 150 | 0.9139 | 0.0235 | 0.60 x 150 x 0.9139 x 0.0235 = 1.93 |

```
DVA ≈ 5.04 + 3.40 + 1.93 = 10.37 万
```

**第五步：BCVA。**

```
BCVA = CVA - DVA = 0 - 10.37 = -10.37 万
```

V_risky = V_riskfree - CVA + DVA = -300 - 0 + 10.37 = -289.63 万。

A 的负债从 300 万"减值"到了 289.63 万——这 10.37 万的"收益"来自 A 自身的信用风险。

---

### 3.2 你的任务一（fading 变式——信用质量变化）

**场景：** 同样的交易，但银行 A 的 CDS spread 突然从 150 bp 跳升到 500 bp（因为市场担忧 A 的偿付能力）。

**任务：**
1. 重新计算 DVA。
2. DVA 增加了多少？这个增量如何在 A 的利润表中呈现？
3. 假设你是 A 的股东——A 的 CDS 从 150 bp 暴升到 500 bp 是一个好消息还是坏消息？解释你的推理。

<details>
<summary>查看答案</summary>

**1. 重新计算 DVA：**

新的 λ_A = 0.05 / 0.60 = 0.08333 = 833.3 bp。

新的逐年 PD：
| 年份 | Q_A(t) | PD_A(t) | ΔPD_A(i)* |
|:---:|:---:|:---:|:---:|
| 1 | 0.9200 | 0.0800 | 0.0800 |
| 2 | 0.8465 | 0.1535 | 0.0735 |
| 3 | 0.7788 | 0.2212 | 0.0677 |

*ΔPD_A(1) = PD_A(1) - 0 = 0.0800；ΔPD_A(2) = 0.1535 - 0.0800 = 0.0735；ΔPD_A(3) = 0.2212 - 0.1535 = 0.0677。

重新计算 DVA：
| i | ENE(万) | DF | ΔPD_A(i) | 贡献 (万) |
|:---:|:---:|:---:|:---:|:---:|
| 1 | 350 | 0.9704 | 0.0800 | 16.30 |
| 2 | 250 | 0.9418 | 0.0735 | 10.39 |
| 3 | 150 | 0.9139 | 0.0677 | 5.57 |

DVA_new ≈ 32.26 万。

DVA 从 10.37 万增加到 32.26 万——增加了约 21.89 万。

**2. 利润表呈现：** 这 21.89 万的 DVA 增加以"DVA 收益"的形式进入当期损益表（P&L），作为负债公允价值变动的贷方。如果 A 在一个季度内报告这个变化，它会被计入"交易收入"或"公允价值调整"项目中。

**3. 股东的视角——好消息还是坏消息？**

表面上，你收到了 21.89 万的 DVA"利润"——对利润表来说是好消息。

但在现实世界中，CDS 从 150 bp 暴升到 500 bp 意味着：
- A 的融资成本急剧上升（如果 A 需要发行新债，利差远高于以前）。
- A 的交易对手可能削减敞口或要求更多 collateral。
- A 可能面临评级下调，触发更多的 collateral call。
- A 的股价几乎肯定在下跌。

所以，DVA 收益是"坏消息被会计规则包装成了好消息"。聪明的投资者和分析师应该从利润中剔除 DVA 来评估银行的真实经营表现。

**核心教训：** DVA 的一个核心问题是它会在银行状况恶化时创造虚假的"盈利"——这扭曲了利润的信号功能。这也是为什么 Basel III 和很多分析师都选择剔除它。

</details>

---

### 3.3 你的任务二（综合讨论——DVA 是否应被废止）

**讨论问题（没有标准答案，需要形成自己的分析框架）：**

三组立场：
- **立场 A（废止 DVA）：** "DVA 是会计垃圾——它让濒死的银行报告盈利。应该完全废除 DVA，衍生品负债按无风险价值入账。"
- **立场 B（保留 DVA，但剔除出利润/资本）：** "DVA 反映真实的经济现象——负债确实因为自身信用风险而减值。但不应影响资本或核心利润（non-GAAP 剔除）。"
- **立场 C（保留 DVA + 全额计入）：** "对称性原则要求 DVA 和 CVA 被同等对待。如果你接受 CVA 减值资产，你就必须接受 DVA 减值负债。不一致的处理会造成套利空间。"

**任务：** 为每个立场各写一个最强有力的论据，然后给出你自己的判断并说明理由。

<details>
<summary>参考分析框架（非标准答案）</summary>

**立场 A 的最强论据："DVA 破坏了利润信号"**

公司利润的核心功能是向股东和管理层传递关于公司经营状况的信号。当一家银行的 CDS 利差暴升（意味着更大的违约风险）时，DVA 向利润表注入了一笔正收益——利润信号和现实完全相反。这不仅是噪音，更是系统性误导——它使得外部投资者难以判断银行的真实健康状态，也使得内部管理层有了操纵利润的动机（比如故意延缓债务偿还以保持较高的 CDS spread）。

**立场 B 的最强论据："经济现象真实但呈现方式错误"**

当你发行债券时，你锁定的是历史融资成本（利息按发行时的利差支付）。而债券的公允价值变化——特别是由你的信用质量变化驱动的部分——确实会影响"如果你今天要回购这些债券需要花多少钱"。这个经济现象是真实存在的（你可以通过实际回购来"实现"它）。问题不在 DVA 的存在，而在于它被放在了错误的地方——它应该进入 OCI（其他综合收益）而不是进入净利润。这样既保持了财务报告的完整性，又避免了利润信号的污染。

**立场 C 的最强论据："对称性是防止监管套利的唯一方法"**

如果 CVA 能进入定价和资本计算而 DVA 不能，银行会有动机选择性地接纳或拒绝对手方——他们愿意和信用差的对手方交易（因为这产生正 CVA，降低资产价值，...等等不对，CVA 使资产减值）。实际上，不对称处理会扭曲双边交易的定价：如果银行不能计入 DVA，它在具有正 ENE（银行在水下）的交易中会"过度惩罚"自己——因为它只能看到对手方风险（CVA）而看不到自身信用对负债的公允价值影响。这可能导致双边市场流动性的减少。

**个人判断（仅供参考的框架，不代替你自己的思考）：**

我倾向于立场 B——DVA 反映真实经济现象，但不应影响核心利润和监管资本。理由：
1. DVA 确实捕捉了一个真实的经济影响（负债的信用敏感公允价值），在完整的公允价值会计框架下有存在的理由。
2. 但它不应该影响银行的核心经营指标（如 EPS、CET1），因为这些指标的目的不同——EPS 反映经营绩效，CET1 反映吸收损失的能力。
3. 技术上，DVA 可以被单独列报、单独披露、在 non-GAAP 指标中剔除，同时保留在完整的 IFRS/US GAAP 报表中。

</details>

---

## 4. 常见误区

**误区一："DVA 就是 CVA 取个负号——DVA = -CVA。"**

**错误来源：** 看到 BCVA = CVA - DVA 就认为 DVA 和 CVA 只差一个符号。

**实际情况：** DVA 和 CVA 的公式结构对称，但**输入不同**：
- CVA 使用对手方的 PD 和我方的 EE。
- DVA 使用我方的 PD 和我方的 ENE（或对手方的 EE）。
- 两者的量级通常不同——因为双方的信用质量不同、双方的 EE 也不同。

只有当双方完全对称时（相同信用质量、相同头寸但方向相反...但这是同一笔交易从两个方向看，不是同一方），DVA 才等于 CVA。

**核心纠正：** DVA 和 CVA 是结构镜像但不等于简单取反——两者的计算需要各自独立的输入。

---

**误区二："既然 DVA 是对称的，那么对于任何交易，CVA 和 DVA 可以互相抵消——所以 BCVA ≈ 0，不需要操心。"**

**错误来源：** 错误地将"对称性"理解为"抵消"。

**实际情况：** CVA 和 DVA 在绝大多数交易中不会抵消。原因：
1. **信用质量不对称：** 银行（通常评级较高）和对手方（评级各异）的 PD 不同。
2. **暴露不对称：** 一方的 EE 等于另一方的 ENE——但 EE 和 ENE 的量级在没有 Wrong-Way Risk 时可以不同（EE profile 和 ENE profile 的形状不同，取决于头寸方向）。
3. **方向性：** 即使双方的信用质量相同，如果一方的敞口高度不对称（例如一方卖出了一个深度虚值的看跌期权——它的 EE 几乎为零，而对手方有巨大的 EE），CVA 和 DVA 的量级会天差地别。

**核心纠正：** 不能因为 DVA 的存在就假设 BCVA ≈ 0。大多数双边交易的 BCVA 不为零。

---

**误区三："DVA 收益是纯会计利润——没有任何经济实质。"**

**错误来源：** 将 DVA 与"虚假利润"划等号。

**实际情况：** DVA 在某些场景下可以产生真实的经济影响：
1. **债券回购：** 如果银行以低于面值的价格买回自己的债券，差额是真实的现金节省——这与 DVA 在衍生品上的效果类似。
2. **Novation / 提前终止：** 如 §2.4 所述，DVA 影响退出价格。
3. **Close-out 净额结算：** 在 ISDA 协议下的违约 close-out 过程中，DVA 的对应物——对手方因为银行违约而无法收回的部分——会体现在 close-out 金额中。

问题不在于 DVA"是否真实"——它确实反映了公允价值会计框架下的真实经济影响。问题在于：(a) 这个影响对大多数利益相关者来说是反直觉的和误导性的；(b) 它无法被对冲，因此其"价值"在银行正常经营时是不确定的。

---

## 5. 动手任务

用 Python 实现 BCVA 计算和 DVA 悖论演示。

```python
import numpy as np
import matplotlib.pyplot as plt

# ============================================================
# BCVA = CVA - DVA 计算 + "DVA 悖论" 演示
# ============================================================

def compute_bcva(notional, maturity, r, recovery, ee_profile, ene_profile,
                 cds_spreads_bank, cds_spreads_cpty, cds_maturities):
    """
    计算 BCVA = CVA - DVA。

    参数:
        ee_profile: dict {t: ee_value} 从银行的视角，EE(t)
        ene_profile: dict {t: ene_value} 从银行的视角，ENE(t)
        cds_spreads_bank: 银行自身的 CDS spread（从市场或代理曲线）
        cds_spreads_cpty: 对手方的 CDS spread
    """
    n_years = int(maturity)
    times = np.arange(0.5, maturity + 0.01, 1.0)  # 年度中点

    # 常数风险率近似：λ = s / (1-R)
    lam_bank = np.mean(cds_spreads_bank) / (1.0 - recovery)
    lam_cpty = np.mean(cds_spreads_cpty) / (1.0 - recovery)

    # 逐年违约概率
    pd_bank = lambda t: 1.0 - np.exp(-lam_bank * t)
    pd_cpty = lambda t: 1.0 - np.exp(-lam_cpty * t)

    cva = 0.0
    dva = 0.0
    cva_breakdown = []
    dva_breakdown = []

    for i, t in enumerate(times):
        t_prev = times[i-1] if i > 0 else 0.0

        # 区间违约概率
        delta_pd_cpty = pd_cpty(t) - pd_cpty(t_prev)
        delta_pd_bank = pd_bank(t) - pd_bank(t_prev)

        df = np.exp(-r * t)

        # EE 和 ENE（从 profile 取值或插值）
        ee_t = ee_profile.get(t, 0.0)
        ene_t = ene_profile.get(t, 0.0)

        cva_contrib = (1.0 - recovery) * df * ee_t * delta_pd_cpty
        dva_contrib = (1.0 - recovery) * df * ene_t * delta_pd_bank

        cva += cva_contrib
        dva += dva_contrib

        cva_breakdown.append((t, cva_contrib))
        dva_breakdown.append((t, dva_contrib))

    bcva = cva - dva
    return {
        'CVA': cva, 'DVA': dva, 'BCVA': bcva,
        'CVA_breakdown': cva_breakdown,
        'DVA_breakdown': dva_breakdown,
        'lam_bank': lam_bank, 'lam_cpty': lam_cpty,
        'pd_bank_5y': pd_bank(maturity), 'pd_cpty_5y': pd_cpty(maturity)
    }


# ============================================================
# 场景：银行 A 在水下（欠对手方 B）
# ============================================================
notional = 100_000_000  # 1 亿
maturity = 5.0
r = 0.03
recovery = 0.40

# 暴露 profile（银行视角）
# 假设银行在水下：EE ≈ 0（几乎无正向暴露），ENE > 0（有负向暴露）
ee_profile = {0.5: 0.1e6, 1.5: 0.3e6, 2.5: 0.2e6, 3.5: 0.1e6, 4.5: 0.05e6}
ene_profile = {0.5: 3.0e6, 1.5: 4.0e6, 2.5: 3.0e6, 3.5: 2.0e6, 4.5: 1.0e6}

cds_maturities = [1.0, 3.0, 5.0]

print("=" * 65)
print("BCVA 计算与 DVA 悖论演示")
print("=" * 65)
print(f"场景: 银行 A 在水下（MtM < 0，欠对手方 B）")
print()

# ---- 场景 1：正常信用环境 ----
cds_bank_bp_1 = [100, 120, 150]    # 银行 CDS
cds_cpty_bp_1 = [80, 100, 120]     # 对手方 CDS
cds_bank_1 = [s/10000 for s in cds_bank_bp_1]
cds_cpty_1 = [s/10000 for s in cds_cpty_bp_1]

result_1 = compute_bcva(notional, maturity, r, recovery,
                         ee_profile, ene_profile,
                         cds_bank_1, cds_cpty_1, cds_maturities)

print("--- 场景 1：正常信用环境 ---")
print(f"  银行 λ = {result_1['lam_bank']*10000:.1f} bp  |  对手方 λ = {result_1['lam_cpty']*10000:.1f} bp")
print(f"  银行 PD(5Y) = {result_1['pd_bank_5y']*100:.1f}%")
print(f"  对手方 PD(5Y) = {result_1['pd_cpty_5y']*100:.1f}%")
print(f"  CVA = ${result_1['CVA']:,.0f}")
print(f"  DVA = ${result_1['DVA']:,.0f}")
print(f"  BCVA = ${result_1['BCVA']:,.0f}")
print(f"  银行负债公允价值减值: {result_1['DVA']/notional*100:.4f}% of notional")
print()

# ---- 场景 2：银行信用恶化（DVA 悖论触发） ----
cds_bank_bp_2 = [300, 400, 500]    # 银行 CDS 大幅恶化
cds_cpty_bp_2 = [80, 100, 120]     # 对手方 CDS 不变
cds_bank_2 = [s/10000 for s in cds_bank_bp_2]
cds_cpty_2 = [s/10000 for s in cds_cpty_bp_2]

result_2 = compute_bcva(notional, maturity, r, recovery,
                         ee_profile, ene_profile,
                         cds_bank_2, cds_cpty_2, cds_maturities)

print("--- 场景 2：银行信用恶化（"DVA 悖论"） ---")
print(f"  银行 λ = {result_2['lam_bank']*10000:.1f} bp  |  对手方 λ = {result_2['lam_cpty']*10000:.1f} bp")
print(f"  银行 PD(5Y) = {result_2['pd_bank_5y']*100:.1f}%")
print(f"  对手方 PD(5Y) = {result_2['pd_cpty_5y']*100:.1f}%")
print(f"  CVA = ${result_2['CVA']:,.0f}  (不变 — 对手方信用未变)")
print(f"  DVA = ${result_2['DVA']:,.0f}  (增加了 ${result_2['DVA'] - result_1['DVA']:,.0f})")
print(f"  BCVA = ${result_2['BCVA']:,.0f}")
print()

delta_dva = result_2['DVA'] - result_1['DVA']
print(f"  *** DVA 收益 = ${delta_dva:,.0f} ***")
print(f"  这笔'收益'来自银行自身信用恶化——CDS 从 {cds_bank_bp_1[-1]}bp 升至 {cds_bank_bp_2[-1]}bp")
print(f"  银行的真实情况: 信用恶化，融资成本上升")
print(f"  银行的利润表: DVA 收益 +${delta_dva:,.0f}")
print()

# ---- 场景 3：银行信用进一步恶化到极端 ----
cds_bank_bp_3 = [800, 1000, 1200]  # 极端恶化
cds_bank_3 = [s/10000 for s in cds_bank_bp_3]
cds_cpty_3 = [s/10000 for s in cds_cpty_bp_2]

result_3 = compute_bcva(notional, maturity, r, recovery,
                         ee_profile, ene_profile,
                         cds_bank_3, cds_cpty_3, cds_maturities)

print("--- 场景 3：银行信用极端恶化（接近违约） ---")
print(f"  银行 λ = {result_3['lam_bank']*10000:.1f} bp")
print(f"  银行 PD(5Y) = {result_3['pd_bank_5y']*100:.1f}%")
print(f"  DVA = ${result_3['DVA']:,.0f}")
print(f"  BCVA = ${result_3['BCVA']:,.0f}")
print()

# ============================================================
# 可视化
# ============================================================
fig, axes = plt.subplots(2, 3, figsize=(16, 10))

scenarios = [
    ('正常信用', result_1, cds_bank_bp_1, 'green'),
    ('信用恶化', result_2, cds_bank_bp_2, 'orange'),
    ('极端恶化', result_3, cds_bank_bp_3, 'red'),
]

# 1. DVA 逐年贡献对比
ax = axes[0, 0]
times_dva = [d[0] for d in result_1['DVA_breakdown']]
for label, res, cds, color in scenarios:
    dva_contribs = [d[1]/1e3 for d in res['DVA_breakdown']]
    ax.plot(times_dva, dva_contribs, 'o-', color=color, label=f'{label} (CDS: {cds[-1]}bp)', linewidth=2)
ax.set_xlabel('Time (years)')
ax.set_ylabel('DVA Contribution (千美元)')
ax.set_title('DVA 逐年贡献对比')
ax.legend(fontsize=8)
ax.grid(True, alpha=0.3)

# 2. CVA vs DVA 堆叠
ax = axes[0, 1]
x = np.arange(3)
width = 0.3
cvas = [result_1['CVA']/1e3, result_2['CVA']/1e3, result_3['CVA']/1e3]
dvas = [result_1['DVA']/1e3, result_2['DVA']/1e3, result_3['DVA']/1e3]
ax.bar(x - width/2, cvas, width, label='CVA', color='blue', alpha=0.7)
ax.bar(x - width/2, [-d for d in dvas], width, label='-DVA', color='red', alpha=0.7)
ax.bar(x + width/2, [c - d for c, d in zip(cvas, dvas)], width, label='BCVA', color='purple', alpha=0.7)
ax.set_xticks(x)
ax.set_xticklabels(['正常', '恶化', '极端'])
ax.set_ylabel('Value (千美元)')
ax.set_title('CVA / -DVA / BCVA 对比')
ax.legend(fontsize=8)
ax.grid(True, alpha=0.3)
ax.axhline(y=0, color='gray', linestyle=':', alpha=0.5)

# 3. DVA 对 PD 的敏感度
ax = axes[0, 2]
pd_range = np.linspace(0.01, 0.50, 50)
dva_sensitivity = []
avg_ene = np.mean(list(ene_profile.values()))
for pd in pd_range:
    lam = -np.log(1 - pd) / maturity
    dva_approx = (1 - recovery) * avg_ene * pd * np.exp(-r * maturity/2)
    dva_sensitivity.append(dva_approx / 1e3)
ax.plot(pd_range * 100, dva_sensitivity, 'b-', linewidth=2)
ax.set_xlabel('Bank PD (% )')
ax.set_ylabel('DVA (千美元)')
ax.set_title(f'DVA 对银行 PD 的敏感度')
ax.grid(True, alpha=0.3)

# 4. 悖论可视化：信用恶化与"收益"
ax = axes[1, 0]
cds_values = [150, 300, 500, 800, 1200]
dva_values = []
for cds_bp in cds_values:
    cds = cds_bp / 10000
    lam = cds / (1 - recovery)
    pd_5y = 1 - np.exp(-lam * maturity)
    dva_est = (1 - recovery) * avg_ene * pd_5y * np.exp(-r * maturity/2)
    dva_values.append(dva_est / 1e3)

color_map = ['green', 'yellowgreen', 'orange', 'darkorange', 'red']
ax.scatter(cds_values, dva_values, c=color_map, s=100, edgecolors='black', zorder=5)
ax.plot(cds_values, dva_values, '--', color='gray', alpha=0.5)
for cds, dva_v in zip(cds_values, dva_values):
    ax.annotate(f'{cds}bp', (cds, dva_v), textcoords="offset points", xytext=(0, 10), fontsize=8, ha='center')
ax.set_xlabel('Bank CDS Spread (bp)')
ax.set_ylabel('DVA (千美元)')
ax.set_title('DVA 悖论: 信用越差 → "收益"越高')
ax.grid(True, alpha=0.3)

# 5. BCVA vs 信用利差
ax = axes[1, 1]
cpty_cds_fixed = 100
bank_cds_range = np.linspace(50, 600, 50)
bcva_range = []
for bank_cds in bank_cds_range:
    lam_b = (bank_cds/10000) / (1-recovery)
    lam_c = (cpty_cds_fixed/10000) / (1-recovery)
    pd_b = 1 - np.exp(-lam_b * maturity)
    pd_c = 1 - np.exp(-lam_c * maturity)
    avg_ee = np.mean(list(ee_profile.values()))
    cva_est = (1-recovery) * avg_ee * pd_c * np.exp(-r * maturity/2)
    dva_est = (1-recovery) * avg_ene * pd_b * np.exp(-r * maturity/2)
    bcva_range.append((cva_est - dva_est) / 1e3)

ax.plot(bank_cds_range, bcva_range, 'purple', linewidth=2)
ax.axhline(y=0, color='gray', linestyle=':', alpha=0.5)
ax.set_xlabel('Bank CDS Spread (bp)')
ax.set_ylabel('BCVA (千美元)')
ax.set_title(f'BCVA vs Bank CDS (对手方CDS={cpty_cds_fixed}bp)')
ax.grid(True, alpha=0.3)

# 6. ENE Profile
ax = axes[1, 2]
t_vals = list(ene_profile.keys())
e_vals = [ene_profile[t]/1e6 for t in t_vals]
ee_vals_small = [ee_profile[t]/1e6 for t in t_vals]
ax.fill_between(t_vals, 0, e_vals, alpha=0.3, color='orange', label='ENE')
ax.plot(t_vals, e_vals, 'o-', color='red', linewidth=2, label='ENE (银行欠款暴露)')
ax.plot(t_vals, ee_vals_small, 's--', color='blue', linewidth=2, label='EE (正向暴露, 几乎为0)')
ax.set_xlabel('Time (years)')
ax.set_ylabel('Exposure (百万美元)')
ax.set_title('银行视角的 EE 与 ENE Profile\n(银行在水下)')
ax.legend(fontsize=8)
ax.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('dva_paradox_demo.png', dpi=150, bbox_inches='tight')
plt.show()

# ============================================================
# 关键结论总结
# ============================================================
print("=" * 65)
print("DVA 关键结论")
print("=" * 65)
print("1. DVA 是 CVA 的镜像——结构对称、输入不同")
print("2. DVA 悖论：银行信用恶化 → DVA 收益 → 利润增加")
print("   这是会计规则对经济现实的反直觉反映")
print("3. Basel III 从监管资本中剔除 DVA——认为它不可对冲、")
print("   不可用于吸收损失、具有顺周期性")
print("4. BCVA = CVA - DVA —— 双边信用调整")
print("5. DVA 在某些场景下可以'实现'(novation/债券回购)")
print("   但在正常经营中，DVA 收益是无法转化为现金的")
print("6. 分析师和投资者应该从核心利润中剔除 DVA")
print("   才能看到银行的真实经营表现")
```

---

## 6. 本节验收

完成本节前，确认能回答：

1. 能写出 DVA 的离散化公式，解释 ENE(t)、PD_A(t)、R_A 各自的含义和来源。
2. 能用自己的话描述 DVA 悖论——为什么信用恶化会产生"利润"——并给出支持和反对将 DVA 计入利润的理由。
3. 能解释 Basel III 从资本中剔除 DVA 的四个原因（保守性、顺周期性、不可对冲性、gone concern 视角）。
4. 能在给定 EE/ENE profile 和双方 CDS 曲线的情况下，手算 BCVA。
5. 能举例说明 DVA 在什么场景下可以"实现"，在什么场景下只是"纸面利润"。
6. 能分析：如果你是一家银行的 CEO，当你的 CFO 告诉你"本季度的利润中有 5000 万的 DVA 收益"时，你应该高兴还是担忧？

若无法完成：
- 问题 1 → §2.1 Step 3-4（DVA 公式推导）
- 问题 2 → §2.2（DVA 悖论拆解）+ §3.3（讨论题）
- 问题 3 → §2.3（Basel III 监管态度）
- 问题 4 → §3.1（BCVA 计算完整示范）
- 问题 5 → §2.4（DVA 能否"实现"）
- 问题 6 → §3.2（任务一——信用质量变化分析）

---

## 7. 自测题

**题 1（概念）**：如果一家银行的 CDS spread 从 100 bp 下降到 50 bp，它的 DVA 会如何变化？这个变化在利润表中如何呈现？

<details>
<summary>查看答案</summary>

CDS spread 下降 → λ 下降 → PD_A(t) 下降 → DVA 下降（负债减值减少）。

在利润表中，这表现为 DVA 损失（负债的重估值上升）。银行的利润因此减少。

**金融直觉：** 银行的信用改善了（CDS spread 从 100 bp 降到 50 bp，市场认为违约风险降低了）→ 银行的负债变得更"值钱"了（因为银行违约的概率降低，对手方更有信心收到全额付款）→ 负债的重估值上升（负债公允价值增加）→ 对银行来说，负债增加 = 损失。

这与直觉一致：信用改善 → 利润受到"惩罚"（DVA 损失）；信用恶化 → 利润得到"奖励"（DVA 收益）。这就是 DVA 的反直觉之处。

</details>

**题 2（推导）**：证明在双方信用质量完全相同、头寸完全对称（V_A = -V_B，EE_A = ENE_B，ENE_A = EE_B）时，BCVA = 0。

<details>
<summary>查看答案</summary>

**条件：** 银行 A 和对手方 B 信用相同（λ_A = λ_B = λ，R_A = R_B = R），头寸对称。

CVA_A（从 A 的角度）= (1-R) x ∫ DF x EE_A(t) x dPD_A(t)，其中 PD_A 是 B 的违约概率（但因为双方信用相同，PD_A = PD_B = PD）。

因为 λ_A = λ_B → PD(t) 相同 → dPD_A(t) = dPD_B(t) = dPD(t)。

DVA_A（从 A 的角度）= (1-R) x ∫ DF x ENE_A(t) x dPD_B(t)。

因为头寸对称：EE_A(t) = ENE_B(t) 且 ENE_A(t) = EE_B(t)。但注意，这里的 dPD_B(t) 是从 A 的角度——这是 A 自身的违约概率。因为在对称条件下，A 的 PD = B 的 PD，所以用的是同一套 PD。

BCVA_A = CVA_A - DVA_A = (1-R) x ∫ DF x [EE_A(t) - ENE_A(t)] x dPD(t)

EE_A(t) 和 ENE_A(t) 不一定相等——A 头寸的方向不同。但如果 A 和 B 是同一笔交易的两方，一方的 EE = 另一方的 ENE。在完全对称的假设下（比如交易在起始时对双方都是 at-the-money，且双方有对称的暴露 profile），EE_A(t) ≈ ENE_A(t) → BCVA ≈ 0。

但这是极度理想化的情况。更一般地说：即使双方信用相同，BCVA 通常不为 0——因为 EE profile 和 ENE profile 的形状取决于头寸方向和未来市场分布的"偏度"。

</details>

**题 3（综合讨论）**：你是一家对冲基金的合伙人。你持有一家欧洲银行的 5 年期次级债券，面值 1000 万。这家银行的 CDS spread 从 200 bp 扩大到 600 bp（欧债危机）。银行的 CFO 在财报电话会议上自豪地报告了 5 亿欧元的 DVA 收益。你应该：(a) 感到安心，因为银行在赚钱；(b) 感到愤怒，因为银行在粉饰太平；(c) 感到无所谓，因为 DVA 只是会计调整，与你持有的次级债券无关？请论证你的答案。

<details>
<summary>查看答案</summary>

最佳答案是 **(b) 感到愤怒（或不信任），同时 (c) 有一定的合理性，但需要更细致的分析。**

**为什么不是 (a)：** 银行的 CDS spread 从 200 bp 扩大到 600 bp——这意味着市场认为银行的违约风险大幅上升（5 年违约概率在 R=40% 下从约 16% 上升到约 39%）。作为一个次级债券持有人，你是银行的无担保债权人——违约风险的上升对你来说是**坏消息**（你的债券的市场价值下跌了）。银行说"DVA 收益 5 亿"是在告诉你"因为我们违约的风险增加了，我们的负债减值了，所以我们'赚了'5 亿"——而你的债券之所以贬值，正是因为同样的原因（银行的违约风险增加了）。银行的"利润"恰恰是你的损失的另一面。

**为什么与 (c) 有关：** DVA 本身不直接影响你作为债券持有人的地位的现金流——你的次级债券的票息支付和本金偿付取决于银行是否真的违约，而非银行如何记账。DVA 收益不会减少银行的偿付能力（它只是账面收入，不是现金流入）。但从信息角度：银行选择将 DVA 收益作为利润的核心组成部分来强调，可能表明管理层在"管理"盈利数字而不是诚实面对信用恶化。

**实务观点：** 成熟的债券投资者会从银行的利润中剔除 DVA 来评估真实的经营表现。如果你看到一个银行的"净利润"中有很大比例来自 DVA，你应该打一个折扣——这些利润是不可持续的、不可对冲的，在真正的危机来临时会瞬间消失（当银行真的接近违约时，DVA 收益无法挽救它）。

</details>

---

## 8. 后续连接

- **XA01-L3（FVA/KVA/MVA）：** DVA 和 FVA 的互动——funding valuation adjustment 是否应包含自身的信用风险成分（所谓的"FVA 中的 DVA"争议）。这是 XVAs 之间最复杂的交叉点之一。
- **XA01-L4（动手计算 CVA）：** 在 L4 中你将实现完整的 CVA 计算——L2 的 DVA 可以自然地加入 BCVA 计算，只要你有自身的 CDS 曲线和 ENE profile。
- **CD（衍生品对冲方案）：** CVA desk 主要管理 CVA 风险（对冲对手方信用风险）——DVA 留给银行的 treasury/funding desk 管理，因为它和银行的整体融资策略有关。
- **与 IFRS 13 / US GAAP 的连接：** DVA 是公允价值会计的直接产物。了解会计标准的要求和它的逻辑，有助于在"会计规则的输出"和"经济现实"之间做出区分。
- **与信用风险管理（VC CB01/CB02）的连接：** 银行如何判断和量化自己的违约概率——这是 DVA 计算中"自身 PD"的来源。银行需要自我评估信用质量（这是一个独特的挑战）。

---

## 9. 来源 / 核验

| 事实 | 来源类型 | 核验日期 | 失效条件 |
|------|---------|---------|---------|
| DVA 定义与对称性 | Gregory (2010). *Counterparty Credit Risk*, Ch.11 | 无需核验（经典文献） | — |
| BCVA = CVA - DVA | Gregory Ch.11; Hull §24.4 | 无需核验 | — |
| DVA 悖论与行业讨论 | JPMorgan 2011 Q3 earnings call; IASB/FASB DVA debate documents | 2026-07 | 会计准则更新可能改变处理方式 |
| Basel III DVA 剔除 | Basel III: Finalising post-crisis reforms (2017), §CAP50 | 2026-07 | 监管框架更新 |
| IFRS 13 公允价值与 own credit risk | IFRS 13 §B4-B18 | 2026-07 | 会计标准更新 |
| DVA 在 novation 中的实现 | ISDA Novation Protocol; market practice | 2026-07 | 市场惯例变化 |
| 结构化信用模型与 DVA | Merton (1974). "On the Pricing of Corporate Debt" | 无需核验 | — |
| 数值示例 | 教学构造 | 2026-07 | — |
