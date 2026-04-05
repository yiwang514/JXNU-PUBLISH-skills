---
name: parse-and-create-cards
description: 解析 archive 目录中的结构化消息数据（messages.md），合并为通知单元，两阶段生成 card markdown 文件。也支持 TG 直接文本输入作为补充。这是 Bot 内容生产的核心 skill。
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
---

# 解析消息并生成卡片

## 输入

**主要输入**：archive 目录中的 `messages.md` 文件内容（由 `incremental-process` 或 `daily-reconcile` skill 传入）。

输入格式为 archive 结构化 Markdown，每条消息段格式：

```md
## YYYY-MM-DD HH:MM:SS
- 来源群: `群名` (`群号`)
- 发送者: `昵称` (`QQ号`)
- 消息ID: `数字ID`

正文内容...

附件:
- 文件: [文件名](files/hash_文件名)
- 图片: ![alt](photos/hash_name)

---
```

**注意**：标题行以 `## [ignore]` 开头的消息段（由发送者使用特定前缀触发，astrbot 自动标记）必须在解析前直接跳过，不参与合并和后续处理。

也可以是 `$ARGUMENTS` 中直接传入的 TG 格式消息文本（偶尔补充输入）。

**Archive 日期目录路径**：处理 archive 数据时，需要知道 `archive/YYYY-MM-DD/` 路径以定位资产文件（图片/附件）。这些路径由 archive submodule 提供，处理前必须确认 submodule 已初始化且已同步。

## 处理流程

### 第一步：消息合并

1. 解析 `messages.md`，按 `---` 分隔符拆分为独立消息段。
2. **过滤 `[ignore]` 消息**：标题行以 `## [ignore]` 开头的段落直接丢弃，不参与后续合并和处理。记录跳过数量。
3. 按 `消息ID` 分组：相同 `消息ID` 的多个段落归属同一条 QQ 消息，必须合并为**一个通知单元**。
4. 合并规则：
   - 取第一个段落的时间戳作为通知时间。
   - 取第一个含正文（非 `[空消息]`）的段落作为正文主体。
   - 所有段落的附件（文件/图片）归并到同一通知。
   - `[空消息]` 段落仅提取其附件部分。
   - `[图片] 已过期` 标记为不可用图片，在 worklog 记录 `expired_image`。
   - `[JSON卡片]` 提取标题、摘要、链接作为外链引用。
   - `[回复]` 开头的段落可能是补充通知（检查关键词后转交 merge-supplement）。
4. 识别结构：
   - **头部**：`来源群`、`发送者`、`消息ID` 元数据行。
   - **正文**：元数据之后的连续文本（排除附件声明行和 `[空消息]` 标记）。
   - **附件**：`附件:` 标记下的文件/图片列表。
5. 过滤空段落和纯表情段。

### 第二步：来源映射

1. 读取 `config/subscriptions.yaml`（只读，不修改）。
2. 从 archive 消息头部提取 `来源群` 名称和群号。
3. 按以下优先级判定 `school_slug`：
   - `来源群` 名称精确匹配 subscription title
   - 同名群歧义时，用群号匹配 subscription number 消歧
   - `发送者` 映射
   - 正文关键词映射
   - 未命中 → `unknown`
4. `source.channel` 设为匹配到的 subscription title，缺失则回退 `未知来源`。
5. `source.sender` 设为 archive 中的发送者昵称。
6. 详细映射规则参考 `map-source` skill。

### 第三步：去重检查

1. 扫描 `content/card/<school_slug>/` 下已有卡片。
2. 比对依据：`source.channel + source.sender + published 时间相近 + 正文关键内容`。
3. 命中重复：跳过写入，在 worklog 标注 `duplicate skipped`。

### 第四步：检测补充/更正通知

若标题或正文命中关键词（补充通知、补充说明、更正、修正、二次通知、后续通知、附件补发），或 `[回复]` 段落包含此类关键词，应转交 `merge-supplement` skill 处理，不新建卡片。

### 第五步：生成卡片（两阶段，强制）

**阶段一（模板落盘 + 原文拼接）**：

1. 确定文件路径：`content/card/<school_slug>/<YYYYMMDD>-<school_slug>-<序号>.md`
2. 序号规则：读取当日该学院已有卡片的最大序号 +1。
3. **复制 archive 资产到 content 目录**：
   - 图片：从 `archive/YYYY-MM-DD/photos/<hash_name>` 复制到 `content/img/`
     - 去掉文件名中的 hash 前缀（`hash_` 部分），使用原始文件名
     - 若原始名为 `download`（无扩展名），使用 `photo_<序号>.jpg` 作为文件名
   - 文件：从 `archive/YYYY-MM-DD/files/<hash_filename>` 复制到 `content/attachments/`
     - 去掉文件名中的 hash 前缀，使用原始文件名
   - 确保目标目录存在
   - 若文件名重复，添加序号后缀
