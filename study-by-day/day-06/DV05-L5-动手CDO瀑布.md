---
course: DV05-信用衍生品
lesson: L5
title: 动手：分析CDO瀑布结构与相关性敏感性
status: active
source_validated_at: 2026-07
type: 代码
---

# Lesson 5：动手——分析 CDO 瀑布结构

> 所属：[[DV05 信用衍生品]] ｜ 课时：约 2.5 学时
> 前置：DV05-L3（CDO 分层和 Gaussian Copula）、DV05-L4（2008 危机复盘）
> 本课工具：Python (NumPy, SciPy, Matplotlib/Pandas)
> 案例来源类型：教学构造（简化 CDO 参数，以便透彻理解 waterfall 逻辑）

---

## 0. 学完你必须能做到

- 能用 Python 实现一个完整的 CDO waterfall 模型：输入违约数量 → 输出各层损失。
- 能用 Gaussian Copula（单因子）模拟违约相关结构，计算各层的期望损失和 breakeven spread。
- 能画出"各层期望损失 vs 相关性 ρ"的变化曲线，验证 L3 的理论结论：高相关性下 equity 风险降低、senior 风险上升。
- 能为你的模型编写 stress test：改变回收率、违约概率、相关性——观察各层在不同情景下的表现。
- 能在代码注释中标注你的模型假设和局限性——践行 L4 的"健康的不信任"。

---

## 1. 问题引入

在前四节课中，你学到了 CDS 的定价（L1）、指数的构造（L2）、CDO 的分层逻辑和 Gaussian Copula（L3）、以及 2008 年模型假设的系统性失效（L4）。

现在，你要把这些知识变成可以运行的代码。

你面前的任务：给定一个简化版的 CDO（10 个 reference entity、各层的 attachment/detachment point、回收率 R=40%），你需要：

1. 写一个 waterfall 函数——给定违约数量和各层的结构，计算各层的损失
2. 用 Gaussian Copula 模拟违约——在给定相关性 ρ 下生成违约情景
3. 计算各层的期望损失和 breakeven spread
4. 分析相关性对各层期望损失的影响
5. 运行 stress test

这不仅仅是编程练习。写代码的过程会迫使你理解那些"看起来懂了"但其实还不清楚的地方——比如：equity 层到底怎么吸收损失的？条件独立性在代码中怎样实现？为什么改变 ρ 会改变 expected loss 的分布？

---

## 2. 核心概念与实现

### 2.1 Waterfall 逻辑

CDO waterfall 的核心逻辑非常简单：

```
初始化：各层剩余本金 = 各层名义本金
        累计损失 = 标的池的违约造成的总损失

for 违约事件 in 违约列表:
    总损失 += 单次违约损失
    for 层 in [equity, mezzanine, senior]: （从最低层到最高层）
        if 总损失 > 0 and 该层剩余本金 > 0:
            该层吸收 = min(总损失, 该层剩余本金)
            该层剩余本金 -= 该层吸收
            总损失 -= 该层吸收
```

任何一层的损失 = 该层初始名义本金 - 该层最终剩余本金。损失率 = 损失 / 该层名义本金。

**Python 实现：**

```python
import numpy as np
from dataclasses import dataclass
from typing import List, Tuple

@dataclass
class Tranche:
    """CDO 的一个分层"""
    name: str
    attachment: float       # 分界点（下方），占 pool 的百分比
    detachment: float       # 分界点（上方），占 pool 的百分比
    notional: float         # 名义本金（元）

    @property
    def thickness(self) -> float:
        """本层厚度，占 pool 的百分比"""
        return self.detachment - self.attachment

    @property
    def notional_pct(self) -> float:
        """本层名义本金占 pool 总名义的百分比"""
        return self.thickness  # 简化：假设厚度 = 名义占比

@dataclass
class CDO:
    """CDO 结构"""
    pool_notional: float           # 标的池总名义本金
    n_entities: int                # reference entity 数量
    recovery_rate: float           # 回收率
    tranches: List[Tranche]        # 分层列表（已按 seniority 排序）

    def waterfall(self, n_defaults: int) -> dict:
        """
        给定违约数量，执行 waterfall 计算各层损失。

        假设：
        - 所有 entity 等权重（每个 = pool_notional / n_entities）
        - 每个违约 entity 的损失 = (1-R) × entity 名义本金
        - 违约顺序对 waterfall 不影响（因为我们只需要总损失量）
        """
        entity_notional = self.pool_notional / self.n_entities
        single_loss = (1 - self.recovery_rate) * entity_notional
        total_loss = n_defaults * single_loss

        remaining = {t.name: t.notional for t in self.tranches}
        losses = {t.name: 0.0 for t in self.tranches}
        loss_to_allocate = total_loss

        for tranche in self.tranches:
            if loss_to_allocate <= 0:
                break
            absorbed = min(loss_to_allocate, remaining[tranche.name])
            losses[tranche.name] = absorbed
            remaining[tranche.name] -= absorbed
            loss_to_allocate -= absorbed

        # 计算各层损失占自身名义本金的百分比
        loss_pct = {
            name: losses[name] / t.notional if t.notional > 0 else 0.0
            for name, t in zip([tr.name for tr in self.tranches], self.tranches)
        }

        return {
            'n_defaults': n_defaults,
            'total_loss_pool': total_loss / self.pool_notional,
            'tranche_loss_abs': losses,
            'tranche_loss_pct': loss_pct,
        }
```

