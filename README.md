# learning-claude-code

# 拆开 Claude Code

> 一组围绕 Claude Code CLI 源码展开的中文架构拆解文章。

## 这是什么

这个仓库不是功能手册，也不是 Claude Code 的使用教程。

它更像一份持续展开的源码研究笔记，核心目标是三件事：

1. 讲清楚 Claude Code 解决了哪些真实的 Agent 工程问题。
2. 解释它为什么这么设计，而不是只罗列“它有什么能力”。
3. 把这些设计迁移成我们自己做 Agent、Coding Agent、AI CLI、AI IDE 时可复用的工程经验。

如果你关心的是下面这些问题，这个仓库会比较对路：

- Agent 为什么一旦产品化，复杂度会突然上升
- 工具调用、权限系统、上下文压缩、会话恢复应该如何一起设计
- 复杂 CLI 为什么最后会长成一个“运行时系统”，而不只是一个命令入口

## 推荐从这里开始

- 系列总目录：[p1/README.md](./p1/README.md)
- 第 1 篇：[拆开 Claude Code，我才看清 Agent 不是一个“会调模型的 CLI”](./p1/01-Claude-Code-为什么值得逐层拆开.md)

## 第一季目录

| 篇次 | 文章 | 核心问题 |
| --- | --- | --- |
| 01 | [拆开 Claude Code，我才看清 Agent 不是一个“会调模型的 CLI”](./p1/01-Claude-Code-为什么值得逐层拆开.md) | 为什么它值得逐层拆开 |
| 02 | [启动链路拆解：它为什么能在大系统里把冷启动压下来](./p1/02-启动链路拆解-它为什么能在大系统里把冷启动压下来.md) | 启动优化到底在优化什么 |
| 03 | [QueryEngine 与 query：为什么 Agent 运行时要分会话层和轮次层](./p1/03-QueryEngine与query-为什么Agent运行时要分会话层和轮次层.md) | 为什么不能一个大循环全做完 |
| 04 | [工具系统设计：Claude Code 的 Tool 为什么不是普通函数调用](./p1/04-工具系统设计-Claude-Code的Tool为什么不是普通函数调用.md) | 工具协议与函数调用有什么本质区别 |
| 05 | [权限与安全边界：为什么工具越强，运行时反而越保守](./p1/05-权限与安全边界-为什么工具越强运行时反而越保守.md) | 安全为什么一定是多层边界 |
| 06 | [上下文工程：Claude Code 为什么不把所有信息都塞进 prompt](./p1/06-上下文工程-Claude-Code为什么不把所有信息都塞进prompt.md) | 长会话为什么不能只靠上下文窗口 |
| 07 | [终端 UI 架构：Claude Code 为什么不用 readline，而要用 React 加 Ink](./p1/07-终端UI架构-Claude-Code为什么不用readline而要用React加Ink.md) | 复杂 CLI 为什么会演化成终端里的前端应用 |
| 08 | [Transcript、compact 与 resume：Claude Code 为什么能把长任务接着聊下去](./p1/08-Transcript-compact与resume-Claude-Code为什么能把长任务接着聊下去.md) | 恢复的到底是聊天记录还是运行时语义 |
| 09 | [Hooks、Skills、Plugins：Claude Code 怎样在可扩展和可控之间找到平衡](./p1/09-Hooks-Skills-Plugins-Claude-Code怎样在可扩展和可控之间找到平衡.md) | 扩展系统如何既开放又不失控 |

## 这一季在讲什么

这一季其实围绕同一个问题展开：

**当 Agent 从“能调模型的原型”走向“要长期运行的产品”时，哪些复杂度必须被工程化？**

Claude Code 给出的答案包括：

- 启动编排
- 会话层与轮次层拆分
- 工具协议与调度
- 权限边界与信任模型
- 上下文压缩与恢复语义
- 终端 UI 运行时
- 受控的扩展机制

## 阅读说明

- 文章默认使用中文写作。
- 文中的源码引用会尽量附上 GitHub 可点击链接，方便对照阅读。
- 每篇文章都优先回答“为什么这么设计”，而不是只做代码翻译。

## 说明

- 本仓库主要用于学习、研究与架构分析。
- Claude Code 为 Anthropic 的产品名称，相关权利归原项目方所有。
- 如果文章中有理解偏差，欢迎提 Issue 或 PR 一起修正。
