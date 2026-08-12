# 如何新增 / 维护一个 Skill

本仓库是「个人长期维护」的技能库，目标是：**加得进、用得上、半年后还看得懂。**

## 新增一个 Skill

1. 复制模板：
   ```bash
   cp templates/SKILL.md skills/<你的技能名>/SKILL.md
   ```
2. 按 `docs/skill-spec.md` 填写 `SKILL.md` 的 frontmatter 与正文。
3. 如需要，在技能目录内新建：
   - `scripts/` 放可执行脚本
   - `references/` 放参考文档
   - `assets/` 放资源文件
4. 在根 `README.md` 的「规划中的 Skill」表里把状态改为 🚧 开发中 / ✅ 已完成。
5. 提交：`git commit -m "feat(skills): 新增 <技能名> 框架"`。

## 维护约定

- 一个 Skill 一个目录，互不干扰。
- 每个 Skill 单独提交，commit message 写清「改了哪个技能、为什么」。
- frontmatter 的字段（name / description 等）保持与 `docs/skill-spec.md` 一致。
- 删除或重命名 Skill 时，同步更新 `README.md` 状态表。

## 命名建议

- 目录用小写英文 + 连字符：`writing`、`image-generation`。
- Skill 名简短、动词化、能表达「做了什么」：`writing`、`ocr`、`image-generation`。
