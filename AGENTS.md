# AGENTS.md — `agent_skill_mcp` 仓库协作规范

本文件约束所有在本仓库（`/home/xyt/ai_skill/agent_skill_mcp`）中工作的 AI Agent。

## 1. 仓库定位与架构边界

本仓库是 **OpenCode** 与 **dsh** 共用的个人 Skill 与 MCP 管理源，遵循**“分类存储 + 扁平软链接激活”**原则：

- `skill/<category>/<skill-name>/`：Skill 实体目录，按场景分为 `core`、`docs`、`code`、`design`、`writing`、`learn`（禁止随意新建未确认的顶层分类）。
- `mcp/`：MCP 配置模板（`mcp/templates/`）与本地自建 MCP Server（`mcp/servers/`）。
- `profiles/*.list`：各场景挂载清单（`global`、`code`、`docs`、`design`、`design-all`、`novel`、`learn`）。
- `docs/SKILL_CATALOG.md`：全量 Skill / MCP / 文档的分区、功能与 GitHub 来源清单。
- `sources.json`：机读版上游仓库来源与快照 commit 记录。
- `scripts/ai-skill`：统一管理 CLI（软链至 `~/.local/bin/ai-skill`）。

> 底层约束：dsh 的 `@deepseek-ai/dsh-skill-filesystem` 仅扫描**单层目录**（`<root>/<name>/SKILL.md`），切勿直接把分类父目录链接到 `~/.agents/skills/`；必须使用 `ai-skill` 生成扁平软链接。

## 2. 增删 Skill / MCP 必须同步更新文档（强制）

**每次新增、删除、重命名、跨区移动或升级任意一个 Skill 或 MCP，必须同步完成以下清单，缺一不可：**

1. **更新实体文件**
   - 新增 Skill：放入 `skill/<category>/<skill-name>/`，**删除其内部 `.git`**（本仓库为 SHA-256 格式，禁止遗留嵌套 `.git`），确保顶层存在 `SKILL.md` 且 YAML frontmatter 同时满足 OpenCode 与 dsh 要求（`name` 为小写 kebab-case，`description` 非空）。
   - 删除 Skill：先检查并清理不再有效的挂载，再移除 `skill/<category>/<skill-name>/`。
   - 增删 MCP：同步维护 `mcp/templates/` 或 `mcp/servers/` 及 `mcp/README.md`。
2. **同步更新 [docs/SKILL_CATALOG.md](docs/SKILL_CATALOG.md)**
   - 更新“一、分区总览与场景映射”中的插件计数（以及全局常驻清单说明，如发生变更）。
   - 在对应分区表格中增删或修正该条目，写明 **Skill ID、分区、本地路径、真实可验证的 GitHub 链接（禁止编造）、核心功能、默认状态**。
   - 如增删 MCP 模板或仓库内文档，同步更新“三、仓库内管理文档、模板与脚本清单”。
3. **同步更新 [sources.json](sources.json)**
   - 新增时登记 `upstream`、`subpath`（若为多技能仓库）及 `snapshotCommit`（若来自独立 git 仓库）。
   - 删除或移动分区时同步删除或修改对应 key。
4. **同步更新 `profiles/*.list` 与软链接**
   - 新增或删除插件若影响某个场景（尤其是 `profiles/global.list`），必须同步修改对应 `.list` 文件。
   - 若修改了 `profiles/*.list` 或增删了插件，运行 `ai-skill sync` 一次性刷新全局 `~/.agents/skills/` 及本机 `mounts.local.json` 中绑定的所有固定目录（自动清理过时软链接与断链）。

## 3. 验证与提交规范

- **提交前必须运行健康检查**：
  ```bash
  ai-skill doctor
  python3 -m json.tool sources.json > /dev/null
  ```
  要求 `ai-skill doctor` 返回 `0 issue(s)`（无断链、无重名、无嵌套 `.git`、frontmatter 合规）。
- **单插件单 Commit**：
  - 每次新增或移除一个 Skill / MCP，必须与本次同步修改的 `docs/SKILL_CATALOG.md`、`sources.json`、`profiles/*.list` 打包为**一次独立 commit**。
  - 推荐提交信息格式：
    - 新增：`feat(<category>): add <name> skill` / `feat(mcp): add <name> mcp`
    - 删除：`chore(<category>): remove <name> skill` / `chore(mcp): remove <name> mcp`
    - 升级：`chore(<category>): update <name> skill`
- **禁止未经明确要求执行 `git push`**；只做本地 commit，由用户复核后自行推送。
