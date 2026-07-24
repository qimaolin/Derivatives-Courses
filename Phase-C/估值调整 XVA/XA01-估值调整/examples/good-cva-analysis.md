# 合格样例：CVA 计算报告

> 对应：XA01 L4 · A级示范

## IRS组合 (5Y, pay fixed 3%, notional=100M)
对手方CDS: 1Y 50bp, 3Y 80bp, 5Y 120bp, recovery=40%

## EE Profile
- 第1年: 0.5M (exposure小)
- 第3年: 2.1M (peak — IRS接近中期,剩余现金流最大)
- 第5年: 0.0M (到期)

EE先增后减 ✓

## CVA
CVA = 0.42M (0.42% of notional, 在0.1-1%合理范围 ✓)

## Wrong-Way Risk
对手方为房地产企业(与利率正相关): CVA → 0.55M (+31%)
方向正确 ✓
