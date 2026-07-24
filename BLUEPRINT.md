# Derivatives-Courses · 课程蓝图

> 10 门 / 约 51 节 · 3 Phase · 4 个课程族
>
> **设计原则**：每 Phase 产出可独立验收的能力闭环；数学+代码+直觉三部曲；每一个衍生品从 payoff 图开始；卖方视角与买方视角并重。

---

## 总体设计原则

1. **Phase = 能力高原**：每个 Phase 毕业时学生拥有一项完整能力
2. **数学 + 代码 + 直觉三部曲**：每条重要结论都经过"数学推导 → Python实现 → 金融直觉检验"三道工序
3. **Payoff 图是起点**：任何一个衍生品或产品，第一件事是画出它的 payoff 图——没有图之前不讨论定价
4. **卖方与买方并重**：买方看决策（这个产品适合我吗），卖方看工程（我怎么定价、怎么对冲、成本多少）
5. **与 QC/WC 体系对齐**：文件结构、命名规范、质量标准继承 Quant-Courses 和 Wealth-Courses 的成熟体系
6. **代码不是演示——是交付**：每门课至少含一个完整的 Python notebook 实现，不是教学伪代码

---

## 课程代码体系

| 代码 | 族 | 含义 | Phase |
|------|----|------|-------|
| DV | Derivatives | 衍生品 | A, B |
| FN | Financial Numerics | 数值方法 | C |
| XA | XVA | 估值调整 | C |
| CD | Capstone Derivatives | 收口：衍生品对冲方案 | C |

编号规则：同族内按依赖顺序递增。跨族编号不保证连续。

---

## Phase A：期权地基（3 门 / 约 17 节）

> **毕业能力**：能对一个期权组合进行 Greeks 分析，设计并执行 delta-gamma hedge。
> **Capstone**：期权组合 Greeks 暴露分析与对冲方案（不独立成课，由 DV02-L5 和 DV03-L6 联合构成）。
> **硬前置**：Quant-Courses MQ01-MQ02 的概率统计和线性代数基础（或等价数学背景）。

---

### DV01 · 期权理论基础（6 节）

**定位**：从 payoff 图出发，逐步建立期权定价的完整直觉。不要求随机微积分前置——用二叉树建立离散直觉，再过渡到 Black-Scholes 的连续极限。

**前置**：MQ01（概率统计直觉）、MQ02（量化建模数学）或等价基础
**后续**：DV02、DV03、DV06、DV07

| # | 标题 | 核心 | 类型 |
|---|------|------|------|
| L1 | 期权的 payoff 图：Call/Put 的四个基本位置 | 买入 Call（看大涨）、卖出 Call（看不涨）、买入 Put（看大跌）、卖出 Put（看不跌）——四张 payoff 图，四种对市场的看法，四种风险结构。有限损失 vs 无限损失、有限收益 vs 无限收益——这些概念不是术语，是 payoff 图上的几何形状 | 概念 |
| L2 | 期权定价的直觉：一阶段二叉树 | 无套利定价的逻辑起点——用股票和债券复制一个 Call 的 payoff。风险中性概率的第一次出现：不是"投资者真的不关心风险"，而是"在复制组合成立的前提下，定价等价于用另一组概率求期望" | 数学推导 |
| L3 | Black-Scholes 推导：从二叉树到连续时间 | 多阶段二叉树取极限——每一步的对冲、中央极限定理的介入、正态分布的出现。BS 公式每一个项从哪里来：`S*N(d1)` 是"持有多少股"，`K*e^(-rT)*N(d2)` 是"借了多少钱" | 数学推导 |
| L4 | 风险中性定价：改变概率测度的直觉 | 为什么可以用无风险利率折现？不是"假设投资者风险中性"——是经过对冲后，标的的漂移率从 μ 变成了 r，定价方程不依赖 μ。测度变换就是"换一个角度看同一个随机过程" | 概念+数学 |
| L5 | 鞅与 Girsanov 定理（直觉层面） | 不深入测度论。直觉：鞅 = "公平游戏"——未来的期望值等于当前值。Girsanov = "改变漂移，保持波动"——这正是从真实世界换到风险中性世界做的事 | 概念 |
| L6 | 动手：用 Python 实现 BS 定价 | 逐行实现 BS 公式，理解 d1/d2、N() 的数值计算（用 scipy.stats.norm.cdf）、每一步的金融含义。不是调 `py_vollib` ——是手写每一个中间变量，print 出来，对照着 L3 的理论理解 | 代码 |

