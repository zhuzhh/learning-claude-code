# 上下文与恢复：Claude Code 如何让长任务在压缩、中断之后仍然接得上？

## 先说核心判断

Claude Code 的上下文系统，最值得学的不是某一个压缩技巧，而是它把**上下文管理、压缩边界、持久化记录、恢复语义**做成了一条连续机制。

它真正解决的不是“怎么把更多信息塞进 prompt”，而是更完整的一组问题：

- 当下这一轮到底该给模型看什么
- 上下文过长时，旧历史该怎么压缩
- 压缩之后，系统如何明确“从哪里开始已经换了表示”
- 进程中断后，系统如何恢复“还能继续工作的会话状态”

这也是为什么我会说：Claude Code 的上下文工程，本质上是在做

**以最小代价维持持续可工作状态。**

本文中的 GitHub 源码链接统一固定到快照 [`zhuzhh/claude-code-cli@290fdc9`](https://github.com/zhuzhh/claude-code-cli/commit/290fdc9481a70612bc5823aa4ed225c52c52aad3)（2026-03-31），避免后续分支继续演进后和文中分析错位。

这里先区分几个很容易混的词：

- `attachment`：运行时追加进消息流的结构化上下文块，比如日期变化、memory、编辑结果、任务通知
- `delta`：不是重发一整份全量描述，而是只告诉模型“相比之前新增/变化了什么”
- `transcript`：会话事件账本，不只是聊天导出
- `compact`：把旧历史改写成更短、但仍然可继续工作的表示
- `resume`：恢复当前有效运行时，而不是简单重播历史

---

## 1. 为什么“上下文越多越好”是 Agent 最危险的错觉

做 Agent 时，一个非常自然的冲动是：

- 历史别删，可能有用
- 工具结果别裁，怕丢信息
- 记忆都塞进去，免得模型忘
- 日期、MCP、工具池变化都直接改 system prompt

短期看，这样会让系统“看起来更全”。

但长期看，它会同时带来四个问题：

1. prompt cache 不稳定，成本飙升
2. 上下文窗口很快被噪音信息占满
3. 压缩变成一刀切，连续性受损
4. resume 之后状态和消息结构容易错位

Claude Code 很早就接受了一个更现实的判断：

**上下文系统的目标，不是完整记住一切，而是以最小代价维持持续可工作状态。**

这也是为什么它不会把“上下文管理”和“恢复能力”拆成两套完全独立的设计。因为长任务真正要解决的，从来不是“信息怎么放进去”，而是：

**信息变多、历史变长、执行被打断之后，系统还能不能继续像同一段任务那样往下走。**

---

## 2. Claude Code 的上下文系统，本质上是一条连续流水线

如果把它压成一张图，大概是这样：

```mermaid
flowchart TD
    A[稳定前缀<br/>system prompt / base context / cached sections] --> B[动态尾部<br/>attachments / delta / queued updates]
    B --> C[检索注入<br/>relevant memory / nested memory / skill discovery]
    C --> D[工具结果预算治理<br/>replacement / preview / attachments]
    D --> E[多级压缩<br/>snip / microcompact / autocompact / collapse]
    E --> F[compact_boundary / transcript]
    F --> G[resume 恢复当前有效视图]
```

这张图里最重要的不是模块数量，而是一个事实：

**Claude Code 没有把“上下文”理解成一个 prompt 字符串，而是理解成一条持续演进的供应链。**

它前半段解决“平时给模型看什么”，后半段解决“出事以后还能从哪里接着跑”。

### 2.1 先记住这 4 条总原则

后面章节很多，其实都在反复展开同一组判断。先把它们压成 4 条，读全文会更轻松：

1. 稳定前缀和动态尾部要分开
   - 稳定规则、工具协议、长期上下文尽量保持前置且稳定；高频变化的信息尽量后置到 `delta` / `attachment`
2. memory 不该全量常驻，而应分层并按需召回
   - 规则型 memory、路径型 memory、语义型 recall 解决的不是同一个问题
3. 先治理最膨胀的内容，再做更重的压缩
   - 工具结果预算通常比 summary 更早该处理
4. compact、boundary、transcript、resume 必须作为一套连续机制设计
   - compact 不是“塞一段摘要”，恢复也不是“重播聊天记录”

后文会分别把这 4 条拆开；如果你只想抓主线，记住这里就够了。

### 2.2 如果代入大多数 Agent 团队，最常见的痛点分别对应什么

如果把这篇文章当成“诊断手册”，最值得先对照的是下面这张表：

| 常见症状 | 典型根因 | 对应解法 | 本文位置 |
| --- | --- | --- | --- |
| 对话越长越慢、越贵 | 稳定前缀被频繁打断，工具结果无限膨胀 | 稳定前缀 + 动态尾部 + 工具结果预算治理 | 3、4、6 |
| 一 compact 模型就变笨 | 把 compact 当成摘要文本，而不是新的工作视图 | multi-stage compact + compact boundary | 7、8 |
| resume 后行为异常 | 只恢复消息，不恢复运行时状态 | transcript 先写 + content replacement + state 恢复 | 9、10、11 |
| memory 做得越多越乱 | 把长期记忆当常驻 prompt，而不是按需召回 | 四级 memory + relevant/nested memory | 5 |
| 工具一多 prompt 就爆 | 所有工具 schema 都常驻前缀 | deferred tools + ToolSearch | 4.3 |
| 明明做了很多优化，但成本还是高 | 只看“字多不多”，没看 cache 友好性 | 稳定前缀、delta、prompt cache 视角 | 3.4 |

这张表的意义在于：Claude Code 这套设计并不是“模块很多”，而是它把市面上最常见的上下文故障，拆成了几类可分别治理的问题。

### 2.3 一句话速查：你现在该先看哪一层

如果你不是来通读原理，而是想快速定位“我现在这个故障该抄哪一层”，可以先看这张迷你决策图：

```mermaid
flowchart LR
    A[你现在最痛的问题?] --> B{上下文太长 / 太贵?}
    B -->|是| C[先看第 3 / 4 / 6 节<br/>稳定前缀 + 动态尾部 + 工具结果预算]
    B -->|否| D{compact 后模型变笨?}
    D -->|是| E[先看第 7 / 8 节<br/>多级 compact + compact_boundary + preserved segment]
    D -->|否| F{resume 后行为异常?}
    F -->|是| G[先看第 9 / 10 / 11 节<br/>transcript 先写 + 恢复运行时状态]
    F -->|否| H{memory 混乱 / 工具太多?}
    H -->|是| I[先看第 5 / 4.3 节<br/>按需召回 + deferred tools]
    H -->|否| J[先看第 12 / 13 节<br/>用案例和迁移清单反推]
```

如果想再压成 4 句：

- 上下文又长又贵：先保前缀稳定，再治理大工具结果
- compact 之后变笨：别只做摘要，要显式立 `compact_boundary`
- resume 之后不对劲：先检查是不是只恢复了消息，没有恢复运行时
- memory 和工具越来越乱：先把“常驻”改成“按需召回 / 延迟暴露”

---

## 3. 第一层：稳定前缀优先，先保住 cache 命中率

这条主线在 `context.ts` 里特别明显。

`getSystemContext()` 和 `getUserContext()` 都做了 memoize，注释也明确写着：

- 这些上下文会 prepend 到每个 conversation
- 并且在会话期间缓存

### 3.1 `getSystemContext()` 缓存的是“会话级快照”

例如：

- git status
- 可选 cache breaker

这里能看出，Claude Code 并不追求每一轮都让 system context 绝对最新。

它更在意的是：

**让前缀在一段会话里尽量稳定。**

因为一旦 system context 经常抖动，prompt cache 的收益就会被快速打穿。

### 3.2 `getUserContext()` 把 `CLAUDE.md` 当成长期上下文，但不会每轮重建

项目规则、协作偏好、目录级说明当然重要，但 Claude Code 不会每轮都重新做整套 cwd walk + 读取，而是尽量缓存结果。

这个选择本质上是一个代价交换：

- 少一点实时性
- 换来更高前缀稳定性和更低 token 成本

对长会话 Agent 来说，这是非常划算的。

### 3.3 为什么要先给上下文做预算，再谈“都塞进去”

这背后其实还有一个很现实的前提：**上下文窗口不是无限的。**

当前代码里，`utils/context.ts` 的默认窗口是 `200_000` tokens；部分 Sonnet / Opus 路径还能扩到 `1_000_000`。但无论窗口多大，都得先做预算分配，否则系统提示、记忆、历史、工具结果会互相抢位置。

可以用一个“典型 200K 窗口”的经验预算来建立直觉。注意，这不是源码里的硬编码配额，而是更适合拿来指导设计取舍的心智模型：

| 组成部分 | 典型占比 | 为什么 |
| --- | --- | --- |
| 系统提示 / 工具定义 | 15% | 工具协议、系统规则、能力声明，必须稳定但不能无限膨胀 |
| `CLAUDE.md` / memory | 5% | 项目规则很重要，但它更适合精炼、稳定，而不是越多越好 |
| 对话历史 | 50% | 用户意图、最近决策、assistant 轨迹，通常是最大头 |
| 工具结果 | 20% | `Read` / `Bash` / `WebFetch` 的输出很容易暴涨，必须受预算治理 |
| 输出预留 | 10% | 要给模型生成和 stop hook 修正留空间 |

这张表最重要的作用不是记数字，而是帮助你回答一个架构问题：

**什么该常驻前缀，什么该按需加载，什么一旦变大就必须先压。**

### 3.4 为什么 prompt cache 会反过来塑造上下文架构

这里有一个很容易被低估的事实：

**Claude Code 的上下文设计，不只是被“窗口大小”约束，也被“前缀能否稳定复用”约束。**

先说一个边界：从这份仓库里，我们看不到模型服务端 prompt cache 的全部内部实现，所以不适合把它讲成某种“底层揭秘”。但从代码里已经能稳定观察到两件事：

1. 系统明确区分了 `cache_creation_input_tokens` 和 `cache_read_input_tokens`
2. 很多架构决策都在刻意保护“稳定前缀”

这足以支撑一个工程上很有用的判断：

**更准确地说，prompt cache 缓存的是稳定前缀对应的服务端缓存表示。你可以把它近似理解成“前缀的 KV cache 或其他预计算状态”，后续请求命中后就不必完整重算这段前缀。**

如果一段 system prompt、工具定义、用户上下文在多轮之间尽量不变，那么后续请求就更容易复用这段前缀；反过来，只要前面某一块频繁抖动，后面整段的复用价值都会跟着下降。

这也是为什么在 `services/api/promptCacheBreakDetection.ts` 里，系统会专门监测这些变化：

- system prompt 变了
- tools 变了
- model 变了
- beta headers 变了
- effort / mode / cache_control 变了

这些字段之所以重要，不是因为它们“看起来像配置”，而是因为它们会改变请求前缀的形状。

#### 3.4.1 这和大模型原理有什么关系

从工程视角理解，大模型处理长上下文的成本，大致会随着输入长度上升。于是只要一段长前缀能被复用，你就避免了每轮都重新为同样的内容付出相同成本。

这并不要求你知道服务端 cache 的每个细节，只要抓住一个足够有用的直觉：

- 稳定前缀越长，复用价值越大
- 前缀越靠前，越值得保持稳定
- 频繁变化的信息越不该污染这段前缀

所以 prompt cache 对 Agent 架构的真正影响，不在于“有没有一个缓存开关”，而在于：

**它迫使你把上下文拆成“值得长期稳定的部分”和“必须动态变化的部分”。**

#### 3.4.2 Claude Code 是怎么把这个原理落成架构的

这一点在代码里其实到处都有痕迹：

- `getSystemContext()`、`getUserContext()` 做 memoize，尽量让前缀在会话期间稳定
- 日期变化不重写前缀，而是补 `date_change` attachment
- 工具池、agent 列表、MCP instructions 变化走 delta，而不是重写整段描述
- deferred tools 通过 `ToolSearch` 延迟暴露，避免把低频长 schema 全塞进首轮前缀
- `tool_result` replacement 会冻结同一个 `tool_use_id` 的表现形式，避免恢复后前缀抖动

甚至 `utils/api.ts` 里还显式区分了 system prompt 的 static / dynamic boundary，用不同 cache scope 去切块；`utils/forkedAgent.ts` 也直接把 `system prompt`、`tools`、`model`、`messages prefix`、`thinking config` 视为 cache-sharing 的关键参数。

这也说明 Claude Code 不是“先写好 prompt，再顺便吃到 cache 红利”，而是从一开始就在问：

**哪些内容必须稳定到值得复用，哪些内容必须后移到动态尾部。**

#### 3.4.3 为什么这比“尽量多塞信息”更重要

很多 Agent 系统在上下文设计上会犯同一种错：

- 担心模型忘，于是什么都想塞
- 一旦有一点变化，就整体重写 prompt
- 最后看起来信息更全，但 cache 命中和窗口预算一起恶化

Claude Code 的做法更克制：

- 稳定规则尽量前置
- 易变信息尽量后置
- 大块低频能力尽量按需发现
- 需要动态变化时，用 delta / attachment，而不是重建前缀

从写作角度看，这一节最该记住的一句话是：

**prompt cache 不是性能优化的附属品，它反过来定义了什么样的上下文结构才是“可持续的”。**

---

## 4. 第二层：易变信息尽量放尾部，而不是反复改前缀

这其实就是前面“稳定前缀 / 动态尾部拆分”原则的具体落地。很多系统一旦遇到这些变化，就会直接重写 prompt：

- 日期变了
- 工具池变了
- agent 列表变了
- MCP instructions 变了

Claude Code 的思路恰好相反：

**只要一条信息足够易变，就尽量别放进可缓存前缀。**

### 4.1 日期跨天，不重建前缀，而是补 `date_change`

如果为了跨午夜更新日期就重建前缀，缓存收益会非常差。

Claude Code 更像是补一条 attachment：

```ts
createAttachmentMessage({
  type: 'date_change',
  newDate: '2026-04-10',
})
```

也就是说，系统不是把整段 system prompt 改写成“今天是新日期”，而是在尾部补一个“日期已切换”的增量事实。

### 4.2 工具池变化、MCP instructions 变化，也尽量走 delta

现有上下文设计里有几个非常典型的名字：

- `deferred_tools_delta`
- `agent_listing_delta`
- `mcp_instructions_delta`

它们的目标完全一致：

**不要因为晚连接、晚发现、晚加载这些动态变化，就去重写前缀。**

可以把它们理解成“增量补丁”：

- `deferred_tools_delta`：后面才暴露出来的工具增量
- `agent_listing_delta`：agent 列表变化的增量
- `mcp_instructions_delta`：MCP 指令变化的增量

这个思路特别适合带插件、MCP、动态工具池的 Agent。

### 4.3 连工具定义本身，也不一定值得常驻前缀

Claude Code 还有一个很容易被忽略的设计：

**不是所有工具 schema 都应该在首轮完整塞进 prompt。**

`utils/toolSearch.ts` 和 `tools/ToolSearchTool/prompt.ts` 这条链说明，很多 deferred tools 会先只暴露“名字”，真正完整的 JSON Schema 在模型需要时再通过 `ToolSearchTool` 拉回来。

这类工具通常满足几个特征：

- 使用频率低
- 描述和 schema 很长
- 首轮不用它也不影响系统开工

而且 `utils/toolSearch.ts` 里还有一个很工程化的判断：当 deferred tool 的描述体积超过上下文窗口的一定比例时，会更积极启用 tool search。默认阈值是 `10%`。

源码里比较典型的例子有：

- `EnterPlanMode`
- `TaskCreate` / `TaskUpdate` / `TaskList`
- `WebFetch` / `WebSearch`
- `NotebookEdit`

它们大多会显式声明 `shouldDefer: true`。模型先看到工具名，真正需要调用时再走一跳：

```text
首轮 prompt
  -> 只知道 deferred tool 的名字
  -> 需要某个工具时调用 ToolSearch("select:TaskCreate,TaskUpdate")
  -> ToolSearch 返回完整 schema
  -> 再正式发起 tool_use
```

这相当于把“工具定义”也纳入上下文预算治理。

代价当然也有：

- 首次调用 deferred tool 会多一次往返
- 工具发现逻辑更复杂

但收益通常更大，因为它能显著降低首轮前缀体积，尤其在工具池很大的 Agent 里。

还有一个细节很值得注意：

- `ToolSearchTool` 自己永远不能被 defer
- 某些工具是否首轮常驻，还会受特性开关影响

所以“延迟加载工具”不是静态清单，而是一种上下文调度策略。

---

## 5. 第三层：记忆系统不是“全塞进去”，而是“分层 + 按需召回”

Claude Code 的记忆线至少有四层：

- Managed memory
- User memory
- Project memory
- Local memory

在这四层之上，才叠加 auto memory / team memory 这类长期文件式记忆，以及 relevant memory 这类按需召回记忆。

### 5.1 四级内存优先级，解决的是“谁更该被模型听见”

`utils/claudemd.ts` 开头的注释其实已经把这套优先级讲得很清楚了：

| 优先级 | 类型 | 路径示例 | 用途 |
| --- | --- | --- | --- |
| 1 | Managed | `/etc/claude-code/CLAUDE.md` | 企业或组织级全局规则 |
| 2 | User | `~/.claude/CLAUDE.md` | 用户私有的全局偏好 |
| 3 | Project | `CLAUDE.md`、`.claude/CLAUDE.md`、`.claude/rules/*.md` | 项目共享规则 |
| 4 | Local | `CLAUDE.local.md` | 本地私有规则，不进 Git |

它的加载顺序是：

```text
Managed -> User -> Project -> Local
```

但模型真正更容易注意到的优先级其实反过来：

```text
Local > Project > User > Managed
```

原因不神秘。源码注释直接写了：**latest files are highest priority**。这套设计利用的是一个很朴素的事实：

**越靠后拼进上下文的规则，模型通常越容易优先参考。**

这里要补一句边界：这更接近一个工程上稳定可见的经验现象，而不是“所有模型都严格遵守”的硬规则。它和长上下文里的位置偏置有关。像 *Lost in the Middle* 这类研究就观察到，不少模型对序列开头和结尾的信息利用更强，对中间位置反而更弱；Claude Code 的这套优先级设计，与这种“近因更强”的实测趋势是吻合的。

这会带来一个非常实用的覆盖关系：

- 企业可以先给出全局安全底线
- 用户可以叠加自己的长期习惯
- 项目可以再定义仓库内协作规则
- 开发者还可以在 `CLAUDE.local.md` 里放本地私有约束，而不用提交到仓库

这比“只有一个巨大 `CLAUDE.md`”成熟得多，因为它天然支持多层治理。

### 5.2 `CLAUDE.md` 更像稳定规则层

这类内容更接近“做事约束”和“项目协作约定”，适合做稳定前缀的一部分。

### 5.3 auto memory / team memory 是持久化记忆层

`memdir/` 这一套设计很值得注意。它不是把 memory 当成数据库，而是：

- 文件化
- 可索引
- 可分主题维护
- 写入与读取规则分离

而且它会明确提醒：

- 不是所有事情都该进 memory
- 能从代码里推出来的，不该存
- 需要更新 current state 的，要先验证

这已经不只是“记忆功能”，更像一套持久上下文治理系统。

### 5.4 relevant memory 不是全量加载，而是轻量检索

典型路径大致是：

1. 先扫 memory file headers
2. 再用 side query 选相关项
3. 最多只注入少量最相关文件

这点非常关键，因为它明确拒绝了一个很常见的错误：

**不要把“长期记忆存在”理解成“长期记忆应该始终在 prompt 里”。**

这里也可以顺手区分两个常见 attachment：

- `nested_memory`：更像路径触发型上下文，比如你碰到了 `packages/foo/`，系统按需挂进该目录下的 `CLAUDE.md`
- `relevant_memories`：更像语义检索型上下文，系统从记忆池里挑出和当前任务最相关的少量片段

#### 5.4.1 `relevant_memories` 是怎么被召回的

如果把源码路径串起来，这条链路其实很清楚：

```text
queryLoop()
  -> startRelevantMemoryPrefetch()
  -> findRelevantMemories()
  -> readMemoriesForSurfacing()
  -> 生成 relevant_memories attachment
```

它不是“每轮都去翻 memory 库”，而是一个很克制的三步流程。

第一步，先判断值不值得搜。

`startRelevantMemoryPrefetch()` 会先做几层门槛：

- auto memory 功能得开着
- 最近一条真实用户消息不能为空
- 单词太少的不搜，因为查询意图不够明确
- 如果本会话已经 surfacing 过太多 relevant memories，也先停

这也意味着，记忆召回一开始就不是默认动作，而是“满足条件才触发”的背景预取。

第二步，不读全文，先扫 header。

`memdir/findRelevantMemories.ts` 里不会直接把整个 memory 目录灌进模型，而是先调用 `scanMemoryFiles()`：

- 最多看 200 个 `.md` 文件
- 只读前 30 行 frontmatter / 开头内容
- 提取 `filename`、`description`、`mtimeMs`、`type`
- 先形成一个轻量 manifest

这一层特别重要，因为它把检索成本压低到了“先看目录卡片”，而不是“先看全文”。

第三步，再让一个 side query 选最相关的少量文件。

`findRelevantMemories()` 会把：

- 用户当前 query
- memory manifest
- 最近刚用过的工具

一起交给一个小的 side query，让模型从中挑出**最多 5 个**“明确有帮助”的 memory 文件。

这里还有两个很好的约束：

- 已经 surfacing 过的文件，会在选择前先过滤掉
- 已经通过 `FileReadTool` 读进上下文的文件，也不会重复注入

它追求的不是“尽量多召回”，而是“把有限的 5 个名额留给真正新鲜、真正相关的记忆”。

最后一步，才是读取正文并生成 attachment。

被选中的 memory 会进入 `readMemoriesForSurfacing()`：

- 读取正文
- 做字节数 / 行数截断
- 保留 `mtimeMs`
- 生成带 freshness 信息的 header
- 包成 `relevant_memories` attachment

所以 `relevant_memories` 更像是一种“轻量语义检索 + 限额注入”，而不是向量数据库式的全量召回。

#### 5.4.2 为什么它要做成 prefetch，而不是同步阻塞

这又回到了 Claude Code 很典型的调度思路：

**能藏在主流程背后的工作，就尽量不要挡在用户面前。**

在 `query.ts` 里，relevant memory search 是通过 `startRelevantMemoryPrefetch()` 提前启动的。它会在主模型流式响应、工具执行期间并行跑；等到 attachment 收集点时，如果已经完成就消费，没完成就跳过这一轮，下次再说。

这意味着：

- 相关记忆有机会及时补进来
- 但它不会为了“也许有帮助的记忆”阻塞整轮对话

这个取舍非常成熟，因为 memory recall 本质上是增强项，不应该抢占主任务的响应路径。

#### 5.4.3 `nested_memory` 则是另一种完全不同的召回

很多人会把 `nested_memory` 和 `relevant_memories` 混成一类，但它们其实解决的是两种不同问题。

`nested_memory` 更像路径触发：

- 当你真正碰到某个目录或文件
- 运行时把这个路径加入 `nestedMemoryAttachmentTriggers`
- 再沿着相关目录去找 `CLAUDE.md`、`.claude/CLAUDE.md`、`.claude/rules/*.md`
- 然后按层级补成 attachment

`utils/claudemd.ts` 里甚至把这条路径拆得很细：

- 先取 Managed / User 的 conditional rules
- 再取当前嵌套目录里的 Project / Local memory
- 再处理 `.claude/rules/` 下的 unconditional / conditional rules

所以它不是“语义上看起来相关”，而是“你已经真的走到这个目录了，那这个目录对应的规则就该生效”。

如果压成一句话：

- `relevant_memories` 解决“这件事在语义上像不像和当前任务有关”
- `nested_memory` 解决“你现在已经进入这个路径作用域了没有”

这两种召回一起存在，Claude Code 的 memory 才既不会过度常驻，也不会在真正需要时缺席。

### 5.5 `@include` 让规则可以模块化，而不是越写越胖

`utils/claudemd.ts` 还支持 memory 文件里的 `@include` 指令：

- `@path`
- `@./relative/path`
- `@~/home/path`
- `@/absolute/path`

这意味着 `CLAUDE.md` 不必无限膨胀成一个总文件，而可以拆成多个规则模块，例如：

- `@./docs/coding-standards.md`
- `@./.claude/rules/testing.md`
- `@~/team/shared-review-rules.md`

这套设计的价值有两个：

1. 规则可以复用，团队不用在多个仓库里复制粘贴
2. 项目规则可以按主题拆开，减少单文件失控增长

源码里也留了两个很重要的护栏：

- `MAX_INCLUDE_DEPTH = 5`，避免无限递归或循环引用
- `MAX_MEMORY_CHARACTER_COUNT = 40000`，控制单个 memory 文件不要无限膨胀

`40000` 字符大致可以粗略看成约一万 tokens 级别。它不是绝对上限的全部答案，但足够提醒一个工程事实：

**memory 文件本身也要受预算治理。**

---

## 6. 第四层：工具结果不直接淹没对话，而是先做预算治理

很多 Agent 的上下文崩坏，根本不是聊天太长，而是工具输出太长。

Claude Code 在 `query.ts` 里专门有一层：

- `applyToolResultBudget()`
- content replacement
- 大结果持久化 / preview

而且这一步发生在 microcompact 之前。

这说明它非常明确地在做一个顺序判断：

**先控制“最膨胀的那类内容”，再做后续压缩。**

如果不先治理工具结果，后面的 compact 常常会被迫压掉本来更重要的对话语义。

这里可以把顺序说得更直白一点：

1. 先看工具结果是不是过大，要不要落盘、换 preview
2. 再做 snip / microcompact 这类局部清理
3. 最后才考虑更重的摘要式 compact

这样做的好处是，真正被压掉的优先是“大而重复”的工具输出，而不是用户意图、关键约束和最近几轮的真实推理上下文。

---

## 7. 第五层：compact 不是一刀切，而是多级压缩流水线

`query.ts` 里这条链路非常有代表性：

- `snip`
- `microcompact`
- `context collapse`
- `autocompact`

而且注释反复强调：

- 它们不是互斥关系
- 顺序有讲究
- 各自针对不同问题

### 7.1 先做 snip / microcompact，是为了尽量保住细粒度上下文

这类压缩更像局部瘦身：

- 清理旧 tool result
- 编辑 cache 相关内容
- 去掉不值得继续留在窗口里的膨胀部分

它的好处是：

**尽量在不触发大规模摘要的前提下，把上下文降下来。**

### 7.2 autocompact 才是真正的“摘要型压缩”

只有前面手段不够时，Claude Code 才会进入更重的 compact。

而且 compact 后还会生成：

- summary messages
- attachments
- hook results
- boundary metadata

这里不再重复展开定义，只强调结论：如前面总原则所说，compact 在 Claude Code 里不是单段摘要，而是把旧历史改写成新的工作视图。

#### 一个最小的 compact 前后对比

如果只看代码名词，compact 很容易显得抽象。其实它做的事可以先用一个极简前后对比理解：

```text
compact 前
[user1] [assistant1] [tool_result1]
[user2] [assistant2] [tool_result2]
[user3]
Tokens: 150,000
```

```text
compact 后
[compact_boundary]
[summary_messages]
[preserved_segment]
[attachments / hook results]
[user3 之后的新消息]
Tokens: 15,000
```

这就是为什么 compact 的产物不能只理解成“摘要文本”。

### 7.3 窗口真的满了，会发生什么

很多文章讲 compact 时都只讲“能压缩”，不讲“压不下来怎么办”。

Claude Code 的路径更像这样：

1. 先做 tool result budget、snip、microcompact、collapse
2. 还不够，再做 autocompact
3. 如果仍然超限，就进入 `Prompt is too long` 或 `context window limit` 这类错误路径

所以 compact 不是可有可无的优化，而是窗口管理的主解法；但它也不是魔法。**如果连 compact 之后都装不下，这段会话就已经超出了当前模型窗口能承载的复杂度。**

---

## 8. 第六层：compact 之后还能继续工作，靠的是 boundary

这是前面第 4 条总原则真正落地的地方。

很多系统也会 compact，但问题出在 compact 之后谁来承认“表示已经切换了”。Claude Code 的答案是显式写入 `compact_boundary`。

它的作用可以压成一句话：

**告诉 transcript、resume、SDK：从这里开始，系统认的是边界之后这份新视图。**

最小示意如下：

```text
[旧历史 1]
[旧历史 2]
[旧历史 3]
--- compact_boundary ---
[summary / preserved segments / 补回 attachments]
[新一轮消息]
```

compact 也不意味着旧历史彻底不可追溯。

`services/compact/prompt.ts` 会在 compact summary 里显式写入 `transcriptPath`，告诉模型：如果你需要压缩前的精确代码片段、报错原文、旧输出细节，可以去读完整 transcript。

这点很关键，因为它说明 Claude Code 并不是在“删除过去”，而是在做一种更像 checkpoint + 外部账本的设计：

- 当前窗口里保留可继续工作的表示
- 需要追溯时，再从 transcript 取回细节

---

## 9. 第七层：Transcript 在 Claude Code 里不是日志，而是外部记账本

第 8 节解决了“视图如何切换”，这一节解决“切换前后哪些事实必须先被记住”。

先看 `QueryEngine.ts` 里非常关键的一段注释：

- 用户消息在进入 query loop 前就要先写 transcript
- 否则如果进程在 API 返回前被杀掉
- `--resume` 会找不到这轮已经接受的用户输入

这是一个特别产品化的判断：

**用户一旦提交消息，系统就应该尽快承认“这件事已经发生了”。**

这意味着 transcript 在 Claude Code 里不是“最后顺便记录一下”的日志，而是系统对会话事实的外部承诺。

重点不是它长得像聊天记录，而是它记录了“系统承认发生过什么”。

### 9.1 为什么一定要“先记再跑”

因为模型调用和工具执行都可能失败、中断、超时或被用户终止。

如果 transcript 只在成功后写，系统会出现一种很糟糕的体验：

- 用户明明刚发过消息
- 进程挂了以后却像什么都没发生

Claude Code 的做法是：

1. 先接收输入
2. 先把输入落入 transcript
3. 再进入 query loop

这其实是在为恢复语义兜底。

### 9.2 assistant、user、compact boundary 都是正式 transcript 事件

Claude Code 并不是只记录最终回答，而是持续把关键事件写成可恢复账本：

- assistant
- user
- `system.compact_boundary`

而且不同消息类型的写入策略并不相同：

- assistant 消息可以 fire-and-forget
- 某些边界点必须 await
- compact boundary 前需要先 flush 关键段

这说明 transcript 不是“统一 append 一行”，而是对恢复语义做过分级处理。

---

## 10. 第八层：resume 恢复的不是历史，而是“当前有效视图”

前两节已经把边界和记账讲清楚了，所以这里可以直接下结论：resume 真正恢复的不是聊天原文，而是当前运行时。

具体来说，它恢复的是：

- 当前有效消息视图
- compact boundary 之后的语义状态
- content replacement 的结果
- file history / agent / mode 等周边状态

这也是为什么 `main.tsx` 的 resume 路径里，不只是拿 messages，还会连同：

- `initialFileHistorySnapshots`
- `initialContentReplacements`
- `initialAgentName`
- `initialAgentColor`
- `initialState`

一起恢复，而不是只塞回一串 `messages`。

这里的 `initialContentReplacements` 特别值得注意。

它说明 resume 恢复的不只是“有哪些消息”，还包括“这些消息里哪些 tool result 当时已经被替换成 preview 了”。否则同一段历史在恢复前后会长得不一样，prompt cache 和引用关系都会抖。

---

## 11. 为什么 compact、resume、tool result replacement 必须一起设计

这是很多项目最容易漏掉的一点。

如果一个系统只做了 compact，却没把下面几件事一起设计：

- tool result replacement
- transcript 写入顺序
- boundary metadata
- content replacement 恢复

迟早就会遇到同一类故障：

- 历史里引用了一个已被替换的 tool result
- summary 里保留了旧结构，但恢复时找不到原始对象
- transcript hash、VCR、resume 引用链彼此不一致

长任务恢复最怕的不是“少一条消息”，而是**引用关系悄悄断掉**。

`tool result replacement` 也值得顺手解释一下。它的意思不是“把结果删了”，而是把超大的工具输出替换成预览 + 引用记录，真正的完整内容落到别处保存；这样 compact 和 resume 时才能既省 token，又保住引用关系。

举个很直观的例子：

```text
原始 tool_result:
Read(logs/build.log) -> 180KB 全量日志

替换后:
Read(logs/build.log) -> 预览前 2KB
完整内容保存在 session/tool-results/xxx.txt
```

这时候 transcript 里还要额外记住一件事：

- 这个 `tool_use_id` 对应的结果，当时已经被 replacement 过

这样 resume 之后，运行时才能继续展示同一份 preview，而不是突然又把 180KB 原文塞回来。这里的关键不是 preview 本身，而是“同一个 `tool_use_id` 的表示必须稳定”。

---

## 12. 所以这条主线真正要解决的是什么

可以把几类常见方案和 Claude Code 对比一下：

| 方案 | 恢复的是什么 | 优点 | 风险 |
| --- | --- | --- | --- |
| 普通聊天持久化 | 原始消息数组 | 实现简单 | 长会话成本高，压缩后难恢复 |
| 只做截断 / 滑动窗口 | 最近几轮消息 | 成本低、实现快 | 旧约束容易静默丢失 |
| 只做 summary | 语义摘要 | 能快速缩短历史 | 结构关系容易丢，继续执行不稳 |
| 检索型 memory | 命中的相关片段 | 适合长期知识召回 | 会话连续性和时序关系不一定稳定 |
| Claude Code 这条路：context + compact + transcript + boundary + resume | 可继续执行的会话表示 | 连续性最好 | 实现复杂度更高 |

Claude Code 选择的是最后这一条路。

如果把前面的 4 条总原则再压成一句方法论，它更像是在说：

**能靠稳定前缀解决的，不放动态尾部；能靠 delta 解决的，不重写前缀；能靠 compact 解决的，不靠生硬截断；能靠 transcript 追溯的，不强行把所有细节都常驻窗口。**

这条路更重，但它解决的是一个更难的问题：

**让 Agent 在经历长对话、工具执行、压缩、中断之后，仍然能继续像“同一段任务”那样往下走。**

这就是为什么我会说，它真正做的不是“上下文管理”，而是“连续性管理”。

### 12.1 不是所有团队都该一次性上完整方案

这里也要克制一点说：

**Claude Code 这套方案很强，但也更重。**

如果你的系统还在很早期，没必要一上来把 transcript、resume、memory recall、compact pipeline 全部做齐。更现实的做法是按问题规模分层升级：

| 你的系统状态 | 暂时不用急着做 | 最该先做 |
| --- | --- | --- |
| 单轮调用为主，几乎没有长会话 | transcript / resume / 多级 compact | 工具结果预算治理、稳定前缀 |
| 有多轮对话，但会话不长 | 复杂 memory recall、边界恢复 | 动态尾部、delta、基础 compact |
| 已经有长任务、自动续跑、恢复需求 | 不能再只靠 summary | transcript、compact boundary、运行时恢复 |
| 工具池很大、插件很多、MCP 动态变化多 | 全量常驻工具 schema | ToolSearch、延迟暴露、cache 友好设计 |

所以这篇文章最适合的读法不是“照单全抄”，而是：

**先找到你当前最痛的那个故障面，再抄对应那一层机制。**

### 12.2 如果你不用 Claude，哪些结论依然成立

这一点需要说得更直接一点：本文确实大量借用了 Claude Code 的源码细节，尤其是 `cache_creation_input_tokens`、`cache_read_input_tokens` 这类 Anthropic 特有指标；但这不等于整套方法只能服务 Claude 模型。

这里的判断依据有两层：

- 第一层是本仓库源码本身，证明 Claude Code 确实围绕稳定前缀、`ToolSearch`、replacement、boundary、transcript、resume 在组织运行时
- 第二层是其他模型/推理栈的官方文档，证明“前缀复用 / context caching / prefix caching”并不是 Anthropic 独有机制

需要单独说明的是：下面关于“如果没有细粒度 prompt cache 指标，也仍然值得保护稳定前缀”的说法，属于基于这些官方机制做的工程推论，不是某一家厂商文档里的原句。对应 URL 我放在文末。

真正通用的，其实是下面这些设计判断：

| 设计点 | 是否依赖 Claude | 原因 |
| --- | --- | --- |
| 稳定前缀 / 动态尾部拆分 | 否 | 任何长会话 Agent 都会受“高频变化污染前缀”影响 |
| `delta` / `attachment` 表达动态变化 | 否 | 本质是把易变信息后置，而不是重写整段上下文 |
| 工具结果预算治理 | 否 | `Read`、`Bash`、网页抓取结果都会膨胀，不分模型 |
| 多级压缩 + `compact_boundary` | 否 | 只要你要做长任务恢复，就需要显式表示切换边界 |
| transcript 先写、恢复运行时而不是只恢复消息 | 否 | 这是恢复语义，不是模型厂商特性 |
| prompt cache 指标化观测 | 部分依赖 | 不同厂商暴露的 cache 统计和粒度差异很大 |
| deferred tools 的 cache 红利 | 部分依赖 | 延迟暴露本身通用，但“是否有明显 cache 加成”取决于模型平台 |

换句话说，Claude 特有的不是“稳定前缀值得保护”，而是它把这件事暴露成了更清晰的工程指标。

如果你用的是 GPT、Gemini，甚至是本地模型，大致可以按三层来改造：

1. 保留通用层
   - 继续使用稳定前缀 / 动态尾部、工具结果预算、多级 compact、`compact_boundary`、transcript 先写、运行时恢复
2. 替换 cache 层
   - 如果平台有前缀缓存或 KV cache，就把“保护稳定前缀”改写成“提高前缀复用率”
   - 如果平台没有显式 cache 指标，就把它退化成“减少前缀抖动、减少重复重发”
3. 放宽观测层
   - 不再强求 `cache_read_input_tokens`
   - 改看首轮/续轮延迟、平均输入 token、压缩后继续完成率、恢复成功率

可以更具体一点看：

- GPT / Gemini 这类托管模型
  - 你未必拿得到 Claude 这种细粒度 cache 统计
  - 但稳定前缀、延迟暴露工具、把动态变化后置，依然会减少重复输入和无谓重建
- vLLM / SGLang / 自建推理服务
  - 可以把“prompt cache”思路部分替换成 KV cache 复用、前缀分段缓存、共享 prefix
  - 这时更重要的不是 Anthropic 的 usage 字段，而是前缀是否真的可复用、会话是否被频繁打断
- 本地小模型或上下文较短的模型
  - 往往更需要激进的工具结果预算、滑动窗口、外部记忆
  - 但代价是连续性更容易受损，所以 `compact_boundary` 和 transcript 反而更值得保留

也因此，真正需要改造的不是“要不要做这些机制”，而是“你能用什么底层设施来近似 Claude Code 的 cache 友好设计”。

一个更现实的替代策略是：

- 没有 prompt cache 指标时，把“稳定前缀”视为减少重复输入的结构纪律
- 没有强 cache 能力时，更积极使用“滑动窗口 + 外部记忆 + 结果落盘”
- 没有大窗口模型时，更早触发 tool result replacement 和 compact

这套替代方案的代价也要说清楚：

- 连续性通常会比 Claude Code 这条路弱一些
- 首次召回外部记忆的延迟会更明显
- 模型对旧约束的保持能力，可能更依赖 transcript / archive 追溯，而不是窗口内常驻

所以我的真实判断是：

**这篇文章里最值得迁移的，不是 Anthropic 的 cache 字段本身，而是“围绕可复用前缀、可恢复边界、可持续上下文”来组织运行时。**

### 12.3 一个最小案例：大日志分析任务是怎么被接住的

先说明口径：这一节是**机制级示意案例**，用来把前面的 replacement、compact、boundary、transcript、resume 串成一条连续路径。它贴合真实源码的职责分工，但不是某次真实运行的逐帧 transcript。

如果前面这些概念还偏抽象，可以把它们压进一个最小场景里看。

假设用户发来一个典型的长任务：

```text
用户: 分析这个 50MB 的构建日志，告诉我失败根因，并给出修复建议。
```

这类任务几乎会把前面讲的所有机制都串起来。

#### Step 1：系统先接收用户输入，并立刻记入 transcript

最先发生的不是模型推理，而是“先记账，再推进执行”：

```text
[transcript]
user: 分析这个 50MB 的构建日志，告诉我失败根因，并给出修复建议
```

这样即使后面 API 调用前进程崩掉，`--resume` 也知道这条请求已经被系统正式接受。

#### Step 2：模型发起工具调用，但大结果不会直接灌回上下文

模型可能先走一轮工具调用：

```text
assistant -> tool_use(Bash / Grep):
  在日志里搜索 ERROR / FAIL / exception 相关片段
```

这里故意不用 `Read` 举例。因为当前源码里 `FileReadTool` 的 `maxResultSizeChars` 是 `Infinity`，它靠自己的读取上限控大小，不走这条“持久化大结果”的 replacement 路径。更贴近真实实现的例子，是 `BashTool` / `GrepTool` 这类有结果阈值的工具返回了过大的 stdout。

如果搜索结果直接把几十万字符塞回消息流，上下文会立刻失控。所以运行时会先做工具结果预算治理：

```text
原始 tool_result:
Bash("rg -n 'ERROR|FAIL|Exception' logs/build.log") -> 180KB stdout

replacement 后:
Bash(...) -> 前 ~2KB preview
完整结果 -> 落盘到 session/tool-results/... 
transcript -> 记住这个 tool_use_id 已被 replacement
```

这一步同时保住三件事：

- 当前轮还能继续推理
- transcript 里保留了稳定引用
- 未来 compact / resume 时不会突然把 180KB 原文塞回来

#### Step 3：任务继续推进，上下文逐渐膨胀

接下来模型可能继续：

- 再读取几段日志
- 调用 `Grep` / `Bash` 找错误栈
- 生成阶段性判断
- 根据新线索再次读取相关文件

消息流会慢慢长成这样：

```text
[user 请求]
[assistant 分析计划]
[tool_use: Bash / Grep 搜索错误片段]
[tool_result: preview + external reference]
[assistant 初步判断]
[tool_use: Read 某段命中的上下文]
[tool_result: targeted file excerpt]
[assistant 缩小怀疑范围]
...
```

这时系统并不是等到“完全装不下了”才处理，而是会先做：

- tool result budget
- snip / microcompact
- context collapse

只有这些还不够，才会进入 autocompact。

#### Step 4：窗口逼近上限，系统生成 compact_boundary

假设这段会话已经逼近当前模型窗口的高水位，例如 `180K/200K tokens` 量级，运行时开始 autocompact。compact 后不会只留一段 summary，而是切换到一份新的工作视图：

```text
[compact_boundary]
[summary_messages: 已分析 build.log，确认失败集中在 webpack 打包阶段，
  已排除网络超时，当前重点怀疑某个插件配置错误]
[preserved_segment: 最近几轮关于 plugin-x 的关键结论]
[attachments / hook results]
[latest user / assistant messages]
```

这一步的关键不是“缩短历史”，而是正式声明：

**从这条 boundary 往后，系统认这份 compact 后的新表示。**

#### Step 5：进程意外中断，但 transcript 仍保留了恢复所需的事实

假设此时进程被 kill。一个设计不好的 Agent 往往只能做到：

- 重新读取历史消息
- 把 summary 再塞回模型
- 但不知道哪些大结果当时已经 externalized
- 也不知道 compact 后的边界在哪里

Claude Code 这套设计想保住的是下面这些恢复材料：

```text
[transcript]
- 用户原始请求
- assistant / tool_use / tool_result 事件
- compact_boundary
- replacement 相关记录

[runtime state]
- 当前有效消息视图
- content replacement 决策
- file history / mode / agent 状态
```

#### Step 6：用户执行 `--resume`，系统恢复的是当前运行时

恢复时，系统不会简单地“重放整段历史”，而是按当前有效状态继续：

```text
resume()
  -> 读取 transcript
  -> 重建 compact_boundary 之后的有效消息视图
  -> 恢复被 replacement 的 tool_result 表示
  -> 恢复 file history / mode / agent state
  -> 从当前轮继续推进
```

于是模型看到的是：

- 这项任务已经分析到哪一步
- 哪些日志已经读过，而且读的是 preview + 外部引用
- 当前最值得继续追查的线索是什么

而不是“好像又回到了一段模糊的聊天历史里”。

#### Step 7：任务继续完成

恢复后的下一轮，Agent 还可以继续：

```text
assistant:
  我已经确认大部分错误都集中在 webpack plugin-x 初始化阶段。
  接下来我会检查它的配置来源和最近一次改动。
```

这就是前面整篇文章一直在说的“连续性”到底长什么样：

- 大结果没有反噬上下文
- compact 没有把任务切断
- 中断没有让系统失忆
- resume 之后还能像同一段任务那样继续推进

如果把这个案例再压成一句话，它其实就是：

**用户发起一个会膨胀、会压缩、会中断的长任务，而运行时依然能把它当成同一段工作持续接住。**

---

## 13. 如果迁移到自己的 Agent，最值得优先抄什么

前面的 4 条总原则已经给了判断框架，这里只保留迁移动作，不再重复定义。

### 13.1 先把上下文拆成稳定前缀和动态尾部

这是大多数 Agent 最该先做的一步。

- 不要把所有信息都堆在一个 system prompt 里
- 高频变化的信息优先走 `delta` / `attachment`
- 工具池、日期、动态服务状态、晚连接能力都应该尽量后置

如果这一步没做，后面的 memory、compact、resume 往往都会建立在一个不稳定前缀上，收益会被大幅稀释。

### 13.2 先治理工具结果，再谈摘要压缩

很多团队会太早上 summary，但真正打爆窗口的常常是工具输出。

- 先给 `tool_result` 做预算
- 超大结果落盘、换 preview、保留引用
- 尽量把“大而重复”的噪音先压下去

不然 compact 很容易沦为给大结果擦屁股。

### 13.3 长记忆按需召回，不要全量常驻

这时再引入 memory 才更划算。

- 规则型 memory 进稳定层
- relevant memory 做轻量召回
- nested memory 走路径作用域触发

记忆系统不是比谁塞得多，而是比谁召回得准。

### 13.4 compact 一定要显式立边界

如果会话开始变长，光有“摘要能力”还不够。

- compact 后要写出明确 `compact_boundary`
- 让 transcript、resume、SDK 输出都认这条边界
- 把“旧表示 -> 新工作视图”的切换正式化

没有 boundary，前面第 8 到 10 节讲的恢复链条就会断。

### 13.5 用户输入先记账，再推进执行

只要你开始支持恢复，就应该把 transcript 提前成正式账本。

- 用户输入一旦被接受，就尽快持久化
- 不要等整轮成功以后再记账
- assistant、tool_result、compact boundary 都要区分语义写入

这一步解决的是“系统承认发生过什么”，对应第 9 节的记账语义。

### 13.6 恢复时优先恢复运行时，不是全量历史

最后再把 resume 做完整。

- 恢复当前有效消息视图
- 恢复 content replacement 决策
- 恢复 file history、mode、agent 状态等外围上下文

这样系统才不会越恢复越重，也不会恢复后“看起来像同一段历史，实际已经换了运行时”。

### 13.7 用指标验证上下文系统到底有没有变好

做到这一步，最好别只凭感觉判断效果。

至少可以看这几类指标：

- `cache_read_input_tokens` 占比是否上升
- 单轮平均输入 token 是否下降
- compact 后继续完成任务的成功率是否稳定
- resume 后 tool result 引用是否保持一致
- relevant memory 的命中率是否高于噪音率

如果你不用 Claude，就把第一条替换成更通用的观测项，例如：

- 续轮延迟是否低于首轮
- 前缀复用后的平均输入长度是否下降
- 滑动窗口 / external memory 介入后，恢复成功率是否仍然稳定

如果这些指标没有改善，那往往说明系统只是“结构更复杂了”，还没有真的变得更稳。

---

## 14. 最后看它到底在解决什么

如果只从表面看，Claude Code 的上下文系统会显得很复杂：

- memory
- attachments
- delta
- microcompact
- autocompact
- boundary
- transcript
- resume

但把它们放在一起看，会发现它们都在回答同一个问题：

**随着会话变长、能力变多、状态变复杂，系统如何不失去“还能继续工作”的连续性。**

Claude Code 的答案不是“交给更大的上下文窗口”，也不是“交给一次 summary”。

它的答案是：

**把上下文做成一条可治理、可压缩、可恢复、对 cache 友好的运行时流水线。**

最后把这一篇收成一句话：

**Claude Code 的上下文与恢复系统，真正保存下来的不是更多文本，而是被压缩、被裁剪、被中断之后仍然成立的运行时语义。**

---

## 附录：Claude Code 的 token 计数口径

前面多次提到“预算”“窗口”“compact 阈值”，这里补一块很多人都会关心的问题：

**Claude Code 到底是怎么算 token 的？**

答案不是“只有一套公式”，而是三套口径一起工作。

### A.1 第一层：有真实 API usage 时，优先用真实值

最准确的口径来自模型 API 返回的 usage。

`utils/tokens.ts` 里的 `getTokenCountFromUsage()` 用的是：

```text
context_tokens =
  input_tokens
  + cache_creation_input_tokens
  + cache_read_input_tokens
  + output_tokens
```

它表达的是：

- 这次请求真正送进模型的输入有多少
- 其中多少来自 cache create / cache read
- 模型又生成了多少输出

这套口径适合回答：

- 上一轮真实上下文有多大
- compact 前后到底省了多少
- 当前 usage 百分比接近窗口上限没有

但它有个天然限制：

**它只能描述“已经发生的那次 API 调用”，没法直接描述“此刻内存里又新加了一串消息之后，现在会有多大”。**

### A.2 第二层：运行时判断阈值时，用“真实 usage + 新消息估算”

所以 Claude Code 真正在主循环里做阈值判断时，并不只看上一轮 usage，而是用 `tokenCountWithEstimation()`。

它的思路可以压成一句话：

```text
当前上下文大小
= 最后一次真实 API usage
+ 那之后新增消息的粗略估算
```

这套逻辑特别适合 `query.ts` 里的实时决策，比如：

- 要不要触发 blocking limit
- autocompact 是否该开始介入
- snip / microcompact 之后是否已经回到安全区间

它比“全量重算一遍”更快，也比“只信上一轮 usage”更接近真实运行态。

### A.3 第三层：没有真实 usage 时，退回粗估

如果当前消息还没发给模型，或者某些场景拿不到精确 token count，系统就会退回 `services/tokenEstimation.ts` 里的粗估逻辑。

最基础的估算是：

```text
rough_tokens ~= content.length / 4
```

也就是常见的“4 chars ~= 1 token”近似。

但 Claude Code 没有把所有内容都粗暴按这个公式算，而是做了几层修正：

- 普通文本：默认按 `4 chars/token`
- JSON 一类高密度内容：按 `2 chars/token`
- 图片 / document：按固定约 `2000 tokens`
- `tool_use`：按 `tool name + JSON.stringify(input)` 估
- `tool_result`：递归估算其内部 text / image / document 内容
- `thinking` / `redacted_thinking`：也单独计入

这说明它不是在算“字符数”，而是在尽量逼近**API 真正看到的序列化内容**。

### A.4 为什么还有一层“保守放大”

在 `services/compact/microCompact.ts` 的 `estimateMessageTokens()` 里，粗估结果最后还会乘一个 `4/3`：

```text
safe_estimate = ceil(rough_estimate * 4 / 3)
```

这不是数学真理，而是工程保守值。

原因很现实：

- underestimate 的代价很高
- 一旦低估，系统会误以为“还没满”
- 结果就是 tool result、history、attachments 一起把窗口打爆

所以在 compact 相关路径里，Claude Code 宁可略微高估一点，也不愿在边界判断上过于乐观。

### A.5 为什么不能只保留一种计数方式

如果只保留 API usage：

- 你拿不到“上一轮之后新加消息”的成本
- 流式执行、工具回填、attachment 注入时就会失真

如果只保留字符数粗估：

- 已经有真实 usage 的地方反而变得不准
- cache token、tool schema、图片块都会被错误建模

所以 Claude Code 的选择其实很合理：

1. 有真实 usage 时，优先信 usage
2. 做运行时决策时，用 usage + estimate 混合口径
3. 没法精确计数时，再退回粗估 fallback

这也是这套系统最值得抄的地方：

**token 计数不是一个工具函数，而是运行时调度的一部分。**

### A.6 这套口径分别服务哪些场景

可以最后用一张表收住：

| 场景 | 主要口径 | 原因 |
| --- | --- | --- |
| 展示上一轮真实消耗 | API usage | 最准确 |
| 判断是否接近窗口上限 | `tokenCountWithEstimation()` | 既利用真实 usage，也覆盖新增消息 |
| 估算工具定义 / memory / attachments 体积 | rough estimate 或 countTokens API | 需要快速、分项估 |
| microcompact / fallback 边界判断 | 保守粗估 | 宁可稍高估，也不要漏判 |

所以如果你在自己的 Agent 里也要做 compact / resume / 长任务恢复，最稳妥的做法通常不是“找一个最准的 token 函数”，而是：

**为不同决策场景准备不同精度的 token 口径。**

---

## 源码锚点

- [`context.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/context.ts)
- [`QueryEngine.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/QueryEngine.ts)
- [`query.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/query.ts)
- [`main.tsx`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/main.tsx)
- [`history.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/history.ts)
- [`memdir/`](https://github.com/zhuzhh/claude-code-cli/tree/290fdc9481a70612bc5823aa4ed225c52c52aad3/memdir)
- [`services/compact/`](https://github.com/zhuzhh/claude-code-cli/tree/290fdc9481a70612bc5823aa4ed225c52c52aad3/services/compact)
- [`utils/attachments.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/utils/attachments.ts)
- [`utils/transcriptSearch.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/utils/transcriptSearch.ts)

## 外部参考：非 Claude 模型适配依据

下面这些链接用于支撑第 `12.2` 节里“跨模型适配”的判断。它们不证明 Claude Code 的具体实现，而是证明其他主流模型/推理栈也在围绕“前缀复用”建设能力。

- Anthropic Prompt Caching
  - https://docs.anthropic.com/zh-CN/docs/build-with-claude/prompt-caching
  - 依据点：`cache_creation_input_tokens`、`cache_read_input_tokens`、`tools -> system -> messages` 的前缀层次、静态内容前置
- OpenAI Prompt Caching
  - https://developers.openai.com/api/docs/guides/prompt-caching
  - 依据点：自动 prompt caching、exact prefix match、把静态内容放前面、可观测 cached tokens / retention
- Gemini Context Caching
  - https://ai.google.dev/gemini-api/docs/caching/
  - 依据点：implicit caching / explicit caching、公共前缀前置、`usage_metadata` 返回 cache hit token
- vLLM Automatic Prefix Caching
  - https://docs.vllm.ai/en/stable/features/automatic_prefix_caching.html
  - 依据点：通过共享前缀复用 KV cache、适用于长文档问答和多轮会话

基于这些官方资料，我在第 `12.2` 节里做了三个工程归纳：

1. “稳定前缀 / 动态尾部”不是 Anthropic 私有技巧，而是所有支持前缀复用的平台都会受益的结构纪律。
2. `delta` / `attachment`、工具结果预算、`compact_boundary`、transcript 先写、运行时恢复，属于模型无关的运行时设计。
3. 如果目标平台没有像 Claude 那样清晰的 cache 指标，就应该把“保护前缀”退化成“减少重复输入、提高可复用前缀比例”的工程目标。

## 扩展阅读

如果你想继续把这篇文章的主线往外扩，可以沿着下面几条线读：

- 官方缓存文档
  - Anthropic Prompt Caching: https://docs.anthropic.com/zh-CN/docs/build-with-claude/prompt-caching
  - OpenAI Prompt Caching: https://developers.openai.com/api/docs/guides/prompt-caching
  - Gemini Context Caching: https://ai.google.dev/gemini-api/docs/caching/
  - vLLM Automatic Prefix Caching: https://docs.vllm.ai/en/stable/features/automatic_prefix_caching.html
- 长上下文位置偏置
  - *Lost in the Middle: How Language Models Use Long Contexts*: https://arxiv.org/abs/2307.03172
  - 适合对照本文第 5 节的“后加载优先级”一起看。它不能直接证明 Claude Code 的实现，但能帮助理解“为什么不要把最重要的信息埋在中间”。
- 其他 Agent / 编排框架的记忆抽象
  - LangChain short-term memory: https://docs.langchain.com/oss/python/langchain/short-term-memory
  - LangChain long-term memory: https://docs.langchain.com/oss/python/langchain/long-term-memory
  - 这两类文档更偏“框架抽象”，适合和本文这种“运行时连续性”视角对照着看。
- 其他开源 Agent 项目
  - AutoGPT 仓库: https://github.com/Significant-Gravitas/AutoGPT
  - 这类项目更适合做横向参照：看看它们在滑动窗口、memory 模块、工具结果处理上是如何取舍的，再回头理解 Claude Code 为什么更强调 transcript、boundary 和 resume 一体化。
