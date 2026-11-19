# AIO DevBox Wiki

欢迎来到 AIO DevBox 的项目 Wiki。这里与仓库内的 `docs/wiki/` 目录保持同步
（由 GitHub Action 自动发布）。

**AIO DevBox** 是一个 Docker + WebUI 的个人开发沙箱，受
[agent-infra/sandbox](https://github.com/agent-infra/sandbox) 启发：一个
mgr 控制面管理任意多个沙箱，浏览器里创建沙箱、拼工作区，并给四个 AI agent
（Claude Code / Codex / Pi / OpenCode）提供统一的模型供应商、MCP 与 Skills
配置中心。工具链是构建期场景预设，整套支持离线分发。

- 主仓库：<https://github.com/Zhruoshui/aio-devbox>
- [README](https://github.com/Zhruoshui/aio-devbox/blob/main/README.md)
  是功能总览与快速开始；**具体使用细节都在这里的各页**

## 页面导航

**上手**

- [快速上手](Quick-Start) —— 从零到四 agent 跑通（含配置实例）
- [架构总览](Architecture) —— mgr 控制面、每沙箱栈、镜像链与网络

**功能指南**

- [沙箱指南](Sandbox-Guide) —— 创建向导 / 编辑 / 启停删 / 纳管 / 工作区
- [Agent 配置](Agent-Config) —— 供应商管理（切换式 / 增量式）、供应商库
- [MCP 指南](MCP-Guide) —— 四客户端矩阵、发现市场、健康检查
- [Skills 指南](Skills-Guide) —— 四列联动矩阵、ZIP / 市场安装、备份恢复
- [工具商店](Tool-Store) —— L5 自选工具货架
- [用量统计](Usage) · [主题](Themes)

**运维**

- [场景配置](Scenarios) —— L1–L5 分层、版本化运行时、向导勾选
- [离线分发](Offline-Bundle) —— `make save` / `make load` 与离线补装
- [常见问题](FAQ) —— 高频坑与排错

## 三分钟速览

```sh
make mgr-up                                   # 控制面：总网关 + mgr-api + mgr-web
echo "127.0.0.1 mgr.localhost" | sudo tee -a /etc/hosts
# 打开 http://mgr.localhost/ → 新建沙箱（四步向导，首次组合构建镜像）
# → 列表「进入工作区」：终端 / code-server
# → 左侧「Agent 配置」：配供应商、MCP/Skills 矩阵按客户端启用
```

单沙箱裸跑形态（不经 mgr）：`make up PROFILES="code-server vnc"` →
`http://localhost:8080`。