**交付物**：Python BS 定价器 notebook，支持 Call/Put、可调参数（S, K, T, r, σ），输出 price + d1 + d2 + N(d1) + N(d2)。
**验收标准**：能与 Bloomberg/公开数据源的期权价格对照（允许 BS 假设与市场的系统偏差）。

---

### DV02 · Greeks 体系（5 节）

**定位**：Greeks 不是"希腊字母表"——是期权风险的语言。每个 Greek 回答一个问题："什么变了，我的仓位会怎样。"

**前置**：DV01
**后续**：DV03、DV06、DV07

| # | 标题 | 核心 | 类型 |
|---|------|------|------|
| L1 | Delta：方向性风险 | Delta 是 payoff 图的斜率。Delta hedging：持有一个期权，卖出 Delta 份标的——这个组合在局部是"无方向"的。离散 hedging vs 连续 hedging 的差距——每天调一次和理论上瞬间调整的 PnL 分布完全不同 | 数学推导 |
| L2 | Gamma：Delta 的变化速度 | Gamma 是 payoff 曲线的曲率。为什么 Gamma 是 option trader 最重要的 Greek——high Gamma 意味着标的每动一下，你的 Delta 就变了，你就要调仓位。Long Gamma = 标的波动你赚钱，但你要为这个 Gamma 付 Theta | 数学推导 |
| L3 | Vega：波动率敏感度 | Vega 是期权价格对波动率的偏导。为什么 Vega 最大在 ATM 附近——直觉：ATM 期权对波动率最敏感，因为标的稍微多动一点就可能从"不值钱"变成"值钱"；深度 ITM/OTM 对波动率已经不太敏感 | 数学推导 |
| L4 | Theta：时间衰减 | Theta 与 Gamma 的跷跷板关系：从 BS PDE 推导 `Θ + ½σ²S²Γ + rSΔ - rV = 0`。Long Gamma 就是 Short Theta——你为"标的波动能赚钱"这个权利付出的代价就是每天的时间衰减 | 数学推导 |
| L5 | 动手：计算一个期权组合的 Greeks 暴露并设计 delta-gamma hedge | 给定一个含多个期权（不同 strike、不同到期日）的组合，计算组合 Delta/Gamma/Vega/Theta。设计对冲：用标的做 delta hedge、用另一个期权做 gamma hedge。模拟第二天在不同标的变动幅度下的 PnL | 代码 |

**交付物**：Greeks 分析 notebook + 对冲方案，含组合 Greeks 矩阵、对冲工具选择、对冲后 PnL 模拟（Monte Carlo 1000 条路径，1 天 horizon）。
**验收标准**：Delta-gamma hedge 后组合的 1 天 PnL 标准差应显著小于未对冲组合。

---

### DV03 · 波动率（6 节）

**定位**：波动率不是 BS 公式里的一个参数——它是一个市场。从历史到隐含，从微笑到曲面，理解波动率是理解期权市场的钥匙。

**前置**：DV01（BS 公式）、DV02（Vega 概念）
**后续**：DV04（利率模型中的波动率）、DV07（结构化产品对冲中的 Vega hedge）、CD（Vega 对冲工具选择）

| # | 标题 | 核心 | 类型 |
|---|------|------|------|
| L1 | 历史波动率 vs 隐含波动率 | 一个向后看（已实现），一个向前看（市场预期）——它们为什么不同？HV 是统计量，IV 是市场出清价格。两者的差（Volatility Risk Premium）本身就是交易信号——大部分时间 IV > HV，卖出波动率赚这个溢价，但肥尾事件来的时候你会输掉之前赚的所有 | 概念 |
| L2 | 波动率微笑 | 1987 年之前 BS 假设波动率恒定——87 年股灾之后，市场永远记住了：OTM Put 的 IV 显著高于 ATM 和 OTM Call。解释：Crashophobia（市场对暴跌的恐惧被定价进 OTM Put）、杠杆效应（股票跌→杠杆率升→波动率升） | 概念+数学 |
| L3 | 波动率曲面 | 三维看波动率——X 轴是 strike（微笑/偏度），Y 轴是期限（term structure），Z 轴是 IV。理解每个维度的驱动因素：短期曲面更陡（事件风险聚集在近期），长期曲面更平（均值回复） | 概念 |
| L4 | VIX：构造、交易、VIX futures 的升水结构 | VIX 是 SPX 30 天期权的加权 IV——从 CBOE 的公式推导 VIX 计算。VIX futures 长期处于 contango（升水）：因为卖出波动率的人要求溢价。这导致 VIX ETF/ETN（如 VXX）因 roll cost 持续衰减——这是一个结构性特征，不是"VIX 不准" | 概念+数学 |
| L5 | 方差互换与波动率交易 | 方差互换（Variance Swap）——payoff = 实现方差 − 行权方差，为什么它能用一篮子不同 strike 的期权静态复制（log contract 的逻辑）；波动率风险溢价的系统性交易——卖方差互换/卖跨式长期赚取 IV>HV 的溢价，但肥尾事件的代价（2018 年 2 月 XIV 清盘）；Dispersion trading——卖指数波动率+买成分股波动率，本质是在交易隐含相关性。这一节把 L1 的"IV > HV"观察变成可执行的仓位，也是 CD 对冲方案中 Vega 对冲工具的来源 | 概念+数学 |
| L6 | 动手：从期权价格提取波动率曲面 | 给定一组 SPX 期权市场报价（不同 strike、不同到期日），用 Python 反推每个期权的 IV（Newton-Raphson），绘制：①微笑曲线（固定到期日，横轴 strike）、②期限结构（固定 delta，横轴 TTM）、③三维曲面。标注哪些区域的 IV 是 interpolated、哪些是直接市场报价。附加：用提取的曲面数据静态复制一个 30 天方差互换，计算其公允行权方差 | 代码 |

