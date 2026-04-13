# vibe-coding-sop

这是一个面向 Claude Code 的目录式 skill 包，用于把模糊需求收敛为可执行、可验证、可交付的六步工作流。

## 包含内容

- `SKILL.md`：skill 入口文件
- `reference.md`：详细执行规则、门禁和质量模型
- `examples.md`：典型调用方式和配套提问示例
- `templates/`：意图定义、上下文包、迭代反馈、验证与交付模板

## 如何在 Claude Code 中使用

如果要让 Claude Code 自动发现该 skill，请将整个目录放到项目的 `.claude/skills/` 下，例如：

```text
.claude/skills/vibe-coding-sop/
```

然后就可以：

- 直接调用：`/vibe-coding-sop <你的任务>`
- 或让 Claude 根据描述自动触发

## 适用场景

- 新功能规划与 MVP 收敛
- 已有项目中的小步实现与验证
- AI 编程 SOP、Prompt、Skill 的整理与沉淀
- 把一次协作沉淀为可复用模板和团队资产
