# Skill & MCP 插件清单

本文档记录 `/home/xyt/ai_skill/agent_skill_mcp` 仓库内所有 **Skill 插件**、**MCP 模板** 与 **仓库文档** 的分区、功能说明、场景归属及对应 GitHub 来源链接。

> 更新原则：每新增或移除一个插件时，同步更新本清单与 [sources.json](../sources.json)，并遵循“单插件单 commit”规范提交。

---

## 一、分区总览与场景映射

仓库采用 **“分类存储 + 扁平软链接激活”** 架构，共分 **6 个 Skill 分区**（30 个插件）与 **1 个 MCP 模板区**：

| 分区目录 | 定位 | 插件数 | 对应场景 Profile | 使用建议 |
| :--- | :--- | :---: | :--- | :--- |
| `skill/core/` | 跨场景通用基座 | 3 | `global` / `docs` / `novel` | 通用润色、找技能、编写 Agent 规范 |
| `skill/docs/` | 技术文档、架构图与项目总结 | 3 | `global` / `docs` / `code` | 写 README、规范文档、项目总结、Mermaid 图 |
| `skill/code/` | 通用软件工程与排障 | 10 | `code` | 仅挂载到代码项目，避免污染写作/小说场景 |
| `skill/design/` | UI/UX 设计、品牌与幻灯片 | 8 | `design`（精简 3 个） / `design-all`（全量 8 个） | 同类重叠较多，日常优先挂 `design` 精简集 |
| `skill/writing/` | 长文结构打磨与小说创作 | 4 | `novel` | 3 个通用写作技能按需点名，`fanqie-market-research` 允许自动触发 |
| `skill/learn/` | 互动学习与教学辅导 | 2 | `global` / `learn` | 苏格拉底问答教学 + 本地网页画图学习 |
| `mcp/` | MCP 配置模板与说明 | 3 模板 | 按项目按需复制 | 避免全局常驻重型 MCP 挤占上下文 |

### 全局常驻集合（`profiles/global.list`，共 7 个）

默认同步到 `~/.agents/skills/`，OpenCode 与 dsh 共同生效：
- `core/humanizer`、`core/find-skills`
- `docs/doc-coauthoring`、`docs/diataxis-docs-framework`、`docs/mermaid-diagrams`
- `learn/socratic-tutor`、`learn/vibe-learning`

---

## 二、Skill 分区清单

### 1. `core` — 跨场景通用基座（3 个）

