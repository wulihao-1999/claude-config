---
name: llm-wiki
description: Build and maintain a persistent, interlinked markdown wiki from source documents. Use when the user wants to create a personal knowledge base, ingest new materials into an existing wiki, query the wiki for synthesized answers, or health-check the wiki. Not for one-shot Q&A, traditional RAG pipelines, or editing wiki content by hand. TRIGGER ON "知识库", "wiki", "知识管理", "知识库维护", "整理资料", "personal wiki", "knowledge base", "llm wiki".
---

# LLM Wiki

## Purpose

Incrementally build and maintain a persistent, interlinked markdown wiki from source documents. The LLM owns the maintenance — you curate sources and ask questions.

## When to use me

- 用户说"帮我建一个个人知识库"或"帮我管理学习笔记"
- 用户说"I want to set up an LLM-powered personal wiki"
- 用户提供新资料要求"把这个添加到我的 wiki 里"
- 用户要求"查一下我的 wiki 里关于 XX 的内容"
- 用户要求"帮我检查一下 wiki 有没有矛盾或过时的内容"

## When NOT to use me

- 普通问答或一次性信息查询
- 传统 RAG（纯检索不维护知识库）
- 用 Notion/飞书等非 markdown 工具管理知识
- 仅转换文件格式，不涉及知识库更新

## Inputs / Preconditions

Required:
- **操作类型**：setup（新建）/ ingest（录入）/ query（查询）/ lint（检查）

If setup: 用户需指定 wiki 存放目录
If ingest: 用户提供源文档路径（URL/本地文件），或者已有 wiki 目录路径
If query: 用户提供查询问题，wiki 目录必须已存在
If lint: wiki 目录必须已存在

如果任一信息缺失，主动询问用户。

## Workflow

### 1. 确定操作类型 — BLOCKING — CONFIRM

明确用户想做什么：
- **setup** — 新建一个 wiki
- **ingest** — 往已有 wiki 中录入新资料
- **query** — 基于 wiki 回答问题
- **lint** — 检查 wiki 健康状况

### 2. setup：初始化 wiki 结构

如选择 setup，执行：

1. 创建目录结构：
   ```
   <wiki-root>/
   ├── raw/          # 源文档（只读，LLM 不修改）
   ├── pages/        # wiki 页面（LLM 生成和维护）
   ├── index.md      # 页面目录，含链接和一句话摘要
   └── log.md        # 操作日志，追加写入
   ```

2. 创建 `index.md` —— 按分类（entities / concepts / sources）列出页面

3. 创建 `log.md` —— 格式：`## [日期] 操作 | 标题`

4. 告知用户 wiki 已就绪："wiki 已建好，位于 <路径>。你可以放入资料后告诉我 `录入`，或直接问我问题。"

### 3. ingest：录入新资料

如选择 ingest，执行：

1. **读取源文档** — 读取用户提供的文件或 URL 内容
2. **讨论要点** — 与用户简要确认关键信息（可选步骤）
3. **更新 wiki**：
   - 在 `pages/` 下创建/更新摘要页面
   - 更新 `index.md` —— 添加新页面链接和摘要
   - 更新相关的实体/概念页面，补充交叉引用
   - 追加 `log.md` 条目
4. 告知用户更新了哪些页面

### 4. query：查询知识

如选择 query，执行：

1. 读取 `index.md` 找到相关页面
2. 读取相关页面内容
3. 综合回答，引用来源页面
4. 如有价值的回答，建议存入 wiki 作为新页面 — CONFIRM

### 5. lint：健康检查

如选择 lint，执行：

1. 扫描所有 wiki 页面，检查：
   - 页面间矛盾
   - 过时信息（有新资料但未更新）
   - 孤立页面（无入链）
   - 缺少交叉引用
   - 缺少重要概念页面
2. 生成检查报告给用户
3. 询问是否需要自动修复 — CONFIRM

## Outputs

- **setup**: 完整的 wiki 目录结构，含 index.md 和 log.md
- **ingest**: 更新后的 wiki 页面 + index.md + log.md 追加
- **query**: 带来源引用的综合回答
- **lint**: 健康检查报告（可选的自动修复）

## Error handling / Fallback

- **wiki 目录不存在但用户要求 ingest/query/lint**：提示用户先 setup，或询问是否自动初始化
- **源文档无法读取**：告知用户并提供支持的格式（markdown、txt、PDF、URL）
- **查询无结果**：告知用户 wiki 中未找到相关内容，建议录入相关源文档

## Resources

- `references/llm-wiki-pattern.md` — Karpathy 原始 LLM Wiki 理念文档，包含完整的架构说明和设计思路
