# Chinese Paper Reviewer Skill

一个面向中文学术论文的 Codex Skill，用于系统检查论证结构、证据链、方法完整性、术语与单位一致性、学术表达、图表和引用。

默认执行只读审稿并生成问题报告；只有用户明确要求修改时，才会创建修订副本，不覆盖原稿。

## 能做什么

- 建立“研究问题 → 方法 → 结果 → 结论 → 贡献”论证地图
- 按重大、主要、次要三级标记问题
- 区分稿内证据不足与需要外部核验的事实
- 检查方法、数据、单位、术语、图表和引用的一致性
- 为理工科、实验和工程论文加载专项检查表
- 审查 DOCX 时保留原稿，并避免把渲染器缺字误判为原文缺失

## 安装

```bash
git clone https://github.com/maien210/chinese-paper-reviewer-skill.git
cp -R chinese-paper-reviewer-skill/chinese-paper-reviewer ~/.codex/skills/
```

重新打开一个 Codex 任务，让 Skill 列表刷新。

## 使用

```text
使用 $chinese-paper-reviewer 审查这篇中文论文，重点检查逻辑和证据链。
```

也可以直接说：

```text
帮我审一下这篇论文，列出重大问题和推荐修改顺序。
```

## 仓库结构

```text
chinese-paper-reviewer/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── output-format.md
    ├── review-checklist.md
    └── science-engineering-checklist.md
```

## 许可证

MIT
