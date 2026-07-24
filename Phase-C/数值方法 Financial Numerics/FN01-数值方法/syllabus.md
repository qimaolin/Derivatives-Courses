---
status: active
---

# FN01 数值方法 — Syllabus

> Phase：C · 工程与收口
> 前置：DV01、MQ02（量化建模数学）
> 后续：XA01（Monte Carlo用于CVA）、CD（对冲方案的MC模拟）

## 1. 课程定位
当解析解不存在时，数值方法是唯一的出路。本课程是DC中技术要求最高的课程之一——要求学生独立实现而非仅调包。

## 2. 章节（5节）
| # | 标题 | 类型 |
|---|------|------|
| L1 | 有限差分法：BS PDE的数值解 | 数学+代码 |
| L2 | Monte Carlo模拟：路径生成与方差缩减 | 数学+代码 |
| L3 | Longstaff-Schwartz：美式期权的LSM方法 | 数学+代码 |
| L4 | FFT在期权定价中的应用 | 数学+代码 |
| L5 | 动手：三种方法定价同一美式期权 | 代码 |

## 3. 交付物
三种方法的Python实现 + 收敛/性能对比报告。验收：三方法定价在tree基准±1%内；收敛曲线符合理论阶数。

## 4. 参考
- Wilmott Ch.77-78 (FDM); Glasserman (2003) *Monte Carlo Methods*; Longstaff & Schwartz (2001)
