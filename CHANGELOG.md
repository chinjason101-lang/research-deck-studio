# 更新日志 / Changelog

本文件记录 **研讲工坊（Research Deck Studio）** 自首次公开发布以来的主要变更。

版本编号遵循语义化版本预发布约定（例如 `v0.3.0-preview.1`），面向使用者的版本定位为 **v0.3 Preview**。当前仓库从 v0.3 Preview 起独立公开维护，不包含此前早期试验阶段的历史提交记录。

---

## [0.3.0-preview.1] — v0.3 Preview（2026-12-19）

首个公开预览版本，定位为轻量、标准的开源 Agent Skill，面向科研与专业汇报的人机协作场景。

### 核心内容 / Included

- **标准 Agent Skill 安装包（`research-deck-studio/`）**：包含 1 份核心入口指令 `SKILL.md`、3 份按需查阅参考文档与随包分发的 `LICENSE`（无自研脚本、无额外运行依赖、不绑定特定 PPT 工具）：
  - `references/narrative-and-visual-craft.md`：科研叙事重组、按时长取舍、代表页视觉语言、原图与原创示意取舍、多面板图拆解及试讲演练参考（附案例对应公开论文引用与 DOI）。
  - `references/evidence-and-claims.md`：出处回查、对照与分母核验、证据归属分层、因果与机制边界、图文冲突及定量重绘/估读把关参考（附案例对应公开论文引用与 DOI）。
  - `references/delivery-and-revision.md`：交付能力预检、用户手调保护与回流、版本分叉处理、局改影响控制、合并串看及讲稿/备注同步参考。
- **面向人与 AI Agent 的公开文档**：提供默认中文 [README.md](README.md)、英文 [README.en.md](README.en.md)、面向 AI Agent 的识别与安装指南 [AGENTS.md](AGENTS.md)、标准 [MIT 许可证](LICENSE) 与简洁贡献指南 [CONTRIBUTING.md](CONTRIBUTING.md)。

### 已完成的基础验证 / Verified Scope

- **内部定版候选（`research-deck-studio-v03`）**：完成 v0.3 候选设计与定版审阅、本机用户目录安装与结构校验、本机 Codex App Server 发现、Codex CLI 显式加载与基础行为验证，以及轻量科研场景中的部分参考文档按需读取。
- **公开候选（`research-deck-studio`）**：完成官方 `quick_validate.py` 结构校验、隔离临时环境中的本地 ZIP 解压安装/发现/单份显式加载与重名恢复对照（覆盖用户级 `$CODEX_HOME/skills/research-deck-studio` 与项目级 `.agents/skills/research-deck-studio`），以及无隐私风险轻量科研情境下的单轮 Codex CLI 在线显式调用与基本行为验证（该单轮问答未触发额外读取 `references/*.md`，不作为完整科研 PPT 质量验证）。

### 当前未验证与已知边界 / Current Limitations

- 公开候选在更复杂场景中按需触发读取全部 3 份 `references/*.md` 的独立在线复验尚未完成；
- 尚未完成在完整真实科研汇报任务中的端到端试用；
- 尚未验证实际长任务中的综合视觉质量与协作效率；
- 尚未验证与完整 PPT 制作工具联动及特殊对象（图表数据、公式、动画、备注等）的导出保真；
- 尚未单独实测桌面端 Skill 选择器点选及自然语言自动触发；
- 尚未针对本公开仓库完成 `$skill-installer` 安装端到端实测；
- 尚未验证其他 Agent 宿主平台的实际兼容性；
- Skill 主体与参考文档目前为中文编写，且方法论与案例主要源于理工科科研汇报实践，英文及其他语言场景、其他学科的实际适用效果有待共同验证与完善。
