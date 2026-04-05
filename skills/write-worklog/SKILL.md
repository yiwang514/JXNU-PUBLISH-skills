---
name: write-worklog
description: 生成或更新当日的工作日志 worklog/YYYY-MM-DD.md。记录扫描统计、新增卡片、去重、映射兜底、时间识别失败、校验结果等关键信息。每次增量处理或对账完成后调用。
allowed-tools: Read, Write, Edit, Glob
---

# 写工作日志（Worklog）

## 目标文件

`worklog/YYYY-MM-DD.md`（中文书写）

## 模板

```md
# Bot 工作日志 YYYY-MM-DD

## 运行信息
- 模式: 增量处理 / 每日对账
- 数据源: archive/YYYY-MM-DD/（列出处理的日期目录）
- 执行时间: YYYY-MM-DD HH:MM:SS +08:00

## Archive 处理详情
- 扫描日期目录: archive/2026-02-13/
- messages.md 消息段数: N
- 忽略消息段数: N（`[ignore]` 标记跳过）
- 合并后通知单元数: N（按消息ID合并）
- 已过期图片数: N（标注 expired_image）

## 统计
- 扫描消息数: N
- 忽略消息数: N（`[ignore]`）
- 合并后通知数: N
- 新增卡片数: N
- 更新卡片数: N（补充/更正合并）
- 重复跳过数: N

## 新增卡片清单
| 卡片 ID | 学院 | 标题 | 来源 |
|---------|------|------|------|
| 20260210-ai-01 | ai | 通知标题 | 22-24级团支书 |

## 自动补全字段（需复核）
- 卡片 `20260210-ai-01`: title, description, category, tags 由 LLM 生成
- 卡片 `20260210-ai-02`: start_at, end_at 由 LLM 推断

## 映射兜底
- 消息 "来源群xxx" 未命中订阅，回退到 `unknown-未知来源`

## 截止时间识别失败
- 卡片 `20260210-ai-03`: 正文未提及明确截止时间，start_at/end_at 置空，标注 `time_uncertain`

## 补充/更正通知处理
- 补充通知并入卡片 `20260210-ai-01`，更新字段: end_at, description
- 更正通知无法定位原卡片，新建临时卡片 `20260210-ai-05`，标注 `needs_merge_review`

## 同名群歧义记录
- school_slug: ai, title: "22-24级团支书", 群号: "849400261"

## 构建结果
- 命令: pnpm run validate:content
- 状态: 通过 / 失败
- 详情: Validated 150 card notices.

## Git 推送
- 目标分支: test
- 提交哈希: abc1234
- 推送状态: 成功 / 失败
```

## 必填内容

至少包含以下 8 项：

1. **数据源** — 处理的 archive 日期目录列表
2. **扫描消息段数与合并后通知数** — 消息ID合并前后的数量
3. **忽略消息数** — `[ignore]` 标记跳过的消息段数
4. **新增/更新卡片数** — 本次写入的卡片数量
4. **重复跳过数** — 去重命中的数量
5. **unknown 映射清单** — 未命中订阅的来源列表
6. **时间识别失败清单** — 无法可靠判断时间的卡片
7. **已过期图片清单** — archive 中标记为已过期的图片
8. **校验与构建结果** — `pnpm run validate:content` 的执行结果

## 注意事项

- 即使当日无消息，也必须生成 worklog，统计归零即可
- 日志使用中文书写
- 若增量处理多次运行，应追加内容而非覆盖
- 校验失败时：不回滚文件，记录失败原因，标注 `needs_manual_review`
