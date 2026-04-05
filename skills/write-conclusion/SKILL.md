---
name: write-conclusion
description: 更新学院的每日总结（conclusion）。在新卡片生成完毕或每日对账时调用，将当日通知标题摘要写入 content/conclusion/<school_slug>.md 的 daily 字段。
allowed-tools: Read, Write, Edit, Glob, Grep
---

# 写每日总结（Conclusion）

## 目标文件

`content/conclusion/<school_slug>.md`

每个学院一个文件，使用 frontmatter 的 `daily` 字段按日期组织。

## 文件结构

```md
---
school_slug: "ai"
daily:
  "2026-02-10": |
    # 人工智能学院 2026-02-10 每日总结

    - 通知标题摘要一
    - 通知标题摘要二
    - 通知标题摘要三
  "2026-02-09": |
    # 人工智能学院 2026-02-09 每日总结

    - 今日无有效通知
---

# 学院名称总结

- 默认总结用于无指定日期时展示。
- 可在 daily 字段中按日期覆盖。
```

## 写入规则

1. 在 `daily` 字段中新增或更新 `"YYYY-MM-DD"` 条目。
2. 每日建议 3~10 条要点。
3. 每条要点为当日该学院的通知标题摘要（简洁表述，不超过一行）。
4. 当日无有效通知也必须写：`今日无有效通知/无新增`。

## 内容提取

1. 扫描当日 `content/card/<school_slug>/` 下所有 `published` 在当日的卡片。
2. 提取每张卡片的 `title` 作为要点基础。
3. 可适当精简标题，去除冗余修饰词，保持核心语义。

## 格式要求

- 日期 key 使用字符串格式 `"YYYY-MM-DD"`，必须加引号
- 内容使用 YAML 多行字符串 `|` 语法
- 每条要点以 `- ` 开头
- 标题行：`# 学院全称 YYYY-MM-DD 每日总结`

## 注意事项

- **不要覆盖**已有的 daily 条目，只新增或更新当日条目
- **不要修改**文件末尾的默认总结正文部分
- 学院名称从 `config/subscriptions.yaml` 的 `name` 字段获取
- 如果学院的 conclusion 文件不存在，需要新建