**交付物**：波动率曲面提取 notebook，含 IV 反推算法、微笑曲线图、期限结构图、三维曲面图 + 套利条件检查（butterfly spread 非负、calendar spread 合理）+ 30 天方差互换的静态复制计算。
**验收标准**：曲面无静态套利机会（butterfly arbitrage 和 calendar arbitrage 检查通过）；方差互换的复制权重与 1/K² 加权的理论形态一致。

---

## Phase B：衍生品谱系（4 门 / 约 20 节）

> **毕业能力**：能拆解任何一个结构化产品，理解其 payoff 构造、内嵌期权和风险。
> **Capstone**：结构化产品的完整拆解报告（DV07-L6 兼具 Capstone 功能）。

---

### DV04 · 利率衍生品（5 节）

**定位**：利率是最大的资产类别。IRS、Swaption、Cap/Floor——这些不是"固定收益"的边角料，是利率市场的核心工具。

**前置**：DV01（BS 框架）、DV03（波动率概念）
**后续**：XA01（CVA 计算需要 IRS）

| # | 标题 | 核心 | 类型 |
|---|------|------|------|
| L1 | IRS（利率互换）：固定 vs 浮动，定价与使用 | 互换的本质是两组现金流的交换——固定端是一组固定票息的债券，浮动端是一组浮动票息的债券。从零息曲线 bootstrap 出 discount factor，再计算 par swap rate。IRS 不是"赌利率方向"——企业用它把浮动利率贷款转固定，锁住融资成本 | 概念+数学 |
| L2 | Swaption：期权上的 IRS | 支付方 Swaption（有权进入一个 pay-fixed IRS）和接收方 Swaption（有权进入一个 receive-fixed IRS）。Black's model 的应用：把 forward swap rate 当做对数正态变量。但为什么需要更复杂的模型？因为利率有 term structure 和 mean reversion——Black's model 忽略这些 | 数学推导 |
| L3 | Cap/Floor：利率的上限与下限保险 | Cap 是多个 Caplet（每个计息期的利率期权）的组合——每个 Caplet 可以视为对 forward rate 的 call option。Floor 的对称逻辑。Cap/Floor 平价关系：Cap - Floor = Swap | 数学推导 |
| L4 | 利率模型：Hull-White、SABR | 为什么 BS/Black 直接用不了？利率的三个特点：均值回复（利率不会无限涨或跌）、整条曲线（不是单一标的）、波动率微笑。Hull-White：均值回复 + 时变参数 + 解析解。SABR：随机波动率 + CEV 过程 + 对波动率微笑的最佳拟合。模型选择的 trade-off：解析解 vs 精度 vs 校准速度 | 概念+数学 |
| L5 | 动手：定价一个利率衍生品组合 | 构建零息曲线（从 deposit + FRA + swap 报价 bootstrap），用 Hull-White 模型校准（fit to swaption 市场报价），定价一个含 IRS + Cap 的组合。输出各成分的 PV01（每个 tenor 点移动 1bp 的 PV 变化） | 代码 |

**交付物**：利率衍生品定价 notebook，含零息曲线 bootstrap、Hull-White 校准、组合定价 + PV01 风险报告。
**验收标准**：零息曲线可复现市场标准的 discount factor；Hull-White 校准后 pricing error 在合理范围。

