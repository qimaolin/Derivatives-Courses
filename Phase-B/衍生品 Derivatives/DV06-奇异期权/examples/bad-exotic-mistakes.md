# 不合格样例：奇异期权常见错误

## 错误 1：用 BS 公式直接定价 Barrier 期权
BS 公式只适用于欧式 vanilla——Barrier 的 payoff 依赖路径。需要用反射原理的扩展 BS 或 MC。

## 错误 2：Digital 期权临近到期时仍用 Delta hedge
T→0 时 Digital 的 Delta 趋近 δ 函数——无法用标的持续对冲。需要用 call spread 近似或接受 tail risk。

## 错误 3：Asian 期权用几何平均近似算术平均
几何平均 Asian 有解析解，但算术平均没有。几何近似在低 σ 时还好，高 σ 或长 T 时偏差大。
