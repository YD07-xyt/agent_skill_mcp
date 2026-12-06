# MCP 管理目录

本目录用于集中管理各场景的 MCP 配置模板与本地自建 MCP Server：

- `templates/`：按场景划分的配置模板，需要时复制到对应项目目录（并按需写入 `.git/info/exclude`），避免全局常驻过多 MCP 占用上下文。
- `servers/`：后续需要托管的本地 / 自研 MCP Server 源码或启动脚本可放于此目录。

## 使用建议

1. **OpenCode**：在具体项目根目录放置项目级 `opencode.json` 来按需启用 MCP（例如需要浏览器自动化时才启 `cloakbrowser`，需要解析 Office/PDF 时才启 `markitdown`）。
2. **dsh**：不同场景（例如日常开发 `web` 与纯写作 `writer`）建议使用独立 profile，在各自 `cordis.patch.yml` 中按需挂载插件与 `customSkillDirs`。