**完整的 10-entity CDO 参数示例：**

```python
def build_sample_cdo(recovery_rate=0.40):
    """构建一个教学用的 10-entity CDO"""
    pool_notional = 10_000_000  # $10M

    tranches = [
        Tranche("Equity",   attachment=0.00, detachment=0.03,
                notional=0.03 * pool_notional),     # $300K
        Tranche("Mezzanine", attachment=0.03, detachment=0.10,
                notional=0.07 * pool_notional),     # $700K
        Tranche("Senior",   attachment=0.10, detachment=1.00,
                notional=0.90 * pool_notional),     # $9M
    ]

    return CDO(
        pool_notional=pool_notional,
        n_entities=10,
        recovery_rate=recovery_rate,
        tranches=tranches
    )

# 测试 waterfall
cdo = build_sample_cdo()
print("=== Waterfall 测试 ===")
print(f"0 违约: {cdo.waterfall(0)['tranche_loss_pct']}")
print(f"1 违约: {cdo.waterfall(1)['tranche_loss_pct']}")
print(f"2 违约: {cdo.waterfall(2)['tranche_loss_pct']}")
print(f"5 违约: {cdo.waterfall(5)['tranche_loss_pct']}")
print(f"10 违约: {cdo.waterfall(10)['tranche_loss_pct']}")
```

**预期输出（R=40%，10 entity 等权重）：**

- 每个 entity 违约损失 = (1-0.4) × ($10M/10) = $600K = 6% of pool
- 0 个违约：全部损失 = 0%
- 1 个违约：总损失 = 6% of pool → Equity（厚度 3%）全部吸收 → 损失 $300K → 剩余 $300K 下一层 → Mezzanine 吸收 $300K（占 Mezzanine 名义 43%）
  - Equity 损失 = 100% of tranche
  - Mezzanine 损失 = 43% of tranche
  - Senior 损失 = 0%
- 2 个违约：总损失 = 12% of pool → Equity 全损 + Mezzanine 全损 ($300K+$700K=$1M) → 剩余 $200K → Senior 吸收
  - Equity 损失 = 100%
  - Mezzanine 损失 = 100%
  - Senior 损失 = $200K/$9M = 2.2%
- 5 个违约：总损失 = 30% of pool = $3M → 全部层都全损
- 10 个违约：总损失 = 60% of pool → 同上

关键观察：**在 R=40% 下，只需要 2 个 entity 违约（10 个中的 2 个），equity 和 mezzanine 就全部亏损。** 这说明了 CDO 分层的"杠杆效应"——下层的厚度很薄，很容易被击穿。

---

### 2.2 Gaussian Copula 模拟违约

回顾 L3 的单因子模型：

```
x_i = √ρ · M + √(1-ρ) · Z_i

发行人 i 在 T 时刻前违约 ⇔ x_i ≤ C_i(T)
其中 C_i(T) = Φ^(-1)(F_i(T))，F_i(T) 是风险中性违约概率
```

**Python 实现：**

```python
from scipy.stats import norm

def gaussian_copula_default_simulation(
    default_probs: np.ndarray,   # shape (N,): 每个 entity 的违约概率
    rho: float,                  # pairwise correlation
    n_sims: int = 100_000,
    seed: int = 42
) -> np.ndarray:
    """
    用 Gaussian Copula 单因子模型模拟违约。

    返回：shape (n_sims, N) 的 bool 数组——T/F 表示是否违约
    """
    rng = np.random.default_rng(seed)
    N = len(default_probs)

    # Step 1: 计算违约阈值
    thresholds = norm.ppf(default_probs)  # shape (N,)
    # 注意：如果 default_probs = 0 或 1，norm.ppf 返回 -inf/+inf
    # 实务中会处理，教学示例假设概率在 (0,1) 之间

    # Step 2: 生成共同因子 M
    M = rng.normal(0, 1, size=(n_sims, 1))  # shape (n_sims, 1)

    # Step 3: 生成特质因子 Z
    Z = rng.normal(0, 1, size=(n_sims, N))  # shape (n_sims, N)

    # Step 4: 构造每个 entity 的 x_i
    X = np.sqrt(rho) * M + np.sqrt(1 - rho) * Z  # shape (n_sims, N)

    # Step 5: 违约判断
    defaults = X <= thresholds[np.newaxis, :]  # shape (n_sims, N)

    return defaults

# 测试
np.random.seed(42)
default_probs = np.array([0.08, 0.15, 0.22, 0.08, 0.15, 0.22, 0.08, 0.15, 0.22, 0.08])
defaults = gaussian_copula_default_simulation(default_probs, rho=0.3, n_sims=100000)

print(f"模拟次数: {defaults.shape[0]}")
print(f"每个 entity 的模拟违约率: {defaults.mean(axis=0)}")  # 应该接近 default_probs
print(f"模拟的 pairwise correlation:")
print(f"  Entity 0 vs Entity 1: {np.corrcoef(defaults[:,0].astype(float), defaults[:,1].astype(float))[0,1]:.4f}")
print(f"  Entity 0 vs Entity 2: {np.corrcoef(defaults[:,0].astype(float), defaults[:,2].astype(float))[0,1]:.4f}")
```

