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
├── scripts/ai-skill   # 场景挂载、固定目录绑定与健康检查 CLI（软链至 ~/.local/bin/ai-skill）
├── mounts.example.json # 固定目录绑定示例模板（本机生效文件为 mounts.local.json，不入库）
├── AGENTS.md          # Agent 维护规范（增删 Skill/MCP 必须同步更新清单与元数据）
└── sources.json       # 上游来源与快照 commit 记录
```

## 常用命令

```bash
# 查看仓库内所有分类与技能
ai-skill list

# 查看预设场景清单
ai-skill profiles

# 固定绑定目录（写入本机 mounts.local.json 并立即挂载，长期生效）
ai-skill bind /home/xyt/MA_2027_Sentry code
ai-skill bind /path/to/multi-repos code --mode git-repos

# 一键同步全局 + 所有已绑定目录（修改 profiles 或增删插件后执行）
ai-skill sync

# 查看全局与各固定目录的挂载状态
ai-skill status

# 解除固定目录绑定并清理软链接
ai-skill unbind /path/to/project

# 临时单次挂载 / 卸载（不写入 mounts.local.json）
ai-skill mount /path/to/novel novel
ai-skill unmount /path/to/novel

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
