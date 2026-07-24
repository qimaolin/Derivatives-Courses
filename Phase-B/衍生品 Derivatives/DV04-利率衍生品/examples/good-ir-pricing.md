# 合格样例：利率衍生品定价报告

> 对应：DV04 L5 · A级示范

## 零息曲线 Bootstrap
从 deposit(1W/1M/3M) + FRA(6M/9M) + swap(1Y-10Y) 报价构建零息曲线。
DF 与市场标准一致（最大误差 < 1bp）。

## Hull-White 校准
校准至 1Y/2Y/5Y/10Y swaption 市场报价。α=0.03, σ=0.008。
Pricing error: 平均 2.3bp（在 bid-ask spread 范围内）。

## 组合定价
IRS(5Y pay fixed 3.2%) + Cap(2Y strike 3.5%, semi-annual)
PV = -125,000（净负债）

## PV01 风险报告
| Tenor | PV01 | 贡献 |
|-------|------|------|
| 2Y | -8,200 | Cap 敏感 |
| 5Y | -15,400 | IRS 最大 |
| 10Y | -3,100 | 尾部 |
