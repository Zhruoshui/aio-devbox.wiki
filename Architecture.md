# 架构总览

[← 返回首页](Home)

双层结构：**mgr 控制面**（一个）+ **沙箱栈**（每沙箱一套）。另有不经 mgr 的
单栈裸跑形态（`make up`），其容器拓扑即沙箱栈本身。

## mgr 控制面（`aio-mgr` compose 项目，`make mgr-up`）

| 容器 | 职责 |
|---|---|
| `gateway`（caddy:2，发布宿主 `:80`） | 按 Host 头路由 `*.mgr.localhost`：`mgr.localhost` → mgr-web；`sbx-<name>.mgr.localhost` → 对应沙箱；`sbx-<name>-piweb.mgr.localhost` → pi Web |
| `mgr-api`（Rust axum，:8089） | 沙箱生命周期 API + mgr-web 静态托管 + 代理到各沙箱 app。状态在 `mgr-data/`（SQLite + 每沙箱 `instances/sbx-<name>/compose.yml` 生成物）。挂 `/var/run/docker.sock` |

mgr-web（React SPA）是**唯一管理界面**：沙箱列表/创建向导/编辑、golden-layout
工作区（多沙箱 pane 混排）、**Agent 配置中心**（供应商/MCP/Skills/用量）、
工具商店、镜像管理。

浏览器解析 `*.mgr.localhost` 需 hosts 条目指向宿主。

## 沙箱栈（mgr 生成，或 `make up` 裸跑）

| 容器 | 镜像 | 职责 | 启动条件 |
|---|---|---|---|
| `app` | `sandbox-app-<hash>` | 沙箱后端：pty 终端桥、`/preview/<port>` dev server 反代、agent-assets 投影引擎（MCP/Skills 落盘）、模型配置渲染、pi-web 自启 :30141 | 总是 |
| `code-server` | `sandbox-code-server-<hash>` | 浏览器 VSCode（:8200） | 服务勾选 |
| `vnc` | `sandbox-vnc` | Xvnc + Chromium + noVNC（:6080），与场景解耦（`FROM debian:bookworm-slim`） | 服务勾选 |

mgr 形态下沙箱**不发布任何宿主端口**——一切经 mgr 网关子域名路由。

## 镜像链与 env_hash

```
Dockerfile.base.head            ┐
scenarios/*/fragment.Dockerfile ─→ aio-config gen ─→ Dockerfile.base ─→ sandbox-base-<hash>
usertools/*/fragment(勾选)       ┘                                  ├─→ sandbox-app-<hash>
                                                                    └─→ sandbox-code-server-<hash>
```

- `env_hash` = 组装后 Dockerfile.base 字节的 sha256 → 同场景组合同镜像秒级
  复用，新组合才构建（见[场景配置](Scenarios)）
- ⚠️ hash 只钉 **Dockerfile 文本**——被 `COPY` 的上下文文件（如 pi 扩展清单）
  或 app 源码变化不会改变 hash；此时需停沙箱删对应镜像链再 PUT/重建强制
- ⚠️ `docker compose up --build` 对运行中的服务不重建：改 Dockerfile 后显式
  build + `--force-recreate`

## 共享网络命名空间与端口

`code-server` 与 `vnc` 用 `network_mode: "service:app"` 加入 app 网络栈：

- 侧车无独立 DNS 名，统一 `app:PORT`；三方共享 loopback——任一终端起的
  dev server，另一侧 `localhost:<port>` 直达（Chromium HTTPS-first 对
  loopback 豁免）
- 共享栈保留端口：`8088`（app）、`8200`（code-server）、`6080`（noVNC）、
  `5900`（Xvnc）、`30141`（pi-web）——dev server 避开
- ⚠️ 不要单独 `docker restart` app 容器：netns 被重建而侧车还指向旧栈，
  网络全断——恢复 = 重启侧车；日常走 mgr 界面的重启

## 工作区卷与数据存活

命名卷挂在所有业务容器 `/root`：

- **扛过重建**（recreate/换镜像）：项目、配置、`~/.local/bin`、运行时
  `mise use -g` 装的工具、agent 配置与 pi 扩展登记全在卷上
- **卷遮盖铁律**：镜像烘在 `/root` 下的内容会被卷盖掉——场景一律装系统路径
  （`/opt`、`/usr/local`、`/etc/profile.d`）
- 容器可写层（卷外）改动 recreate 即丢

## 安全边界

全系统**无认证**（网关直暴露），信任边界 = 宿主机；面向本机/受信内网，勿暴露
公网。

[场景配置](Scenarios) · [离线分发](Offline-Bundle) · [常见问题](FAQ)
