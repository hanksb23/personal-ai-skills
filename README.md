# 个人 AI Skills 实验库 (personal-ai-skills)

> 一个用于**学习、实验、沉淀**个人 AI Skill 的仓库。当前为个人实验库，未来会公开分享，欢迎借鉴思路。

## 这是什么

本仓库用于收集并维护一系列 **AI Skill**（给 AI 助手的「指令 + 脚本」组合），
覆盖写作、OCR、图片生成、知识库、自动化工作流等方向。
每个 Skill 独立成目录，可单独启用、测试和迭代。

**定位说明**：这是我个人学习与实验的 Skill 库。内容可能不成熟、会频繁调整，
目标是把常用的 AI 工作流「存下来、讲清楚」。如果你未来看到它，欢迎参考思路，
但请按自己的需求重新实现，不要直接依赖未稳定的内容。

## 目录结构

```
personal-ai-skills/
├── README.md          # 本文件：总入口
├── LICENSE            # 开源协议（MIT）
├── CONTRIBUTING.md    # 如何新增 / 维护 Skill
├── .gitignore         # 忽略密钥、缓存、依赖等
├── docs/
│   └── skill-spec.md  # Skill 编写规范
├── templates/
│   └── SKILL.md       # 新增 Skill 的空白模板
└── skills/            # 所有 Skill 的家
    ├── writing/           # 写作（scaffold 占位）
    ├── ocr/               # OCR（scaffold 占位）
    ├── image-generation/  # 图片生成（scaffold 占位）
    ├── knowledge-base/    # 知识库（scaffold 占位）
    └── automation/        # 自动化工作流（scaffold 占位）
```

## Skill 状态

每个 Skill 的 `SKILL.md` 用 frontmatter 的 `status` 字段标记状态：

- `scaffold`：占位脚手架，框架已就位但能力未实现，**AI 不应调用**，仅用于展示结构。
- `active`：已实现、可用的 Skill。

| 目录 | 方向 | 状态 |
| --- | --- | --- |
| `skills/writing/` | 写作辅助 | 📋 scaffold |
| `skills/ocr/` | 文字识别 | 📋 scaffold |
| `skills/image-generation/` | 图片生成 | 📋 scaffold |
| `skills/knowledge-base/` | 知识库 | 📋 scaffold |
| `skills/automation/` | 自动化工作流 | 📋 scaffold |

## 如何使用

1. **安装某个 Skill**：clone 本仓库，把对应 `skills/<名称>/` 目录放进
   你的 AI 工具支持的 skills 目录即可启用（仅 `active` 状态的 Skill 应被启用）。
2. **新增一个 Skill**：复制 `templates/SKILL.md` 到 `skills/<新名称>/`，
   按 `docs/skill-spec.md` 的规范填写。详见 `CONTRIBUTING.md`。
3. **本地预览 / 测试**：在支持 Skill 的工具中指向本仓库的 `skills/` 目录。

## 维护约定

- 每个 Skill 独立提交，commit message 写清「改了哪个技能、为什么」。
- 新增 / 实现 Skill 时：将 `SKILL.md` 的 `status` 改为 `active`，并同步更新本文件状态表。
- 长期维护，欢迎用 Issue 记录待办与想法。

## License

[MIT](./LICENSE)
