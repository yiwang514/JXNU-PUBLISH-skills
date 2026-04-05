---
name: merge-supplement
description: 处理补充通知、更正通知、二次通知等。将补充内容并入原卡片，而非新建重复卡片。当消息标题或正文命中「补充通知」「更正」「修正」「二次通知」「附件补发」等关键词时使用。
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
---

# 合并补充/更正通知

## 触发条件

消息标题或正文命中以下任一关键词：
`补充通知`、`补充说明`、`更正`、`修正`、`二次通知`、`后续通知`、`附件补发`

Archive 格式中，`[回复]` 开头的消息段如果包含上述关键词，也触发本流程。

## 处理流程

### 第一步：定位原通知

1. 在 `content/card/<school_slug>/` 下搜索候选原卡片：
   - 条件：同学院 + 同主题 + 时间窗口相近（通常 7 天内）
   - 优先匹配 `source.channel` + 关键词相似度
2. 若找到唯一匹配 → 执行并入
3. 若找到多个候选 → 选择最相关的一个，在 worklog 记录候选列表
4. 若无法确定归属 → **不强行并入**，新建临时卡片并标注 `needs_merge_review`

### 第二步：并入原卡片

读取原卡片文件，执行以下修改：

**正文更新** — 在原文末尾新增补充段落：

```md

---

**补充说明**（YYYY-MM-DD HH:MM 发送者）：

补充内容正文...
```

**附件合并** — 新增附件并入 `attachments`，去重（同 URL/同文件名只保留一份）。若附件来自 archive，需先执行 asset copy（从 `archive/YYYY-MM-DD/photos/` 或 `files/` 复制到 `content/img/` 或 `content/attachments/`，规则同 `parse-and-create-cards` 的资产复制）。

**语义字段同步修订**（仅当补充内容明确改变时）：
- `description`：若截止时间、地点、对象或提交方式变化，同步更新
- `tags`：若需新增标签
- `start_at` / `end_at`：若截止时间变更，必须同步修改
- `title`：一般不改，除非更正通知明确改变了通知主题

**时间更新** — `published` 更新为该通知链最新一条消息时间，保证列表排序与最新状态一致。

### 第三步：记录日志

在 worklog 中记录：
- 原卡片 id
- 补充内容摘要
- 修改的字段列表
- 若无法确定归属：记录候选原卡片 id，标注 `needs_merge_review`

## 无法确定归属时

新建临时卡片，title 前缀加 `[待合并]`：

```md
---
title: "[待合并] 补充通知标题"
...
---
```

- 在 worklog 标注 `needs_merge_review`
- 记录候选原卡片 id 列表
- 等待人工复核后再合并
