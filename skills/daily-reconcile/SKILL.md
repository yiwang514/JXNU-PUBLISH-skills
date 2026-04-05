---
name: daily-reconcile
description: 每日对账模式。扫描 archive 目录中所有日期数据，与 content/card/ 下已有卡片比对，补漏遗漏的消息。执行完整的扫描→去重→补漏→一致性检查→总结→日志→推送流程。
disable-model-invocation: true
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
---

# 每日对账（补漏校验）

## 时间窗口

默认处理全部 archive 数据，也支持指定日期范围：

- 若由用户指定日期（如 `/daily-reconcile 2026-02-13`），则仅扫描该日期的 archive 目录。
- 若无参数，扫描所有 archive 日期目录，全量比对已有卡片。
- 定时执行时，建议扫描当日的 archive 目录。

## 处理流程

### 第一步：扫描 archive 目录

1. 列出 `archive/` 下所有 `YYYY-MM-DD/` 日期目录（或指定日期目录）。
2. 对每个日期目录，读取 `messages.md` 文件并解析。
3. **过滤 `[ignore]` 消息**：标题行以 `## [ignore]` 开头的消息段直接跳过，不解析、不合并。统计跳过数量。
4. 按 `消息ID` 分组合并消息段落为通知单元（同 `parse-and-create-cards` 第一步）。
5. 统计扫描消息段总数和合并后通知单元总数。

### 第二步：去重比对

1. 扫描 `content/card/` 下所有已有卡片。
2. 对 archive 中每条通知单元执行去重检查：
   - 已存在对应卡片 → 标记 `duplicate skipped`
   - 新通知（未在任何已有卡片中找到匹配）→ 进入卡片生成流程
3. 去重比对依据：`source.channel + source.sender + published 时间相近 + 正文关键内容`

### 第三步：补漏写入

1. 对遗漏的通知执行 `/parse-and-create-cards` 完整流程。
2. 检查是否有补充/更正通知未合并，执行 `/merge-supplement`。

### 第四步：一致性检查

检查当日所有卡片的 frontmatter 完整性：
- 必填字段：`id`、`school_slug`、`title`、`description`、`published`、`source`
- `published` 格式是否为 ISO8601 `+08:00`
- `school_slug` 是否在 `config/subscriptions.yaml` 中存在
- `source.channel` 是否能映射到有效订阅
- `id` 无重复
- 附件引用是否有效（站内路径对应的文件是否存在）

### 第五步：生成总结与日志

1. 调用 `/write-conclusion` 更新当日各学院的 daily 总结
2. 调用 `/write-worklog` 生成完整的当日工作日志

### 第六步：校验并推送

1. 调用 `/validate-and-push` 执行内容校验和推送
2. 推送后轮询 GitHub Actions workflow 状态
3. 若 workflow 失败，拉取日志摘要并记录

## 注意事项

- 当日无有效通知也必须写 worklog 和 conclusion（写 `今日无有效通知/无新增`）
- 若多日未运行，需逐日处理积累的 archive 目录，每日独立生成 worklog
- 增量提交频率可采用事件触发 + 最短间隔（3~10 分钟节流）
- 每次 push 后需轮询 workflow 状态
