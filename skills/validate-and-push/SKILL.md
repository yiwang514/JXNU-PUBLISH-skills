---
name: validate-and-push
description: 校验内容完整性后提交并推送到 test 分支。执行 pnpm run validate:content，校验通过后 git commit & push，然后监控 GitHub Actions workflow 状态。
disable-model-invocation: true
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
---

# 校验内容并推送

## 处理流程

### 第一步：内容校验

```bash
pnpm run validate:content
```

这会运行 `scripts/compile-content.mjs --validate-only`，检查：
- 所有卡片的 frontmatter 必填字段完整性
- `id` 无重复
- `school_slug` 在 `config/subscriptions.yaml` 中存在
- `source.channel` 能映射到有效订阅
- 日期格式合法
- 附件格式合法

### 第二步：处理校验结果

**校验通过**：
1. 记录结果到 worklog
2. 继续执行 Git 提交与推送

**校验失败**：
1. **不回滚文件**
2. 记录失败原因到 worklog
3. 标注 `needs_manual_review`
4. 尝试修复明显的格式问题（如日期格式、缺失字段）
5. 修复后重新校验
6. 若仍失败，停止推送，等待人工介入

### 第三步：Git 提交

```bash
git add content/card/ content/conclusion/ worklog/
git commit -m "bot: 增量更新 YYYY-MM-DD（新增N条，更新N条）"
```

### 第四步：推送到 test

```bash
git push origin test
```

### 第五步：监控 Workflow

1. 推送后轮询 GitHub Actions `deploy.yml` workflow 状态
2. 等待 workflow 完成（通常 1~3 分钟）
3. 若成功，记录到 worklog
4. 若失败：拉取日志摘要，回传到通知渠道，在 worklog 记录失败详情

## 写入边界（严格遵守）

**允许修改**：
- `content/**/*.md`
- `worklog/**/*.md`

**禁止修改**：
- `config/subscriptions.yaml`
- `public/generated/**`
- `scripts/` 下的脚本文件
- 前端代码（`components/`、`hooks/`、`lib/`、`services/`、`api/`）
- 配置文件（`package.json`、`tsconfig.json`、`vite.config.ts` 等）

## 提交频率建议

- 增量模式：事件触发 + 最短 3~10 分钟间隔节流
- 对账模式：每日 21:00 一次批量提交
