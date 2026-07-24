# 合格样例：波动率曲面提取报告

> 对应：DV03 L6 · A 级示范

## 数据源
SPX 期权链，2026-07-15 收盘，教学构造数据（基于真实市场结构模拟）

## IV 反推成功率
98.5%（237/241 个期权成功反推，4 个深度 OTM 标记为 NaN）

## 微笑曲线
T=30天：OTM Put (K=80) IV=28.2% > ATM IV=20.0% > OTM Call (K=120) IV=17.1%
符合典型 SPX 负偏度微笑。

## 套利检查
- Butterfly arbitrage：0 个违规（全部 butterfly price ≥ 0）
- Calendar arbitrage：0 个违规（monotonic in T after div adjustment）

## 方差互换复制
- 30天公允行权方差：K²_var = 0.0423 → K_var = 20.6%
- 同期 VIX = 20.3%（偏差 0.3pp，在 bid-ask spread 范围内）
- 1/K² 权重曲线与理论形态 R² = 0.997

## 标注
曲面图中：● = 市场直接报价 ○ = 插值点（透明度区分）