**验证：条件独立性的作用**

在单因子模型中，给定 M=m 后，所有 x_i 是条件独立的。这可以通过检查"条件违约概率是否等于边际违约概率之积"来验证：

```python
def verify_conditional_independence(defaults, M, bin_idx=50):
    """验证：在 M 相近的模拟路径上，违约是否近似独立"""
    # 找出 M 值在某个范围内的所有模拟路径
    m_low = np.percentile(M, bin_idx)
    m_high = np.percentile(M, bin_idx + 1)
    mask = (M.flatten() >= m_low) & (M.flatten() < m_high)

    cond_defaults = defaults[mask]
    if len(cond_defaults) < 100:
        return None

    # 条件违约概率
    p_cond = cond_defaults.mean(axis=0)

    # 条件联合违约概率（entity 0 和 entity 1）
    joint_cond = (cond_defaults[:, 0] & cond_defaults[:, 1]).mean()

    # 在独立性下，joint_cond ≈ p_cond[0] * p_cond[1]
    independent_joint = p_cond[0] * p_cond[1]

    return {
        'n_samples': len(cond_defaults),
        'p0|M': p_cond[0],
        'p1|M': p_cond[1],
        'joint|M': joint_cond,
        'product|M': independent_joint,
        'ratio': joint_cond / independent_joint if independent_joint > 0 else float('nan')
    }
```

---

### 2.3 计算期望损失和 Breakeven Spread

将 Gaussian Copula 模拟和 waterfall 结合：

```python
def compute_tranche_metrics(
    cdo: CDO,
    default_probs: np.ndarray,
    rho: float,
    n_sims: int = 100_000,
    seed: int = 42
) -> dict:
    """
    计算 CDO 各层的期望损失和 breakeven spread。

    返回每个 tranche 的:
    - expected_loss_pct: 期望损失占 tranche 名义的百分比
    - breakeven_spread_bps: 公允价差（bps）
    - loss_distribution: 损失分布的百分位数（用于查看尾部风险）
    """
    # 模拟违约
    defaults = gaussian_copula_default_simulation(
        default_probs, rho, n_sims, seed
    )

    # 对每条模拟路径，计算违约数量并跑 waterfall
    n_defaults_per_sim = defaults.sum(axis=1)  # shape (n_sims,)
    # 效率优化：预计算每个违约数量下的 waterfall 结果
    max_defaults = len(default_probs)
    waterfall_cache = {
        nd: cdo.waterfall(nd)['tranche_loss_pct']
        for nd in range(max_defaults + 1)
    }

    tranche_names = [t.name for t in cdo.tranches]
    all_losses = {name: np.zeros(n_sims) for name in tranche_names}

    for sim_idx, nd in enumerate(n_defaults_per_sim):
        losses = waterfall_cache[nd]
        for name in tranche_names:
            all_losses[name][sim_idx] = losses[name]

    # 计算各层的统计量
    results = {}
    for name in tranche_names:
        loss_array = all_losses[name]
        expected_loss = loss_array.mean()
        loss_std = loss_array.std()
        loss_95 = np.percentile(loss_array, 95)
        loss_99 = np.percentile(loss_array, 99)

        # Breakeven spread 的简化计算
        # 假设：5年期，平坦的无风险利率 r=3%，年金 DV01 ≈ 4.5
        # Breakeven spread = E[Loss] / DV01
        # 更精确的计算需要考虑损失时间分布——这里简化为：
        # spread (bps) = E[Loss%] * 10000 / DV01
        # 对于 5 年期，RPV01（risky PV01）≈ 4.5
        dv01_approx = 4.5
        breakeven_spread = (expected_loss * 10000) / dv01_approx  # bps

        results[name] = {
            'expected_loss_pct': expected_loss,
            'loss_std_pct': loss_std,
            'loss_95th_pct': loss_95,
            'loss_99th_pct': loss_99,
            'breakeven_spread_bps': breakeven_spread,
        }

    return results

# 测试
cdo = build_sample_cdo()
# 10 个 entity，不同的违约概率（教学构造）
default_probs = np.array([0.02, 0.03, 0.04, 0.025, 0.035,
                          0.03, 0.02, 0.045, 0.03, 0.025])

results_rho02 = compute_tranche_metrics(cdo, default_probs, rho=0.2)
results_rho06 = compute_tranche_metrics(cdo, default_probs, rho=0.6)

print("\n=== CDO 分层期望损失分析 ===")
print(f"{'Tranche':<12} {'ρ=0.2 Loss%':<14} {'ρ=0.2 Sprd':<12} {'ρ=0.6 Loss%':<14} {'ρ=0.6 Sprd':<12}")
print("-" * 65)
for name in cdo.tranches:
    r02 = results_rho02[name]
    r06 = results_rho06[name]
    print(f"{name.name:<12} {r02['expected_loss_pct']:<14.4f} {r02['breakeven_spread_bps']:<12.1f} "
          f"{r06['expected_loss_pct']:<14.4f} {r06['breakeven_spread_bps']:<12.1f}")
```

**预期输出：**

