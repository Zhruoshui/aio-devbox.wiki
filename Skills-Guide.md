# Skills 指南

[← 返回首页](Home)

技能（skills）的货架 + 四列投影矩阵。Agent 配置 → **Skills**。

![Skills 矩阵](assets/feat-skills-matrix.png)

## 矩阵交互

与 [MCP 矩阵](MCP-Guide) 同形态，一个关键差异：

**`pi` 与 `opencode` 两列是联动的**——它们都读共享的 `~/.agents/skills/`
目录（后端客户端名 `agents`），勾任意一列即写入共享目录，两列状态恒同。

| 列 | 投影目录 |
|---|---|
| claude | `~/.claude/skills/<id>` |
| codex | `~/.codex/skills/<id>` |
| pi / opencode | `~/.agents/skills/<id>`（共享，联动） |

投影方式 = symlink（失败自动回退递归拷贝）。行尾 ⋯ 菜单：查看 SKILL.md /
编辑 / 更新（重拉内容不动选择）/ 恢复备份 / 卸载守卫 / 删除货架条目。

## 安装途径

- **发现市场**（「发现」tab）：skills.sh 目录离线快照，搜索安装两步流，安装
  后引导条跳回矩阵启用

  ![Skills 市场](assets/feat-skills-discover.png)

- **ZIP 上传**：「上传 ZIP」拖拽导入（需含 `SKILL.md`；嵌套 `skills/<name>/`
  结构自动定位）
- **货架编辑**：编辑器支持内容替换与 meta 修改

## 备份与恢复

每次更新/卸载前自动备份到沙箱卷（`backups/` 下）；行菜单「恢复备份」回到最近
一份，恢复后自动重投影。「重同步」整表重推（换机器/手动清理后的对齐手段）。

## 状态行徽标

- `symlink` / `copy`：投影方式
- `已在库`：内容与货架一致
- `用户修改已保留`：盘上内容被手改过，系统不覆盖
- `源缺失`：启用的技能货架条目已被删——清理（移出启用集）或去市场重装
- `库内缺 SKILL.md`：降级条目

沙箱停止时操作走「待收敛」，启动后自动生效。
