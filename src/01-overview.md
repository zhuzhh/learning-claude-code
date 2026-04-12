# 拆开 Claude Code，我才看清 Agent 不是一个“会调模型的 CLI”

## 导语

如果你最近在看 Agent、Coding Agent 或 AI IDE，很容易产生一种错觉：好像只要把模型、工具调用和一个命令行界面拼起来，Agent 产品就差不多成型了。

但真正把系统做深以后你会发现，难点从来不只是“模型能不能调工具”，而是这套系统能不能持续运行、能不能治理权限、能不能恢复长任务、能不能把 UI、上下文和扩展能力收进同一套边界里。

Claude Code 值得研究，正是因为它已经不再是一个“会调模型的 CLI”，而是一套开始认真处理这些问题的 Agent Runtime。下面这篇文章，就是整个系列的开篇：先不急着钻单个模块，而是先回答一个更重要的问题，为什么它值得被逐层拆开。

阅读完本文，你将获得：一套判断 Agent 是否“产品化就绪”的检查清单，以及 5 条可直接迁移到自家 Agent 的架构决策原则。

## 一句话先说结论

Claude Code 真正值得拆开的地方，不是它接了多少工具，也不是它把终端界面做得多花，而是它把 Agent 做成了一个**有边界的运行时系统**。

如果只把它看成“命令行版 AI 助手”，你会看到很多功能。

如果把它当成“Agent Runtime”，看到的问题会完全不一样：

- 如何把一次用户输入转成可持续的多轮执行
- 如何让模型能力、工具能力、权限能力进入同一个治理边界
- 如何让长任务不中断、可恢复、可压缩、可追踪
- 如何让 UI、状态、命令、工具、扩展系统协同，而不是彼此缠死

这也是我认为 Claude Code 值得被逐层拆开的原因。

---

## 1. 为什么很多 Agent Demo 能跑，却很难长期维护

今天很多 Agent 项目一开始都长得很像：

1. 接收用户输入
2. 拼 system prompt
3. 调模型
4. 模型输出 `tool_use`
5. 执行工具
6. 把结果再塞回模型

这里的 `tool_use` 指的不是普通文本，而是模型协议里的“工具调用块”。模型不是在说“建议你去读文件”，而是在正式请求运行时执行某个工具。

在 Demo 阶段，这种结构完全够用。

但一旦你往里加真实产品需求，事情就开始失控：

- 要支持 `/resume`
- 要支持长任务中断恢复
- 要支持权限审批
- 要支持不同模式下的工具边界
- 要支持 UI 的流式反馈
- 要支持多 Agent、远程会话、Hooks、Plugins、Skills、MCP

这时候你会发现，难点根本不是“再多接几个工具”，而是：

**如何把一个会持续运行、持续变更状态、持续调工具、持续压缩上下文的系统，做成可维护的软件。**

Claude Code 的价值，就在这里。

---

## 2. 从源码看，它真正的身份不是 CLI，而是 Runtime

先看这几个核心文件：

