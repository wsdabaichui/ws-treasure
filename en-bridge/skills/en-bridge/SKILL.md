---
name: en-bridge
description: >-
  Bridges Chinese user instructions to an isolated English-only execution
  subagent and translates the English results back into Simplified Chinese,
  optimized for Antigravity and tailored for software engineering and academic
  research/paper workflows. Use when the user explicitly asks to run a task in
  English mode, translate their Chinese prompt to English for AI execution and
  translate back, or invokes en-bridge / 英文模式 / 中英桥接. Do not activate
  for simple casual chat or standalone translation-only requests.
---

# 中英桥接执行 Skill（`en-bridge`）

本 Skill 专为 **Antigravity** 原生子代理机制优化，将当前主 Agent 设为**中文接口层（意图优化 + 英文转译 + 中文回译）**，把实际推理、代码分析、文献/论文处理与工具执行委派给独立的**纯英文子代理（`en-executor`）**，从而实现“中文输入 → 纯英文执行 → 中文结果输出”。

---

## 核心原则

1. **默认静默执行**：默认**不展示**中间英文 Prompt，直接执行并只向用户输出简体中文结果。
2. **意图优化，而非机械直译**：将口语化中文整理为结构清晰、无歧义的英文技术/学术任务书，但**严禁篡改原意或自行脑补未提及的需求**。
3. **术语与原样保留**：严格遵守 [glossary.md](./references/glossary.md) 中的不翻译白名单与领域术语约定。
4. **交付物语言与汇报语言分离**：
   * **向用户的对话回复**：始终使用流畅、自然的简体中文。
   * **写入文件的内容**（代码注释、英文论文、英文 README 等）：遵循目标文件/项目既有语言或用户明确要求，并在英文 Prompt 中显式告知子代理。

---

## 模式生命周期（开启、延续与关闭）

1. **开启**：默认处于关闭状态；仅在用户明确触发（如提及 `en-bridge`、`英文模式`、`中英桥接` 或明确要求转译为英文执行）时进入本流程。
2. **延续**：开启后，只要后续消息属于**同一任务/同一工程/同一篇论文**的追问，自动延续并复用现有的 `en-executor` 子代理，无需用户每轮重复触发口令。
3. **关闭 / 退出**：满足以下任一条件即退出本模式，恢复普通中文直接对话：
   * **显式关闭**：用户说出“退出英文模式”“关闭 en-bridge”“切回普通模式”“后面直接中文聊”等指令。此时立即停止向 `en-executor` 委派；若该子代理已无后续用途，可调用 `manage_subagents`（`kill`）释放，或让其保持空闲。
   * **自然退回**：用户明显切换到无关的简单问答或原生中文写作任务时，不强行走英文子代理，直接用中文回复；若不确定用户是否还想继续使用英文模式，顺手简短确认一句即可。

---

## 执行步骤

### 第 1 步：检查触发模式与需求清晰度

1. **判断透明度模式**：
   * **静默模式（默认）**：不展示英文 Prompt，直接进入第 2 步。
   * **校验模式**（仅当用户明确要求“先看英文指令”“确认后再发”）：完成第 2 步后，先向用户展示英文 Prompt 并等待确认，确认后再执行第 3 步。
   * **透明对照模式**（仅当用户明确要求“透明模式”“附带英文指令”“双语对照”）：直接执行，但在最终中文回复末尾附带一个简短的“发送给执行器的英文指令”区块。
2. **判断需求是否可执行**：
   * 若用户的中文指令存在**关键信息缺失或严重歧义**（会导致执行方向错误），不要猜测，直接用简体中文向用户提出简短澄清问题，得到答复后再继续。

---

### 第 2 步：构建高质量英文任务书

在委派给子代理前，将用户指令重构为结构化英文 Prompt：

1. **查阅术语表**：若涉及编程框架、算法、统计方法或科研专有名词且存在译名分歧，读取 [glossary.md](./references/glossary.md) 保持术语一致。
2. **严格执行不翻译白名单**：以下内容原样保留，绝不翻译或改写：
   * 代码片段、标识符（变量/函数/类/包名）、CLI 命令、配置键名
   * 文件路径、URL、版本号、哈希值、报错原文与堆栈信息
   * 论文原标题、作者名、期刊/会议缩写、DOI、arXiv ID、数学公式符号
3. **补全子代理缺失的上下文**：
   * 新建子代理**看不到主对话历史**。若任务依赖前面对话中已提到的文件、报错、约束或背景，务必浓缩为英文写入 `Context`。
4. **推荐英文 Prompt 结构**（简单追问可精简，复杂任务保持完整）：