---

### DV05 · 信用衍生品（5 节）

**定位**：CDS 改变了信用市场——信用风险本身成为一个可交易资产。也改变了 2008。理解 CDS 不是要交易它，是要理解"风险可以被剥离、定价、和交易"这个现代金融的核心逻辑。

> **边界**：本课讲信用衍生品的定价数学与结构。信用市场的宏观视角（利差周期、评级迁移、证券化的市场结构与历史教训）见 Macro-Courses FI02/FI03；单个发行人的信用分析（违约概率、回收率、Covenant）见 Value-Courses CB01。

**前置**：DV01（衍生品定价框架）
**后续**：XA01（CVA 需要 CDS 曲线）

| # | 标题 | 核心 | 类型 |
|---|------|------|------|
| L1 | CDS 定价：信用利差、风险率、回收率 | CDS 的现金流：买方每季度支付 premium（coupon），如果 reference entity 违约，卖方赔付面值-回收值。定价逻辑：premium leg 的 PV = protection leg 的 PV。从 CDS spread 反推风险率（hazard rate），理解"风险中性违约概率 ≠ 真实违约概率" | 概念+数学 |
| L2 | CDS 指数（CDX/iTraxx） | 交易信用市场的方式——购买一个 CDS 篮子比购买单个 CDS 更高效。指数的构造（equally weighted）、滚动（每半年发行新 series）、coupon 标准化。为什么指数 spread ≠ 成分 CDS spread 的加权平均——相关性效应 | 概念 |
| L3 | CDO 分层与信用相关性 | CDO 把一篮子信用风险切片：Equity（最先吸收损失，收益最高）、Mezzanine（中间层）、Senior（最后被触及，评级最高）。分层的核心参数是信用相关性——相关性高时 equity 层风险降低（损失更集中，equity 更可能被穿透但 senior 更安全）。Gaussian Copula：用单一参数（correlation）描述所有标的之间的依赖结构——简洁但致命 | 数学推导 |
| L4 | 2008 危机中的信用衍生品：复盘 | 不是"衍生品有问题"——是模型假设（相关性不变、流动性无限、房价永远涨）在市场压力下同时失效。关键是：当市场最需要定价和避险的时候，模型告诉你的数字最没有意义。这一课的目的是建立对模型的"健康不信任" | 概念+历史 |
| L5 | 动手：分析一个 CDO 的瀑布结构 | 给定一个简化的 CDO（10 个 reference entity、recovery rate 40%、各层 attachment/detachment point），模拟不同违约数量下的各层损失。计算各层的期望损失和 breakeven spread。加入相关性分析：改变 pair-wise correlation，观察各层期望损失的变化 | 代码 |

**交付物**：CDO 瀑布分析 notebook，含现金流 waterfall 结构、各层期望损失、相关性敏感性分析。
**验收标准**：现金流 waterfall 逻辑正确；相关性对各层影响的定性方向正确（higher correlation → equity safer, senior riskier）。

---

### DV06 · 奇异期权（4 节）

**定位**：不是"奇怪"——是"路径依赖"或"payoff 不连续"。这些期权的定价和 hedging 挑战是衍生品工程的核心课题。

**前置**：DV01、DV02
**后续**：DV07（结构化产品大量使用奇异期权）

| # | 标题 | 核心 | 类型 |
|---|------|------|------|
| L1 | Barrier 期权：敲入/敲出的定价和 hedging | Knock-in 和 Knock-out 的 payoff 依赖于价格路径是否触碰到某个障碍 H。定价方法：用反射原理推导 barrier 期权的解析解（BS 框架下的 barrier 调整项）。Hedging 的挑战：当标的价格接近 barrier 时，Delta 会剧烈变化——你需要在 barrier 附近大量交易，但越是接近 barrier，流动性可能越差 | 数学推导 |
| L2 | Digital/Binary 期权：不连续的 payoff | 到期日 payoff 形态：标的 > K 就付 1 元（Cash-or-Nothing），否则 0。这个二元的 payoff 函数在 strike 处有一个跳跃——导致 Delta 在到期日附近趋近无穷（一个狄拉克 δ 函数）。Gamma 在 strike 附近剧烈震荡，无法用标的持续对冲。这就是为什么 Binary 是 hedging 的噩梦 | 数学推导 |
| L3 | Asian/Lookback 期权：路径依赖的定价技术 | Asian：payoff 依赖于标的在存续期内的均价——降低了到期日的操纵风险，但定价需要处理"均值的分布"（不再是简单的对数正态）。Lookback：payoff 依赖于存续期内标的的最高/最低价——"如果我能完美择时"——但这个期权的价格反映了这个权利的昂贵 | 数学推导 |
| L4 | Cliquet 与其他结构化常用奇异期权 | Cliquet（棘轮期权）：在每个重置日锁定前一段的收益并开启新一段——每一段是一个 forward-start option。这是结构化产品中最常见的嵌入期权——"每年保底 3%、收益锁定"。理解它的 Greeks 需要理解 forward-start 的时间衰减模式——不是简单的 Theta | 概念+数学 |

