# FN01 · 数值方法

> 当解析解不存在时，数值方法是唯一的出路。DC 技术要求最高的课程之一。
> 前置：DV01、MQ02 | 后续：XA01、CD

| # | 标题 |
|---|------|
| L1 | 有限差分法：BS PDE的数值解 |
| L2 | Monte Carlo模拟：路径生成与方差缩减 |
| L3 | Longstaff-Schwartz：美式期权的LSM方法 |
| L4 | FFT在期权定价中的应用 |
| L5 | 动手：三种方法定价同一美式期权 |

交付物：`notebooks/numerical-methods.ipynb` — FD/MC/LSM 完整实现 + 收敛对比报告

验收：三方法定价在tree基准±1%内；收敛曲线符合理论阶数
