---
name: map-source
description: 将消息的来源群/发送者映射到 school_slug 和 source.channel。包含全部学院速查表、映射优先级规则、同名群歧义处理方案。供其他 skill 引用。
user-invocable: false
---

# 来源映射

## 配置来源

`config/subscriptions.yaml`（只读，**禁止修改**）

## 当前学院速查表

| slug | 名称 | 短名 |
|------|------|------|
| ai | 人工智能学院 | 计信院 |
| public-funded-normal | 公费师范生学院 | 公院 |
| pe | 体育学院 | 体院 |
| chem-materials | 化学与材料学院 | 化材院 |
| chem-eng | 化学工程学院 | 化工院 |
| history-tourism | 历史文化与旅游学院 | 史旅院 |
| geography-environment | 地理与环境学院 | 地环院 |
| urban-construction | 城市建设学院 | 城建院 |
| foreign | 外国语学院 | 外院 |
| psychology | 心理学院 | 心院 |
| law | 政法学院 | 政法院 |
| education | 教育学院 | 教院 |
| math-stat | 数学与统计学院 | 数统院 |
| literature | 文学院 | 文院 |
| journalism | 新闻与传播学院 | 新传院 |
| physics-electronics | 物理与通信电子学院 | 理电院 |
| life-science | 生命科学学院 | 生科院 |
| economics-management | 经济与管理学院 | 经管院 |
| fine-arts | 美术学院 | 美院 |
| pharmacy | 药学院 | 药院 |
| marxism | 马克思主义学院 | 马院 |
| unknown | 未知学院 | 未知 |

## 映射判定顺序

### 1. 来源群精确映射

将消息的 `来源群` 名称与每个学院的 `subscriptions[].title` 精确匹配。

Archive 输入中 `来源群` 格式为 `` `群名` (`群号`) ``，同时提供群名和 QQ 群号。
- 首先按群名匹配 subscription title
- 若群名匹配到多个同名订阅（同名群歧义），使用群号与 subscription number 比对消歧
- 示例：来源群 = `` `22-24级团支书` (`849400261`) `` → 群名匹配 + 群号确认 → `ai` 学院

### 2. 发送者映射
某些发送者可通过历史记录关联到特定学院。

### 3. 正文关键词映射
从正文中提取学院关键词（"人工智能学院" → `ai`，"政法学院" → `law` 等）。

### 4. 未命中 → `unknown`

## 回退规则

- `school_slug` 缺失或非法 → 回退 `unknown`
- `source.channel` 缺失 → 回退 `未知来源`
- `source.channel` 存在但匹配不到订阅 → 回退 `{school_slug}-未知来源`
- 每个学院都有 `未知来源` 订阅兜底（由编译器保证）

## 同名群歧义处理

1. Archive 输入中同时提供群名和群号，优先使用群号与 subscription number 比对
2. 若群号无法匹配（subscription 未配置 number），记录 `school_slug + title + 群号` 三元组到 worklog
3. 尝试从上下文（正文中的学院名称、发送者历史）推断
4. 仍无法判定 → 落入该学院 `未知来源`，worklog 标注 `ambiguous_channel_number`

## subscription_id 推导

由编译器自动推导：`{school_slug}-{slugify(source.channel)}`。Bot 不需要手动填写，只需确保 `school_slug` 和 `source.channel` 正确。

## 重要约束

- 配置文件只读，发现需要新增订阅时在 worklog 记录建议，等待人工添加
- 不自动改 `config/subscriptions.yaml`（不可协商规则）
