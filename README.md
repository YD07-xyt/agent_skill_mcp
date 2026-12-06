# agent_skill_mcp

统一管理 **OpenCode** 与 **dsh** 的个人 Agent Skills 与 MCP 模板仓库。

核心原则：**分类存储（本仓库）与扁平激活（软链接）分离**。
- 全局 `~/.agents/skills/` 仅保留极简常驻技能，避免上下文膨胀与跨场景误触发。
- 不同工作目录（写代码 / 写技术文档 / 做 UI / 写小说）按场景软链接到 `<项目目录>/.agents/skills/`，同时兼容 OpenCode 与 dsh（满足 dsh 单层目录扫描限制），并通过 `.git/info/exclude` 避免污染项目 Git 状态。

## 目录结构

```text
agent_skill_mcp/
├── skill/
│   ├── core/          # 跨场景通用（humanizer, find-skills, writing-for-agents）
│   ├── docs/          # 技术文档与项目总结（diataxis-docs-framework, doc-coauthoring, mermaid-diagrams）
│   ├── code/          # 通用编码与架构（code-review, diagnosing-bugs, codebase-design, ...）
│   ├── design/        # UI / 视觉 / 幻灯片（apple-design, ui-ux-pro-max, slides, ...）
│   ├── writing/       # 长文与小说创作（writing-beats, writing-fragments, writing-shape）
│   └── learn/         # 学习教学（socratic-tutor, vibe-learning）
├── profiles/          # 场景清单（global / code / docs / design / design-all / novel / learn）
├── docs/              # 插件清单与索引文档（见 docs/SKILL_CATALOG.md）
├── mcp/               # MCP 配置模板与说明
├── scripts/ai-skill   # 场景挂载、全局同步与健康检查 CLI（软链至 ~/.local/bin/ai-skill）
├── AGENTS.md          # Agent 维护规范（增删 Skill/MCP 必须同步更新清单与元数据）
└── sources.json       # 上游来源与快照 commit 记录
```

## 常用命令

```bash
# 查看仓库内所有分类与技能
ai-skill list

# 查看预设场景清单
ai-skill profiles

# 按 profiles/global.list 同步全局 ~/.agents/skills/（极简 7 个常驻）
ai-skill sync-global

# 为代码项目挂载工程 + 文档技能（自动写入 .git/info/exclude，不污染仓库）
ai-skill mount /path/to/code-project code

# 为小说/创作目录只挂载写作技能（与代码技能隔离）
ai-skill mount /path/to/novel novel

# 为 UI 项目按需挂载单个或精简设计技能
ai-skill mount /path/to/app design
ai-skill mount /path/to/app design/apple-design

# 卸载项目挂载的技能
ai-skill unmount /path/to/project

# 健康检查（断链、重名、OpenCode/dsh frontmatter 规范）
ai-skill doctor
```

## 新增插件规范

1. 将新 Skill 放入对应分类目录 `skill/<category>/<skill-name>/`（去除内部 `.git`，确保顶层存在合规 `SKILL.md`）。
2. 在 `sources.json` 记录上游地址与快照 commit。
3. **每次加入一个插件提交一次 commit**：
   ```bash
   git add skill/<category>/<skill-name> sources.json
   git commit -m "feat(<category>): add <skill-name> skill"
   ```
4. 如需全局常驻，更新 `profiles/global.list` 并运行 `ai-skill sync-global`；否则用 `ai-skill mount` 按项目挂载。