4. 以下字段可在此阶段直接填写：
   - `id`：与文件名一致（不含 `.md`）
   - `school_slug`：来源映射结果
   - `published`：消息原始时间（archive 中 `## ` 后的时间戳），ISO8601 `+08:00`
   - `pinned`: 固定 `false`（bot 不得自动置顶）
   - `cover`: 第一张图片的站内路径，无图片则 `""`
   - `source.channel`：匹配到的订阅 title
   - `source.sender`：archive 中的发送者昵称
   - `attachments`：提取的附件列表（使用站内路径 `/img/...` 和 `/attachments/...`）

**阶段二（LLM 补语义字段）**：

逐条使用 LLM 生成以下字段，**严禁脚本批量生成**：

- `title`：可读、非模板化、非机械截断
- `description`：50~70 字，覆盖对象、动作、时间约束，**必须使用 `>-` 语法**
- `category`：如 `通知公告`、`活动报名`、`竞赛通知` 等
- `tags`：2~4 个有效业务标签，最多 5 个
- `start_at`：活动/截止开始时间（ISO8601 `+08:00`），无法判断置空
- `end_at`：截止时间（ISO8601 `+08:00`），无法判断置空

### 第六步：时间处理规则

- 所有时间统一 ISO8601 且显式 `+08:00`，示例：`'2026-02-01T09:00:00+08:00'`
- `published` 使用 archive 消息段中 `## ` 后的时间戳
- 时间字段按通知类型分三类处理：
  - **活动进行型**：`start_at = 活动开始`，`end_at = 活动结束`
  - **报名/材料收集型**：`start_at = published`，`end_at = 报名截止 / 提交截止 / 入群截止 / 收集截止`
  - **只有日期型活动**：`start_at = 00:00:00+08:00`，`end_at = 23:59:59+08:00`
- 若通知明确存在报名截止、提交截止、入群截止、收集截止，`end_at` 优先取该截止时间，而不是活动举办时间。
- 若正文同时出现活动举行时间和报名截止时间，前端限时条优先服务报名窗口，`end_at` 仍取截止时间。
- 仅提及活动/比赛/会议开始时间但未明确结束时间，且明确属于活动进行型时：`end_at` 默认为 `start_at + 2小时`
- 若 end_at 取的是报名或材料收集截止，start_at 默认使用 published (需满足 published < end_at)，避免出现 start_at > end_at
- 若同时存在 `start_at` 与 `end_at`，必须保证 `start_at < end_at`
- 无法可靠判断：置空，并在 worklog 标注 `time_uncertain`

### 第六步补充：标题规则

- 标题必须自然、可读、贴近原通知事实。
- 避免机械使用“关于……的通知”“……通知”等模板句式，不要把一批卡片都写成同一种死板标题。
- 可以在不改事实的前提下优化措辞，但不得改动对象、动作、时间要求、活动性质等核心信息。

### 第七步：正文处理

- 保留原通知语义，**禁止改写事实**
- 可删除 archive 元数据行（`来源群: xxx`、`发送者: xxx`、`消息ID: xxx`）与纯空白段
- 删除 `[空消息]` 标记
- `[图片] 已过期` 在正文中标注"（图片已失效）"或省略
- 图片引用替换：将 archive 相对路径 `photos/hash_name` 替换为站内路径 `/img/...`
- 文件引用替换：将 archive 相对路径 `files/hash_name` 替换为站内路径 `/attachments/...`
- 附件优先写入 `frontmatter.attachments`
- 禁止在正文中保留 archive 相对路径

## 输出模板

```md
---
title: "标题"
description: >-
    50~70字描述（必须使用 >- 语法，禁止双引号包裹）
category: "通知公告"
tags: ["标签1", "标签2"]
start_at: ''
end_at: '2026-01-10T23:59:59+08:00'
id: YYYYMMDD-school_slug-序号
school_slug: school_slug
published: 'YYYY-MM-DDTHH:MM:SS+08:00'
pinned: false
cover: ""
source:
  channel: 订阅群名称
  sender: 发送者昵称
attachments:
  - name: 文件名
    url: /attachments/...
---

通知正文（保留原文语义）
```

## 质量红线

- 标题/描述必须可读、非模板化、非机械截断
- 避免机械套用“关于……的通知”“……通知”等模板标题
- `description` 建议 50~70 字，覆盖对象、动作、时间约束
- 标签最多 5 个，建议 2~4 个有效业务标签
- 禁止正文代码块化污染（不要用 ``` 包裹正文）
- 禁止生成与正文矛盾的时间或附件信息
- 若 `end_at` 采用报名截止类时间，不得把 `start_at` 写成晚于 `end_at` 的活动举行时间
- 禁止自动将 `pinned` 设为 `true`
- 禁止在正文中保留 archive 相对路径

## 后续动作

完成卡片生成后，应依次调用：
1. `/write-conclusion` — 更新每日总结
2. `/write-worklog` — 更新工作日志
3. `/validate-and-push` — 校验并推送
