# QueryEngine 与 query.ts：为什么 Agent 运行时要分“会话层”和“轮次层”？

## 一句话先说结论

Claude Code 把核心执行拆成 `QueryEngine.ts` 和 `query.ts`，不是为了“代码文件更整洁”，而是为了把两类完全不同的复杂度分开：

- `QueryEngine` 负责会话边界
- `query.ts` 负责轮次边界

前者关心的是一段会话如何成立、如何持续、如何记录、如何对外暴露。

后者关心的是一轮执行如何推进、如何压缩、如何流式输出、如何跑工具、如何 fallback、如何继续下一轮。

这层拆分，决定了 Claude Code 不是“一个大循环 Agent”，而是一个能持续演进的 Agent Runtime。

本文中的 GitHub 源码链接统一固定到快照 [`zhuzhh/claude-code-cli@290fdc9`](https://github.com/zhuzhh/claude-code-cli/commit/290fdc9481a70612bc5823aa4ed225c52c52aad3)（2026-03-31），避免后续分支继续演进后和文中分析错位。

---

## 1. 为什么“大循环式 Agent”迟早会写崩

很多 Agent 项目最初都会写成这种样子：

```text
while (没结束) {
  拼上下文
  调模型
  如果有 tool_use 就跑工具
  把结果塞回去
}
```

这里的 `tool_use` 不是“模型随口提了一句要调用工具”，而是模型输出的一种正式协议块，意思是“请运行这个工具，并把结果按指定 `tool_use_id` 回填给我”。

刚开始很顺。

但随着需求增加，你会慢慢把这些东西也塞进去：

- transcript 写入
- resume
- slash command
- attachment 注入
- compact
- budget 限制
- fallback model
- stop hook
- tool result 裁剪
- structured output

最后这个大循环会遇到一个根本问题：

**它既要承担会话生命周期，又要承担单轮内部状态机。**

这两类复杂度一旦缠在一起，系统就会非常难扩展。

Claude Code 的拆法，本质上是在解决这个问题。

---

## 2. `QueryEngine` 在解决什么，`query.ts` 又在解决什么

先把两层角色分开看，直觉会建立得最快：

- `QueryEngine` 是外层导演
- `query.ts` 是内层发动机

如果再严谨一点，可以写成这张表。

| 模块 | 主要职责 | 典型问题 |
| --- | --- | --- |
| `QueryEngine.ts` | 管一整个会话的生命周期 | 这条消息属于哪个会话？系统提示怎么组装？用户输入如何预处理？何时写 transcript？如何把内部消息翻译给 SDK / UI？ |
| `query.ts` | 管一轮执行内部的状态机 | 本轮发什么上下文？要不要 compact？模型流式输出怎么消费？遇到 `tool_use` 怎么执行？fallback 后如何继续？ |

这两层分离后，一个非常重要的效果就出现了：

**会话可以稳定存在，而轮次执行可以在内部反复变化。**

这就是产品级 Agent 需要的能力。

如果再往下压一层，可以直接用“状态属于谁”来理解这次拆分：

| 状态 | 持有者（示例） | 归属层级 | 生命周期 | 为什么放这里 |
| --- | --- | --- | --- | --- |
| `mutableMessages` | `QueryEngine.mutableMessages` | 会话级 | 跨轮持久化 | 整段会话的消息主视图，不能一轮结束就丢 |
| `readFileState` | `QueryEngine.readFileState` | 会话级 | 跨轮持久化 | 文件读取缓存会被后续轮次继续复用 |
| `totalUsage` | `QueryEngine.totalUsage` | 会话级 | 跨轮持久化 | 成本 / token 统计天然是整段会话维度 |
| `permissionDenials` | `QueryEngine.permissionDenials` | 会话级 | 跨轮持久化 | 被拒绝过什么动作，会影响后续轮次判断 |
| `discoveredSkillNames` | `QueryEngine.discoveredSkillNames` | 会话级 | 跨轮持久化 | 已发现过的能力不该每轮从零开始 |
| `loadedNestedMemoryPaths` | `QueryEngine.loadedNestedMemoryPaths` | 会话级 | 跨轮持久化 | 已加载过哪些 memory 路径属于会话资产 |
| `toolUseContext` | `query.ts` 的 `State.toolUseContext` | 轮次级 | 当前 query loop 内传递 | 它描述的是“本轮工具运行环境”，不是整段会话的永久资产 |
| `turnCount` | `query.ts` 的 `State.turnCount` | 轮次级 | 当前 query loop 内演进 | 它只回答“这一轮已经转了几次” |
| `transition` | `query.ts` 的 `State.transition` | 轮次级 | 当前轮次结束即失效 | 它描述“为什么继续下一轮” |
| `stopHookActive` | `query.ts` 的 `State.stopHookActive` | 轮次级 | 当前轮次结束即失效 | 它只和本轮收束判定有关 |
| `pendingToolUseSummary` | `query.ts` 的 `State.pendingToolUseSummary` | 轮次级 | 当前轮次结束即失效 | 它服务于本轮工具阶段的后续收尾 |

注：这里的 `State` 指的是 `query.ts` 中 `queryLoop()` 维护的局部循环状态，不是一个全局类实例。读的时候也可以直接把它理解成“queryLoop 内部状态”。

把这张表看清之后，`QueryEngine` 和 `query.ts` 的边界就会非常清楚：前者保存“这段会话已经积累了什么”，后者决定“这一轮接下来怎么继续”。

**一个关键对象：`toolUseContext`**

它不是“工具列表”，而是本轮执行中工具可用的完整运行时环境：里面通常会带着 permission mode、`AppState` 读写接口、MCP 客户端、文件历史记录、通知能力，以及这轮 query 所处的链路信息。

可以先粗略记成一句话：

**`QueryEngine` 负责把这轮执行要用的环境拼出来，`query.ts` 负责在轮次状态机里持续传递和消费它。**

---

## 3. 先看外层：`QueryEngine` 为什么更像“会话 orchestrator”

源码里最值得注意的一句注释是：

> One QueryEngine per conversation. Each submitMessage() call starts a new turn within the same conversation.

它直接把 `QueryEngine` 的身份说透了：

- 一个 `QueryEngine` 对应一段会话
- 每次 `submitMessage()` 只是这个会话的一轮
- 跨轮状态会留在这个实例里

### 3.1 它先持有的是“会话级状态”

类成员里能看到几类很典型的会话级数据：

- `mutableMessages`
- `readFileState`
- `totalUsage`
- `permissionDenials`
- `abortController`
- `discoveredSkillNames`
- `loadedNestedMemoryPaths`

这些对象有个共同特点：

它们都不是“本轮执行结束就应该销毁”的临时值。

换个更直白的说法，`QueryEngine` 存在的意义就是让系统知道：

**我们现在不是在处理一条孤立请求，而是在推进一段已经开始的会话。**

### 3.2 它先组装 system prompt，而不是直接问模型

在 `submitMessage()` 里，`QueryEngine` 会先调用 `fetchSystemPromptParts()`，拿到：

- 默认 system prompt
- 用户上下文
- 系统上下文

然后根据情况拼出最终的 `systemPrompt`。

这里最关键的不是“拼提示词”这件事本身，而是职责划分：

**system prompt 的来源和会话边界相关，所以它属于 QueryEngine，而不是 query loop。**

### 3.3 它先构造一份共享 runtime context

`processUserInputContext` 这一大坨对象非常关键。

里面放的不只是 messages，还包括：

- `readFileState`
- `nestedMemoryAttachmentTriggers`
- `loadedNestedMemoryPaths`
- `dynamicSkillDirTriggers`
- `discoveredSkillNames`
- `getAppState`
- `setAppState`
- `updateFileHistoryState`
- `updateAttributionState`

Claude Code 并不是“先处理输入，再临时拼点参数给工具”，而是：

**先建立一份运行时上下文，再让输入处理、附件注入、工具执行、状态同步共用它。**

这也是会话层该做的事。

### 3.4 它先处理用户输入，再决定要不要进模型

`submitMessage()` 不会收到输入后立刻调模型，而是先走 `processUserInput()`。

这一步能处理：

- 普通文本
- slash commands
- attachments
- pasted contents
- IDE selection
- meta message

这很关键，因为对真实 Agent 来说，用户输入从来不只是“一段 prompt 文本”。

如果把这一步简化成一个“返回什么”的直觉模型，可以先理解成：

```ts
const {
  messages,
  nestedMemoryAttachmentTriggers,
  dynamicSkillDirTriggers,
  pastedContents,
  shouldBypassModel,
} = await processUserInput(...)
```

这里不一定是一模一样的源码字段，但语义上差不多就是：

- 产出一组已经标准化的消息
- 顺手带回本轮后续还要用的附件触发器 / 动态能力发现信息
- 某些情况下直接告诉外层“这次不用继续进模型了”

这里的 `shouldBypassModel` 值得专门点一下：如果它是 `true`，`QueryEngine` 可能会跳过后续 `query()` 调用，直接返回本地处理后的消息流。最典型的场景就是某些 slash command 只需要本地执行，不需要再进模型。

`processUserInput()` 不是直接去改 `queryLoop()` 里的状态对象，而是先把输入收敛成一份会话层可消费的标准结果，再由 `submitMessage()` 决定后续要不要写 transcript、要不要进入 `query()`

这里两个概念很值得顺手说明一下：

- `attachment` 在 Claude Code 里不是单指“用户上传了个文件”，而是运行时塞进消息流的一张结构化“小卡片”。它可能装的是图片元信息、memory、任务通知、编辑结果；重点不是它长得像文件，而是它会跟普通消息一起被模型看见。
- `meta message` 也不是一种独立消息类型，通常还是 `user` message，只是带了 `isMeta: true`。它的特点是“用户界面隐藏、模型可见”

`meta message` 常见场景有三类：

- slash command 处理完后，系统补一条隐藏提示，让模型继续按某个内部规则执行
- 图片或附件处理后，补一条模型可见的元信息说明
- 定时任务、自动续跑、系统生成追问时，塞一条不打扰用户界面的内部提示

它的值通常就是普通文本，复杂一点时也可以是 content block 数组。比如：

```ts
createUserMessage({
  content: '继续完成上一步，但不要重复已经做完的部分',
  isMeta: true, // 用户看不到，模型能看到
})
```

**谁来把多种输入来源收敛成标准消息流？**

Claude Code 的答案是：会话层来做。

### 3.5 它会在进入 query loop 前先写 transcript

这是整个设计里我特别喜欢的一点。

源码注释写得非常直白：

- 用户消息要先写入 transcript
- 否则如果 API 还没回、进程就被杀掉
- resume 会找不到这次已经接受的用户消息

这背后体现的不是一个小技巧，而是一种产品意识：

**系统接受了用户输入，就要尽快把这件事写进可恢复介质。**

`QueryEngine` 不是只管“请求能不能跑起来”，它还管“这段会话以后能不能接着跑”。

---

## 4. 再看内层：`query.ts` 为什么必须是一台“轮次状态机”

如果说 `QueryEngine` 解决的是“这一轮从哪里来”，那 `query.ts` 解决的就是“这一轮内部怎么走”。

`query()` 本身只是个薄包装，真正复杂的是 `queryLoop()`。

而 `queryLoop()` 一开头就暴露了它的真实身份：

```ts
let state: State = {
  messages: params.messages, // 本轮当前可见的消息视图，后面可能被 compact 后替换
  toolUseContext: params.toolUseContext, // 工具运行上下文，里面带权限、AppState、MCP 等
  maxOutputTokensOverride: params.maxOutputTokensOverride, // 某些恢复路径会临时调大输出上限
  autoCompactTracking: undefined, // 自动 compact 的跟踪状态
  stopHookActive: undefined, // stop hook 是否已经介入，避免重复触发
  maxOutputTokensRecoveryCount: 0, // max_output_tokens 自救次数，防止无限重试
  hasAttemptedReactiveCompact: false, // 是否已经尝试过响应式 compact
  turnCount: 1, // 当前 query loop 内的第几轮
  pendingToolUseSummary: undefined, // 工具摘要的异步结果，供后续轮次/收尾使用
  transition: undefined, // 上一轮为什么继续，例如 tool loop、compact、fallback
}
```

这个结构非常说明问题。

它不是普通 async 函数，而是一个：

- 有显式状态
- 有 continue 分支
- 会跨迭代演进
- 会根据不同异常路径转移

的执行状态机。

### 4.1 它关心的是“轮次前准备”

每轮开始时，`queryLoop()` 会做这些事：

- relevant memory prefetch
- skill discovery prefetch
- 根据 compact boundary 截取可见消息
- 处理 tool result budget
- 进行 snip、microcompact、context collapse、autocompact

在 Claude Code 里，“调用模型前的上下文整理”已经是轮次层的重要职责，而不是会话层顺手做的准备动作。

这里的 `compact boundary` 可以直白地理解成一句话：

**从这里往前的老聊天，系统不再原样拿给模型看了；后面继续干活时，真正会拿来用的是压缩后的版本。**

所以它不是随手打的一个标记，而是在正式告诉系统：

- 旧历史已经换了一种更短的表示
- 后面恢复会话时，要按这条线后的新状态继续
- transcript、resume、SDK 输出都要认这次“表示切换”

如果把整台轮次状态机压成一张最小流程图，可以先这样看：

```text
进入一轮
  -> yield stream_request_start（由 query.ts 内部产出，外层可直接消费）
  -> 整理本轮消息视图（budget / compact / prefetch）
  -> 请求模型并流式消费
  -> 如果出现 tool_use：执行工具 -> 回填 tool_result -> 进入下一轮
  -> 如果没有 tool_use：进入 stop hooks / 终止判定
  -> 如果 stop hook 阻断：补错误/提示 -> 进入下一轮
  -> 如果通过：本轮收束，返回外层
```

这个图最重要的价值，不是帮助你记顺序，而是帮助你意识到：`compact`、`tool loop`、`stop hook`、`fallback` 这些看似不同的特性，其实都在回答同一个问题:

**这一轮现在该结束，还是该以另一种状态继续？**

### 4.2 它关心的是“本轮如何调模型”

进入模型调用时，它会带上：

- 处理后的消息
- 完整 system prompt
- thinking config
- tools
- fallback model
- budget
- mcp tools / agents / permission context 等运行时信息

而且是流式消费输出。

所以 `query.ts` 干的不是“一次 ask”，而是“本轮推理执行控制”。

这里还有一个小但很有代表性的事件：`stream_request_start`。

它会在每轮 query 一开始就被显式 yield 出来，意思是“这一轮真正向模型发请求了”。这个事件本身不承载业务语义，但对 UI、SDK、埋点特别有用，因为外层可以立刻知道：

- 新一轮请求开始了
- 现在可以切换 loading / spinner 状态
- 可以开始记这轮的 TTFT、耗时、链路埋点

`stream_request_start` 虽然不承载业务结果，却是一个非常重要的“可观测起点”事件。没有它，UI、SDK、profiling 很难准确知道“这一轮真正开始请求模型”的时刻。

### 4.3 它关心的是“模型流式输出期间如何处理异常路径”

这部分特别有价值。

在 streaming 过程中，Claude Code 还要同时处理：

- `tool_use` block 的提取
- streaming tool execution
- recoverable error 的暂缓暴露
- fallback 触发后的 orphan message 清理
- protected thinking block 的兼容处理

真正复杂的 Agent 轮次，不是“拿到一整段 assistant 回复后再处理”，而是：

**在模型还没说完的时候，系统已经在和它协同推进执行。**

一个更具体的例子是：

- 模型先流出一段 assistant 内容
- 但随后命中了 `max_output_tokens` 一类可恢复错误
- 运行时决定 fallback 到另一条恢复路径继续这一轮
- 这时前面那段已经不再可信的 partial assistant 消息，就不能继续留在下一轮可见消息里

因此运行时会把这些“已经生成、但不该再参与后续推理”的内容清理掉，必要时用 `tombstone` 这种显式占位标记出来，避免下一轮把一段半截回答误当成稳定历史继续引用。

这里的配对关系也值得说清楚：

- `tool_use`：模型发起工具调用，请运行某个工具。可以把它理解成模型递过来的一张“工具工单”：工具名、参数、关联 id 都写好了。
- `tool_result`：运行时把结果按对应的 `tool_use_id` 回填给模型。它更像这张工单执行完后的“回执”，告诉模型工具到底做出了什么结果，方便它继续下一步推理。

一个最小例子可以写成这样：

```ts
// assistant 先发起工具调用
{ type: 'tool_use', id: 'toolu_123', name: 'Read', input: { file_path: 'src/app.ts' } }

// 运行时执行后，再补一条 tool_result
{
  type: 'tool_result',
  tool_use_id: 'toolu_123',
  content: '...文件内容预览...',
}
```

### 4.4 它关心的是“本轮是否结束，还是进入下一轮”

只要本轮出现 `tool_use`，系统就不会直接结束，而会：

1. 执行工具
2. 产出 `tool_result`
3. 补回必要上下文
4. 更新消息状态
5. 继续进入下一轮

因此 `query.ts` 的本质，不是“调一次模型”，而是“驱动一轮轮直到可收束为止”。

而在“是否收束”这件事上，`stop hook` 非常关键。

很多人第一次听到 `stop hook`，会误以为它只是“回答结束后的回调函数”。但在 Claude Code 里，它更接近“本轮结束前的最后一道控制流闸门”：

- 模型看起来说完了，不代表这一轮就能结束
- stop hook 可以检查结果是否满足要求
- 如果不满足，它可以塞回 blocking error，迫使状态机继续下一轮
- 如果满足，它才允许这一轮真正收束

一个典型场景是：

- 用户要求严格结构化输出
- 模型虽然回复了，但格式不对
- stop hook / enforcement 发现结果不满足约束
- 运行时补一条隐藏错误提示，再推进下一轮修正

所以它不是“收尾日志”，而是“本轮是否真的结束”的判定器。

---

## 5. 拆开之后，工程收益会立刻出现

### 5.1 可扩展：会话可以稳定，轮次可以激进演化

很多运行时特性都非常容易变化，比如：

- compact 策略
- fallback 策略
- tool streaming 策略
- token budget 策略

如果这些都和会话管理绑死，改起来会非常危险。

Claude Code 拆成两层之后，`query.ts` 可以专心迭代轮次状态机，而 `QueryEngine` 继续维持稳定的会话边界。

如果你想用最小伪代码感受一下这种“可扩展”的好处，可以先想象成：

```ts
// 会话层稳定不动
class QueryEngine {
  async submitMessage(input) {
    const stream = query({
      turnStrategy: { compactStrategy, fallbackModel, toolLoopPolicy },
      ...
    })
    return consume(stream)
  }
}

// 轮次层可以持续替换策略
function query({ turnStrategy, ...params }) {
  return runTurnLoop(turnStrategy, params)
}
```

这里的 `turnStrategy` 不一定是源码里的真实字段名，它只是一个更具体的示意：compact、fallback、tool loop 这些“本轮如何推进”的策略，可以独立变化，而不必每次都去碰会话持久化和 transcript 边界。

### 5.2 可恢复：transcript、resume、SDK 输出翻译有了明确归属

这些都更接近“会话外围职责”，放在 `QueryEngine` 很合理。

如果把这些逻辑塞进 `query.ts`，内层循环会变得既要跑工具，又要管持久化，又要考虑 SDK 协议，非常容易膨胀。

其中最关键的一条就是：用户输入会先被写进 transcript，再进入 query loop。你可以把它理解成“先记流水，再开工”。这样即使 API 还没回、进程就先被杀掉，resume 也知道“这次输入已经被系统正式收下了”，而不是误以为这件事从来没发生过。

如果把这个收益写成最小对比，差异会非常直观：

```ts
// 更稳的做法：先记录，再执行
await transcript.append(userMessage)
const stream = query(...)
```

```ts
// 更危险的做法：先执行，再记录
const stream = query(...)
await transcript.append(userMessage)
```

后一种写法一旦在模型响应前崩掉，resume 看起来就会像“用户从来没发过这条消息”。

### 5.3 可观测：compact、fallback、tool loop 有了统一的轮次控制中心

这些功能都共享同一个特点：

- 它们发生在单轮执行内部
- 它们会改写本轮消息视图
- 它们会影响是否继续下一轮

所以把它们放在 `query.ts` 统一处理，是非常自然的。

而一旦这些变化都被统一收进显式状态机，外层 UI、SDK、transcript、调试日志就更容易“看见”内部到底发生了什么。

可以先把这种“可观测”理解成：

```ts
yield { type: 'stream_request_start' }
yield { type: 'assistant', ... }
yield { type: 'tool_use_summary', ... }
yield { type: 'tombstone', ... }
```

只要内层肯把关键转折显式消息化，外层就更容易接 UI、SDK、日志和调试面板。

---

## 6. 一条消息从进入到结束，实际是怎样跑的

可以把这条链路简化成下面这张图。

```mermaid
sequenceDiagram
    participant U as 用户输入
    participant QE as QueryEngine
    participant PI as processUserInput
    participant Q as query.ts
    participant M as 模型
    participant T as Tools
    participant H as Transcript

    U->>QE: submitMessage()
    QE->>QE: 组装 system prompt / userContext / systemContext
    QE->>PI: 预处理输入
    PI-->>QE: 标准消息集合
    QE->>H: 先写 transcript
    QE->>Q: 进入 query()
    Q->>Q: compact / budget / prefetch / 状态准备
    Q->>M: 发起流式请求
    M-->>Q: assistant / tool_use / stream events
    alt 出现 tool_use
        Q->>T: 执行工具
        T-->>Q: tool_result
        Q->>Q: 进入下一轮
    else 无 tool_use
        Q-->>QE: 最终消息流
    end
    QE->>H: 持续写 transcript
    QE-->>U: SDK / UI 可消费输出
```

这张图里最值得注意的两个点是：

1. transcript 在进入 query loop 前就已经参与了
2. `QueryEngine` 不是直接产出答案，而是在消费 `query()` 返回的内部消息流

这正是两层结构的价值。

把第一点再说透一点，就是一条非常产品化的恢复语义：

- 用户一提交输入，系统先确认“这条输入属于这段会话”
- 然后尽快把它写进 transcript
- 再进入真正的模型请求和工具循环

这样一来，resume 恢复的就不是“模型上次大概聊到哪”，而是“系统已经正式接收到了哪一次用户动作”。

---

## 7. 为什么这层设计也顺手解决了“可恢复”和“可观测”

这是很多人第一次读源码时不太容易一下看出来的地方。

### 7.1 可恢复，来自“会话边界先于执行结果被记录”

因为 `QueryEngine` 会先写 transcript，所以即使模型还没回、进程先停了，系统也知道用户刚刚发了什么。

这让 resume 的语义更完整。

### 7.2 可观测，来自“内层执行过程被显式消息化”

`query.ts` 在执行过程中会产生：

- `stream_request_start`
- `assistant`
- `user`
- `system`
- `tool_use_summary`
- `tombstone`

这些并不是最终产品 UI 才需要的“展示数据”，而是运行时本身的可观测事件流。

一旦内部过程能消息化，外层就更容易：

- 记录 transcript
- 翻译 SDK 输出
- 生成调试信息
- 做 UI 状态同步

这也是两层拆分的额外收益。

`tool_use_summary` 也顺手解释一下。它不是原始工具结果，而是运行时额外生成的一条“工具调用摘要消息”，主要给 UI、SDK、日志这些观察者消费，方便外层知道这一轮工具阶段大概发生了什么。

这里再补一个对 `tombstone` 的直觉理解：它更像“这个位置原本有消息/块，但因为 fallback、清理、兼容性处理等原因被逻辑上作废了”。有了这种显式占位，外层做 transcript、调试和 SDK 翻译时才不会把内部状态变化误读成“消息凭空消失”。

如果用一个极简 JSON 感受一下，它大概更像：

```ts
{ type: 'tombstone', originalId: 'msg_123', reason: 'fallback_cleanup' }
```

重点不是业务内容，而是显式告诉外层：“这里原本有东西，但现在被逻辑上作废了。”

---

## 8. 把这层设计迁回自己项目时，我最看重什么

如果要带走几条最硬的经验，我会先记下面这 4 条。

### 8.1 不要把“会话生命周期”和“单轮状态机”写在一起

这是后面很多可恢复、可扩展、可观测能力能否成立的前提。

具体实践方式就是：

- 会话层先负责“接受并记录”
- 轮次层再负责“推进并收束”

一旦系统接受了用户输入，会话层就应该尽快把它纳入状态，而不是等整轮跑完再说。

### 8.2 轮次层要敢于显式建状态对象

不要害怕状态机。复杂 Agent 的轮次执行，本来就是状态机。

前面那张最小流程图已经能看出来，真正的“状态”并不只是 `messages`，而是至少还包括：

- 当前处在第几轮
- 当前消息视图是否已经 compact 过
- 是否刚经历过 fallback
- 当前有没有待处理的工具摘要
- stop hook 是否已经激活过
- 这一次继续，是因为 tool loop 还是因为 compact / recovery

一旦把这层当成状态机来看，Agent Runtime 的内部流程图会清晰很多。

### 8.3 把 compact、fallback、tool loop 当成同一类问题

它们本质上都在修改“本轮如何继续”。统一到轮次层，系统会清晰很多。

### 8.4 外层尽量输出标准消息流，而不是把 UI 耦死在核心循环上

这样后面接 REPL、SDK、日志、测试、录制、回放都会容易很多。

---

## 9. 收尾

这层拆分真正拆开的，不是文件，而是两种复杂度：

- 会话复杂度
- 轮次复杂度

把结论再压短一点：

**QueryEngine 和 query.ts 的拆分，本质上不是代码组织技巧，而是 Agent Runtime 从 Demo 走向产品的分水岭。**

如果回头看开篇里提到的“Agent Runtime 不是一个会调模型的 CLI，而是一套有边界的运行时系统”，这一章其实就在展示这个运行时内部的第一道重要边界。

---

## 源码锚点

- [`QueryEngine.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/QueryEngine.ts)
- [`query.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/query.ts)
- [`context.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/context.ts)
- [`history.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/history.ts)
- [`cost-tracker.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/cost-tracker.ts)
- [`services/compact/`](https://github.com/zhuzhh/claude-code-cli/tree/290fdc9481a70612bc5823aa4ed225c52c52aad3/services/compact)
- [`utils/processUserInput/`](https://github.com/zhuzhh/claude-code-cli/tree/290fdc9481a70612bc5823aa4ed225c52c52aad3/utils/processUserInput)
