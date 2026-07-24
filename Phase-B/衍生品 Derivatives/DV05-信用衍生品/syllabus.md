---
status: active
---

# DV05 信用衍生品 — Syllabus

> Phase：B · 衍生品谱系
> 前置：DV01（衍生品定价框架）
> 后续：XA01（CVA需要CDS曲线）
> **边界声明：本课只写定价数学。信用市场宏观视角见 MC FI02/FI03；发行人信用分析见 VC CB01。**

## 1. 课程定位
CDS 改变了信用市场——信用风险本身成为一个可交易资产。理解 CDS 不是为了交易它，是为了理解"风险可以被剥离、定价、和交易"。

## 2. 课程目标
1. 能从CDS spread反推风险率曲线
2. 能解释CDS指数的构造和相关性效应
3. 能分析CDO分层和信用相关性的影响
4. 能理解2008危机中模型假设的系统性失效
5. 能实现CDO瀑布结构分析

## 3. 章节拆分（5 节）
| # | 标题 | 类型 |
|---|------|------|
| L1 | CDS定价：信用利差、风险率、回收率 | 概念+数学 |
| L2 | CDS指数（CDX/iTraxx） | 概念 |
| L3 | CDO分层与信用相关性 | 数学推导 |
| L4 | 2008危机中的信用衍生品：复盘 | 概念+历史 |
| L5 | 动手：分析CDO瀑布结构 | 代码 |

## 4. 交付物
CDO瀑布分析notebook：现金流waterfall、各层期望损失、相关性敏感性分析。
验收：waterfall逻辑正确；相关性对各层影响方向正确（higher correlation → equity safer, senior riskier）。

## 5. 参考
- Hull Ch.25-26
- Li (2000). "On Default Correlation: A Copula Function Approach."
- Lewis (2010). *The Big Short* (历史背景)