**交付物**：奇异期权定价 notebook，含 Barrier（解析解 + Monte Carlo 对照）、Digital（Delta 收敛分析）、Asian（Monte Carlo + 控制变量法）。
**验收标准**：Barrier 期权的 Monte Carlo 定价收敛到解析解（given enough paths）；Digital 的 Delta 在临近到期时表现出预期的极端行为。

---

### DV07 · 结构化产品构造（6 节）

**定位**：结构化产品是衍生品的"应用层"——把期权打包进一个产品，卖给需要特定 payoff 的人。这一门课从构造者和对冲者的视角看这些产品。**与 WC 的 PA04（买方视角）形成完整闭环。**

**前置**：DV01、DV02（Greeks）、DV06（奇异期权，特别是 Barrier 和 Cliquet）
**后续**：CD（Capstone 对冲方案）

| # | 标题 | 核心 | 类型 |
|---|------|------|------|
| L1 | 结构化产品的构造逻辑 | 从买方视角到卖方视角的翻转——买方看到的是"到期我能拿多少"，卖方看到的是"我卖出了什么期权组合、净 Greeks 是什么、对冲成本多少"。构造的两种基本路径：保本型（零息债+期权）和收益增强型（卖出期权换取coupon） | 概念 |
| L2 | 雪球产品：拆解 | 一张雪球条款：挂钩中证 500、敲入价 70%、年化票息 15%、每月观察敲出。拆开来看——你卖出了一个 Down-and-In Put（敲入后你承担下跌损失）+ 同时买入了一个 Conditional Coupon（只要没敲入就每月收票息）。从卖方视角：你的对手方（券商）在卖你一个 Embedded Short Put + Conditional Coupon Payment。定价 = Knock-in Put 的价值 - Coupon PV | 概念+数学 |
| L3 | 凤凰/鲨鱼鳍/range accrual | 凤凰：逐月观察敲出的雪球变体——敲出机会更多但票息更低。鲨鱼鳍：嵌入 barrier option 的结构——触碰障碍则收益归零或转为固定。Range accrual：每天观察标的是否在预设区间内——在区间内的天数越多，收益越高——本质是卖出多个 digital option | 概念+数学 |
| L4 | 保本产品的构造 | 零息债 + 期权的组合——公式：本金 = 零息债面值/(1+r)^T + 期权费。保本部分锁定在零息债的到期面值；浮动收益部分 = 用剩余资金购买 Call spread。这个结构完美展示了"衍生品不是赌博——是用来精确调控 payoff 形状的工具" | 数学推导 |
| L5 | 卖方如何对冲 | 销售一个雪球产品后，券商的 hedging book 长什么样——初始 Delta（卖出一个 Put，Delta 为负，需要买入标的→导致正的 Delta 敞口），Gamma（越接近敲入价 Gamma 越大，越需要频繁调仓），Vega（波动率上升→期权更贵→你在 Vega 上亏钱）。对冲成本不是一次性的——是每天 rebalance 的交易成本 + bid-ask spread + 滑点 | 概念+数学 |
| L6 | 动手：拆解一个真实结构化产品 | 从一份（脱敏后的）产品条款说明书出发：①提取条款（挂钩标的/敲入价/敲出价/票息/观察频率/到期日）→②反推 payoff 函数（分场景：未敲入未敲出/敲出/敲入）→③用 Python 写 payoff 函数→④ Monte Carlo 模拟 10000 条路径→⑤计算各场景概率、期望收益、VaR 和 CVaR→⑥计算发行方的 Greeks 暴露和理论对冲成本 | 代码 |

**交付物**：结构化产品拆解报告（≥8 页），含条款→payoff 映射、Monte Carlo 模拟结果、各场景概率、风险指标（VaR/CVaR）、Greeks 分析、对冲成本估算。
**验收标准**：Payoff 函数能复现条款说明书中的所有场景；Monte Carlo 模拟结果合理（与产品理论定价一致方向）；Greeks 暴露方向正确。

