---
name: githubupdate
description: 将 C:\Users\wulihao\.claude 目录的配置改动同步到 GitHub 仓库 wulihao-1999/claude-config。当需要备份或推送 Claude Code 配置（skills、rules、agents、CLAUDE.md）到 GitHub 时使用。仅适用于 .claude 配置目录，不适用于其他仓库或项目的 git 操作。TRIGGER ON "githubupdate", "sync claude config", "同步配置到github", "推送配置", "备份claude配置"
---

# GitHub Update

## Purpose

将 `C:\Users\wulihao\.claude` 目录中白名单追踪的配置文件提交并推送到 GitHub 仓库 `wulihao-1999/claude-config`。

## When to use me

- 用户输入 `/githubupdate`
- 用户说 "同步配置到 GitHub"、"推送 claude 配置"、"备份配置"
- 用户想将 skills、rules、agents、CLAUDE.md 等配置改动上传到 GitHub

## When NOT to use me

- 对其他仓库或项目进行 git 操作
- 仅查看配置状态而不推送（直接用 `git status`）
- 首次设置 GitHub 仓库或配置远程地址
- 修改 .gitignore 白名单规则

## Inputs / Preconditions

Required:
- `C:\Users\wulihao\.claude` 已是 git 仓库且已配置远程 origin
- GitHub 个人访问令牌（PAT）有效

Optional:
- 用户可指定自定义 commit message（默认 "sync claude config"）

## Workflow

### 1. 检查状态

运行：

```
git -C "C:/Users/wulihao/.claude" status --porcelain
git -C "C:/Users/wulihao/.claude" log @{u}..HEAD --oneline
```

两项均为空则告知用户 "无需同步，配置已是最新"，流程结束。

### 2. 展示改动摘要

向用户展示：
- 未提交的修改/新增文件列表
- 未推送的本地提交（含 hash 和 message）
- 提醒仅白名单文件会被同步（CLAUDE.md、skills/、rules/、agents/、.gitignore）

### 3. 确认 — CONFIRM

征询用户意见：
- 是否继续提交并推送？
- 是否需要自定义 commit message？（默认 "sync claude config"）

用户确认后继续。用户拒绝则终止。

### 4. 暂存并提交

仅暂存白名单内文件：

```
git -C "C:/Users/wulihao/.claude" add CLAUDE.md skills/ rules/ agents/ .gitignore
git -C "C:/Users/wulihao/.claude" commit -m "<message>"
```

若无需提交（无改动），跳过此步骤。

### 5. 推送

```
git -C "C:/Users/wulihao/.claude" push
```

展示推送结果（提交数、文件数）。

## Outputs

- 推送成功/失败的明确状态
- 推送的提交 hash 和变更摘要

## Error handling / Fallback

- **403 权限拒绝**：PAT 已过期或被吊销，指导用户前往 https://github.com/settings/tokens/new 生成新令牌（需勾选 repo），然后运行 `git remote set-url origin https://wulihao-1999:新令牌@github.com/wulihao-1999/claude-config.git`
- **无远程配置**：运行 `git -C "C:/Users/wulihao/.claude" remote add origin https://github.com/wulihao-1999/claude-config.git`
- **网络不可达**：检查网络连接或代理设置后重试
- **推送冲突**：远程有新提交时，先 `git pull --rebase` 再推送

## Resources

此技能完全自包含，无额外资源文件。