- Equity 层的期望损失较高（它在 waterfall 的最底端），breakeven spread 可能在几百 bps
- Senior 层的期望损失很低，breakeven spread 可能只有几个 bps
- **关键验证点：** 当 ρ 从 0.2 升到 0.6 时：
  - Equity 层的期望损失**下降** —— 相关性高时，"少量违约"场景减少（diversification 失效），但"大量违约"场景也使得 equity 不再独担损失（损失溢出到上层）
  - Senior 层的期望损失**上升** —— 相关性高时，"多家同时违约"的概率上升 → senior 层的尾部风险增大
  - 这验证了 L3 §2.2 的理论结论

---

### 2.4 相关性敏感性分析

系统地改变 ρ，观察各层期望损失的变化：

```python
import matplotlib.pyplot as plt
import pandas as pd

def correlation_sensitivity(
    cdo: CDO,
    default_probs: np.ndarray,
    rho_values: List[float],
    n_sims: int = 100_000
) -> pd.DataFrame:
    """计算各层在不同 ρ 下的期望损失"""
    records = []
    for rho in rho_values:
        results = compute_tranche_metrics(cdo, default_probs, rho, n_sims)
        for name in cdo.tranches:
            records.append({
                'rho': rho,
                'tranche': name.name,
                'expected_loss_pct': results[name.name]['expected_loss_pct'],
                'breakeven_spread_bps': results[name.name]['breakeven_spread_bps'],
                'loss_99th_pct': results[name.name]['loss_99th_pct'],
            })
    return pd.DataFrame(records)

# 运行敏感性分析
rho_vals = np.arange(0.0, 0.91, 0.1)
df_sens = correlation_sensitivity(cdo, default_probs, rho_vals)

# 画图
fig, axes = plt.subplots(1, 3, figsize=(18, 5))

for ax, metric, title in zip(
    axes,
    ['expected_loss_pct', 'breakeven_spread_bps', 'loss_99th_pct'],
    ['期望损失率', 'Breakeven Spread (bps)', '99% VaR 损失率']
):
    for tranche_name in [t.name for t in cdo.tranches]:
        subset = df_sens[df_sens['tranche'] == tranche_name]
        ax.plot(subset['rho'], subset[metric], 'o-', label=tranche_name)
    ax.set_xlabel('Correlation (ρ)')
    ax.set_ylabel(title)
    ax.set_title(f'{title} vs ρ')
    ax.legend()
    ax.grid(True, alpha=0.3)

plt.tight_layout()
# plt.savefig('cdo_correlation_sensitivity.png', dpi=150)
plt.show()

print("\n=== 相关性敏感性分析表 ===")
summary = df_sens.pivot_table(
    index='rho',
    columns='tranche',
    values='expected_loss_pct'
)
print(summary.round(4))
```

**预期图形特征：**

1. **Equity 层（期望损失 vs ρ）：** 近似递减或 U 形 —— 低 ρ 时 diversification 使其收益最好（最分散），高 ρ 时损失都被"集中"成要么全无要么全有 → "全有"场景中 equity 也全损，但"全无"场景中 equity 无损 → 期望损失可能下降
2. **Senior 层（期望损失 vs ρ）：** 单调递增 —— ρ 越高，同时多家违约的概率越高，senior 层的尾部风险越大
3. **Mezzanine 层（期望损失 vs ρ）：** 通常呈倒 U 形——在中等 ρ 时损失最大（diversification 部分失效但还没有失效到让 senior 层也大量吸收损失）。这是 mezzanine 层"两边不靠"的尴尬处境

---

### 2.5 Stress Test：改变回收率和违约概率

```python
def stress_test(
    cdo: CDO,
    base_default_probs: np.ndarray,
    base_rho: float,
    scenarios: List[dict],
    n_sims: int = 100_000
) -> pd.DataFrame:
    """
    运行多情景 stress test。

    每个 scenario 是 dict：{'name': str, 'default_mult': float, 'rho': float, 'recovery': float}
    default_mult = 违约概率倍数（相对于 base）
    """
    all_results = []

    for scenario in scenarios:
        name = scenario['name']
        rho = scenario.get('rho', base_rho)
        recover = scenario.get('recovery', cdo.recovery_rate)
        mult = scenario.get('default_mult', 1.0)

        # 调整违约概率
        stressed_probs = np.clip(base_default_probs * mult, 0.0, 0.999)

        # 创建调整了回收率的 CDO（实际中可能需要重新创建）
        stressed_cdo = CDO(
            pool_notional=cdo.pool_notional,
            n_entities=cdo.n_entities,
            recovery_rate=recover,
            tranches=cdo.tranches  # 分层的名义不变（实务中也是固定的）
        )

        results = compute_tranche_metrics(stressed_cdo, stressed_probs, rho, n_sims)

        for tranche_name in [t.name for t in cdo.tranches]:
            all_results.append({
                'scenario': name,
                'tranche': tranche_name,
                'expected_loss_pct': results[tranche_name]['expected_loss_pct'],
                'breakeven_spread_bps': results[tranche_name]['breakeven_spread_bps'],
                'loss_99th_pct': results[tranche_name]['loss_99th_pct'],
            })

    return pd.DataFrame(all_results)

# 定义压力情景
scenarios = [
    {'name': 'Base (正常)',     'default_mult': 1.0, 'rho': 0.20, 'recovery': 0.40},
    {'name': '轻度压力',        'default_mult': 1.5, 'rho': 0.35, 'recovery': 0.35},
    {'name': '中度压力',        'default_mult': 2.5, 'rho': 0.50, 'recovery': 0.25},
    {'name': '重度压力 (2008级)', 'default_mult': 4.0, 'rho': 0.70, 'recovery': 0.15},
    {'name': '相关性冲击',      'default_mult': 1.0, 'rho': 0.60, 'recovery': 0.40},
    {'name': '回收率冲击',      'default_mult': 1.0, 'rho': 0.20, 'recovery': 0.15},
]

df_stress = stress_test(cdo, default_probs, base_rho=0.20, scenarios=scenarios)

print("\n=== Stress Test 结果 ===")
print(df_stress.pivot_table(
    index=['scenario'],
    columns=['tranche'],
    values='breakeven_spread_bps'
).round(0))
```

