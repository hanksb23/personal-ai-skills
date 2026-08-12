# 个人 AI Skills 仓库 (personal-ai-skills)

> 一个长期维护的个人 AI 技能库。把常用的 AI 工作流沉淀成可复用、可安装的 Skill。

## 这是什么

本仓库收集并维护一系列 **AI Skill**（给 AI 助手的「指令 + 脚本」组合），
覆盖写作、OCR、图片生成、知识库、自动化工作流等方向。
每个 Skill 独立成目录，可单独启用、测试和迭代。

## 目录结构

```
personal-ai-skills/
├── README.md          # 本文件：总入口
├── LICENSE            # 开源协议（MIT）
├── CONTRIBUTING.md    # 如何新增 / 维护 Skill
├── docs/
│   └── skill-spec.md  # Skill 编写规范
├── templates/
│   └── SKILL.md       # 新增 Skill 的空白模板
└── skills/            # 所有 Skill 的家
    ├── writing/           # 写作 Skill（规划中）
    ├── ocr/               # OCR Skill（规划中）
    ├── image-generation/  # 图片生成 Skill（规划中）
    ├── knowledge-base/    # 知识库 Skill（规划中）
    └── automation/        # 自动化工作流 Skill（规划中）
```

## 规划中的 Skill

| 目录 | 方向 | 状态 |
| --- | --- | --- |
| `skills/writing/` | 写作辅助 | 📋 规划中 |
| `skills/ocr/` | 文字识别 | 📋 规划中 |
| `skills/image-generation/` | 图片生成 | 📋 规划中 |
| `skills/knowledge-base/` | 知识库 | 📋 规划中 |
| `skills/automation/` | 自动化工作流 | 📋 规划中 |

## 如何使用

1. **安装某个 Skill**：clone 本仓库，把对应 `skills/<名称>/` 目录放进
   你的 AI 工具支持的 skills 目录即可启用。
2. **新增一个 Skill**：复制 `templates/SKILL.md` 到 `skills/<新名称>/`，
   按 `docs/skill-spec.md` 的规范填写。详见 `CONTRIBUTING.md`。
3. **本地预览 / 测试**：在支持 Skill 的工具中指向本仓库的 `skills/` 目录。

## 维护约定

- 每个 Skill 独立提交，commit message 写清「改了哪个技能、为什么」。
- 改动 Skill 时同步更新对应目录的 `SKILL.md` 与 `README` 中的状态表。
- 长期维护，欢迎用 Issue 记录待办。

## License

[MIT](./LICENSE)
