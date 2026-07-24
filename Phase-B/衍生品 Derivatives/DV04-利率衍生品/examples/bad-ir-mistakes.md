# 不合格样例：利率衍生品常见错误

## 错误 1：用同一个 r 折现所有现金流
IRS 的固定端和浮动端现金流发生在不同时间——需要用对应期限的 DF 折现，不能用单一 r。

## 错误 2：忽略 Hull-White 的均值回复参数校准
随便设 α=0.1 而不校准 → 利率路径的分布完全不对 → 定价偏差可能很大。

## 错误 3：用 Black's model 定价远期 Swaption
Black's model 假设 forward swap rate 是对数正态——忽略了利率的 mean reversion 和 term structure → 对远期期权定价偏差大。
