# 合格样例：衍生品对冲方案

> 对应：CD L5 · DC体系毕业考试 · A级示范
> 仓位：卖出雪球 (挂钩沪深300, KI=70%, KO=103%, coupon=12%, 24M, notional=100万)

## Greeks分析
| Greek | 暴露 | 来源 |
|-------|------|------|
| Delta | +0.25 | Short D&I Put |
| Gamma | -0.08 | Short Gamma near KI |
| Vega | -0.35 | Short Vega |
| Theta | +0.02/天 | Long Theta (收时间价值) |

## 对冲方案
- Delta Hedge: 买入沪深300 ETF (25% notional), Delta band=±20%
- Gamma Hedge: 买入OTM Put (K=3200) — 提供正Gamma
- Vega Hedge: 部分用VIX futures (注意tenor错配)

## 压力测试 (10条极端路径)
- 1987式暴跌: PnL -18% (对冲部分缓解)
- 2008式缓慢下跌+vol飙升: PnL -25% (Gamma+Vega双杀)
- 2015式流动性枯竭: 无法调仓—PnL不确定

## 对冲手册 (≥10页)
包含每项决策的理由和替代方案分析 ✓
