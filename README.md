# 设计全集原则 · Design Completeness

**简体中文** · [English](README.en.md)

本原则由 [DeTing1998](https://github.com/DeTing1998) 原创。

> 设计应在逻辑上覆盖设计对象的全集。

这是一条关于**如何选择切法、如何逐层拆解、如何让完备性自明**的设计原则。它适用于产品结构、评测框架等需要从整体出发的设计。

- **怎么切：**目的决定设计要支持什么判断，视角决定从哪里看。
- **怎么拆完整：**从整体出发，每一级拆出的部分合起来都应完整覆盖其上一级。
- **拆多深：**不同部分所需呈现的细节不同，可以在不同层次停止。
- **怎么看出完整：**切分依据和边界应该体现在结构本身。

[读完整原则与正反例](skills/design-completeness/SKILL.md)：字典说明怎么选择切法；扑克牌说明怎样逐层拆得完整；两组反例展示常见的结构错误。

## 在 Codex 里用

将 [`design-completeness`](skills/design-completeness) 文件夹复制到用户级 Skills 目录 `~/.agents/skills/`，或放到单个仓库的 `.agents/skills/` 下。然后选择「设计全集原则」，也可以显式调用 `$design-completeness`。

试一句：

> 使用 `$design-completeness`，为一款桌面工具设计评测框架。

这个 Skill 仅包含原则和示例，没有脚本或运行依赖。可直接阅读，也可以只在需要结构化拆解的任务中调用。

[Codex Skills 文档](https://learn.chatgpt.com/docs/build-skills)
