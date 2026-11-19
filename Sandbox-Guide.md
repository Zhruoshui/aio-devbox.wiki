# 沙箱指南

[← 返回首页](Home)

沙箱全生命周期：创建、编辑、启停、删除、纳管，以及工作区的日常使用。

## 沙箱列表

![沙箱列表](assets/feat-sandbox-list.png)

每张卡片：状态徽标（运行中/已停止/错误/纳管）、入口子域名、镜像 hash、资源、
创建时间。操作：「进入工作区」「编辑配置」「启动/停止/重启」「删除」。

## 创建向导（四步）

![创建向导](assets/feat-create-wizard.png)

1. **名称** — `[a-z0-9-]`，字母数字开头，≤32 字符；即子域名
   `sbx-<name>.mgr.localhost` 的 `<name>`
2. **服务** — 决定容器组合，**创建后不可改**：
   - code-server：浏览器 VSCode（按需拉起，沙箱停止时一并停）
   - VNC：Xvnc + Chromium 桌面（pi Web 的浏览器代理也靠它）
   - pi / pi Web：agent + 网页 UI（pi Web 级联强制开 pi + VNC）
3. **场景** — 构建期工具链勾选（详见[场景配置](Scenarios)）；Claude Code /
   Codex / Pi / OpenCode 四个 agent 场景也在这里勾
4. **资源** — CPU 核数与内存上限（MB），留空 = 不限；修改需重建生效（数据卷
   保留）

提交后进任务视图实时看构建/启动日志。**镜像复用规则**：同一场景组合 +
版本 = 同一 `env_hash` → 同一镜像秒级复用；新组合才构建。

## 编辑配置

改场景/版本 → `env_hash` 变化 → 走重建流（容器换新镜像，`/root` 工作区卷上的
数据全部保留：项目、`~/.config`、运行时 `mise use -g` 装的工具、agent 配置）。
改资源同理。服务组合不可改（属镜像内容）。

## 启停与删除

- 启动/停止/重启：compose up/stop 级别，秒级
- 删除：可选「同时清理数据卷」——不勾只移除容器与登记，卷和镜像保留

## 纳管外部栈

「导入现有栈」向导可把一个已在跑的 compose 栈登记进 mgr（指 compose 文件路径
+ gateway/app 服务名）：只读式管理——状态展示与启停，不改其 env/资源。适合把
手工起的旧栈纳入统一入口。

## 工作区

![工作区](assets/feat-workspace.png)

golden-layout 平铺布局，左侧沙箱树是入口：

- **终端**：xterm.js + WebSocket pty，落在共享 netns 的 app 容器里，多实例；
  agent TUI（claude/codex/pi/opencode）就是预置的终端命令按钮，装了才有
- **code-server / VNC**：iframe 面板，按需拉起
- **pi Web**：iframe，`sbx-<name>-piweb.mgr.localhost` 直达
- **自注册按钮**：树面板 `+` 表单——「终端命令」（login shell 执行）或
  「Web 端口预览」（dev server 端口探活后 iframe 打开）

**dev server 预览**：`/preview/<port>/` 反代共享网络命名空间的
`127.0.0.1:<port>`——工作台或 VSCode 终端里起的服务（含只绑 loopback 的）都可
达，WebSocket/SSE 透传。两个边界：输出 `/_next/...` 根绝对 URL 的应用挂不住子
路径；vite 需 `base`/`hmr.path` 两行配置。避开保留端口 8088/8200/6080/5900/30141。

## 手工接管

每个沙箱是标准 compose project：

```sh
docker compose -f mgr-data/instances/sbx-<name>/compose.yml ps   # 或 down/up
```

mgr 只通过它生成的 compose 文件操作沙箱，接管后回 mgr 界面刷新即可看到状态。
