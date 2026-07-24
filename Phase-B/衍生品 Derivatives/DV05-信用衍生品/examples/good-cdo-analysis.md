# 合格样例：CDO 瀑布分析

> 对应：DV05 L5 · A级示范

## 结构
10 reference entities, recovery=40%, notional each=10M

## 分层
| 层 | Attach | Detach | 厚度 | 期望损失 | Breakeven Spread |
|----|--------|--------|------|---------|-------------------|
| Equity | 0% | 3% | 3M | 1.2M | 400bp |
| Mezzanine | 3% | 10% | 7M | 0.5M | 71bp |
| Senior | 10% | 100% | 90M | 0.1M | 1bp |

## 相关性敏感性
ρ↑: Equity层期望损失↓(更集中→equity更可能被穿透但senior更安全)
     Senior层期望损失↑(集中违约→可能穿透到senior)

方向正确 ✓
