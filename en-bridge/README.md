# EN-Bridge（中英桥接执行插件）

> **专为 Antigravity 优化** —— 基于 Antigravity 原生子代理隔离机制（`define_subagent` / `invoke_subagent` / `send_message` / `manage_subagents`）构建，面向**编程开发**与**学术科研/论文**场景。  
> 所属合集仓库：[wsdabaichui/ws-treasure](https://github.com/wsdabaichui/ws-treasure)

`en-bridge` 让你用**中文输入需求、看中文结果**，同时把真正的深度推理、代码排查、英文资料检索与学术审阅交由一个**完全独立的纯英文子代理（`en-executor`）**在干净的英文上下文中完成。

---

## 为什么不是让同一个 AI 自己“翻成英文再回答”？

如果只是写一段普通提示词让当前 AI“先把我的中文翻成英文、再用英文作答、再翻回中文”：
1. 中文原话已经进入同一上下文，并未实现真正隔离；
2. 同一轮输出三份文本，上下文迅速膨胀且 Token 消耗翻倍。

`en-bridge` 利用 Antigravity 的子代理隔离架构，把**语言转换层**与**任务执行层**彻底拆开：

```mermaid
flowchart LR
    U["用户（中文输入）"] --> O["主 Agent（意图重构 + 英文转译）"]
    O -->|"结构化英文任务书"| E["en-executor 子代理（纯英文推理 / 读代码 / 查资料 / 执行）"]
    E -->|"精准英文执行汇报"| O
    O -->|"去翻译腔 + 术语保真回译"| R["用户（简体中文结果）"]
```

### 核心特性

* **意图重构，而非机械直译**：将口语化、零散的中文诉求整理为包含 `Goal` / `Context` / `Constraints` / `Expected Deliverable` 的无歧义英文任务书，同时严禁擅自脑补未提及的需求。
* **纯英文独立上下文**：复杂排错、长论文精读过程中的大量文件读取和中间试错全部隔离在 `en-executor` 中，不污染主对话窗口；同一任务的后续追问通过 `send_message` 自动续接同一子代理。
* **交付物语言与汇报语言分离**：润色英文论文、起草英文 Abstract 或修改英文代码仓库时，成品文本保留地道英文，仅将分析过程与修改建议翻译为简体中文。
* **默认静默 + 按需透明**：默认静默执行只交付中文结果；需要检查英文 Prompt 时，一句话即可切换为“先确认再发”或“透明对照模式”。
* **内置双领域术语表与不翻译白名单**：附带 [glossary.md](./skills/en-bridge/references/glossary.md)，严格保护代码、命令、文件路径、报错原文、DOI、数学公式与专业缩写，并支持自定义扩展。

---

## 何时开启 / 何时关闭

`en-bridge` 并非万能加速器，按场景按需开启体验最好：

| 场景类型 | 是否推荐开启 | 原因 |
| :--- | :---: | :--- |
| 硬核底层技术排错、并发/分布式/复杂架构设计 | **推荐** | 一手英文技术语料推理更稳，且大量代码与日志阅读隔离在子代理中 |
| 英文论文审阅、方法论挑刺、润色与 Rebuttal | **推荐** | 对齐国际顶会/顶刊学术范式，避免中式英文直译与术语歧义 |
| 复杂任务但当前想法较口语化、零散 | **推荐** | 主 Agent 先做隐形 Prompt 结构化拆解，执行准确度更高 |
| 简单快问快答（写正则、查命令、改单行报错） | 不推荐 | 直接中文交互已足够好，套子代理反而增加等待时间 |
| 原生中文内容（中文论文、中文文档、本土业务） | 不推荐 | 中→英→中会造成语境损耗和翻译腔 |
| 高频短回合微调（样式、排版逐字调整） | 不推荐 | 中转延迟会打断快速迭代节奏 |

---

## 安装方式（Antigravity）

本目录同时符合 Antigravity 的 **Plugin 规范**与 **Skill 规范**，任选其一安装即可（请勿同时安装两份，以免重复加载）：

### 方式一：作为 Plugin 安装（推荐，支持在 UI 中一键启用/停用）

克隆仓库后将 `en-bridge` 目录复制到 Antigravity 全局插件目录：

**Windows（PowerShell）：**

```powershell
git clone https://github.com/wsdabaichui/ws-treasure.git
Copy-Item -Recurse -Force ".\ws-treasure\en-bridge" "$env:USERPROFILE\.gemini\config\plugins\en-bridge"
```

**macOS / Linux：**

```bash
git clone https://github.com/wsdabaichui/ws-treasure.git
cp -r ./ws-treasure/en-bridge ~/.gemini/config/plugins/en-bridge
```

> 也可以放到单个项目的 `.agents/plugins/en-bridge` 下供团队共享，或通过 `~/.gemini/config/plugins.json` 直接指向本地克隆的 `ws-treasure` 仓库（配合 `"include_only": ["en-bridge"]`）。安装完成后，新建对话即可自动发现并在 Antigravity 的 **Plugins / Customizations** 面板中管理开关。

### 方式二：仅作为独立 Skill 安装

如果你只需要 Skill 文件本身，将 `en-bridge/skills/en-bridge` 目录复制到全局技能目录：

* **Windows**：`%USERPROFILE%\.gemini\config\skills\en-bridge\`
* **macOS / Linux**：`~/.gemini/config/skills/en-bridge/`

---

## 使用指南

### 1. 开启方式

Skill 默认处于**关闭**状态，不会影响日常普通对话。在需要时于消息开头加上触发口令即可：

* **默认静默模式（只看中文结果）**：
  ```text
  开英文模式，帮我排查这个异步任务偶发死锁的根因并给出最小化修复方案。
  ```
  或：
  ```text
  用 en-bridge 帮我审阅这篇英文论文的 Method 部分，重点看实验设计和消融实验有没有漏洞。
  ```
* **先确认再执行模式**：
  ```text
  用 en-bridge（先给我看英文指令确认后再发）：帮我重构这个模块的缓存失效逻辑。
  ```
* **透明对照模式（回复末尾附带英文 Prompt）**：
  ```text
  开英文模式（透明模式），帮我润色这段英文 Abstract 并说明每处改动理由。
  ```

### 2. 多轮延续

开启后，针对**同一工程、同一问题或同一篇论文**的连续追问会自动复用现有的 `en-executor` 子代理延续上下文，无需每句话重复触发口令。

### 3. 关闭方式

* **手动关闭**：在当前对话中说一句 `退出英文模式`、`关闭 en-bridge` 或 `后面直接中文聊`，即可立即切回普通中文直接对话。
* **自然退回**：突然切换到无关的简单问答或中文原生写作任务时，会自动退回普通模式直接回复。
* **新建对话**：每个新对话默认均为关闭状态。

---

## 使用示例

### 示例 1：编程排错（静默模式）

* **你的输入**：
  > 开英文模式，这个 Go 服务在高并发下偶尔会报 `fatal error: concurrent map writes`，帮我定位哪里没加锁并顺手补个并发复现测试。
* **内部发生的事**：
  1. 主 Agent 将诉求整理为结构化英文任务书，保留 `fatal error: concurrent map writes` 原文；
  2. `en-executor` 在独立英文上下文中检索代码、定位共享 `map` 写入路径、编写最小修复并执行 `go test -race ./...` 验证；
  3. 主 Agent 将根因分析、改动文件链接与测试结果翻译为流畅的简体中文回报给你。

### 示例 2：英文论文润色与审阅

* **你的输入**：
  > 用 en-bridge 帮我改写下面这段英文 Introduction，让它更符合顶会学术风格，并指出逻辑跳步的地方。
* **最终输出**：
  * **润色后的英文成品原文**（保留纯正学术英文，不被翻成中文）；
  * **简体中文修改说明与逻辑漏洞清单**（清晰指出哪几句论证跳跃、为什么这样改）。

---

## 自定义术语表

打开 [skills/en-bridge/references/glossary.md](./skills/en-bridge/references/glossary.md)，在底部 **“用户自定义术语区”** 按表格格式追加你的专业词汇即可优先生效。

> **开源隐私提醒**：如果你准备向公开仓库提交修改，请不要将公司内部代号、未发表论文专有名称或其他涉密术语写入公开提交的 `glossary.md`。

---

## 兼容性说明

* 本插件**专为 Antigravity 优化**，依赖其原生子代理生命周期工具（`define_subagent`、`invoke_subagent`、`send_message`、`manage_subagents`）。
* 如需移植到其他支持 Agent Skills 规范的平台，只需替换 `skills/en-bridge/SKILL.md` 第 3 步中的子代理调用工具名称即可。

## License

[MIT](../LICENSE)