---

## Phase C：工程与收口（3 门 / 约 14 节）

> **毕业能力**：能独立完成衍生品定价/对冲方案的工程实现。
> **Capstone**：CD 衍生品对冲方案——为一份结构化产品仓位设计完整对冲方案。

---

### FN01 · 数值方法（5 节）

**定位**：当解析解不存在时，数值方法是唯一的出路。这一门课覆盖衍生品定价的三大数值方法。**本课程是 DC 中技术要求最高的课程之一——要求学生能独立实现而非仅调包。**

**前置**：DV01、MQ02（量化建模数学）
**后续**：XA01（Monte Carlo 用于 CVA 计算）、CD（对冲方案的 Monte Carlo 模拟）

| # | 标题 | 核心 | 类型 |
|---|------|------|------|
| L1 | 有限差分法：Black-Scholes PDE 的数值解 | 把 BS PDE `∂V/∂t + ½σ²S²∂²V/∂S² + rS∂V/∂S - rV = 0` 离散化到 (S,t) 网格上。显式方法（简单但不稳定）、隐式方法（稳定但每步要解线性方程组）、Crank-Nicolson（二阶精度+无条件稳定——工业标准）。收敛性验证：网格加密一倍，误差缩小四倍（二阶收敛） | 数学+代码 |
| L2 | Monte Carlo 模拟：路径生成与方差缩减 | 用 Euler-Maruyama 或 exact solution `S_t = S_0 * exp((r-½σ²)t + σW_t)` 生成标的路径。方差缩减技术：对偶变量（每生成一条路径同时用其对称路径）、控制变量（用 BS 解析解作为 control variate 减少方差）——同样的精度所需路径数可以减少 5-10 倍 | 数学+代码 |
| L3 | Longstaff-Schwartz：美式期权的 LSM 方法 | 美式期权可以在到期前任何时刻行权——定价需要比较"立即行权"和"继续持有"的价值。LSM 方法：从后往前回溯，在每个时间点用回归（basis function 通常是 Laguerre 多项式）估计继续持有价值——这是美式期权定价的工业标准 | 数学+代码 |
| L4 | FFT 在期权定价中的应用 | Carr-Madan 方法——用特征函数 + 傅里叶变换一次性算出所有 strike 的期权价格。为什么比 Monte Carlo 快：FFT 的复杂度是 O(N log N)，而 MC 需要大量路径。适用条件：特征函数封闭（如 Heston、Variance Gamma），不能直接用于美式期权 | 数学+代码 |
| L5 | 动手：三种方法（FD/MC/LSM）定价同一个美式期权 | 同一份美式 Put (S=100, K=100, T=1Y, r=5%, σ=20%)，用有限差分（Crank-Nicolson）、Monte Carlo（LSM）、和 Binomial Tree（1000 步，作为 benchmark）分别定价。对比收敛速度、精度（以 tree 为基准）、计算时间。输出收敛图和性能表。分析每种方法的适用场景和限制 | 代码 |

**交付物**：三种方法的完整 Python 实现 + 收敛/性能对比报告（含收敛图、误差表、性能基准）。
**验收标准**：三种方法的定价结果应在 tree benchmark 的 ±1% 以内；收敛曲线符合理论阶数；性能对比合理。

---

### XA01 · 估值调整（4 节）

**定位**：2008 年之后，衍生品估值不再只是 BS 公式——对手方可能违约、你的融资有成本、你的资本占用有机会成本。XVA 是"衍生品交易的真实价格"。

**前置**：DV04（IRS）、DV05（CDS 曲线）、FN01（Monte Carlo）
**后续**：CD（对冲方案中的 CVA hedge）

