# DV01 参考资料目录

## 核心教材

| 文献 | 关联课程 | 说明 |
|------|---------|------|
| Hull, J.C. (2022). *Options, Futures, and Other Derivatives* (11th ed.). Pearson. | 全部 lesson | 期权定价的标准教科书。Ch.13 (二叉树), Ch.15 (BS), Ch.19 (Greeks) |
| Shreve, S.E. (2004). *Stochastic Calculus for Finance I*. Springer. | L2, L4, L5 | 二叉树模型、鞅、风险中性定价的数学基础 |
| Wilmott, P. (2013). *Paul Wilmott on Quantitative Finance* (2nd ed.). Wiley. | L3, L6 | BS 的工程视角——从 PDE 到数值实现 |

## 原始论文

| 论文 | 关联课程 | 说明 |
|------|---------|------|
| Black, F. & Scholes, M. (1973). "The Pricing of Options and Corporate Liabilities." *JPE* | L3 | BS 公式的原始推导 |
| Merton, R.C. (1973). "Theory of Rational Option Pricing." *Bell Journal* | L3 | BS 框架的扩展和严格化 |
| Cox, J.C., Ross, S.A. & Rubinstein, M. (1979). "Option Pricing: A Simplified Approach." *JFE* | L2, L3 | CRR 二叉树模型 |
| Harrison, J.M. & Kreps, D.M. (1979). "Martingales and Arbitrage in Multiperiod Securities Markets." *JET* | L4, L5 | 风险中性定价的数学基础 |
| Harrison, J.M. & Pliska, S.R. (1981). "Martingales and Stochastic Integrals in the Theory of Continuous Trading." *SPA* | L4, L5 | 连续时间中的鞅定价 |

## 在线资源

| 资源 | 说明 |
|------|------|
| [CBOE Options Institute](https://www.cboe.com/education/) | 期权基础教育和市场数据 |
| [QuantLib Documentation](https://www.quantlib.org/docs.shtml) | 开源量化金融库——可对照实现 |
| [Wikipedia: Black-Scholes model](https://en.wikipedia.org/wiki/Black%E2%80%93Scholes_model) | 快速查阅公式和推导 |

## 工具链参考

| 工具 | 文档 | 用途 |
|------|------|------|
| NumPy | https://numpy.org/doc/ | 数组计算、数学函数 |
| SciPy (scipy.stats) | https://docs.scipy.org/doc/scipy/reference/stats.html | norm.cdf, norm.pdf |
| Matplotlib | https://matplotlib.org/stable/ | 绘图 |

---

## 核验状态

所有教材、论文、在线资源的引用已在 2026-07 核验。关键公式（BS、二叉树、Greeks）与 Hull 第 11 版一致。

**失效条件：** 教材出新版时需检查章节对应关系；在线资源 URL 可能变更。
