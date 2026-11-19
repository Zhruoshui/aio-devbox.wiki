# 常见问题

[← 返回首页](Home)

高频问题与排错。背景见 [架构总览](Architecture) 与 [场景配置](Scenarios)。

## 安装与启动

**打开 mgr.localhost 不通？**

hosts 没解析。`echo "127.0.0.1 mgr.localhost" | sudo tee -a /etc/hosts`；
沙箱入口 `sbx-<name>.mgr.localhost` 同理按需追加（hosts 不支持通配符）。

**首次启动报 .env 缺失？**（单栈裸跑形态）

```sh
cp .env.example .env && make up
```

**code-server / VNC 面板不出现？**

创建时没勾对应服务（创建后不可改，编辑页也改不了——属镜像/容器组合）。排查
沙箱 `docker ps | grep sbx-<name>`；mgr 界面「服务」单启按钮可按需拉起。

## Agent 配置

**codex 配了供应商不生效 / 报 `wire_api = "chat" is no longer supported`？**

codex-cli ≥0.155 只认 `wire_api = "responses"`，见到 `"chat"` 会拒载整个
config.toml。用预设模板新建的供应商已是 responses；手写/外部模板注意三件套：
`wire_api = "responses"`、`env_key = "AIO_CODEX_API_KEY"`（镜像自动从
auth.json 导出，勿手 export OPENAI_API_KEY——会污染 pi）、`base_url` 用
**Responses 端点**（智谱 Coding Plan 是 `https://open.bigmodel.cn/api/v1`）。

**pi -p 报 OpenAI 401？**

两种情况：① 没设**默认指针**——pi 回退内置 OpenAI 却没有它的 key；在 Pi 页把
默认 provider/model 指到你的供应商。② 沙箱里 export 过 `OPENAI_API_KEY` 且值
不是 OpenAI 的——清掉它（codex 的 key 走 `AIO_CODEX_API_KEY`，不冲突）。

**切换 codex 供应商后 MCP servers 消失了？**

不会——模型应用后系统自动重投影 agent-assets（MCP/Skills）到新写入的文件。
若你手动覆盖过 `~/.codex/config.toml`，到 MCP 页点行菜单「重同步」即可对齐。

## MCP / Skills

**勾了格但配置文件里没有？**

- 客户端未安装（沙箱没勾该 agent 场景 → 无 `~/.codex` 等目录）→ 该格跳过，
  悬停有提示
- 沙箱停止时操作 → 「待收敛」，启动后自动生效

**pi 列勾了没反应？**

pi 核心无 MCP，消费者是随 pi 场景烘焙的 pi-mcp-extension。沙箱里
`pi list` 应能看到它；没有就跑一次 `aio-pi-extensions`（幂等）。

**Skills 的 pi / opencode 两列为什么总是一起变？**

它们共享 `~/.agents/skills/` 目录（设计使然）——两列是同一物理投影的两个
入口。

## 场景与重建

**场景重新勾选后为什么不生效？**

选择只改 env_json，工具链要烘进镜像。mgr 形态：编辑保存触发重建（hash 变化
自动构建）；单栈形态：`make build` + `docker compose up -d --force-recreate`。
⚠️ `docker compose up --build` 对运行中的服务会跳过重建。

**改了 app 源码 / 场景里的 COPY 文件（如 pi 扩展清单），重建后镜像没变？**

env_hash 只钉 Dockerfile **文本**——COPY 的上下文文件与 app 源码不改变
hash，同 hash 镜像被「exists, skip」复用。强制法：停沙箱 →
`docker rmi` 对应 `sandbox-app-<hash>`（必要时连 base 一起）→ 编辑保存/PUT
触发重建。

**运行时自装的工具，重建后没了？**

`~/.local/bin` 与 `mise use -g` 的数据目录都在卷上，**扛重建**；`apt
install` / 裸 `mise use`（非 -g）落可写层，recreate 即丢——要留就进场景或
工具商店。

## 运维

**dev server 怎么在浏览器预览？**

三方共享 loopback：沙箱树 `+` 注册「Web 端口预览」按钮（`/preview/<port>/`
反代，WS/SSE 友好）；或 VNC 里 Chromium 直接开 `http://localhost:<port>`。
vite 需 `base`/`hmr.path` 指到子路径；`/_next/` 根绝对 URL 的应用挂不住
（pi-web 因此独立子域名）。

**磁盘涨得快 / 构建报 no space left on device？**

大头是构建缓存与孤儿镜像链（每条沙箱镜像链 3 枚可达 10GB+）：
`docker builder prune -af` 清缓存；删除沙箱后 `docker images | grep
sandbox-` 清孤儿链。频繁重建前留出一半余量。

**单独重启 app 容器后 sidecar 全断？**

app 的网络命名空间被重建，code-server/vnc 还指着旧栈。恢复 = 一并重启侧车；
日常用 mgr 界面的「重启」。

## 安全边界(无认证)

全系统**不带认证**，网关直接暴露，信任边界 = 宿主机。面向本机/受信内网，
勿暴露公网。
