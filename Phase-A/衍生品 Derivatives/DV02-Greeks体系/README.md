# DV02 · Greeks 体系

> **定位**：Phase A 第二门课。Greeks 是期权风险的语言——每个 Greek 回答"什么变了，我的仓位会怎样"。
> **前置**：DV01（BS 公式、d1/d2）
> **后续**：DV03、DV06、DV07

---

## 课程概览

| 节次 | 标题 | 类型 | 核心 |
|------|------|------|------|
| L1 | Delta：方向性风险 | 数学推导 | Delta hedging 的离散 vs 连续差距 |
| L2 | Gamma：Delta 的变化速度 | 数学推导 | Gamma 是 option trader 最重要的 Greek |
| L3 | Vega：波动率敏感度 | 数学推导 | 为什么 Vega 最大在 ATM |
| L4 | Theta：时间衰减 | 数学推导 | Gamma-Theta 跷跷板——BS PDE 推导 |
| L5 | 动手：组合 Greeks 与 delta-gamma hedge | 代码 | 1000 路径 Monte Carlo PnL 模拟 |

---

## 学习路径

```
DV01（BS 定价）→ DV02（Greeks）→ DV03（波动率）
                      ↓
              DV06/DV07（产品拆解 + 对冲）
```

---

## 交付物

- **Greeks 分析 notebook**（`notebooks/greeks-hedging.ipynb`）：组合 Greeks 矩阵 + 对冲方案 + Monte Carlo PnL 模拟

---

## 快速开始

1. 阅读 [`syllabus.md`](syllabus.md)
2. 按 L1→L5 顺序学习
3. L5 打开 notebook 动手实现
