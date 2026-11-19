# Agent 配置

[← 返回首页](Home)

四个 AI agent（Claude Code / Codex / Pi / OpenCode）的模型供应商管理中心。
主界面左侧「**Agent 配置**」进入；顶部切换器选择作用沙箱（配置写在所选沙箱的
`/root` 下，每沙箱独立）。

![Agent 配置](assets/feat-hub-codex.png)

## 布局

200px 侧栏：四张 agent 供应商页（带品牌图标）+ 全局组（**供应商库** / MCP /
Skills / 用量）。MCP 与 Skills 见各自指南（[MCP](MCP-Guide) /
[Skills](Skills-Guide)），本页讲供应商。

## 切换式 agent（Claude Code / Codex）

每个供应商 = 一份**完整配置快照**，切换 = 原子替换整份文件（codex 的
`config.toml` + `auth.json`；claude 的 `settings.json` env 块）。

- 卡片堆叠：`● 使用中` 状态位、▶ 一键设当前、排序、编辑、⋯ 菜单（源码视图/
  删除守卫）
- **新建两步流**：预设选择器（mgr 内置模板 + 供应商库为预设源，只填空白字段）
  → 表单 / 源码双分段编辑器
- **保存 ≠ 应用**：保存写库；「应用」才把当前供应商写盘。dirty 徽标 + live
  回读（应用后自动重读沙箱实际文件比对）所见即所得

![供应商编辑器](assets/feat-codex-editor.png)

### codex 供应商要点（0.155+）

- `wire_api` 只能是 `"responses"`——写 `"chat"` 会让 codex **拒载整个
  config.toml**（所有配置失效）
- 自定义供应商认证走 `env_key` 环境变量（模板生成的 `AIO_CODEX_API_KEY` 由
  镜像 profile.d 从 auth.json 自动导出到 login shell，无需手动 export）
- `base_url` 必须是 **Responses API 端点**。智谱 GLM Coding Plan 用
  `https://open.bigmodel.cn/api/v1`（不是 chat 端点的 coding/paas/v4）
- 切换供应商不会丢 MCP：模型应用后自动重投影 agent 配置段

## 增量式 agent（Pi / OpenCode）

多个 provider 节点共存于同一份配置，另有**默认指针**（provider / model 下拉）
决定 CLI 实际使用谁。

![Pi 供应商页](assets/feat-hub-pi.png)

⚠️ **新建第一个节点后记得设默认指针**——指针为空时 `pi -p` 会回退内置
OpenAI 并报 401。节点卡片 ▶ 设默认、编辑（表单 + 获取模型列表）；
页头 ⋯ 菜单进整文件源码编辑（受管键解析回填）。

OpenCode 页未配置时是空态——同流程新建即可。

## 供应商库（全局模板）

![供应商库](assets/feat-provider-library.png)

mgr 级共享的模板库，与任何沙箱/agent 解耦：分组卡片堆叠 + 搜索；两步新建
（可从库内模板预填）；`key 已保存（掩码）/ 新值` 状态；保存时**探测合并**
（同名模板按 baseUrl 探测，key 探测合并去重）；模型行支持「测试」pill（直连
端点试一刀）。四张 agent 页的预设选择器都以它为预设源。

## 与 agent CLI 的对应

| agent | 落盘 | 形态 |
|---|---|---|
| Claude Code | `~/.claude/settings.json`（env 块） | 快照切换 |
| Codex | `~/.codex/config.toml` + `auth.json` | 快照切换 |
| Pi | `~/.pi/agent/models.json` + `settings.json` | 增量 + 默认指针 |
| OpenCode | `~/.config/opencode/opencode.jsonc` | 增量 + 默认 |

用量图表见 [用量](Usage)。
