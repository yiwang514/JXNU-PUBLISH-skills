---
name: incremental-process
description: archive 增量处理入口。检测到新的 archive 日期目录或 messages.md 更新后，解析新消息并分类调度（普通通知→生成卡片、补充通知→并入原卡片、重复→跳过），然后串联后续的 conclusion、worklog、validate-push 流程。
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
---

# 增量处理消息

## 前置检查（强制）

在扫描 archive 前，先确认运行环境正确：

1. 主仓库默认工作分支应为 `test`；未经用户明确允许，不得在 `main` 上修改、提交、推送。
2. `archive/` 必须已经作为 Git submodule 存在。
3. 若 `archive/` 未初始化，先执行：
   - `git submodule init`
   - `git submodule update`
4. 若本次处理需要同步最新 archive 数据，先进入 `archive/` 子仓库执行 `git pull`。
5. 若 archive 本身有新数据需要提交，只能在 `archive/` 子仓库内单独执行 `git add` / `git commit` / `git push`，不得把 archive 提交混进主仓库内容提交。

## 触发场景

以下情况触发增量处理：

1. **新的 archive 日期目录出现**：`archive/` 下出现新的 `YYYY-MM-DD/` 目录。
2. **messages.md 更新**：已有日期目录的 `messages.md` 文件内容发生变化（astrbot 追加了新消息）。
3. **手动触发**：用户手动调用 `/incremental-process` 并指定要处理的日期或消息。
4. **TG 补充输入**：偶尔用户直接提供 TG 格式的消息文本作为补充。

## 处理流程

### 第一步：扫描 archive 目录

1. 确认 `archive/` submodule 已初始化且已同步到本次处理所需状态。
2. 列出 `archive/` 下所有 `YYYY-MM-DD/` 日期目录。
3. 对每个日期目录，读取 `messages.md` 文件。
4. **过滤 `[ignore]` 消息**：标题行以 `## [ignore]` 开头的消息段直接跳过，不解析、不合并、不计入通知单元。统计跳过数量，供 worklog 记录。
5. 按 `消息ID` 分组合并消息段落（同 `parse-and-create-cards` 第一步）。
6. 对每个通知单元，检查是否已有对应卡片（去重检查）。
7. 收集所有未处理的通知单元。
8. 控制批大小，每批不超过 20 条通知单元，避免上下文爆炸。

### 第二步：去重与分类处理

**去重方式**：扫描 `content/card/` 下已有卡片，将 archive 中每个通知单元与已有卡片比对：
- 比对依据：`source.channel + source.sender + published 时间相近 + 正文关键内容`

对每条通知单元判断类型：

**A. 补充/更正通知**（命中关键词：补充通知、补充说明、更正、修正、二次通知、后续通知、附件补发，或 `[回复]` 段落包含此类关键词）
→ 调用 `/merge-supplement` 并入原卡片

**B. 重复消息**（已有卡片内容匹配）
→ 跳过，在 worklog 记录 `duplicate skipped`

**C. 普通通知**（以上都未命中）
→ 调用 `/parse-and-create-cards` 生成新卡片

### 第三步：后续处理

1. 调用 `/write-conclusion` — 更新涉及学院的当日总结
2. 调用 `/write-worklog` — 追加增量日志
3. 调用 /validate-and-push — 执行内容校验，并在主仓库 test 分支提交改动
4. 等待人工审核后再决定是否同步到 `main`

### 第四步：节流控制

- 最短提交间隔：3~10 分钟
- 若 archive 在短时间内多次更新，合并为一次处理
- 避免频繁零碎提交触发过多 GitHub Actions workflow runs

## 与每日对账的关系

- 增量处理响应 archive 目录变化，每日对账（`/daily-reconcile`）是全量补漏校验
- 两者互补，共同保证消息不遗漏
- 两种模式都要写 worklog
- 两种模式都要通过内容校验后再推送

## 完成后固定回报模板

每次处理结束后，必须按固定结构回报，至少包含：

- 新增卡片：`card_id | school_slug | title`
- 并入更新卡片：`card_id | 变更说明`
- 来源信息：`来源群 | 发送者 | published`
- 附件 / 图片落地：目标路径列表
- summary / worklog 更新情况：是否更新 `content/conclusion/<school_slug>.md` 与 `worklog/YYYY-MM-DD.md`
- 校验结果：校验命令成功 / 失败
- Git 信息：主仓库 `test` 状态、archive 子仓库是否执行 `pull` / `commit` / `push`