**预期结果模式：**

- **Base 正常：** Senior spread 可能 = 几个 bps
- **重度压力：** Senior spread 可能 = 几十到几百 bps —— 这是"AAA 变垃圾"的量化版本
- **相关性冲击（单独）：** Senior spread 显著上升（因为尾部风险增加），Equity spread 可能下降——体现了"correlation risk"作为一个独立的风险因子
- **回收率冲击（单独）：** 各层的 spread 同比例上升——因为违约损失变大，waterfall 更快被击穿

关键教学点：**不同的风险因子对各层的影响方向和幅度不同。** 相关性主要伤害 senior 层（通过增加尾部集中风险），而违约概率和回收率的上升对所有层都是不利的。这种"风险因子的分层敏感性"是 CDO 投资组合管理的核心。

---

## 3. 完整代码

### 3.1 项目结构

建议的 notebook 结构（详见 `notebooks/cdo-waterfall.ipynb`）：

```
Cell 1：导入包、定义参数（10 entities、各层结构、违约概率）
Cell 2：定义 Tranche 和 CDO dataclass、waterfall 函数
Cell 3：测试 waterfall —— 不同违约数量下的各层损失
Cell 4：实现 Gaussian Copula 模拟
Cell 5：验证 Gaussian Copula —— 核对边际违约率和 pairwise correlation
Cell 6：计算期望损失和 breakeven spread
Cell 7：相关性敏感性分析 —— 画图
Cell 8：Stress test —— 多情景比较
Cell 9：总结和模型局限性讨论
```

### 3.2 完整代码骨架（整合以上所有函数）