| # | 标题 | 核心 | 类型 |
|---|------|------|------|
| L1 | CVA：对手方信用风险的定价 | CVA = 对手方违约概率 × 违约时的预期暴露。需要三个输入：对手方的 CDS 曲线（风险率）、衍生品的预期正向暴露 EE（Expected Exposure，通过 Monte Carlo 模拟计算）、回收率。CVA 不是 BS 公式的附加项——它是"这笔交易在对手方可能违约的情况下，真正值多少钱" | 数学推导 |
| L2 | DVA：自身信用风险的争议 | DVA 是 CVA 的镜像——"如果我自己可能违约，我的负债会贬值"。逻辑上对称但直觉上反常识：一家银行如果真的快破产了，在会计报表上它的负债反而"减少"了——因为 DVA 增加。这是会计套利还是真实的经济现实？监管（Basel III）的态度：CVA 必须计入，DVA 从监管资本中剔除 | 概念+讨论 |
| L3 | FVA/KVA/MVA：资金、资本、保证金的成本 | FVA（Funding Valuation Adjustment）：衍生品交易需要融资——collateral posting 的资金成本，OIS discounting 取代 LIBOR discounting 的原因。KVA（Capital Valuation Adjustment）：银行持有衍生品需要留存监管资本——这个资本的机会成本需要定价进交易。MVA（Margin Valuation Adjustment）：中央清算（CCP）要求 initial margin 和 variation margin——保证金的机会成本 | 概念 |
| L4 | 动手：计算一个简单 IRS 组合的 CVA | 给定一份 5 年 IRS（pay fixed 3%，receive floating），对手方的 CDS spread 曲线（1Y 50bp, 3Y 80bp, 5Y 120bp），回收率 40%。用 Monte Carlo 模拟利率路径（Hull-White 模型），计算每个模拟时点的 Expected Positive Exposure，积分得到 CVA。做错向风险（Wrong-Way Risk）分析：如果对手方和利率高度相关（如对手方是房地产企业，利率上升加重其负担），CVA 如何变化 | 代码 |

**交付物**：CVA 计算 notebook + XVA 总览表，含 EE/EPE profile、CVA 随时间变化图、Wrong-Way Risk 分析。
**验收标准**：CVA 数量级合理（通常在 IRS notional 的 0.1-1% 量级）；EE profile 的形状正确（先增后减，在中期达到峰值）；Wrong-Way Risk 的方向正确。

---

### CD · Capstone：衍生品对冲方案（5 节）

**定位**：Phase A 教了你 Greeks，Phase B 教了你各种产品怎么拆——CD 要你把这些全部组装起来，为一份真实仓位设计可执行的对冲方案。**这是整个 DC 体系的毕业考试。**

**前置**：全部 Phase A 和 Phase B 课程、FN01、XA01
**后续**：无（体系终点）

| # | 标题 | 核心 | 类型 |
|---|------|------|------|
| L1 | 对冲方案的结构 | 一份职业级的对冲方案包含什么：仓位描述（标的/名义本金/到期日/条款摘要）、风险分解（Delta/Gamma/Vega/Theta/Rho 各多少，从哪来）、对冲工具选择（标的/期货/期权/方差互换（DV03-L5）——各有利弊）、再平衡规则（时间触发 vs 阈值触发 vs 混合）、约束（交易成本预算/流动性/监管/集中度）、监控指标体系 | 概念 |
| L2 | Delta Hedge 的实务 | BS 世界的连续 delta hedge 假设你可以在每个时刻无成本地调整仓位——真实世界不成立。离散调整：设一个 Delta band（如 ±20% 的初始 Delta），触及时才调整——这个 band 是交易成本和对冲精度之间的 trade-off。再平衡触发：每天收盘前调一次（calendar-based），或 Delta 超出阈值立即调（threshold-based），或两者结合。Hedging error 的量化：用 Monte Carlo 模拟在不同假设下的 hedging PnL 分布 | 数学+代码 |
| L3 | Vega Hedge 与 Volatility Surface 的风险 | 对冲 Vega 比对冲 Delta 复杂——波动率不是单一数字：ATM vol 和你仓位的 vol 不同 strike、不同 tenor。你用 VIX futures 对冲 Vega 时暴露于 term structure 变化；你用 OTM option 对冲时又引入了新的 Gamma。Vega hedge 的实践：计算你的仓位在不同 strike/tenor bucket 上的 Vega 暴露（Vega bucketing），选择合适的对冲工具，监控 cross-gamma（标的和波动率同时变动时的二阶效应） | 数学推导 |
| L4 | 压力测试：你的对冲在极端行情下还活着吗 | 设计极端情景——不是"假设最坏一天"，是设计系统性的市场断裂：标的一日跳空 -20% + 波动率翻倍 + bid-ask spread 扩大 10 倍 + 部分对冲工具停牌。在这种情景下：你的 Greeks 还准吗（假设连续对冲失效）？你的保证金够吗（variation margin call）？你的流动性允许你调仓吗（如果市场已经 freeze）？从历史中找模板：1987 年股灾、2008 年雷曼、2015 年瑞郎脱钩、2020 年 3 月 COVID crash | 概念+代码 |
| L5 | 动手：为一份结构化产品仓位设计完整对冲方案 | 给定一个仓位：卖出了 100 万名义本金的雪球产品（挂钩沪深 300、敲入 70%、敲出 103%、年化票息 12%、24 个月、每月观察敲出）。你需要：①计算该仓位的 Delta/Gamma/Vega/Theta/Rho 暴露（用 DV07-L6 的方法）②设计 delta hedge（选标的：沪深 300 ETF or 期货？band 设多少？触发规则？）③设计 gamma/vega hedge（可以用其他期权吗？成本如何？）④做 10 条极端路径的 pressure test ⑤写出完整的对冲手册（≥ 10 页，包含每一项决策的理由和替代方案分析） | 代码 |

