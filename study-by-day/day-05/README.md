# Day 5：利率衍生品+信用衍生品开篇

> [课程日历](../../CALENDAR.md) | [蓝图](../../BLUEPRINT.md) | [内容标准](../../可读性/STANDARDS.md)

---

## 📋 课表

| 概念 | 概念+数学 | 数学推导 | 代码 | 其他 |
|------|----------|---------|------|------|
| 1 | 2 | 1 | 1 | 0 |

**工作量估算：** ~8h（含阅读+代码+自测）

---

## ✅ 课程

### #1 DV04 L3 — Cap/Floor——利率的上下限保险

📖 [打开课程文件](DV04-L3-CapFloor.md) · ``

- [ ] 能解释为什么一个 Cap 是"一串 Caplet 的篮子"——每个 Caplet 对应一个独立的利率重置日，而不是一个整体期权。
- [ ] 能用 Black's formula 定价单个 Caplet——写出完整定价公式，标注每一项的金融含义（forward rate、discount factor、year fraction）。
- [ ] 能推导 Cap/Floor 平价关系：Cap - Floor = Forward-starting Swap——并从金融直觉和数学两个层面解释为什么这个平价成立。

### #2 DV04 L4 — 利率模型——Hull-White、SABR

📖 [打开课程文件](DV04-L4-利率模型.md) · ``

- [ ] 能写出 Hull-White 单因子模型的 SDE，并解释每一项的金融含义——特别是 mean reversion 速度 a 和时变参数 θ(t) 的角色。
- [ ] 能解释为什么 Hull-White 模型有零息债券价格的解析解——推导债券价格公式，并理解这个性质对校准效率的意义。
- [ ] 能写出 SABR 模型的四个参数（α、β、ρ、ν）的定义，并解释它们在波动率微笑拟合中各控制什么特征。

### #3 DV04 L5 — 动手——定价利率衍生品组合

📖 [打开课程文件](DV04-L5-动手定价组合.md) · ``

- [ ] 能从存款（deposit）、FRA、IRS 的报价出发，bootstrap 出一条完整的零息 discount factor 曲线——不需要外部库的曲线构建函数，理解每一步的数学逻辑。
- [ ] 能解释为什么 bootstrap 过程中需要对缺失期限的 discount factor 做插值——以及不同插值方法（线性在 log-discount 上 vs 线性在 zero rate 上）对远期利率和定价的影响。
- [ ] 能将零息曲线转换为远期利率曲线和 forward swap rate——并验证自洽性：用 bootstrap 出的曲线计算的 par swap rate 应该等于输入的市场 swap rate。

### #4 DV05 L1 — CDS定价：信用利差、风险率、回收率

📖 [打开课程文件](DV05-L1-CDS定价.md) · ``

- [ ] 能画出 CDS 合约的现金流图：买方每季度支付 premium、违约时卖方赔付面值减回收值。
- [ ] 能写出 CDS 的两条腿——premium leg 和 protection leg——各自的 PV 表达式，并解释"公允 CDS spread 使两条腿 PV 相等"的定价逻辑。
- [ ] 能从 CDS spread 反推风险率（hazard rate），理解离散版本和连续版本的推导过程，不跳步。

### #5 DV05 L2 — CDS指数（CDX / iTraxx）

📖 [打开课程文件](DV05-L2-CDS指数.md) · ``

- [ ] 能解释 CDX 和 iTraxx 的构造原理：equally weighted、每半年滚动、固定 coupon。
- [ ] 能区分 CDS 指数和其成分 CDS 的价格关系——为什么指数的 spread 不等于成分 CDS spread 的算术平均。
- [ ] 能从一篮子信用风险的角度，解释相关性如何影响指数 spread 与成分 spread 之间的差异。