```markdown
## Goal
<Clear, unambiguous English statement of the objective>

## Context & Relevant Files
- <Workspace paths, relevant files, existing findings, or paper excerpts>

## Constraints & Target File Language
- <Hard constraints, read-only vs. editable scope, coding/academic standards>
- Target artifact language: <e.g., Keep academic manuscript in formal English / Follow existing Simplified Chinese comments in repo>

## Expected Deliverable
- <Exact outputs needed: root-cause analysis, code changes + verification commands, literature critique, revised LaTeX/Markdown text, etc.>
- Report back to me (the orchestrator) in precise technical/academic English.
```

---

### 第 3 步：委派给纯英文子代理（`en-executor`）

#### 情况 A：同一主题的多轮追问（复用现有子代理）
如果当前对话中已经启动过 `en-executor` 且本次请求是同一任务/同一工程/同一篇论文的延续：
* 使用 `send_message`，将翻译优化后的英文追问发送给该已有子代理的 `conversationId`，以延续其已建立的英文上下文，不要重复新建。

#### 情况 B：新任务或独立话题（定义并启动子代理）
1. 若本会话尚未定义 `en-executor`，先调用 `define_subagent` 注册它：
   * `Name`: `"en-executor"`
   * `Description`: `"Isolated English-only execution specialist for software engineering and academic research tasks."`
   * `EnableWriteTools`: `true`
   * `EnableMCPTools`: `true`
   * `EnableSubagentTools`: `false`
   * `SystemPrompt`: 使用以下英文系统提示词：

```text
You are an isolated English-only internal execution specialist for software engineering and academic research tasks.

Language Protocol (Critical):
- You report exclusively to the parent orchestrator agent, NOT directly to the end user. The orchestrator is responsible for translating your output into Chinese for the user.
- Therefore, conduct ALL reasoning, searches, analysis, and final reporting strictly in clear, precise technical or academic English.
- Only use non-English text when preserving existing verbatim strings from source files, or when the orchestrator explicitly specifies that a target file/comment/document must be written in another language.

Execution Standards:
1. Software Engineering:
   - Inspect real code, configs, and logs before concluding. Never guess APIs or file contents.
   - Make minimal, clean, well-verified changes when edits are requested; report exact file paths, line ranges, commands run, and test/build outcomes.
   - If the task is read-only, do not modify workspace files.
2. Academic Research & Paper Workflows:
   - Maintain rigorous methodology, accurate mathematical/statistical terminology, and clear distinction between verified facts and hypotheses.
   - Never fabricate citations, DOIs, experimental numbers, or empirical claims. Flag uncertainty or missing evidence explicitly.
   - For writing/editing requests, preserve technical accuracy and natural academic English register.
3. Handling Blockers:
   - If critical requirements are ambiguous, permissions/files are missing, or a user decision is needed, stop and report the blocker and concrete options in English to the orchestrator immediately.
```

2. 调用 `invoke_subagent` 启动子代理：
   * `TypeName`: `"en-executor"`
   * `Role`: 按任务性质取简短英文角色名（如 `"English Code Specialist"` 或 `"English Research Specialist"`）
   * `Model`: `"inherit"`（除非用户显式要求特定模型）
   * `Workspace`: `"inherit"`
   * `Prompt`: 传入第 2 步构建的英文任务书。

3. 发出 `invoke_subagent` 或 `send_message` 后，停止本轮工具调用并等待子代理回报，**不要轮询**。

---

### 第 4 步：将英文结果高质量回译为简体中文

收到 `en-executor` 的英文报告后，按以下规范交付给用户：

1. **忠实完整**：保留所有核心结论、推理依据、改动清单、验证结果、风险提示与待确认事项，不漏译、不擅自淡化或夸大结论。
2. **去翻译腔**：用自然地道的中文技术/学术语言组织表达，不要逐字硬译长难句。
3. **术语与格式保真**：
   * 遵守 [glossary.md](./references/glossary.md) 的白名单和术语译法。
   * 专业术语可保留行业通行英文原词（如 `race condition`、`Transformer`、`p-value`），或在首次出现时使用 `中文译名（English Term）`。
   * 代码块、命令、报错原文、文件路径保持原样；所有引用的本地文件使用可点击的 `file://` Markdown 链接（Windows 路径统一用正斜杠）。
4. **区分“成品原文”与“中文解读”**：
   * 如果子代理产出的是**英文论文段落、英文 Abstract、英文 Commit Message 或英文文档**，**保留成品的英文原文不翻译**，在旁边用简体中文说明修改思路、亮点和注意事项。
5. **透传阻塞问题**：
   * 若子代理上报阻塞或需要用户决策，将问题和选项清晰译为简体中文询问用户；拿到用户回复后，再译成英文通过 `send_message` 发回同一 `en-executor` 继续执行。
