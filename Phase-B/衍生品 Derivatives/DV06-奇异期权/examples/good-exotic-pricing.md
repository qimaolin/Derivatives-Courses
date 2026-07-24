# 合格样例：奇异期权定价报告

> 对应：DV06 · A级示范

## Barrier期权
Down-and-Out Call: S=100, K=100, H=80, T=1, σ=20%, r=5%
- 解析解（BS+反射原理）: 8.23
- MC (100k路径): 8.19 ± 0.05
- 收敛在1σ内 ✓

## Digital期权
Cash-or-Nothing Call: S=100, K=100, T=5天 vs T=1天
- T=5天: Delta=0.89, Gamma=0.12
- T=1天: Delta=3.45, Gamma=25.3
- Delta趋近无穷的极限行为明显 ✓

## Asian期权
Arithmetic Average Call: S=100, K=100, T=1
- MC+控制变量: 5.82 (std reduced by 8x vs plain MC)
