# DV02 Greeks 体系 · 复习自检清单

## L1：Delta

- [ ] 能写出 BS 框架下 Call/Put 的 Delta 公式并完整推导
- [ ] 能解释 N(d1) 为什么是 Delta——不是死记，是从推导理解
- [ ] 能计算 delta-neutral 组合需要的标的数量
- [ ] 能解释离散 Delta hedge 和连续 Delta hedge 的区别

## L2：Gamma

- [ ] 能写出 Gamma 公式并解释每个符号
- [ ] 能解释为什么 ATM 期权的 Gamma 最大、T→0 时 Gamma 爆炸
- [ ] 能计算标的变动后的 Delta 变化量（ΔDelta ≈ Gamma × ΔS）

## L3：Vega

- [ ] 能写出 Vega 公式
- [ ] 能解释为什么 Vega 最大在 ATM 附近
- [ ] 能解释"BS 假设 σ 恒定却又有 Vega"这个表面矛盾

## L4：Theta

- [ ] 能写出 Theta 公式（Call 和 Put 分开）
- [ ] 能从 BS PDE 推导 Gamma-Theta 跷跷板：Θ ≈ -½σ²S²Γ
- [ ] 能解释为什么 Theta 不是线性的（加速衰减）

## L5：组合对冲

- [ ] 能计算多期权组合的净 Greeks 暴露
- [ ] 能解 delta-gamma hedge 的 2×2 方程组
- [ ] 能用 Monte Carlo 模拟对冲后 PnL 分布（1000 条路径）
- [ ] 能解释对冲后残余风险的来源

## 综合能力

- [ ] 给定一个期权组合，能在 5 分钟内给出完整的 Greeks 风险报告
- [ ] 能设计 delta-gamma hedge 方案，并评估对冲成本
- [ ] 能判断组合的"最大风险源"是哪个 Greek
