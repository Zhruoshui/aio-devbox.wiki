# MCP 指南

[← 返回首页](Home)

MCP server 的货架 + 四客户端投影矩阵。Agent 配置 → **MCP**。

![MCP 矩阵](assets/feat-mcp-matrix.png)

## 矩阵交互

- **行** = MCP server（货架条目 ∪ 仅本沙箱 inline 条目 ∪ 源缺失残留行）
- **列** = 四个 agent 客户端：claude / codex / opencode / pi（带品牌图标）
- **一格** = 「该 server 是否投影进该客户端配置」——点击即启停，写对应配置
  文件里的一个条目
- **列头**：启用计数；点开**列批量**对话框（启用全部 / 全部停用）

![列批量](assets/feat-mcp-batch.png)

- 行尾 ⋯ 菜单：编辑规范 / 复制 JSON / 健康检查 / 删除守卫（本沙箱正在启用的
  条目删除后会变「源缺失」行——守卫会提示）

## 添加 server

「添加」分裂钮：

- **手动添加规范**：填 name / 传输（stdio 命令行 或 http url+headers）——进
  共享货架
- **从应用导入（收编）**：扫描四个客户端配置文件里**未纳管**的条目，选择性
  收编进货架并就地启用（用户配置文件字节零改动）
- **inline 仅本沙箱**：规范只存本沙箱 env，不进共享货架（行上有「仅本沙箱」
  徽标）

## 发现市场

![发现市场](assets/feat-mcp-discover.png)

「发现」tab：官方 MCP Registry 的离线快照目录，搜索 + 安装两步流——安装把
规范转换入货架，顶部引导条一键跳回「已安装」启用。快照为离线数据，搜索不发
网络请求；`make` 级更新见 [离线分发](Offline-Bundle)。

## 健康检查

行菜单「检查」：真实 MCP 握手（initialize + tools/list），三色结果——
ok（绿，含工具数）/ auth（需认证）/ error（不可达或规范错）。

## 底层语义（了解即可）

| 客户端 | 落盘位置 |
|---|---|
| claude | `~/.claude.json` → `mcpServers.<id>` |
| codex | `~/.codex/config.toml` → `[mcp_servers.<id>]` |
| opencode | `~/.config/opencode/opencode.jsonc` → `mcp.servers.<id>` |
| pi | `~/.pi/agent/mcp.json` → `mcpServers.<id>`（pi 核心无 MCP，消费者是随 pi 场景烘焙的 pi-mcp-extension） |

- 客户端未安装的沙箱（无对应 `~/.xxx` 目录）→ 该格跳过且不建目录
- **防抹除**：切换 codex/claude 供应商会整文件替换 → 系统在模型应用后自动
  重投影 MCP 条目，不需要手动恢复
- 沙箱停止时操作 → 「待收敛」：已记账，沙箱下次启动自动收敛
