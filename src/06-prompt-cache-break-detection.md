# Prompt Cache Break Detection：Claude Code 如何发现“明明没想变，缓存却断了”？

## 先拿走结论

Claude Code 在保护 prompt cache 时，做的不只是：

- 稳定前缀
- `delta` / `attachment`
- deferred tools
- cache-safe fork

它还专门工程化了另一件事：

**当 cache miss 发生时，尽量把“为什么断了”解释清楚。**

这件事在复杂 Agent 里很重要，因为一次 cache miss 背后，可能是三类完全不同的问题：

1. 客户端真的改了 prompt 形状
2. 系统刚做了 compaction / deletion 这类合法结构变化
3. prompt 没变，但 TTL 过了，或模型 API 提供方那一侧这次没有命中缓存

Claude Code 的做法可以概括成一句话：

**请求前先拍快照，响应后再判定 break，并把“合法变化”从“异常变化”里剥出去。**

先把一个最常见的问题讲清楚：

**如果 prompt cache 变化，最直接的影响不是“答案一定变差”，而是原本可复用的前缀要重新计算了。**

这通常会带来 3 个后果：

1. **延迟上升**
   - system prompt、tools、长历史这些大前缀不能复用时，请求会更慢
2. **成本上升**
   - `cache_read_input_tokens` 下降，`cache_creation_input_tokens` 上升
3. **工程判断变难**
   - 你会看到“这轮突然更贵更慢了”，但不容易立刻知道到底是 prompt 变了、TTL 过了，还是模型 API 那一侧这次没命中

所以这篇文章真正要解决的，不是“cache 断了会不会影响回答质量”，而是：

**当 cache 断掉时，我们能不能快速知道它为什么断。**

## 阅读导航

如果你只想快速解决一个具体问题，可以这样读：

| 你现在遇到的问题 | 先看哪里 |
| --- | --- |
| cache read tokens 突然掉了，但不知道为什么 | 第 4 节 |
| 想自己做一版最小实现 | 第 2 节 |
| 不理解“快照”到底是什么 | 第 3 节 |
| fork / side-question 总是打碎 cache | 第 6 节 |
| 想抄 Claude Code 的落地 checklist | 第 8 节 |

再给你一版一句话速查表：

| 现象 | 先怀疑什么 |
| --- | --- |
| 工具名没变，但 cache 突然断了 | 工具 schema 变了 |
| compact 之后 cache read 下降 | 先确认是不是合法 reset baseline |
| prompt 看起来没变，但 gap 很长 | 先怀疑 TTL |
| prompt 没变，gap 也不长 | 再考虑模型 API 侧行为 |
| 只有 fork 容易 miss | 先检查 cache-safe params 是否一致 |

---

## 1. 为什么 Agent 系统里的 cache miss 特别难查

普通聊天应用里，prompt cache 断了，原因往往比较直接：

- prompt 文本改了
- model 改了
- 工具定义改了

但 Claude Code 这类 Agent Runtime 不一样。它真正发给模型的“稳定前缀”不是一段静态 system prompt，而是一整组会持续演化的输入：

- system prompt
- system context
- user context
- tools schema
- beta headers
- effort / fast mode / cache 策略
- forked agent 是否沿用了父上下文

所以一次 cache miss，背后可能是三类完全不同的原因：

1. **真实客户端变更**
   - 例如 system prompt、tools、model、betas 变了
2. **预期中的结构变化**
   - 例如 compaction、cache deletions 会合法地降低 `cache_read_input_tokens`
3. **并非客户端问题**
   - 例如 prompt 没变，但 gap 超过 TTL，或者模型 API 提供方那一侧这次没有命中缓存

如果不把这三类原因拆开，团队最后只会得到一句很模糊的话：

```text
最近 cache 命中率好像变差了，但不知道是哪次改动导致的。
```

