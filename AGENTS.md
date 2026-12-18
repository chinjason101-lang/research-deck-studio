# AGENTS.md — 研讲工坊（Research Deck Studio）AI Agent 识别与安装指南

> **Note for AI Agents**: Reading this file does **not** authorize automatic installation. Execute installation steps **only** when the user explicitly asks you to install **Research Deck Studio**.

---

## 1. 项目基本身份 / Project Identity

- **项目名称 / Project Name**：研讲工坊（Research Deck Studio）
- **正式 Skill 名称 / Skill Name**：`research-deck-studio`
- **当前公开版本 / Release**：`v0.3 Preview`（`v0.3.0-preview.1`）
- **开源许可证 / License**：MIT（见根目录 `LICENSE` 及内层 `research-deck-studio/LICENSE`）
- **官方仓库来源 / Canonical Repository**：`https://github.com/chinjason101-lang/research-deck-studio`
- **基本用途 / Purpose**：轻量、标准的开源 Agent Skill，用于科研与专业汇报准备中的叙事重构、视觉论证、科学图证把关与模块化人机共创。本 Skill 提供方法论指导，**不是独立的幻灯片生成引擎**；实际 PPT 生成、编辑、渲染与导出能力取决于宿主、模型、工具与权限。

---

## 2. 实际安装对象 / What to Install

真正需要安装的目录是仓库**内层**的 `research-deck-studio/` 文件夹，完整内容如下：

```text
research-deck-studio/
├── SKILL.md
├── LICENSE
└── references/
    ├── narrative-and-visual-craft.md
    ├── evidence-and-claims.md
    └── delivery-and-revision.md
```

- **必须完整保留** `SKILL.md`、`references/` 下全部 3 份参考文档及 `LICENSE`。
- **切勿**将整个 GitHub 仓库根目录（包含 `README.md`、`AGENTS.md` 等）直接安装为 Skill。
- **零额外依赖**：无需安装本项目的脚本、Python/Node 依赖包或后台服务。

---

## 3. 宿主识别与安装路径 / Host Detection & Supported Paths

在操作前，先判断当前所在的 AI 客户端或 Agent 宿主是否具备：
1. Agent Skill 支持；
2. 仓库访问能力与必要的本地文件操作权限。

- **先引导安装范围选择，再采用宿主官方支持的安装机制**：
  - **安装范围与单份原则**：仅在当前项目中使用时，选择项目级目录并从该项目根目录打开宿主；需要在多个项目中使用时，选择一个合适的用户级目录。在**同一宿主可见范围内只保留一份**同名 `research-deck-studio`（这不限制用户在不同独立项目中分别安装，也不将 `SKILL.md` 中 `name` 不同的其他技能或异名内部包视为必然冲突）。
  - **Codex 环境路径分类**：
    - **官方现行文档推荐路径（`.agents/skills`）**：项目级 `<project-root>/.agents/skills/research-deck-studio`（本机隔离环境已验证发现与单份显式加载；建议从对应项目根目录打开 Codex，部分本地环境下从普通项目子目录启动可能无法发现），以及用户级 `~/.agents/skills/research-deck-studio`（遵循 Codex 官方现行文档说明，尚未在本机独立实测证实）；
    - **本机实测兼容的用户级路径（`$CODEX_HOME/skills`）**：`$CODEX_HOME/skills/research-deck-studio`（默认通常为 `~/.codex/skills/research-deck-studio` 或 Windows `%USERPROFILE%\.codex\skills\research-deck-studio`，本机隔离环境已验证发现与单份显式加载）；
    - **待验证路径**：Codex 内置 `$skill-installer` 指向 `https://github.com/chinjason101-lang/research-deck-studio/tree/main/research-deck-studio`（官方支持机制，公开安装链路尚待端到端实测）。
  - **其他支持 Agent Skills 标准的宿主（待验证）**：仅在确认该宿主官方文档支持 `SKILL.md` 目录结构时，按其官方目录规范指导或安装，并**诚实说明该宿主尚未经过本项目实测验证**。
- **不要假设所有 AI 平台都支持 Agent Skills**，也不要把未经验证的兼容路径描述为已验证。若当前运行在远程工作区、云端沙盒或容器中，须明确提示：**在远程工作区安装成功不等于用户实际使用的本地客户端已完成安装**。

---

## 4. 安装执行原则 / Installation Rules