| Skill ID | 分区 | 本地路径 | GitHub 来源链接 | 核心功能 | 默认状态 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `humanizer` | `core` | [SKILL.md](../skill/core/humanizer/SKILL.md) | [blader/humanizer](https://github.com/blader/humanizer)（`@a32f244`） | 检测并改写 AI 套话与生硬句式，保留代码块、链接与原意，让文本更自然 | 全局常驻 |
| `find-skills` | `core` | [SKILL.md](../skill/core/find-skills/SKILL.md) | [vercel-labs/skills (find-skills)](https://github.com/vercel-labs/skills/tree/main/skills/find-skills) | 在用户询问“有没有做 X 的 skill”时搜索并协助发现可安装的 Agent Skills | 全局常驻 |
| `writing-for-agents` | `core` | [SKILL.md](../skill/core/writing-for-agents/SKILL.md) | [mattpocock/skills (writing-for-agents)](https://github.com/mattpocock/skills/tree/main/skills/engineering/writing-for-agents) | 编写与优化面向 AI Agent 的文档，如 `SKILL.md`、`AGENTS.md`、`CLAUDE.md` | 按需挂载 |

---

### 2. `docs` — 技术文档与项目总结（3 个）

| Skill ID | 分区 | 本地路径 | GitHub 来源链接 | 核心功能 | 默认状态 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `diataxis-docs-framework` | `docs` | [SKILL.md](../skill/docs/diataxis-docs-framework/SKILL.md) | [anivar/developer-docs-framework](https://github.com/anivar/developer-docs-framework)（`@2c56086`） | 基于 Diátaxis 四象限 + Google/Stripe/Good Docs 规范，提供 27 条规则、14 类技术文档模板（架构/API/README/排障/Runbook/Changelog）与反模式审查 | 全局常驻 |
| `doc-coauthoring` | `docs` | [SKILL.md](../skill/docs/doc-coauthoring/SKILL.md) | [anthropics/skills (doc-coauthoring)](https://github.com/anthropics/skills/tree/main/skills/doc-coauthoring) | Anthropic 官方三阶段文档共写流：收集上下文 → 分节迭代起草 → 读者视角盲测，适合项目总结、技术方案、RFC 与评审文档 | 全局常驻 |
| `mermaid-diagrams` | `docs` | [SKILL.md](../skill/docs/mermaid-diagrams/SKILL.md) | [softaworks/agent-toolkit (mermaid-diagrams)](https://github.com/softaworks/agent-toolkit/tree/main/skills/mermaid-diagrams) | 将架构、流程、数据模型与调用链转为标准 Mermaid 图（流程图、时序图、类图、ER 图、状态机、C4 架构图等），规避常见渲染语法错误 | 全局常驻 |

---

### 3. `code` — 通用软件工程与开发（10 个）

| Skill ID | 分区 | 本地路径 | GitHub 来源链接 | 核心功能 | 默认状态 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `code-review` | `code` | [SKILL.md](../skill/code/code-review/SKILL.md) | [mattpocock/skills (code-review)](https://github.com/mattpocock/skills/tree/main/skills/engineering/code-review) | 沿“工程规范”与“需求一致性”双轴并行审查分支/PR/工作区改动 | `code` 场景挂载 |
| `diagnosing-bugs` | `code` | [SKILL.md](../skill/code/diagnosing-bugs/SKILL.md) | [mattpocock/skills (diagnosing-bugs)](https://github.com/mattpocock/skills/tree/main/skills/engineering/diagnosing-bugs) | 面向疑难 Bug 与性能回退的结构化诊断闭环（复现 → 假设 → 验证 → 根因） | `code` 场景挂载 |
| `codebase-design` | `code` | [SKILL.md](../skill/code/codebase-design/SKILL.md) | [mattpocock/skills (codebase-design)](https://github.com/mattpocock/skills/tree/main/skills/engineering/codebase-design) | 基于“深模块（Deep Modules）”理念设计或改进模块接口、边界与可测试性 | `code` 场景挂载 |
| `domain-modeling` | `code` | [SKILL.md](../skill/code/domain-modeling/SKILL.md) | [mattpocock/skills (domain-modeling)](https://github.com/mattpocock/skills/tree/main/skills/engineering/domain-modeling) | 梳理项目领域模型、统一术语表（`GLOSSARY.md`）与架构决策记录（ADR） | `code` 场景挂载 |
| `tdd` | `code` | [SKILL.md](../skill/code/tdd/SKILL.md) | [mattpocock/skills (tdd)](https://github.com/mattpocock/skills/tree/main/skills/engineering/tdd) | 测试驱动开发（Red-Green-Refactor）与集成测试先行工作流 | `code` 场景挂载 |
| `pr` | `code` | [SKILL.md](../skill/code/pr/SKILL.md) | [mattpocock/skills (pr)](https://github.com/mattpocock/skills/tree/main/skills/engineering/pr) | 撰写清晰、结构化的 Pull Request 说明正文 | `code` 场景挂载 |
| `prototype` | `code` | [SKILL.md](../skill/code/prototype/SKILL.md) | [mattpocock/skills (prototype)](https://github.com/mattpocock/skills/tree/main/skills/engineering/prototype) | 快速构建一次性原型以验证状态模型、交互逻辑或设计假设 | `code` 场景挂载 |
| `grilling` | `code` | [SKILL.md](../skill/code/grilling/SKILL.md) | [mattpocock/skills (grilling)](https://github.com/mattpocock/skills/tree/main/skills/productivity/grilling) | 通过连续追问对方案、决策或思路进行压力测试，暴露盲点 | `code` 场景挂载 |
| `research` | `code` | [SKILL.md](../skill/code/research/SKILL.md) | [mattpocock/skills (research)](https://github.com/mattpocock/skills/tree/main/skills/productivity/research) | 基于高可信一手资料调研技术问题，并将结论沉淀为仓库 Markdown 文档 | `code` 场景挂载 |
| `wizard` | `code` | [SKILL.md](../skill/code/wizard/SKILL.md) | [mattpocock/skills (wizard)](https://github.com/mattpocock/skills/tree/main/skills/engineering/wizard) | 生成交互式 Bash 向导，分步引导人工完成凭证配置、环境初始化或一次性迁移 | `code` 场景挂载 |

---

### 4. `design` — UI / UX 设计与视觉呈现（8 个）

> 注意：`design` 分区内有 7 个来自 `nextlevelbuilder/ui-ux-pro-max-skill` 套件，能力存在交集。日常推荐用 `ai-skill mount <dir> design` 只挂载精简 3 件套（`apple-design` + `ui-ux-pro-max` + `slides`）；需要完整品牌/海报/Tailwind 规范时再挂 `design-all` 或单挂某项。

| Skill ID | 分区 | 本地路径 | GitHub 来源链接 | 核心功能 | 默认状态 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `apple-design` | `design` | [SKILL.md](../skill/design/apple-design/SKILL.md) | [dickwu/apple-design-skill](https://github.com/dickwu/apple-design-skill)（`@f3379ac`） | 内置 124 份 Apple HIG 文档，审查与改进 iOS/macOS/Flutter/React Native/Tauri/Electron 界面、无障碍与 Liquid Glass 设计 | `design` 精简集 |
| `ui-ux-pro-max` | `design` | [SKILL.md](../skill/design/ui-ux-pro-max/SKILL.md) | [nextlevelbuilder/ui-ux-pro-max-skill (ui-ux-pro-max)](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/main/.claude/skills/ui-ux-pro-max) | 跨 Web/移动/桌面的 UI/UX 设计知识库（79 风格、192 配色方案、74 字体搭配、119 条 UX 指南、22 技术栈，带本地检索脚本） | `design` 精简集 |
| `slides` | `design` | [SKILL.md](../skill/design/slides/SKILL.md) | [nextlevelbuilder/ui-ux-pro-max-skill (slides)](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/main/.claude/skills/slides) | 生成带 Chart.js、设计 Token 与响应式排版的策略型 HTML 演示文稿 / 汇报 PPT | `design` 精简集 |
| `design` | `design` | [SKILL.md](../skill/design/design/SKILL.md) | [nextlevelbuilder/ui-ux-pro-max-skill (design)](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/main/.claude/skills/design) | 综合设计总入口，覆盖品牌识别、Design Token、UI、Logo、CIP、PPT、Banner、Icon 与社媒图 | `design-all` |
| `design-system` | `design` | [SKILL.md](../skill/design/design-system/SKILL.md) | [nextlevelbuilder/ui-ux-pro-max-skill (design-system)](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/main/.claude/skills/design-system) | 三层 Token 架构（primitive → semantic → component）、CSS 变量、间距/字体规范与组件规格书 | `design-all` |
| `ui-styling` | `design` | [SKILL.md](../skill/design/ui-styling/SKILL.md) | [nextlevelbuilder/ui-ux-pro-max-skill (ui-styling)](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/main/.claude/skills/ui-styling) | 基于 shadcn/ui（Radix UI）+ Tailwind CSS 的组件样式、暗色模式、响应式与 Canvas 视觉实现 | `design-all` |
| `banner-design` | `design` | [SKILL.md](../skill/design/banner-design/SKILL.md) | [nextlevelbuilder/ui-ux-pro-max-skill (banner-design)](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/main/.claude/skills/banner-design) | 面向社媒、广告、官网 Hero 与印刷品的多风格 Banner / 海报设计方案 | `design-all` |
| `brand` | `design` | [SKILL.md](../skill/design/brand/SKILL.md) | [nextlevelbuilder/ui-ux-pro-max-skill (brand)](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/main/.claude/skills/brand) | 品牌语调、视觉识别体系、传播框架、品牌资产组织与一致性审查清单 | `design-all` |

---

### 5. `writing` — 长文与小说创作（4 个）

> 说明：`writing-*` 3 个通用写作技能默认设为手动调用（`disable-model-invocation: true`），需显式点名触发；`fanqie-market-research` 允许按任务语义自动触发。

| Skill ID | 分区 | 本地路径 | GitHub 来源链接 | 核心功能 | 默认状态 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `fanqie-market-research` | `writing` | [SKILL.md](../skill/writing/fanqie-market-research/SKILL.md) | 本地自研（本仓库原创） | 面向番茄新人与 AI 辅助写作的六维市场调研与爆款拆解：市场供需、产业上下游、读者反馈、编辑红线、新人可执行性及投入产出 ROI/止损测算 | `novel` / `writing` 场景（自动触发） |
| `writing-fragments` | `writing` | [SKILL.md](../skill/writing/writing-fragments/SKILL.md) | [mattpocock/skills (writing-fragments)](https://github.com/mattpocock/skills/tree/main/skills/in-progress/writing-fragments) | 探索阶段：在定结构前挖掘零散灵感、核心观点与原始素材片段 | `novel` 场景（手动触发） |
| `writing-beats` | `writing` | [SKILL.md](../skill/writing/writing-beats/SKILL.md) | [mattpocock/skills (writing-beats)](https://github.com/mattpocock/skills/tree/main/skills/in-progress/writing-beats) | 编排阶段：将原始素材串联为层层递进的叙事节拍（beats），确保每个概念先铺垫后引用 | `novel` 场景（手动触发） |
| `writing-shape` | `writing` | [SKILL.md](../skill/writing/writing-shape/SKILL.md) | [mattpocock/skills (writing-shape)](https://github.com/mattpocock/skills/tree/main/skills/in-progress/writing-shape) | 成稿阶段：逐段雕琢节奏、衔接与表达，将素材打磨成完整成文 | `novel` 场景（手动触发） |

---

### 6. `learn` — 互动学习与教学（2 个）

| Skill ID | 分区 | 本地路径 | GitHub 来源链接 | 核心功能 | 默认状态 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `socratic-tutor` | `learn` | [SKILL.md](../skill/learn/socratic-tutor/SKILL.md) | [janestreet/agent_skills (socratic-tutor)](https://github.com/janestreet/agent_skills/blob/master/socratic-tutor/SKILL.md) | 苏格拉底启发式导师：摸底诊断 → 0-5 级技能图谱 → 以提问代替灌输 → 间隔复习与结业测评 | 全局常驻 |
| `vibe-learning` | `learn` | [SKILL.md](../skill/learn/vibe-learning/SKILL.md) | [YD07-xyt/vibe-learning](https://github.com/YD07-xyt/vibe-learning)（`@2846376`） | 本地网页交互学习程序，支持提问后由 AI 边讲边生成图解、数学公式渲染与多轮追问 | 全局常驻 |

---

## 三、仓库内管理文档、模板与脚本清单

| 文件路径 | 所属分区 | 功能说明 |
| :--- | :--- | :--- |
| [README.md](../README.md) | 根目录 | 仓库总览、目录结构、常用 `ai-skill` 命令与新增插件提交规范 |
| [AGENTS.md](../AGENTS.md) | 根目录 | Agent 协作规范：强制规定每次增删 Skill / MCP 时同步更新清单、`sources.json`、`profiles/` 并单插件单 commit |
| [docs/SKILL_CATALOG.md](./SKILL_CATALOG.md) | `docs/` | 本文档：全量 Skill / MCP / 文档清单、GitHub 链接、功能与分区索引 |
| [sources.json](../sources.json) | 根目录 | 机读版上游来源清单（记录各插件 GitHub 地址、子路径与快照 commit） |
| [scripts/ai-skill](../scripts/ai-skill) | `scripts/` | Python CLI 管理工具（软链至 `~/.local/bin/ai-skill`），支持 `list` / `profiles` / `bind` / `unbind` / `sync` / `status` / `mount` / `unmount` / `doctor` |
| [mounts.example.json](../mounts.example.json) | 根目录 | 固定目录绑定配置示例（本机实际配置存于未入库的 `mounts.local.json`） |
| [profiles/global.list](../profiles/global.list) | `profiles/` | 全局极简常驻清单（7 个） |
| [profiles/code.list](../profiles/code.list) | `profiles/` | 代码开发场景清单（`code/*` + `docs/*`，共 13 个） |
| [profiles/docs.list](../profiles/docs.list) | `profiles/` | 技术文档与项目总结场景清单（`core/humanizer` + `docs/*`，共 4 个） |
| [profiles/design.list](../profiles/design.list) | `profiles/` | UI/前端精简设计清单（3 个） |
| [profiles/design-all.list](../profiles/design-all.list) | `profiles/` | 全量设计清单（`design/*`，共 8 个） |
| [profiles/novel.list](../profiles/novel.list) | `profiles/` | 小说与长文创作场景清单（`core/humanizer` + `writing/*`，共 5 个） |
| [profiles/learn.list](../profiles/learn.list) | `profiles/` | 学习场景清单（`learn/*`，共 2 个） |
| [mcp/README.md](../mcp/README.md) | `mcp/` | MCP 按场景管理原则与 OpenCode / dsh 使用说明 |
| [mcp/templates/opencode.minimal.json](../mcp/templates/opencode.minimal.json) | `mcp/templates/` | OpenCode 极简项目级配置模板（无重型 MCP） |
| [mcp/templates/opencode.browser.json](../mcp/templates/opencode.browser.json) | `mcp/templates/` | OpenCode 浏览器自动化 MCP 模板（`cloakbrowser-mcp`） |
| [mcp/templates/dsh.writer.patch.yml](../mcp/templates/dsh.writer.patch.yml) | `mcp/templates/` | dsh 轻量写作/文档 Profile 的 `cordis.patch.yml` 挂载模板 |
