# 术语表与不翻译白名单（`en-bridge`）

本文件用于保证 `en-bridge` 在**编程开发**与**学术科研/论文**场景下中英互译的一致性与准确性。你可以随时在底部“用户自定义术语区”追加自己的常用词汇。

---

## 一、严格不翻译白名单

以下内容在中译英与英译中两个方向都必须**保持原样**：

* **代码与系统元素**：代码块内容、变量名、函数名、类名、模块/包名、API 端点、SQL、正则、CLI 命令、命令行参数、环境变量、配置项键名。
* **路径与标识**：文件路径、目录名、URL、Git 分支名/Commit Hash、Issue/PR 编号、版本号。
* **日志与报错**：原始报错信息、Exception 名称、Stack Trace、HTTP 状态码。
* **科研元数据**：论文英文原标题、作者姓名、期刊/会议简称（如 `NeurIPS`、`ICML`、`CVPR`、`Nature`、`IEEE`）、DOI、arXiv ID、PMCID、数据集原名（如 `ImageNet`、`MIMIC-IV`）、数学公式及符号。
* **英文成品交付物**：用户明确要求起草或润色的英文论文正文、Abstract、Rebuttal、英文 README/PR 描述等，成品文本本身保留英文，仅将解释与修改建议翻译为中文。

---

## 二、编程开发术语策略

| 英文原词 | 建议中文呈现方式 | 备注 |
| :--- | :--- | :--- |
| `race condition` | 竞态条件（`race condition`） | 首次标注英文，后续可用中文或原词 |
| `deadlock` | 死锁 | 标准译名 |
| `idempotent` / `idempotency` | 幂等 / 幂等性 | 标准译名 |
| `hydration` | 水合（`hydration`） | 前端语境常保留原词 |
| `memoization` | 记忆化（`memoization`） | 避免误译为“备忘录” |
| `refactor` | 重构 | 标准译名 |
| `regression` | 回归（指功能退化/回归 Bug） | 注意与统计学“回归”区分 |
| `overhead` | 开销 | 如性能开销、内存开销 |
| `bottleneck` | 瓶颈 | 标准译名 |
| `boilerplate` | 样板代码 | 标准译名 |
| `breaking change` | 破坏性变更 | 标准译名 |
| `side effect` | 副作用 | 标准译名 |
| `dependency injection` | 依赖注入（DI） | 标准译名 |
| `edge case` | 边界情况 | 标准译名 |
| `AST` / `LSP` / `API` / `SDK` / `CLI` / `CI/CD` | 保留英文缩写 | 无需强行翻译 |

---

## 三、学术科研与论文术语策略

| 英文原词 | 建议中文呈现方式 | 备注 |
| :--- | :--- | :--- |
| `ablation study` | 消融实验（`ablation study`） | 机器学习/工程论文高频词 |
| `baseline` | 基线模型 / 基线方法（`baseline`） | 视上下文选词 |
| `benchmark` | 基准测试 / 基准数据集（`benchmark`） | 视上下文选词 |
| `ground truth` | 真实标签 / 真值（`ground truth`） | 避免直译为“地面真相” |
| `confounding variable` / `confounder` | 混杂变量 / 混杂因素 | 统计与医学科研常用 |
| `p-value` / `confidence interval` | `p` 值 / 置信区间（CI） | 保持规范统计写法 |
| `statistical significance` | 统计显著性 | 避免混用“重要性” |
| `generalization` | 泛化能力 | 机器学习语境 |
| `overfitting` / `underfitting` | 过拟合 / 欠拟合 | 标准译名 |
| `hallucination` | 幻觉 | 大模型语境 |
| `zero-shot` / `few-shot` | 零样本（`zero-shot`）/ 少样本（`few-shot`） | 可保留原词 |
| `reproducibility` | 可复现性 | 标准译名 |
| `state-of-the-art (SOTA)` | 当前最优（`SOTA`） | 常保留 `SOTA` |
| `rebuttal` | 审稿回复（`rebuttal`） | 投稿流程高频词 |
| `supplementary material` | 补充材料 | 标准译名 |
| `related work` | 相关工作 | 论文章节名 |

---

## 四、用户自定义术语区

> 按相同格式在下方追加你的专属词汇；当本区与上方规则冲突时，**以本区为准**。

| 中文说法 | 对应英文（中译英） | 回译中文偏好（英译中） | 备注 |
| :--- | :--- | :--- | :--- |
| （示例）微调 | `fine-tuning` | 微调 | 仅作示例，可随时替换或追加 |
