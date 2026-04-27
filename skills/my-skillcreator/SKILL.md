---
name: my-skillcreator
description: 创建符合 SKILL-SPEC 标准的 Claude Code 技能。当需要创建新技能、将临时工作流转化为技能，或审计/修复现有技能结构时使用。不适合一次性脚本或仅修改技能内容而不涉及结构变更的场景。TRIGGER ON "create skill", "new skill", "make a skill", "skill from", "audit skill", "创建技能", "新建 skill".
---

# My Skill Creator

## Purpose

生成严格遵循 SKILL-SPEC 标准的技能。每个交付的技能必须通过结项检查清单。

## When to use me

- 用户要求创建一个新技能
- 用户想将重复工作流转化为可复用的技能
- 用户要求审计或重构现有技能结构

## When NOT to use me

- 一次性脚本或不会复用的自动化任务
- 编辑现有技能内容（逻辑/措辞）而不涉及结构变更
- 创建非技能类的自动化（hooks、定时任务、配置变更）

## Inputs / Preconditions

Required:
- **What the skill does** — 清晰描述技能自动化的任务
- **When it triggers** — 应该触发该技能的真实用户提示词或场景
- **When it should NOT trigger** — 接近但不该触发的场景

Optional（缺失时会主动询问）:
- 输入/输出示例
- 已知陷阱或失败模式
- 需要打包的脚本

如果用户只提供一个模糊的想法，进行简短访谈（最多 5 个问题）以确定上述 3 个必要输入。

## Workflow

### 0. 选择 skill 版本 — BLOCKING — CONFIRM

系统中有两个可用的 skill 创建工具：**`skill-creator`**（原版，功能完整，支持评测/基准/盲比/描述优化等）和 **`my-skillcreator`**（轻量版，聚焦 SKILL-SPEC 标准生成）。激活此技能后，**必须首先询问用户**：

> "你想使用哪个版本？"
> - **skill-creator** — 原版全功能（评测、基准对比、盲比、描述优化、打包）
> - **my-skillcreator** — 轻量版（按 SKILL-SPEC 模板生成 + 检查清单验证）

根据用户选择，执行对应版本的后续流程。如果用户选择 `skill-creator`，则应转而加载并执行原始 skill-creator 的指令，而不是继续执行 my-skillcreator 的流程。

### 1. 收集需求 — BLOCKING

确认以下 3 项后再继续：
- 技能做什么（一句话）
- 真实触发场景（2 个以上）
- 接近但不触发的场景（2 个以上）

任一缺失则询问用户。未集齐 3 项不得继续。

### 2. 起草 frontmatter

按照以下规则编写 `name` 和 `description`：
- `name`：小写字母 + 连字符，最长 64 字符，与技能职责匹配
- `description`：最长 1024 字符；前 250 字符必须包含关键触发词；必须说明做什么/何时用/何时不用；以 `TRIGGER ON <关键词>` 结尾

对照 `references/spec-checklist.md` §Frontmatter 验证。

### 3. 起草 SKILL.md 结构

使用 `assets/templates/SKILL-template.md` 模板。填充全部 8 个必需章节：
1. Purpose（1 句到 1 小段）
2. When to use me（真实触发场景，而非抽象能力）
3. When NOT to use me（接近但不触发的场景）
4. Inputs / Preconditions（需要什么、如何获取缺失信息）
5. Workflow（编号步骤、动作动词、BLOCKING/CONFIRM/CONDITIONAL 标记）
6. Outputs（确切交付物和格式）
7. Error handling / Fallback（前提条件失败时的处理）
8. Resources（明确引用子目录中的每个文件）

规则：
- SKILL.md 必须控制在 500 行以内
- 工作流步骤必须是动作，而非主题词
- 默认路径优先，分支在后
- 全文使用祈使语气

### 4. 确定目录结构

最小：
```
skill-name/
└── SKILL.md
```

仅在需要时添加目录：
- `references/` — 规则/示例/文档过长不适合放在 SKILL.md 正文
- `scripts/` — 稳定、机械、易出错的步骤
- `assets/templates/` — 技能从可复用模板生成文件时
- `evals/` — 团队共享技能时始终创建
- `gotchas/` — 存在已知的高成本、可复现的失败模式

### 5. 生成文件

创建所有文件。确保 SKILL.md §Resources 按名称引用每个子目录文件。

### 6. 生成 evals — CONDITIONAL（个人专用技能可跳过）

创建 `evals/evals.json`，至少包含：
- 2 个应该触发的提示词
- 2 个不应该触发的接近场景
- 1 个核心功能评估及预期输出描述

### 7. 运行结项检查清单 — BLOCKING

逐项检查 `references/spec-checklist.md`。任一项目失败则修复后再交付。向用户报告检查结果。

### 8. 输出给用户

展示：
- 创建的技能目录树
- 完整的 SKILL.md 内容供审阅
- 检查清单通过/失败汇总
- 需要用户决策的项目

## Outputs

- 位于 `~/.claude/skills/<skill-name>/` 的完整技能目录
- 所有文件符合 SKILL-SPEC 标准
- 通过结项检查清单

## Error handling / Fallback

- **用户无法说清触发条件**：提供 3 个示例提示词，询问"这个会触发技能吗？"
- **技能范围太广**：建议拆分为 2 个以上聚焦的技能
- **SKILL.md 超过 500 行**：长内容移至 `references/`，长模板移至 `assets/templates/`，机械步骤移至 `scripts/`
- **现有技能冲突**：展示冲突并请用户决定如何处理

## Resources

- `references/spec-checklist.md` — 完整的结项检查清单，源自 SKILL-SPEC §8.3 和 §7
- `assets/templates/SKILL-template.md` — 包含全部 8 个必需章节的 SKILL.md 骨架模板
- `evals/evals.json` — my-skillcreator 自身的自我评估