```python
#!/usr/bin/env python3
"""
CDO Waterfall Analysis with Gaussian Copula
============================================
教学用：10-entity 简化 CDO 的 waterfall 分析和相关性敏感性分析。
假设：等权重、等权重违约概率（可配置）、R=40%（可配置）。

模型局限性（必须标注）：
1. 单因子 Gaussian Copula：无尾部依赖（λ_L=0），
   在系统性危机中严重低估 senior 层风险。
2. 等权重假设：未反映行业集中风险
3. 恒定回收率：在压力时期 R 显著低于 40%
4. 静态模型：未考虑违约时序、传染效应
5. 无限流动性假设：实际 CDO 市场在压力时期流动性枯竭
"""
import numpy as np
from scipy.stats import norm
from dataclasses import dataclass
from typing import List, Dict
import matplotlib.pyplot as plt
import matplotlib
matplotlib.rcParams['font.sans-serif'] = ['Arial Unicode MS', 'SimHei', 'DejaVu Sans']
matplotlib.rcParams['axes.unicode_minus'] = False

# --- 设定随机种子 ---
SEED = 42
rng = np.random.default_rng(SEED)

# --- CDO 参数 ---
POOL_NOTIONAL = 10_000_000   # $10M
N_ENTITIES = 10
RECOVERY_RATE = 0.40
ENTITY_NOTIONAL = POOL_NOTIONAL / N_ENTITIES  # 等权重

# 10 个 entity 的 risk-neutral 违约概率（教学构造，非市场数据）
# 这隐含了各 entity 有不同的 CDS spread
DEFAULT_PROBS = np.array([
    0.020, 0.025, 0.030, 0.035, 0.040,
    0.025, 0.030, 0.020, 0.045, 0.035
])

# CDO 分层结构 (attachment/detachment as % of pool)
# 典型的 CDX/iTraxx 标准 tranche 的简化版
TRANCHE_SPECS = [
    ('Equity',    0.00, 0.03),
    ('Mezzanine', 0.03, 0.10),
    ('Senior',    0.10, 1.00),
]

# --- Dataclass 和 Waterfall（见 §2.1）---
# [以上定义的 Tranche、CDO 类]

# --- Gaussian Copula（见 §2.2）---
# [以上定义的 gaussian_copula_default_simulation 函数]

# --- 期望损失计算（见 §2.3）---
# [以上定义的 compute_tranche_metrics 函数]

# --- 敏感性分析（见 §2.4）---
# [以上定义的 correlation_sensitivity 函数]

# --- Stress Test（见 §2.5）---
# [以上定义的 stress_test 函数]


if __name__ == '__main__':
    # 构建 CDO
    cdo = CDO(
        pool_notional=POOL_NOTIONAL,
        n_entities=N_ENTITIES,
        recovery_rate=RECOVERY_RATE,
        tranches=[
            Tranche(name, att, det, (det-att) * POOL_NOTIONAL)
            for name, att, det in TRANCHE_SPECS
        ]
    )

    print("=" * 60)
    print("CDO Waterfall Analysis")
    print("=" * 60)

    # 1. Waterfall 测试
    print("\n--- 1. Waterfall 测试 ---")
    for nd in [0, 1, 2, 3, 5, 10]:
        result = cdo.waterfall(nd)
        print(f"  {nd} 违约: 各层损失率 = {result['tranche_loss_pct']}")

    # 2. Gaussian Copula 验证
    print("\n--- 2. Gaussian Copula 验证 ---")
    defaults_sim = gaussian_copula_default_simulation(
        DEFAULT_PROBS, rho=0.30, n_sims=100_000
    )
    simulated_probs = defaults_sim.mean(axis=0)
    print(f"  输入的违约概率: {DEFAULT_PROBS}")
    print(f"  模拟的违约概率: {np.round(simulated_probs, 4)}")
    print(f"  最大偏差: {np.max(np.abs(simulated_probs - DEFAULT_PROBS)):.4f}")

    # 3. 期望损失和 breakeven spread
    print("\n--- 3. 期望损失和 Breakeven Spread ---")
    for rho_test in [0.1, 0.3, 0.5, 0.7]:
        results = compute_tranche_metrics(cdo, DEFAULT_PROBS, rho_test, n_sims=100_000)
        print(f"\n  ρ = {rho_test}:")
        for name in [t.name for t in cdo.tranches]:
            r = results[name]
            print(f"    {name:<12} E[Loss]={r['expected_loss_pct']:.4f}  "
                  f"Spread={r['breakeven_spread_bps']:.0f}bps  "
                  f"99%Loss={r['loss_99th_pct']:.4f}")

    # 4. 敏感性分析图
    print("\n--- 4. 生成相关性敏感性分析图 ---")
    rho_vals = np.arange(0.0, 0.95, 0.05)
    df_sens = correlation_sensitivity(cdo, DEFAULT_PROBS, rho_vals, n_sims=100_000)

    fig, axes = plt.subplots(1, 3, figsize=(18, 5))
    metrics = [
        ('expected_loss_pct', 'Expected Loss (% of Tranche)'),
        ('breakeven_spread_bps', 'Breakeven Spread (bps)'),
        ('loss_99th_pct', '99th Percentile Loss (% of Tranche)')
    ]
    for ax, (metric, ylabel) in zip(axes, metrics):
        for tname in [t.name for t in cdo.tranches]:
            sub = df_sens[df_sens['tranche'] == tname]
            ax.plot(sub['rho'], sub[metric], 'o-', label=tname, linewidth=2)
        ax.set_xlabel('Pairwise Correlation (ρ)')
        ax.set_ylabel(ylabel)
        ax.set_title(f'{ylabel} vs ρ')
        ax.legend()
        ax.grid(True, alpha=0.3)

    plt.tight_layout()
    plt.savefig('cdo_sensitivity.png', dpi=150, bbox_inches='tight')
    print("  图表已保存到 cdo_sensitivity.png")

    # 5. Stress Test
    print("\n--- 5. Stress Test ---")
    scenarios = [
        {'name': 'Base (正常)',     'default_mult': 1.0, 'rho': 0.20, 'recovery': 0.40},
        {'name': '轻度压力',        'default_mult': 1.5, 'rho': 0.35, 'recovery': 0.35},
        {'name': '中度压力',        'default_mult': 2.5, 'rho': 0.50, 'recovery': 0.25},
        {'name': '重度压力 (2008级)', 'default_mult': 4.0, 'rho': 0.70, 'recovery': 0.15},
        {'name': '仅相关性冲击',    'default_mult': 1.0, 'rho': 0.60, 'recovery': 0.40},
        {'name': '仅回收率冲击',    'default_mult': 1.0, 'rho': 0.20, 'recovery': 0.15},
    ]
    df_stress = stress_test(cdo, DEFAULT_PROBS, base_rho=0.20, scenarios=scenarios)
    pivot = df_stress.pivot_table(
        index='scenario', columns='tranche', values='breakeven_spread_bps'
    )
    print(pivot.round(0))

    print("\n" + "=" * 60)
    print("分析完成。")
    print("=" * 60)
```

---

## 4. 常见误区

**误区一："waterfall 实现很简单——就是把损失一层层往下倒。"**

Waterfall 的逻辑看似简单，但实现中容易出错的细节很多。最常见的问题：

1. 混淆了"pool notional 百分比"和"tranche notional 百分比"：总损失占 pool 的 X%，但在计算某层的损失率时，应该用"该层吸收的损失 / 该层的名义本金"，而不是"该层吸收的损失 / pool 总名义"。
2. 忘记处理边界条件：当总损失恰好等于 attachment point 时，该层损失 = 0（还是 > 0）？当总损失超过 detachment point 时，该层损失 = detachment - attachment，不能再多。
3. 假设 entity 违约的先后顺序影响 waterfall 结果：对于只关心最终总损失的分析（如你在这里做的），顺序无所谓。但对于考虑 coupon 现金流和 excess spread 的完整分析（更贴近实务），违约的时间顺序很重要——因为早期违约意味着 coupon 现金流提前停止，降低保护缓冲。

**误区二："只要我的 Monte Carlo 模拟次数足够多（如 100 万次），结果就是精确的。"**

对于 senior 层——它的期望损失可能只有 0.01% 量级——即使 100 万次模拟也可能不够。几个极端路径（大量 entity 同时违约）对 senior 层的期望损失有不成比例的影响，而这些路径可能在整个模拟中只出现几次甚至不出现。