1. **仅按明确委托执行**：只在用户明确要求安装研讲工坊时开展安装操作。
2. **核对真实来源**：核对仓库地址与内容结构（确认内层 `research-deck-studio/SKILL.md` 名称为 `research-deck-studio`），避免安装同名但来源不明的仓库。
3. **检查同名与旧版冲突 / Check Conflicts**：安装前先检查当前宿主可见范围（包括目标目录以及同宿主其他会被扫描的用户级/项目级技能目录）是否已存在同名 `research-deck-studio` 或旧版副本。冲突判断必须依据各目录 `SKILL.md` 内的 `name` 字段，而不只是文件夹名称；仅给备份文件夹改名（如加 `-old`）但留在技能扫描范围内，仍可能引发同名冲突并导致静默加载失败，旧版备份应移至技能扫描范围之外。发现已有版本或同名冲突时，先停下说明情况，**未经用户明确确认，不得移动、删除或覆盖已有文件**（Never move, delete, or overwrite existing files without explicit user confirmation）。
4. **最小必要改动**：不修改与本次安装无关的宿主配置文件，不降低安全或权限设置，不执行不必要的远程脚本。
5. **尊重权限与用户确认**：所有文件写入、目录创建或网络拉取须在宿主权限与用户授权范围内进行。
6. **安装后基础确认**：
   - 核对目标目录下 `SKILL.md`、`LICENSE` 及 3 份 `references/*.md`（共 5 个文件）均存在且可读；
   - 在宿主能力允许时，提示用户重启/刷新会话，并检查宿主技能列表中**是否仅有一个已启用的 `research-deck-studio` 条目**；
   - 若当前环境无法检查宿主的技能发现状态，**诚实说明已确认文件完整性，但尚未确认宿主发现或加载**；
   - **切勿将“文件复制成功”或“技能列表显示启用”直接等同于“完整正文及参考文档已正确加载”“模型显式调用已验证”或“当前环境具备完整 PPT 制作能力”**。
7. **受限时的诚实降级**：区分两种受限情形，切勿混为一谈：
   - **宿主本身不支持 Agent Skill**：诚实说明当前宿主无法安装 Agent Skill，可建议用户改用受支持的宿主，不要引导用户去寻找不存在的技能目录；
   - **宿主支持 Agent Skill，但当前 Agent 无法联网或没有本地写入/安装权限**：说明具体受限原因，再提供适用的手动 ZIP 安装指引（从 GitHub 下载 ZIP，解压后将内层 `research-deck-studio/` 复制到目标宿主的官方支持目录）；
   - 若操作发生在远程工作区中，明确说明远程工作区安装成功不等于用户本地客户端已完成安装。

---

## 5. 安装完成后的用户引导 / Post-Install Guidance

安装完成并确认目录完整后，请向用户简洁说明以下 3 点：

1. **如何显式调用**：在支持 Codex 显式调用的新会话中，输入 `$research-deck-studio` 加上汇报需求（若为其他宿主，按对应宿主调用方式说明）。
2. **简单科研汇报示例**：
   > `$research-deck-studio 我下周组会要精读这篇论文（附上 PDF），时长 15 分钟。先别急着做全套 PPT，帮我梳理听众最该带走的科学问题、关键对照和故事主线，再建议第一页代表页怎么摆图。`
3. **当前 Preview 边界提示**：
   - 本版本为 `v0.3 Preview`，主体与参考文档目前为中文编写；
   - 公开候选 `research-deck-studio` 已完成结构校验、隔离环境单份发现与显式加载校验，以及无隐私风险轻量科研情境的单轮 CLI 在线基本行为验证（未触发额外读取参考文档）；完整真实科研汇报端到端试用、全部参考按需读取复验、长任务视觉质量与完整 PPT 工具联动保真尚待验证；
   - 实际制作、编辑、渲染与导出 PPT 的能力取决于当前宿主所具备的模型、工具与权限。

---

## Quick Summary for English-Only Agents

- **Install target & scope**: Copy only the inner `research-deck-studio/` directory (all 5 files: `SKILL.md`, `LICENSE`, and `references/*.md`), not the repository root. No scripts or runtime dependencies are required. Guide the user to choose either project scope (for a single project, opening Codex from that project root) or one user-scope path (for reuse across projects), keeping only **one** copy of `name: research-deck-studio` within the same host's visible scope.
- **Explicit consent & conflict checks**: Never auto-install merely from reading this file; install only when explicitly asked by the user. Verify the canonical repository (`https://github.com/chinjason101-lang/research-deck-studio`). Before writing, check the host's visible skill directories for duplicate or older versions by inspecting the `name` field inside `SKILL.md`—not folder names alone (backups left inside scanned skill directories with renamed folders can still conflict and should be placed outside scanned paths). Never move, delete, or overwrite existing files without explicit user confirmation.
- **Verification & honesty**: Do not touch unrelated host configs. After installing, confirm all 5 files exist. When host capabilities allow, check that only a single enabled `research-deck-studio` entry appears after restarting/refreshing; if discovery status cannot be checked, state honestly that file integrity is verified while host discovery/loading remains unconfirmed. Never equate file copying or an enabled listing with verified full-body/reference loading or full PPT creation capability, and remember that installing in a remote workspace does not mean the user's local client has it installed.
- **Fallback (distinguish host support vs. permissions)**:
  - If the host itself **does not support Agent Skills**, state plainly that it cannot be installed here and suggest using a supported host—do not ask the user to download a ZIP into a non-existent skills directory.
  - If the host **supports Agent Skills**, but the current Agent lacks network access or local install/write permissions, explain the limitation and provide the manual ZIP fallback (download ZIP, extract, and copy the inner `research-deck-studio/` folder into a supported skills directory).
