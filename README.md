# ws-treasure

> 各种看着有用其实没用的 Skill —— 专为 **Antigravity** 优化的个人 Skill / Plugin 合集仓库。

本仓库采用**分目录独立模式**：每个一级子目录都是一个结构完整、可单独安装的 Antigravity Plugin（同时也包含独立的 `skills/` 目录，方便按需单取）。

---

## 目录索引

| 名称 | 类型 | 简介 | 文档 |
| :--- | :--- | :--- | :--- |
| [`en-bridge`](./en-bridge) | Plugin / Skill | 中英桥接执行器：将中文需求重构为结构化英文任务书，委派独立纯英文子代理执行后高质量回译为简体中文（面向编程开发与学术科研） | [查看文档](./en-bridge/README.md) |

> 更多 Skill 持续收录中……

---

## 快速安装单个插件 / Skill（Antigravity）

先将本仓库克隆到本地任意目录：

```bash
git clone https://github.com/wsdabaichui/ws-treasure.git
```

以下以安装 **`en-bridge`** 为例（安装其他目录只需替换文件夹名）：

### 方式一：作为 Plugin 安装（推荐，支持在 UI 中一键开关）

将对应子目录复制到 Antigravity 全局插件目录：

**Windows（PowerShell）：**

```powershell
Copy-Item -Recurse -Force ".\ws-treasure\en-bridge" "$env:USERPROFILE\.gemini\config\plugins\en-bridge"
```

**macOS / Linux：**

```bash
cp -r ./ws-treasure/en-bridge ~/.gemini/config/plugins/en-bridge
```

> **进阶（免手动复制，随时 `git pull` 更新）**：也可以不复制文件，直接在 `~/.gemini/config/plugins.json` 中注册本仓库路径：
>
> ```json
> {
>   "entries": [
>     {
>       "path": "~/path/to/ws-treasure",
>       "include_only": ["en-bridge"]
>     }
>   ]
> }
> ```

### 方式二：仅作为独立 Skill 安装

如果只想使用单个 Skill 而不启用 Plugin 封装，将其 `skills/<name>` 复制到全局技能目录即可：

* **Windows**：`%USERPROFILE%\.gemini\config\skills\en-bridge\`
* **macOS / Linux**：`~/.gemini/config/skills/en-bridge/`

> 请勿同时安装同一项的 Plugin 版与独立 Skill 版，以免重复加载。

---

## 仓库结构约定

后续新增 Skill / Plugin 时，只需按如下独立目录模板追加即可：

```text
ws-treasure/
├── README.md                    # 总索引文档
├── LICENSE                      # MIT 许可证
├── .gitignore
└── <plugin-name>/               # 每个子目录是一个独立 Plugin
    ├── plugin.json              # Antigravity 插件清单
    ├── README.md                # 该插件的详细使用说明
    └── skills/
        └── <skill-name>/
            ├── SKILL.md         # 核心指令
            └── references/      # 可选参考文档 / 术语表
```

---

## License

[MIT](./LICENSE) © 2026 [wsdabaichui](https://github.com/wsdabaichui)
