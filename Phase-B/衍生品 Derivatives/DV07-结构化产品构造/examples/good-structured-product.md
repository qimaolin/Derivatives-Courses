# 合格样例：结构化产品拆解报告

> 对应：DV07 L6 · Phase B Capstone · A级示范
> 案例来源类型：脱敏（基于中国市场真实结构，关键参数已调整）

## 产品概述
挂钩沪深300，12个月，KI=75%, KO=102%, coupon=10%年化，每月观察。

## Payoff分解
- Short Down-and-In Put (KI=3000)
- Long Conditional Coupon (每月0.833%)
买方视角：期望收益约3.2%（σ=22%假设下）
卖方视角：Short Gamma near KI, Short Vega

## MC模拟结果（10k路径）
- 敲出: 42% | 未敲入未敲出: 31% | 敲入到期涨回: 9% | 敲入到期仍跌: 18%
- 期望收益: +3.2% | VaR(95%): -15% | CVaR(95%): -28%

## 双视角分析 ✓
- 买方：高票息吸引人，但18%概率亏15%+
- 卖方：Short Gamma在接近KI时对冲成本极高，需要Vega hedge