这就是为什么实务中很多 CDO 定价不是纯 Monte Carlo，而是用的半解析方法（L3 中提到的 Gaussian quadrature 对 M 积分）——它直接计算条件期望，不需要"幸运地"采样到极端路径。

使用更高精度的数值积分方法（如 Gauss-Hermite quadrature）是更好的选择：

```python
def semi_analytic_cdo_price(cdo, default_probs, rho):
    """
    半解析 CDO 定价：对 M 用 Gaussian quadrature 积分。
    避免 Monte Carlo 的尾部采样问题。
    """
    from numpy.polynomial.hermite import hermgauss
    n_nodes = 32  # 足够精确

    nodes, weights = hermgauss(n_nodes)
    # Hermite quadrature 节点是针对 e^(-x^2) 权重的
    # 需要调整为标准正态积分的 scaling
    m_values = nodes * np.sqrt(2)        # 转换到 N(0,1) 分布的节点
    w_adjusted = weights / np.sqrt(np.pi)  # 调整权重

    thresholds = norm.ppf(np.clip(default_probs, 1e-10, 1-1e-10))

    expected_losses = {t.name: 0.0 for t in cdo.tranches}

    for m, w in zip(m_values, w_adjusted):
        # 条件违约概率
        cond_probs = norm.cdf(
            (thresholds - np.sqrt(rho) * m) / np.sqrt(1 - rho)
        )

        # 条件独立性下的违约数量分布（大篮子近似）
        # 对于 10 个 entity，可以用卷积精确计算
        expected_n_defaults = cond_probs.sum()
        # 简化：将条件违约概率视为违约率，计算期望总损失
        # 更精确的版本需要计算违约数量的完整分布（泊松二项分布）
        expected_pool_loss_rate = expected_n_defaults * (1 - cdo.recovery_rate) / cdo.n_entities

        # Waterfall：这里用期望值做近似
        # 完整的半解析方法需要计算违约数量的完整分布然后对 waterfall 求期望
        # 此处做简化的"大篮子近似"——仅供教学演示
        result = cdo.waterfall(int(round(expected_n_defaults)))
        for t in cdo.tranches:
            expected_losses[t.name] += w * result['tranche_loss_pct'][t.name]

    return expected_losses
```

**误区三："我的模型已经包括了相关性分析，所以我已经充分理解了风险。"**

相关性分析告诉你的是：**在给定模型假设下**，各层风险对相关性参数的敏感度。但 L4 告诉我们的核心教训是：**在真正的危机中，模型本身的结构性假设也可能崩溃。** 相关性敏感度分析不能替代对 model risk（模型风险）的理解。

你的代码应该包含一个"模型局限性"注释块——如 §3.2 的代码骨架所示。这是 L4 "健康的不信任"在工程实践中的体现。

---

## 5. 动手任务

1. **基础实现：** 用 §3.2 的代码骨架，在 `notebooks/cdo-waterfall.ipynb` 中完成整个 CDO waterfall 分析。验证各层期望损失和 breakeven spread 的数量级是否合理。
2. **扩展分层：** 将 CDO 从 3 层扩展到 5 层结构：Equity (0-3%), Junior Mezz (3-7%), Senior Mezz (7-12%), Junior Senior (12-22%), Super Senior (22-100%)。观察"相关性微笑"是否在你的模拟中浮现——各层对 ρ 的敏感性是否呈现 U 形？
3. **加入时间维度：** 当前瀑布流假设违约发生在同一时刻。扩展模型——假设违约在 0 到 T 时间均匀发生（用指数分布模拟违约时间）。早期违约对 equity 层的影响是否更大？（提示：有 excess spread 缓冲的情况下可能是相反）
4. **对比 t-Copula：** 将 Gaussian Copula 替换为 t-Copula（自由度 ν = 4）。对比两种 copula 下 senior 层的期望损失差异。t-Copula 下的 senior spread 是否更高？这验证了尾部依赖的重要性。
5. **对比半解析方法：** 用 Gaussian quadrature 半解析方法重新计算期望损失。对比 Monte Carlo 结果——特别是 senior 层的收敛性。半解析方法是否更"稳定"（对小概率事件的处理）。

---

## 6. 本节验收

- 能用 Python 实现完整的 CDO waterfall（包括正确处理边界条件）
- 能实现 Gaussian Copula 单因子模型，并通过验证边际违约率来确认正确性
- 能计算并解释各层的期望损失和 breakeven spread
- 能从敏感度分析图中验证：ρ 越高 → equity 风险越低、senior 风险越高
- 能在代码中标注模型假设和局限性（践行 L4 的"健康不信任"）

若无法完成：
- 问题 1 → §2.1（waterfall 代码）
- 问题 2 → §2.2（Gaussian Copula 实现）
- 问题 3 → §2.3（期望损失计算）
- 问题 4 → §2.4（相关性敏感度分析）
- 问题 5 → §3.2（完整代码骨架中的"模型局限性"注释块）

---

## 7. 自测题

**题 1（实现）**：在 waterfall 函数中，为什么使用 `min(loss_to_allocate, remaining[tranche.name])` 而不是直接把 `loss_to_allocate` 分配到该层？

<details>
<summary>查看答案</summary>