**交付物**：完整对冲方案文档（≥10 页），含仓位 Greeks 分析、对冲工具选择及理由、再平衡规则、交易成本估算、10 条极端路径压力测试、对冲手册。Python notebook 实现所有定量分析。
**验收标准**：对冲方案逻辑自洽（选择的工具能覆盖识别的风险）；压力测试覆盖至少 3 种不同性质的市场极端情景；对冲手册可被他人按步骤执行；所有假设和限制明确标注。

---

## 附录 A：课程设计自检清单

每门课在写入 syllabus 和 lessons 时必须：

- [ ] 课程定位明确（为什么学这门课？学完能做什么？）
- [ ] 前置课程清晰标注
- [ ] 每节有明确的"学完你必须能做到"——使用"能"开头，不用"了解""理解"
- [ ] 每个数学公式遵循五步法：问题→示例→公式→符号含义→限制
- [ ] 每个概念块有锚点句收束
- [ ] 每个动手任务有具体交付物和验收标准
- [ ] 定价模型标注假设和限制
- [ ] 产品案例标注来源类型：市场公开信息/脱敏/教学构造
- [ ] Python code 不是伪代码——是可运行、有输出的 notebook cell
- [ ] §7 自测题使用 `<details>` 折叠答案

---

## 附录 B：与其他课程体系的交叉引用

| 交叉点 | QC/WC 课程 | DC 课程 | 关系 |
|--------|-----------|---------|------|
| 市场微观结构 | QC QF04 交易底层逻辑 | DV07-L5（卖方对冲中的流动性和滑点）、CD-L2（delta hedging 的交易成本） | 互补——QC 提供微观结构基础，DC 应用到期权对冲实务 |
| 回测与统计检验 | QC SV01/SV02 | CD-L4（压力测试的统计方法论） | 互补——DC 继承 QC 的统计方法论，应用到衍生品压力测试 |
| 概率统计基础 | QC MQ01/MQ02 | DV01（BS 推导）、DV03（波动率分布） | 前置——DC 假定学生已有 MQ01/MQ02 的数学基础 |
| 结构化产品买方 | WC PA04 | DV07（结构化产品构造） | 双向补充——WC 学生看"能不能买"，DC 学生看"怎么造出来的和对冲成本是多少" |
| 债券数学与曲线 | MC FI01（债券数学与曲线） | DV04（利率衍生品） | 前置推荐——FI01 的久期与曲线构建是 DV04 的基础 |
| 信用市场宏观视角 | MC FI02/FI03 | DV05（信用衍生品） | 互补——Macro 讲利差周期与证券化的市场结构，DC 讲定价模型 |
| 发行人信用分析 | VC CB01（信用分析） | DV05、XA01（对手方信用） | 互补——CB01 提供违约概率与回收率的发行人视角 |
| 可转债发行逻辑 | VC EC01-L3（可转债） | DV01/DV02（期权定价与 Greeks） | 互补——EC01 讲发行条款博弈，DC 提供转股权的定价工具 |
| 量化建模数学 | QC MQ02 | FN01（FDM/MC/LSM 的数学基础） | 前置——FN01 的数值方法需要 MQ02 的矩阵、回归、Monte Carlo 基础 |

**QC Phase C DV01-04 已被本体系取代**：Quant-Courses Phase C 中 DV01-04 的远期占位不再独立开发。Derivatives-Courses 完全覆盖并超越了那些占位的内容深度。

---

## 课程族索引

| 代码 | 族名 | 英文 | Phase A | Phase B | Phase C |
|------|------|------|---------|---------|---------|
| DV | 衍生品 | Derivatives | 3 门 | 4 门 | — |
| FN | 数值方法 | Financial Numerics | — | — | 1 门 |
| XA | 估值调整 | XVA | — | — | 1 门 |
| CD | 收口 | Capstone Derivatives | — | — | 1 门 |
