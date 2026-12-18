# 分诊标签

技能用两个分类角色与五个状态角色表述。本文件把这些角色映射到本仓库 issue tracker 中实际使用的标签字符串。

## 分类角色

| 标准角色      | 本仓库的标签  | 含义           |
| ------------- | ------------- | -------------- |
| `bug`         | `bug`         | 有东西坏了     |
| `enhancement` | `enhancement` | 新功能或改进   |

## 状态角色

| 标准角色          | 本仓库的标签      | 含义                               |
| ----------------- | ----------------- | ---------------------------------- |
| `needs-triage`    | `needs-triage`    | 维护者需要评估此 issue             |
| `needs-info`      | `needs-info`      | 等待报告人补充更多信息             |
| `ready-for-agent` | `ready-for-agent` | 任务要求完整，AFK agent 可直接开始 |
| `ready-for-human` | `ready-for-human` | 需要人工实现                       |
| `wontfix`         | `wontfix`         | 不予处理                           |

当技能提到某个角色时（如“打上 AFK 就绪的分诊标签”），使用本表中对应的标签字符串。

## bot 评审标签

bot 策略为 `cislunarspace`，评审开始时按改动类型打 `kind/*` 标签，可选 `area/*` 标签。

| 标签 | 含义 |
| --- | --- |
| `kind/feature` | 新功能 |
| `kind/bug-fix` | 缺陷修复 |
| `kind/doc` | 文档 |
| `kind/testing` | 测试 |
| `kind/cleanup` | 清理与重构 |
| `kind/dependency` | 依赖变更 |
| `area/docs` | 文档 |
| `area/infra` | 基础设施与构建 |