- [`main.tsx`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/main.tsx)
- [`QueryEngine.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/QueryEngine.ts)
- [`query.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/query.ts)
- [`Tool.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/Tool.ts)
- [`tools.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/tools.ts)
- [`tasks/`](https://github.com/zhuzhh/claude-code-cli/tree/290fdc9481a70612bc5823aa4ed225c52c52aad3/tasks)
- [`hooks/`](https://github.com/zhuzhh/claude-code-cli/tree/290fdc9481a70612bc5823aa4ed225c52c52aad3/hooks)
- [`skills/`](https://github.com/zhuzhh/claude-code-cli/tree/290fdc9481a70612bc5823aa4ed225c52c52aad3/skills)
- [`plugins/`](https://github.com/zhuzhh/claude-code-cli/tree/290fdc9481a70612bc5823aa4ed225c52c52aad3/plugins)
- [`state/`](https://github.com/zhuzhh/claude-code-cli/tree/290fdc9481a70612bc5823aa4ed225c52c52aad3/state)

本文中的 GitHub 源码链接统一固定到快照 [`zhuzhh/claude-code-cli@290fdc9`](https://github.com/zhuzhh/claude-code-cli/commit/290fdc9481a70612bc5823aa4ed225c52c52aad3)（2026-03-31），避免后续分支继续演进后和文中分析错位。

只看命名你就能感受到，它已经不是一个“命令入口 + 工具函数”的小程序了。比如 [`main.tsx`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/main.tsx) 在这里并不是薄薄一层入口，而是整个 CLI 的启动装配器；[`QueryEngine.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/QueryEngine.ts) 也不是“请求函数”，而是“一段会话对应一个实例”的会话运行时。

从职责上看，Claude Code 更接近下面这个结构：

```mermaid
flowchart TD
    A[用户输入 / CLI Flags / Slash Commands / Attachments] --> B[main.tsx 启动与装配]
    B --> C[UI Runtime<br/>Ink + AppState]
    C --> D[QueryEngine<br/>会话层]
    D --> E[query.ts<br/>轮次执行层]
    E --> F[Tool Runtime<br/>工具协议 / 调度 / 校验]
    F --> G[权限与安全边界<br/>sandbox / approval / mode]
    E --> H[上下文系统<br/>memory / cache / compact / transcript]
    F --> I[扩展系统<br/>MCP / Skills / Plugins / Hooks]
    H --> D
```

这张图里最重要的不是模块数量，而是一个事实：

**Claude Code 把“Agent 的复杂度”分摊到了多个层次，每层都只负责一类问题。**

为了后面读起来不打顿，这里先把几个高频词钉住：

- `AppState`：不是“某个组件的局部状态”，而是 UI、任务、权限、MCP、插件等共享的一整份运行时状态树。可以先把它理解成“终端前台看到的那份总状态”。
- `cache` / `prompt cache`：可以先粗略理解成“稳定前缀的复用机制”。如果 system prompt、工具描述、长期上下文在多轮之间尽量不变，后续请求就更容易直接复用这段前缀，而不用每次都完整重算。它最直接的作用，就是减少重复输入带来的 token 成本，也让长会话里的多轮请求更容易维持稳定性能。
- `transcript`：不是普通聊天记录导出，而更像“会话流水”。用户发了什么、系统回了什么、工具做了什么，都会按正式事件一条条记进去；后面做 `resume` 时，系统读的就是这份流水，而不只是把聊天记录重新显示一遍。
- `compact`：不是简单摘要，更不是删旧消息；它更像把一大叠旧材料压成一份更短的“工作稿”，让模型后面继续干活时还能抓住关键上下文。
- `tool_use`：模型正式发起的一次工具调用请求，不是模型随口说“建议去用某个工具”，而是在明确地向运行时下达“请帮我执行这个工具”的请求。
- `tool_result`：运行时把工具执行结果按 `tool_use_id` 回填给模型的正式结果块。可以把它理解成“工具执行完后，专门回送给模型继续推理用的那份结果消息”，不是普通日志输出。
- `resume`：不是“把上次聊天记录读出来”，而是尽量恢复到“这段任务还能继续执行”的那种状态，也就是系统要尽量回到上次停下时还能接着干活的位置。

这和常见的“一个大循环里全做完”非常不一样。

如果上面那张图回答的是“它有哪些层”，下面这张图回答的就是“它实际怎么跑”：

```mermaid
flowchart LR
    A[用户输入] --> B[QueryEngine.submitMessage()<br/>进入会话层]
    B --> C[queryLoop()<br/>进入轮次状态机]
    C --> D[模型流式响应]
    D --> E{是否产生 tool_use}
    E -- 否 --> F[整理回复 / 更新状态]
    E -- 是 --> G[工具运行时执行]
    G --> H[写回 tool_result / 更新状态]
    H --> C
    F --> I[返回 UI / 返回用户]
```

你可以先把它理解成一条最小主路径：

`用户输入 → 会话层接住 → 轮次层推进 → 模型可能调工具 → 工具结果再写回状态 → 继续循环或返回用户`

---

## 3. Claude Code 到底在解决哪些“Agent 级问题”

往下读源码时，你会发现问题其实会不断落回下面这几层。

| 层 | 要解决的问题 | 对应代表模块 |
| --- | --- | --- |
| 启动与装配层 | 如何尽快进入可交互状态，同时把大系统装起来 | `main.tsx` |
| UI 与状态层 | 如何在终端里维持长时交互体验 | `ink/` `state/` |
| 会话层 | 如何管理一整个会话的状态与边界 | `QueryEngine.ts` |
| 轮次执行层 | 如何把单轮推理、工具循环、预算、回退组织起来 | `query.ts` |
| 工具运行时 | 如何把能力暴露给模型但不失控 | `Tool.ts` `tools.ts` |
| 安全边界层 | 如何让“能做很多事”和“不会乱做事”同时成立 | `utils/permissions/` `utils/sandbox/` |
| 上下文与恢复层 | 如何让长任务继续、压缩、恢复、记忆 | `context/` `history.ts` `memdir/` |

这里有一个很关键的判断：

Claude Code 不是先有一个模型调用器，再慢慢往上补功能。

它更像是从一开始就接受了一个事实：

**只要你想把 Agent 做成产品，就必须同时面对状态、权限、恢复、上下文、UI、扩展这些问题。**

所以它的源码不是“功能堆叠”，而是“复杂度拆层”。

---

## 4. 这套系统最该记住的，是“运行时优先”而不是“Prompt 优先”

很多人做 Agent 时，最先关注的是：

- system prompt 怎么写
- tool schema 怎么写
- 模型参数怎么调

Claude Code 当然也关心这些，但它真正优先设计的是运行时。

从源码里能明显看到三个信号。

### 4.1 [`main.tsx`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/main.tsx) 不是薄入口，而是总装配器

[`main.tsx`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/main.tsx) 不是传统意义上的 `index.ts`。

它要做的事包括：

- 参数解析
- 会话恢复
- 权限模式解析
- Commands / Agents / MCP / Plugins / Skills 装载
- 交互模式与非交互模式分流
- Ink 根节点创建
- trust、setup、prefetch、hooks 的时序编排

这说明 Claude Code 很早就把“启动编排”视为运行时的一部分，而不是把逻辑散落到各处。

### 4.2 [`QueryEngine.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/QueryEngine.ts) 明确是“会话实例”，不是请求函数

源码里有一段注释非常重要：

> One QueryEngine per conversation. Each submitMessage() call starts a new turn within the same conversation.

这句话意味着：

- `QueryEngine` 管的是一整个会话
- 一次 `submitMessage()` 只是会话里的一轮
- 消息、文件缓存、usage、权限拒绝记录，会跨轮次保存

这已经不是普通“发一次请求拿一次结果”的模型调用器了。

### 4.3 [`query.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/query.ts) 被做成了显式状态机

`query()` 最终进入 `queryLoop()`，而 `queryLoop()` 一开头就构造了一个 `state` 对象：

- `messages`
- `toolUseContext`
- `autoCompactTracking`
- `maxOutputTokensRecoveryCount`
- `hasAttemptedReactiveCompact`
- `turnCount`
- `pendingToolUseSummary`

这说明它处理的不是单函数内部流程，而是一个会跨多个 continue 点演进的执行状态机。

为什么是这些字段？因为它们都需要跨 continue 点存活。相比之下，`currentToolResult` 这种只在一轮内有效、消费完就可以丢弃的数据，就没必要放进 `state` 里。

`toolUseContext` 这个名字第一次看也容易糊。它本质上是“工具运行时上下文”，里面不只是工具列表，还带了权限模式、`AppState` 读写、MCP、文件历史、通知等能力。

Claude Code 的顺序大致是：先把运行时边界画出来，再决定哪些状态要跨轮存活，最后才把模型、工具、压缩、恢复这些东西接进来。

这就是“运行时优先”。

---

## 5. 它和“聊天套壳 + 工具调用”的差异，到底在哪里

很多表面上看起来相似的 Agent，其实底层完全不是一回事。

| 维度 | 普通 Agent Demo | Claude Code | 代价 / 权衡 |
| --- | --- | --- | --- |
| 核心对象 | 一次 prompt 请求 | 一个持续会话 | 状态管理复杂度上升 |
| 执行模型 | 大循环或递归 | 会话层 + 轮次层拆分 | 调试链路变长 |
| 工具系统 | 函数绑定 | 协议化工具运行时 | 接入成本更高，心智模型更重 |
| 状态管理 | 以内存对话数组为主 | transcript + memory + compact + UI state | 需要维护更多状态一致性 |
| 恢复能力 | 通常弱或没有 | 明确支持 resume / compact boundary（压缩分界线）/ replay | 必须设计稳定的 transcript 格式 |
| 安全边界 | 常依赖 prompt 自觉 | permission + sandbox + mode 联动 | 执行前检查更多，交互路径更复杂 |
| UI | 输入输出壳子 | 终端里的状态化应用 | 前台渲染与后台执行要持续对齐 |
| 扩展系统 | 额外挂几个插件 | Skills / Plugins / Hooks / MCP 分层 | 扩展协议和兼容性治理更难 |

这张表里最关键的一行是“核心对象”。

普通 Agent Demo 的核心对象，是一次请求。

Claude Code 的核心对象，是一段会持续变化、持续治理、持续恢复的会话。

一旦核心对象变了，整个软件架构都会跟着变。

---

## 6. 为什么“分层”是它最重要的工程能力

很多人看大型源码时会本能地觉得：文件太多、模块太散、看不清。

但在 Claude Code 这里，模块多本身不是问题。真正该看的，是它用分层解决了哪些结构性冲突。

### 6.1 把“会话边界”和“轮次边界”拆开

这解决的是：长会话如何持续存在，而单轮执行如何独立演进。

如果不拆，代码很容易长成这样：

```ts
async function runAgent(userInput, history) {
  const messages = [...history, { role: 'user', content: userInput }]

  while (true) {
    const result = await callModel(messages)
    messages.push(result)

    if (result.toolUse) {
      const toolResult = await runTool(result.toolUse)
      messages.push(toolResult)
      continue
    }

    return messages
  }
}
```

这个版本做 Demo 没问题，但一到 `/resume` 就会露馅。因为你能恢复的通常只有 `messages`，却不知道：

- 哪些工具已经执行过
- 哪些权限已经批准过
- 当前中断在“整段会话”的哪里，还是只是在“这一轮工具循环”的中间

结果就是恢复时只能把历史消息重新塞给模型，希望它“自己想起来”执行到了哪。看上去像恢复了，实际上语义并没有恢复。

Claude Code 的拆法本质上是：

```ts
class QueryEngine {
  conversationState // 跨轮持久化：messages、usage、permissionDenials...

  async *submitMessage(input) {
    yield* queryLoop({
      conversationState: this.conversationState,
      turnInput: input,
    })
  }
}
```

也就是说，会话层负责“这段会话是谁、已经积累了什么状态”，轮次层负责“这一轮怎么推理、怎么调工具、怎么继续下一步”。这样 `/resume` 恢复的就不只是聊天记录，而是恢复到“哪段会话里的哪一轮执行”。

### 6.2 把“工具能力”和“权限能力”绑在一起

这解决的是：模型能调用工具，不等于工具可以直接执行。

如果不分层，工具通常会把“能做什么”和“这次准不准做”写在一起：

```ts
async function bashTool(command) {
  if (command.includes('rm -rf')) {
    throw new Error('forbidden')
  }
  return execa(command)
}
```

这种写法一开始很省事，但很快就会遇到问题：

- 安全策略散落在每个工具里，无法统一治理
- 权限模式一变化，所有工具都得跟着改
- 工具作者既要负责能力实现，又要负责审批、审计、沙箱，边界很快变糊

Claude Code 更像是这样拆：

```ts
const tool = buildTool({
  name: 'Bash',
  run: executeBash, // 只描述能力
})

if (canUseTool(tool, context)) {
  const approved = await requestPermissionIfNeeded(tool, input, context)
  if (approved) {
    return runInSandboxIfNeeded(tool, input, context)
  }
}
```

这样工具本身只回答“我能做什么”，权限层回答“这次允不允许做”，沙箱层回答“允许做时要在哪个边界里做”。这就是为什么 Claude Code 的工具系统看上去更重，但长期更稳。

### 6.3 把“UI 状态”和“执行状态”桥接，而不是混写

这解决的是：终端里既要流式展示，又不能让界面逻辑反向污染核心执行循环。

如果 UI 直接侵入执行循环，审批弹窗、流式输出、取消操作很快就会把核心逻辑缠死；如果 UI 完全不感知执行状态，用户又看不到进度、也无法在关键节点介入。Claude Code 用 `AppState` 做桥接，本质上是在保证：界面能观察和驱动运行时，但不直接改写运行时语义。

### 6.4 把“消息历史”和“可恢复状态”区分开

这解决的是：resume 不是把聊天记录打印回来，而是恢复可继续运行的语义状态。

这也是为什么 transcript、compact、resume 要一起设计。这里的 `transcript` 不只是聊天记录导出，而是恢复时要读取的那份会话轨迹；`compact` 也不只是摘要，而是把旧上下文压缩成更短、但仍然保留后续执行语义的中间表示。消息历史只负责“我们聊过什么”，而可恢复状态负责“系统现在还能从哪里继续”。这两者混在一起时，压缩和恢复几乎一定会互相打架。

### 6.5 把“扩展能力”做成受控入口

这解决的是：系统能扩展，但核心运行时不被扩展点拖垮。

Hooks、Plugins、Skills、MCP 如果都直接插进主循环，短期会显得很灵活，长期则会让执行链路越来越不可预测。Claude Code 把它们做成不同层次的入口，本质上是在说：扩展可以进来，但要按协议、按时机、按边界进来。

这些都是 Agent 产品到了真实工程阶段才会遇到的问题。

Claude Code 的厉害之处，在于它没有试图绕开这些问题，而是正面把它们工程化。

---

## 7. 读这套源码时，最容易出现的三个误判

### 误判 1：它只是一个命令行前端

错。

CLI 只是入口形态，它的核心其实是会话执行与工具运行时。

### 误判 2：QueryEngine 就是模型调用封装

也错。

它的职责更像会话 orchestrator，要处理系统提示组装、用户输入预处理、transcript、query loop 接入、SDK 输出翻译等外围生命周期。

### 误判 3：工具多就是它的主要优势

不完整。

Claude Code 的优势当然包含工具丰富，但更核心的是：

**它建立了“工具如何被描述、如何被暴露、如何被校验、如何被审批、如何被裁剪结果、如何进入下轮上下文”的整套机制。**

这比“多几个工具”重要得多。

---

## 8. 对我们做自家 Agent，真正可迁移的东西是什么

如果你也在做 Agent，我认为 Claude Code 最值得借鉴的不是具体实现细节，而是下面这 5 条判断。

### 8.1 先设计运行时边界，再设计 Prompt

如果没有清晰的会话层、执行层、状态层、边界层，Prompt 写得再漂亮，系统也很难长大。

如果你正在做多轮对话恢复，可以直接参考 `QueryEngine.ts` 的 `submitMessage()`：哪些信息应该跨轮保存，例如 `permissionDenials` 和 `totalUsage`，这里都给了一个很清楚的样板。

### 8.2 先明确“谁跨轮存在”，再决定“谁当场计算”

哪些状态要跨轮保存，哪些只在单轮内使用，必须早定。

这时最值得对照的是 `query.ts` 里那份显式 `state`：像 `messages`、`toolUseContext`、`autoCompactTracking` 会跨 continue 点存活，而单轮消费完即弃的数据就不要硬塞进去。

### 8.3 工具必须进入治理，不要把函数直接暴露给模型

模型调用函数只是开始，真正难的是权限、校验、失败恢复、结果裁剪、上下文注入。

如果你在设计工具层，可以先读 `Tool.ts` 和 `tools.ts`，重点看“工具如何被描述”和“工具如何被收进统一调度边界”，而不是先写一堆裸函数。

### 8.4 长任务系统一定要把 transcript、compact、resume 一起考虑

只设计对话，不设计恢复，长会话迟早崩。

对应到 Claude Code，可以沿着 `query.ts` 和 transcript 相关逻辑去看：压缩不是结尾动作，而是为了下一次 resume 还能接着跑。

### 8.5 UI 不是可选装饰，复杂 Agent 的 UI 本身就是运行时的一部分

一旦有审批、中断、恢复、长任务、多状态，就已经不是“打印几行字”能解决的问题。

如果你正在做交互层，`state/AppStateStore.ts` 和 `state/onChangeAppState.ts` 很值得一起看，它们展示了 UI 状态如何和执行状态桥接，而不是相互穿透。

---

## 9. 收尾：为什么这套源码值得被一层层拆

如果只想做一个能跑的 Demo，Claude Code 太重了。

但如果你想理解：

- Agent 为什么会在工程化阶段突然复杂起来
- 为什么真正能落地的 Agent 必须关注边界、状态和恢复
- 为什么“调模型”只是整个系统里最显眼、却不一定最难的一环

那么 Claude Code 非常值得拆。

因为它把很多团队迟早会撞到的问题，提前写进了架构里。

把话再说短一点：

**Claude Code 最有价值的地方，不是展示了一个“会写代码的 AI”，而是把“AI Agent 一旦走向产品化，运行时应该长什么样”提前写进了架构。**

下一篇，我们就从最容易被低估、但最能体现工程水平的一层开始拆：

**启动链路。**

---

## 10. 阅读路线

作为系列开篇，看完整体判断之后，最自然的问题往往不是“懂了”，而是“接下来先从哪里读最值当”。如果你的目标不同，建议的切入顺序也不同：

| 你的关注点 | 建议从这开始 | 原因 |
| --- | --- | --- |
| 启动性能 | `main.tsx` 前 200 行 | 并行预取、延迟加载、首屏关键路径治理最集中地发生在这里 |
| 工具设计 | `Tool.ts` + `tools.ts` | 工具协议、权限检查、渐进式暴露、并发控制会在这里汇合 |
| 长任务恢复 | `query.ts` 状态机 | transcript、compact、resume 的联动都要回到这条主循环里理解 |
| 权限安全 | `utils/permissions/` | 四层权限模式、规则判定和执行边界的设计逻辑都从这里展开 |

如果你只打算先精读一篇后续文章，我建议优先看“启动链路”或“QueryEngine / query.ts”这两篇，因为它们最能建立 Claude Code 的运行时心智模型。

---

## 源码锚点

- [`main.tsx`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/main.tsx)
- [`QueryEngine.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/QueryEngine.ts)
- [`query.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/query.ts)
- [`Tool.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/Tool.ts)
- [`tools.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/tools.ts)
- [`state/AppStateStore.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/state/AppStateStore.ts)
- [`state/onChangeAppState.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/state/onChangeAppState.ts)
- [`hooks/`](https://github.com/zhuzhh/claude-code-cli/tree/290fdc9481a70612bc5823aa4ed225c52c52aad3/hooks)
- [`skills/`](https://github.com/zhuzhh/claude-code-cli/tree/290fdc9481a70612bc5823aa4ed225c52c52aad3/skills)
- [`plugins/`](https://github.com/zhuzhh/claude-code-cli/tree/290fdc9481a70612bc5823aa4ed225c52c52aad3/plugins)

## 一句收束

**Claude Code 值得反复看的，不是它把模型接进了终端，而是它把 Agent 做成了一套可以持续运行、持续治理、持续恢复的运行时系统。**
