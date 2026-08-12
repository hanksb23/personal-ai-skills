# Skill 编写规范 (skill-spec)

本文件定义本仓库内所有 Skill 的统一格式，确保长期可维护、可被工具自动识别。

## 最小结构

每个 Skill 必须是一个**独立目录**，至少包含 `SKILL.md`：

```
skills/<name>/
├── SKILL.md        # 必需：技能定义
├── scripts/        # 可选：脚本
├── references/     # 可选：参考材料
└── assets/         # 可选：资源
```

## SKILL.md 格式

`SKILL.md` 由 **YAML frontmatter** + **Markdown 正文** 组成。

```markdown
---
name: <技能名，小写，与目录一致>
description: <一句话说明这个技能做什么、何时触发，给 AI 判断是否调用>
---

# <技能标题>

<正文：工作流程、触发条件、注意事项、示例>
```

### frontmatter 字段

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `name` | 是 | 技能标识，建议与目录名一致 |
| `description` | 是 | 触发说明——AI 靠它决定「什么时候用这个技能」，**写得越清楚越不容易误触发** |
| `status` | 否 | 标记 Skill 状态：`scaffold`（占位脚手架，未实现，AI 不应调用）/ `active`（已实现可用）。占位 Skill 统一用 `scaffold` |

### 正文建议

- **触发条件**：什么情况下该用、什么情况下不该用。
- **工作流程**：分步骤写明 AI 该怎么做。
- **示例 / 边界**：给出输入输出样例，标注易错点。
- **依赖**：需要哪些工具、脚本、环境变量。

## 版本与状态

- 在根 `README.md` 的状态表中维护每个 Skill 的状态（规划中 / 开发中 / 已完成）。
- 重大改动建议在 commit message 标注，便于回溯。
