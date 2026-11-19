# 快速上手

[← 返回首页](Home)

从零到「四个 AI agent 在浏览器沙箱里跑起来」的完整路径。约 15 分钟（不含首次
镜像构建的等待）。

## 0. 前置要求

- Linux 宿主机 + Docker（含 compose v2）
- `make`、`git`
- 浏览器（Chrome/Chromium 最佳——VNC 面板用 noVNC）

## 1. 启动控制面

```sh
git clone https://github.com/Zhruoshui/aio-devbox && cd aio-devbox
make mgr-up          # 总网关(caddy,:80) + mgr-api + mgr-web
```

让浏览器能解析管理域名（一次性）：

```sh
echo "127.0.0.1 mgr.localhost" | sudo tee -a /etc/hosts
```

打开 **<http://mgr.localhost/>** ——左侧 rail 六项：工作区 / 沙箱列表 / 镜像 /
**Agent 配置** / 工具商店 / 主题与语言。

![管理界面](assets/feat-sandbox-list.png)

## 2. 创建第一个沙箱

「沙箱列表 → 新建沙箱」四步向导：

1. **名称**：小写字母数字连字符（如 `dev1`）
2. **服务**：勾 code-server（浏览器 VSCode）与 VNC（Chromium 桌面）——创建后
   不可改
3. **场景**：勾你需要的工具链与 agent——`claude-code` / `codex` / `pi` /
   `opencode` 都在这里；Node/Python 是必装（只能选版本）
4. **资源**：CPU / 内存上限，留空不限

![创建向导](assets/feat-create-wizard.png)

首次出现的场景组合会构建新镜像（分钟级），任务页实时滚动构建日志；相同组合此后
秒级复用。

## 3. 进入工作区

列表页「进入工作区」：左侧沙箱树展开刚建的沙箱，点节点按钮打开 **终端** /
**code-server** / **VNC** 面板——golden-layout 平铺，可拖拽分栏，多沙箱的面板
可混排在一个布局里。

![工作区](assets/feat-workspace.png)

终端里跑的任何 dev server，注册一个 Web 端口预览按钮即可在面板里直接打开
（`/preview/<port>/` 反代，含 vite HMR）。

## 4. 给 agent 配模型提供商

左侧 **Agent 配置**（顶部切换器选沙箱）：

- **Codex / Claude Code**（切换式）：供应商卡片堆叠；「新增」→ 预设选择器里
  从**供应商库**模板一键预填 → 补 API key → 保存 → 卡片上 ▶ 图标**设为当前**，
  配置即写入 `~/.codex/`、`~/.claude/`
- **Pi / OpenCode**（增量式）：节点卡片 + 顶部「默认指针」行（provider / model
  下拉）。⚠️ 新建第一个 provider 后**记得把默认指针指过去**，否则 `pi -p` 会
  回退到内置 OpenAI 报错

![Agent 配置](assets/feat-hub-codex.png)

codex 供应商的 config.toml 模板要点（预设自动生成，手改时注意）：

```toml
model = "glm-5.3-flash"
model_provider = "glm"

[model_providers.glm]
base_url = "https://open.bigmodel.cn/api/v1"   # 必须是 Responses API 端点
wire_api = "responses"                          # 0.155+ 仅支持 responses
env_key = "AIO_CODEX_API_KEY"                   # 镜像自动从 auth.json 导出
```

验证：工作区终端里 `codex exec "hi"` 走你的提供商即通。

## 5. 启用 MCP 与 Skills

- **MCP**：Agent 配置 → MCP，「发现」tab 搜索（如 `context7`）→ 安装 → 回
  「已安装」在矩阵里按客户端勾选；勾 `pi` 列前确认沙箱带 `pi` 场景（自带
  pi-mcp-extension 消费者）
- **Skills**：同形态矩阵；`pi` 与 `opencode` 两列联动（共享 `~/.agents/skills`）

![MCP 矩阵](assets/feat-mcp-matrix.png)

## 6. 日常循环

```sh
make mgr-up / mgr-down      # 控制面启停（不影响运行中的沙箱）
```

沙箱的启停/编辑/删除都在 mgr 界面；每个沙箱是独立 compose 栈
（`mgr-data/instances/sbx-<name>/`），数据在 `aio_workspace` 卷上，删除时可选
是否连带清卷。

排错先看 [FAQ](FAQ)；架构与边界见 [架构总览](Architecture)。
