# 贡献指南

## 施工前必读（顺序阅读，不可跳过）

施工者在写任何一个字之前，必须完整阅读以下文档。它们定义了什么是对、什么是错、什么是 A 级、什么不达标：

| 序号 | 文档 | 用途 |
|------|------|------|
| 1 | [BLUEPRINT.md](BLUEPRINT.md) | 全课程蓝图——Phase 划分、课程清单、每课的 lesson 设计和依赖关系 |
| 2 | [可读性/STANDARDS.md](可读性/STANDARDS.md) | 内容开发规章——文件组织、syllabus 结构、lesson 10 节结构、DC 特有规则、质量分级、硬门槛 |
| 3 | [可读性/WRITING-PATTERNS.md](可读性/WRITING-PATTERNS.md) | Before/After 速查表——10 个最常见写作错误的对照修正，全部适配衍生品/金融工程语境 |
| 4 | [Quant-Courses 可读性/课程语言与可读性标准.md](../Quant-Courses/可读性/课程语言与可读性标准.md) | 上游写作规范——DC 继承并适配 QC 的语言哲学 |

---

## Lesson 硬门槛自检清单

每节 lesson 完工后，必须逐条核对以下清单。任一条未通过，该节不可标注为 A 级：

- [ ] **均行 >= 300**：运行 `bash scripts/verify.sh --depth`，课程均行不低于 300（单节不低于 200）
- [ ] **§§0-9 全部有内容**：运行 `bash scripts/verify.sh --skip`，无 `（略）` 标记，无空节占位
- [ ] **§7 自测答案折叠**：运行 `bash scripts/verify.sh --details`，所有答案使用 `<details>` 折叠，覆盖率 >= 90%
- [ ] **§9 来源核验表完整**：至少 3 行，每行含法域、核验日期、失效条件
- [ ] **术语引入规范**：新术语首次出现时先建问题空间再给定义（参见 STANDARDS §5.2）
- [ ] **worked example + fading 变式**：至少 1 个完整 worked example，后跟至少 1 个 fading 变式（减少引导、增加独立性）
- [ ] **至少一次预测纠错循环**：先暴露直觉，再用数学/数据纠正（参见 STANDARDS §4.2.5）
- [ ] **推导不是跳步**：任何数学推导的每一步必须标注"为什么这步成立"（用了什么假设、什么等价变换）
- [ ] **Python 代码可运行**：不是伪代码——是完整的、有输出的 notebook cell。关键变量 print 出来。标注每个输出的金融含义
- [ ] **Payoff 图规范**：任何衍生品/产品引入时必须包含 payoff 图和 4 种场景分析（大涨/小涨/小跌/大跌）
- [ ] **模型假设显式标注**：每个定价模型显式列出所有假设（参见 STANDARDS §7.2 #3）
- [ ] **模型假设失效后果已标注**：每个假设在真实市场中不成立时的后果已标注（参见 STANDARDS §7.2 #4）
- [ ] **判断性结论不写成教条**：任何判断性结论写成可检验假设，不写成教条（参见 STANDARDS §7.2 #7）

---

## PR 流程

1. **开工前**：在 BLUEPRINT.md 的对应课程处确认 lesson 设计无误
2. **施工中**：每个 lesson 完工后自行运行硬门槛自检清单
3. **完工后**：运行 `bash scripts/verify.sh --all`，所有检查项 通过
4. **代码验证**：所有 Python 代码必须在提交前实际运行并确认输出合理
5. **提交 PR**：Fork 本仓库 → 修改内容 → 提交 PR，附：
   - 修改说明
   - `verify.sh --all` 完整输出
   - Python notebook 的运行截图或关键输出
6. **Review**：至少一人 Review 通过后合并

---

## 质量分级

见 [可读性/STANDARDS.md](可读性/STANDARDS.md) §七。摘要：

| 等级 | 含义 | 最低要求 |
|------|------|---------|
| A | 可独立学习 | syllabus + lesson + 动手任务 + 自测 + 交付物模板 + good/bad examples + Python notebook，全部硬门槛通过 |
| B | 可学习但不完整 | syllabus + lesson 完整，缺 examples 或交付物模板或 Python notebook |
| C | 骨架 | syllabus 完整但 lesson 只有标题和要点 |
| D | 占位 | 仅 syllabus 完成，无 lesson 内容 |

**DC 特别要求：** A 级课程必须有至少一个完整、可运行的 Python notebook（.ipynb），放在课程的 `notebooks/` 目录下。没有 Python notebook 的课程最高只能到 B 级。

---

## 文件命名规范

见 [可读性/STANDARDS.md](可读性/STANDARDS.md) §2.2。摘要：

| 文件类型 | 格式 | 示例 |
|---------|------|------|
| 课程目录 | `{CODE}-{中文名}/` | `DV01-期权理论基础/` |
| Syllabus | `syllabus.md` (固定) | |
| Lesson | `L{num}-{标题}.md` | `L1-期权的payoff图.md` |
| 课程 README | `README.md` (固定) | |
| Python Notebook | `{描述}.ipynb` | `bs-pricing.ipynb` |
| 合格样例 | `good-{描述}.md` | `good-payoff-diagram.md` |
| 不合格样例 | `bad-{描述}.md` | `bad-delta-hedge.md` |
| 参考文件 | `{描述}.md` | `official-sources.md` |
| Review Checklist | `review-checklist.md` (固定) | |

---

## DC 特有施工注意

1. **数学推导的完整性**：DC 的数学要求高于 QC 和 WC。每一步推导不能跳——标注"这一步用了什么假设/什么等价变换"。学生应该能跟着推导自己在纸上复现。

2. **Python 代码是交付不是演示**：每一段代码必须完整可运行。不能出现 `# TODO: implement this` 或 `...` 省略。关键中间变量必须 print 出来并标注金融含义。

3. **Payoff 图是第一优先**：任何衍生品、产品、策略——在讨论定价、风险、对冲之前，必须先画 payoff 图。Payoff 图要标注四个象限（标的价格涨/跌 × 你做多/做空）。

4. **卖方视角与买方视角并重**：特别是 DV07（结构化产品），要从两个视角各写一遍：买方看到的 payoff 和风险 vs 卖方看到的 Greeks 和对冲成本。不能只写一个视角。

5. **模型假设不能省略**：每个定价模型（BS、Hull-White、SABR、Gaussian Copula 等）必须显式列出所有假设。更重要的是——标注"每个假设在真实市场中不成立时，后果是什么"。

6. **与 QC/WC 的交叉引用**：当 DC 内容与 QC 或 WC 有交集时，明确标注引用关系。例如："如果你学过 QC 的 QF04 市场微观结构，这里对冲滑点的分析是对 QF04 的衍生品场景应用。"