Claude Code 在 [`services/api/promptCacheBreakDetection.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/services/api/promptCacheBreakDetection.ts) 里做的，就是把这件事变成一个可解释的运行时能力。

---

## 2. 先给你一套最小可落地版本

如果你不是来研究 Claude Code 本身，而是想把这套思路迁移到自家 Agent，最小实现可以压成下面这套：

```ts
type PromptSnapshot = {
  systemHash: string
  toolsHash: string
  model: string
  flagsHash: string
  prefixMessagesHash: string
}

let previousSnapshot: PromptSnapshot | null = null
let prevCacheReadTokens: number | null = null
let pendingDiff: object | null = null

function beforeRequest(req): void {
  const current = {
    systemHash: hash(req.system),
    toolsHash: hash(req.tools),
    model: req.model,
    flagsHash: hash(req.flags),
    prefixMessagesHash: hash(req.prefixMessages),
  }

  pendingDiff = diff(previousSnapshot, current)
  previousSnapshot = current
}

function afterResponse(resp): void {
  if (prevCacheReadTokens === null) {
    prevCacheReadTokens = resp.cacheReadTokens
    return
  }

  const tokenDrop = prevCacheReadTokens - resp.cacheReadTokens
  const significant =
    resp.cacheReadTokens < prevCacheReadTokens * 0.95 &&
    tokenDrop > 2000

  if (significant) {
    reportCacheBreak({
      pendingDiff,
      prevCacheReadTokens,
      cacheReadTokens: resp.cacheReadTokens,
    })
  }

  prevCacheReadTokens = resp.cacheReadTokens
}
```

主线只有三步：

1. 请求前保存快照
2. 响应后只在 read drop 显著时再做诊断
3. 诊断依据不是“临时猜”，而是请求前已经保存好的差异

Claude Code 在这条主线之上，又额外补了几层很有价值的增强：

- `cache_control` 单独跟踪
- per-tool schema diff
- compaction / deletion 豁免
- TTL 推断
- cache-safe fork 参数协议
- diff 文件落盘

---

## 3. Phase 1：为什么一定要在请求前先拍一张“快照”

Claude Code 的检测器不是在响应后看到 `cache_read_input_tokens` 下降，才开始倒推原因。

它先做的是：

- 请求发出前，先 `recordPromptState(...)`
- 响应回来后，再 `checkResponseForCacheBreak(...)`

调用位置在 [`services/api/claude.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/services/api/claude.ts#L1460) 和 [`services/api/claude.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/services/api/claude.ts#L2382)。

### 3.1 这里说的“快照”到底是什么

这里的快照，不是“把整段 prompt 文本复制一份”那么简单。

更准确地说，它是：

**这次请求真正准备发给模型的 cache-critical 结构摘要。**

Claude Code 里会记录的核心字段包括：

- `systemHash`
- `toolsHash`
- `cacheControlHash`
- `perToolHashes`
- `model`
- `fastMode`
- `globalCacheStrategy`
- `betas`
- `autoModeActive`
- `isUsingOverage`
- `cachedMCEnabled`
- `effortValue`
- `extraBodyHash`

你可以把它理解成两层：

1. **轻量快照**
   - hash、布尔值、枚举值
   - 用来快速回答“这次和上次哪里不一样”
2. **可 diff 快照**
   - `buildDiffableContent()`
   - 用来在真的发生 break 时，把 system / tools 的差异展开给人看

### 3.2 为什么一定要在请求前保存，而不是响应后再回头算

因为响应回来时，你本地运行时看到的状态，往往已经不是“刚才发出去的那一版 prompt”了。

最常见的变化有这些：

1. `messages` 已经追加了 assistant message、`tool_use`、`tool_result`
2. tools 可能变了
   - 例如 deferred tool 被发现、MCP 重新连接、动态 agent 列表刷新
3. header / mode 可能变了
   - 例如 fast mode、effort、cache scope、beta header 切换
4. compaction / deletion 可能刚刚发生
5. stop hooks 已经保存了更新后的 `cacheSafeParams`

所以更准确的说法不是“请求前后 prompt 形状会自己变化”，而是：

**服务器真正收到的那份 prompt 已经成为过去时；而响应回来时，你手里的本地状态通常已经往前推进了。**

如果你等响应后再临时重建 prompt，就很容易把：

- 上一轮发送前的 prompt
- 这一轮响应后的本地状态

错误地拿来比较，然后制造误诊。

### 3.3 一个最小误诊例子

假设某轮请求发出前，真正的前缀是：

```text
system prompt v1
tools v1
messages prefix v1
```

请求回来后，本地运行时马上做了两件事：

- 追加了一条 assistant 输出
- 因为达到阈值，触发了 compaction

这时你如果才去“重建本轮 prompt”，拿到的其实更像：

```text
system prompt v1
tools v1
messages prefix v2
```

然后你再看到 cache miss，就可能误以为：

```text
是 messages prefix 变了，所以 break 了
```

但真实原因可能只是：

- TTL 过期
- 模型 API 提供方那一侧这次没有命中缓存

这就是为什么 Claude Code 坚持要在请求前先拍快照。

---

## 4. Phase 2：响应回来后，它是怎么判断“这次真的 break 了”

收到响应后，Claude Code 不会因为 `cache_read_input_tokens` 少了一点，就立刻报警。

它的判断更像一棵决策树：

```text
收到响应
  -> 第一次调用？是：跳过
  -> 模型在排除名单里？是：跳过
  -> 刚发生过合法 compaction / cache deletion？是：重置基线
  -> cache_read_input_tokens 是否满足“相对下降 + 绝对下降”？否：跳过
  -> 请求前有 pendingChanges？有：按客户端变化解释
  -> 没有 pendingChanges：按 TTL / server-side 解释
```

对应实现就在 [`services/api/promptCacheBreakDetection.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/services/api/promptCacheBreakDetection.ts#L437)。

### 4.1 它看的不是“任何下降”，而是“值得排查的下降”

真正的 break 判断条件不是“只要少了就算”。

它要求同时满足：

- `cache_read_input_tokens` 至少下降超过 5%
- 且绝对下降超过 `MIN_CACHE_MISS_TOKENS = 2000`

这很实用，因为：

- 只看相对值，小波动会非常吵
- 只看绝对值，大请求上的比例变化又会被淹没

所以它找的不是任意波动，而是：

**值得你停下来排查的 cache read drop。**

### 4.2 它会把“合法结构变化”从异常里剥出去

这部分是整套设计里最成熟的地方之一。

#### compaction 之后的 read drop，不算 break

压缩之后，前缀本来就可能变短。

这时如果还沿用旧的 baseline，就会把压缩后的下一轮误判成 cache break。于是 compaction 成功后，系统会显式调用：

- `notifyCompaction(...)`

对应调用点包括：

- [`commands/compact/compact.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/commands/compact/compact.ts)
- [`services/compact/compact.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/services/compact/compact.ts)
- [`services/compact/autoCompact.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/services/compact/autoCompact.ts)

它本质上是在说：

**系统结构刚刚合法重排过，所以旧 baseline 不再适用。**

#### cached microcompact 的 cache deletions，也不算 break

`microCompact.ts` 某些场景会调用：

- `notifyCacheDeletion(...)`

含义是：

- 运行时主动删掉了一部分已缓存前缀
- 下一轮 `cache_read_input_tokens` 下降，是预期行为

所以检测器会把它当成 expected drop，而不是误报。

### 4.3 当 prompt 没变，它不会强行归因为客户端

如果 `pendingChanges` 为空，Claude Code 不会硬说“肯定是客户端最近改了 prompt”。

它还会结合时间 gap 推断：

- 超过 1 小时：`possible 1h TTL expiry`
- 超过 5 分钟：`possible 5min TTL expiry`
- 没超过 5 分钟：`likely server-side (prompt unchanged, <5min gap)`

这点很成熟，因为它显式承认：

**不是所有 cache miss 都是客户端 prefix 抖动造成的。**

---

## 5. 它记录的不是“文本变化”，而是“哪些变化会影响 cache key”

`recordPromptState()` 跟踪的不是一个笼统的“大 prompt 字符串”，而是一组更细的 cache-critical 因素。

### 5.1 它会排除“看起来变了，其实不会进 cache key”的东西

在 [`services/api/claude.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/services/api/claude.ts#L1460) 里，系统会先把 `defer_loading` 的工具排除：

```ts
const toolsForCacheDetection = allTools.filter(
  t => !('defer_loading' in t && t.defer_loading),
)
```

原因很简单：

- 这类工具会被 API 从真正的 prompt 里剥掉
- 如果检测器把它们也 hash 进去，就会制造大量假阳性

这说明 Claude Code 的问题意识不是“把所有能看到的东西都 hash 一遍”，而是：

**哪些变化，真的会反映到模型 API 那一侧看到的前缀里。**

### 5.2 它对 `cache_control` 做了双层处理

还有一个很好的细节：

- `systemHash` / `toolsHash` 会先 `stripCacheControl(...)`
- 但又单独保留一个 `cacheControlHash`

这么做是为了把两类问题分开：

1. 文本内容有没有变
2. cache scope / TTL 这类元数据有没有变

否则你最后只会得到一句很笼统的“system prompt changed”，但看不出到底是文字改了，还是 cache policy 改了。

### 5.3 它不仅看工具集合，还看同名工具的 schema 漂移

如果只看：

- 加了几个工具
- 删了几个工具

你会漏掉一种很常见的 break 来源：

**工具名字没变，但 description / input schema 变了。**

所以 Claude Code 还会维护 `perToolHashes`，进一步识别：

- `addedTools`
- `removedTools`
- `changedToolSchemas`

这样它才能把日志说得更具体：

```text
tools changed (tool prompt/schema changed, same tool set)
```

而不是只报一句模糊的 `tools changed`。

### 5.4 它不会追踪所有 querySource，只盯长链路

`getTrackingKey(querySource, agentId)` 不会把所有请求源都纳入检测，而只关注真正有长期成本和可比基线的链路：

- `repl_main_thread`
- `sdk`
- `agent:custom`
- `agent:default`
- `agent:builtin`

其中 `compact` 还会共享 `repl_main_thread` 的 tracking key。

这背后的判断很实用：

- speculation
- prompt suggestion
- session memory

这类短命 fork 即使有 cache metrics，也未必值得做 break 诊断，因为它们生命周期太短，很难形成稳定基线。

---

## 6. 为什么说 `forkedAgent.ts` 是这篇文章的另一半

如果只看 `promptCacheBreakDetection.ts`，你会觉得它只是一个诊断器。

但 Claude Code 更强的一点是：

**它一边检测 break，一边又专门设计了减少 break 的 fork 协议。**

这部分主要在 [`utils/forkedAgent.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/utils/forkedAgent.ts)。

### 6.1 它先把“想共享父缓存”定义成一组明确参数

代码里把下面这些东西明确打包成 `CacheSafeParams`：

- `systemPrompt`
- `userContext`
- `systemContext`
- `toolUseContext`
- `forkContextMessages`

注释说得很直白：如果 fork 想复用父会话的 prompt cache，这些 cache-critical 参数就要尽量保持一致。

这很重要，因为它把一个模糊目标：

```text
尽量让 fork 命中 cache
```

变成了一条明确协议：

```text
fork 必须复用这组 cache-safe 参数
```

### 6.2 stopHooks 会把最近一轮的 cache-safe params 存下来

在 [`query/stopHooks.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/query/stopHooks.ts#L97) 里，主线程每轮结束后会：

```ts
saveCacheSafeParams(createCacheSafeParams(stopHookContext))
```

这一步的意义是：

**把主线程刚刚真正发给模型的那版关键前缀，保存成后续 fork 可复用的快照。**

于是像这些 post-turn forks：

- prompt suggestion
- `/btw`
- SDK side question

就不用各自重新拼一份“看起来差不多”的前缀了。

### 6.3 就算没有快照，它也尽量做 fallback 重建

有些分支场景里，fork 可能在 stop hooks 之前就发生，这时还拿不到 `lastCacheSafeParams`。

Claude Code 也没有直接放弃，而是通过 [`utils/queryContext.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/utils/queryContext.ts) 尽量重建接近的 cache-key prefix。

这代表的工程态度不是：

```text
命中就命中，命不中算了
```

而是：

```text
优先复用真实前缀；实在没有，再尽量重建一个最接近的版本
```

---

## 7. 一个最小案例：这套检测器到底帮团队避免了什么误判

假设你最近同时改了两件事：

1. 给某个内置 agent 加了一段动态工具说明
2. 开启了 cached microcompact

随后监控里出现：

```text
cache_read_input_tokens 明显下降
```

如果没有这套检测器，团队通常会在三条错误方向上浪费时间：

- 以为是 microcompact 有 bug
- 以为是模型 API 侧缓存不稳定
- 以为最近所有 prompt 相关改动都可能是元凶

而 Claude Code 会把它拆成下面这种更可操作的结果：

```text
Phase 1:
  tools schema changed
  cached microcompact toggled

Phase 2:
  如果是 deletion 导致的预期下降 -> 不报警
  如果 prompt 真变了且 read 大幅下降 -> 报 tools changed
  如果 prompt 没变但 gap > 5m / 1h -> 报可能 TTL
  如果 prompt 没变且 gap < 5m -> 报 likely server-side
```

这样团队看到的就不再是“cache 变差了”，而是：

- 是结构变化造成的
- 是预期 compaction 行为
- 还是更像模型 API 侧缓存现象

它真正提升的，不只是命中率，而是：

**cache 稳定性的可解释性。**

---

## 8. 如果迁移到自己的 Agent，最值得抄什么

如果你准备把这套思路搬到自己的 Agent，可以直接照这张表做：

| 要抄的点 | 最小做法 | 不这样做会怎样 |
| --- | --- | --- |
| 请求前快照 | 发请求前记录 system/tools/model/prefix 的 hash | 响应后很难还原当时真正发出去的 prompt |
| 显著下降判定 | 同时看相对下降和绝对下降 | 误报太多，日志会失去信号 |
| 合法变化豁免 | compaction / deletion 后 reset baseline | 正常结构重排也会被报成 break |
| fork 协议 | 定义 cache-safe params 并尽量复用 | side-question / subagent 很容易偷偷打碎 cache |
| TTL / server-side 分类 | 当 prompt 没变时，不强行归因为客户端 | 团队会在错误方向上排查很久 |
| 可 diff 快照 | 除 hash 外，再落一份人能看的 diffable 内容 | 出问题时只能知道“变了”，不知道“哪里变了” |

如果再压成 5 条原则，就是：

1. 不要只看响应后的 miss，要在请求前先记“潜在变化”
2. 把合法结构变化从异常变化里剥出去
3. 把 fork 视为 cache 稳定性的高风险点
4. 允许“likely server-side”这种答案存在
5. 生成可 diff 的 prompt 快照，而不只是统计日志

---

## 9. 最后一句：它真正工程化的不是“缓存命中率”，而是“缓存为什么会断”

如果只看表面，Claude Code 好像只是多做了一层 prompt cache 调试。

但放到整个 Agent Runtime 里看，它真正厉害的地方在于：

**它把 prompt cache 从一个成本指标，提升成了一个可诊断、可归因、可恢复工程秩序的运行时问题。**

这篇文章最值得带走的，不是某个固定阈值，也不是某个具体 API 字段，而是这条顺序：

1. 请求前记录可能变化
2. 响应后判断是否真的 break
3. 对合法结构变化做豁免
4. 给 fork 设计 cache-safe 协议
5. 把结果产出成团队能排查的 diff 和分类结论

如果把全文收成一句话：

**Claude Code 在保护 prompt cache 时，做的不只是优化前缀，更是在工程化“缓存为什么会断”这件事。**

---

## 源码锚点

- [`services/api/promptCacheBreakDetection.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/services/api/promptCacheBreakDetection.ts)
- [`services/api/claude.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/services/api/claude.ts)
- [`utils/forkedAgent.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/utils/forkedAgent.ts)
- [`query/stopHooks.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/query/stopHooks.ts)
- [`utils/queryContext.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/utils/queryContext.ts)
- [`services/compact/microCompact.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/services/compact/microCompact.ts)
- [`services/compact/compact.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/services/compact/compact.ts)
- [`services/compact/autoCompact.ts`](https://github.com/zhuzhh/claude-code-cli/blob/290fdc9481a70612bc5823aa4ed225c52c52aad3/services/compact/autoCompact.ts)