因为每一层的吸收能力是有限的——最多只能吸收它自己的全部名义本金（detachment - attachment 对应的金额）。如果总损失超过了该层的厚度，超出的部分需要"瀑布"到下一层（更 senior 的层）。

例如：Equity 层厚度=3%（$300K），如果总损失=$600K，Equity 层只能吸收 $300K（全部本金），剩下的 $300K 需要由 Mezzanine 层吸收。

`min(loss_to_allocate, remaining)` 正好实现了"该层吸收能力 = 该层剩余名义本金"的逻辑。
</details>

**题 2（调试）**：你运行 Gaussian Copula 模拟后发现：simulated default probability for entity 3 = 0.055，但你的输入 default_probs[3] = 0.04。偏差 = 0.015。这是 bug 吗？如何诊断？

<details>
<summary>查看答案</summary>

偏差 = 0.015（即 1.5%），对于 100,000 次模拟来说，这有点大（标准误差约 sqrt(0.04 × 0.96 / 100000) ≈ 0.00062）。它可能是：

1. **统计噪声：** 运行多次（不同 seed），看偏差是否持续。如果换了 seed 后偏差消失或变小，就是噪声。

2. **代码 bug：** 检查阈值计算 —— `norm.ppf(default_probs)` 是否正确。检查因子结构 —— 是否误用了相同的 Z_i 或 M。

3. **种子问题：** 如果只运行了一次，恰好这次的 M 和 Z 组合导致了某个 entity 的违约概率偏高。

诊断步骤：
```python
# 检查阈值
print(f"Thresholds: {thresholds}")
print(f"Expected: {norm.ppf(default_probs)}")

# 多次模拟
for seed in range(5):
    defaults = gaussian_copula_default_simulation(
        default_probs, rho=0.3, n_sims=100_000, seed=seed
    )
    simulated = defaults.mean(axis=0)
    max_dev = np.max(np.abs(simulated - default_probs))
    print(f"Seed {seed}: max deviation = {max_dev:.4f}")
```
</details>

**题 3（分析）**：你的相关性敏感度图显示：Senior 层在 ρ=0.0 时的期望损失 ≈ 0.0001（0.01%），在 ρ=0.9 时的期望损失 ≈ 0.015（1.5%）。两者相差 150 倍。但 Senior 层的 breakeven spread 只从 2 bps 涨到 333 bps（167 倍）。为什么这两个倍数不完全一致？

<details>
<summary>查看答案</summary>

公式：Breakeven spread = E[Loss%] × 10000 / DV01

如果假设 DV01 是常数（如 4.5），那 breakeven spread 应该和 E[Loss%] 成正比。150 倍和 167 倍之间的差异（约 11%）可能来自：

1. **DV01 随 ρ 变化：** 严格来说，DV01 不是常数——它取决于各层的生存概率曲线。在高相关性下，senior 层的 survival probability 曲线下降得更快 → 有效 duration 更短 → DV01 更小 → 给定 E[Loss%] 的 spread 更高。这个效应方向解释了为什么 spread 的增长倍数（167×）大于 E[Loss] 的增长倍数（150×）。

2. **数字精度：** E[Loss%] = 0.0001 和 = 0.015 都有 Monte Carlo 噪声（对 100,000 次模拟）。两个数字的比值对噪声敏感。

3. **简化 DV01 的误差：** 使用常数 DV01=4.5 是对真实 RPV01（risky PV01）的粗略近似。真实的 RPV01 取决于各层的风险特征。

要得到精确的一致性，需要用各层各自的 RPV01 而非统一的 DV01。
</details>

---

## 8. 后续连接

- **notebooks/cdo-waterfall.ipynb：** 本节的完整代码应放在这个 notebook 中
- **DV05-L3（CDO 分层）**：本节的 Gaussian Copula 是 L3 理论的代码实现
- **DV05-L4（2008 复盘）**：本节的 stress test 场景来自 L4 的历史教训
- **FN02（Monte Carlo 方法）**：更高级的 Monte Carlo 技术（importance sampling、Quasi-Monte Carlo）用于处理尾部概率
- **QC MQ03（多元统计）**：多元正态分布和 Copula 的数学背景
- **CD Capstone（Capstone 项目）**：将本节的 CDO 模型扩展为完整的定价和对冲分析工具

---

## 9. 来源 / 核验

| 事实 | 来源类型 | 核验日期 | 失效条件 |
|------|---------|---------|---------|
| CDO waterfall 逻辑 | Hull §26；市场公开（CDX/iTraxx tranche 规则） | 2026-07 | — |
| Gaussian Copula 单因子模拟 | Li (2000); Hull §26.5 | 2026-07 | — |
| 10-entity CDO 参数和违约概率 | 教学构造 | 2026-07 | — |
| 各层 attachment/detachment | CDX/iTraxx 标准 tranche 的市场惯例（简化版） | 2026-07 | 指数规则更新 |
| Breakeven spread 近似公式 | Hull §26.3 | 2026-07 | — |
| 半解析定价方法（Gaussian quadrature 对 M 积分） | Gibson (2004); 业界实践 | 2026-07 | — |
| 模型局限性清单 | 教学构造（基于 L4 的 2008 复盘） | 2026-07 | — |
| 代码骨架和变量命名 | 教学构造 | 2026-07 | — |
