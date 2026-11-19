# 用量统计

[← 返回首页](Home)

Agent 配置 → **用量**：所选沙箱各 agent 的按日 token 与成本图表。

![用量](assets/feat-usage.png)

- 窗口切换（24h / 7d / 30d），按 agent 分色的每日输入/输出/缓存 token 与
  折算成本曲线
- 数据来源：沙箱内各 agent 自带的统计库（如 opencode 的 SQLite）只读汇聚，
  mgr 不落库、不写任何 agent 数据
- 用量随沙箱：切顶部的沙箱切换器查看不同沙箱

成本折算依赖供应商库模板里的模型单价（input/output/cache 字段）；未录单价的
模型只计 token。
