# 04 · Agent 适配层、启动器、Hooks 与 Native Chat 渲染引擎

> **本章吃透目标**：彻底打通从「点击新建 Agent 会话」到「Native Chat 气泡流式渲染 + 状态点实时变化 + 审批按钮落盘」的完整内部机理；理解 Structured 与 PTY 双轨决策、ACP vs JSONL-RPC、Claude/Codex/OpenCode/Gemini 四种深度集成差异、11 态状态机与 Hook/OSC 7501 优先级仲裁，以及 Journal v4 / 60ms Delta Coalescer / 虚拟化 Slot 渲染。

---

## 1. 核心工程问题（Why）

市面上的 AI 编程工具五花八门：Claude Code 有官方 SDK stream-json、Codex 有 JSON-RPC App Server、Gemini/OpenCode 走 ACP、还有大量纯终端 TUI CLI。Lany 要同时解决四个难题：
1. **双轨无缝切换**：能走结构化 Native Chat（好看、支持内联 Diff/审批/可撤回 Rewind）就走结构化，远端或受阻时优雅降级到 PTY 终端；
2. **统一状态语言**：20+ 种 Agent 怎么统一映射成侧边栏的圆点（等你/审批/工作中/完成/失败/空闲），且在 Hook 失效或用户关掉 Hook 时仍有兜底？
3. **流式渲染不丢字不卡顿**：高频 token 吐出时如何避免 React 疯狂重绘，同时保证审批/结束卡片绝不「抢跑」到未刷出的文字前面？
4. **多端并发防双写**：桌面端和手机端同时点「允许工具调用」时，如何保证不会把 provider 回调执行两次？

---

## 2. 启动决策与双轨降级（`src/main/agent-launch/`）

```mermaid
flowchart TD
    Start["openAgentLaunch() / executeAgentLaunch()<br/>agent-launch-execution.ts:56-200"] --> Mode["decideAgentLaunchMode()<br/>agent-launch-mode.ts:81-150<br/>检查: surface / nativeChatPreference /<br/>remote_execution_host / structured support"]
    Mode -- "structured" --> CreateS["surfaces.createStructuredSession()<br/>(agent-launch-surface-factories.ts:26-79)"]
    CreateS -- "成功" --> NC["Native Chat 结构化会话"]
    CreateS -- "捕获 AgentLaunchStructuredSessionRefusedError<br/>且 isDefinitiveAgentSessionCreateRefusal()" --> Fallback["自动降级 createTerminalSurface()<br/>agent-launch-execution.ts:169-182"]
    Mode -- "terminal" --> CreateT["surfaces.createTerminalAgent()"]
    CreateT --> PTY["PTY 终端会话<br/>argv 注入 prompt 或 deliverTerminalLaunchPrompt"]
    Fallback --> PTY
```

**源码溯源**：
- `decideAgentLaunchMode`（`src/main/agent-launch/agent-launch-mode.ts:81-150`）：综合评估 `AgentLaunchSurface`、用户偏好 `nativeChatPreferenceFor`、远端执行主机（`placement.on` 时记为 `remote_execution_host` 降级原因）、`resolveStructuredNativeChatSupport`（`BLOCKER_REASON`，`:59-68`）及 `callerRendersStructured`。
- `executeAgentLaunch`（`src/main/agent-launch/agent-launch-execution.ts:56-200`）：先解析/创建工作区 → 确定主机模式 → 创建结构化或终端表面；遇到确定性拒绝错误（`AgentLaunchStructuredSessionRefusedError`）自动无感回落到 PTY（`:169-182`）。

---

## 3. 结构化传输协议与四类 Agent 集成深度对比

### 3.1 两大通用结构化协议层
1. **ACP（Agent Client Protocol，JSON-RPC 2.0 over NDJSON）**（`src/main/acp/`）：
   - `AcpJsonRpcPeer`（`src/main/acp/transport/acp-json-rpc-peer.ts:38-160`）：基于 `createIncrementalNdjsonFramer` + `AcpWriteQueue` + `AcpIncomingRequests` 在子进程 stdio 上跑 JSON-RPC 2.0；请求超时发 `$/cancel_request`（`:151-153`），超大单行由 `settleOversizedAcpLine` 安全收敛。
   - `AcpStructuredSessionAdapter`（`src/main/acp/session/acp-structured-session-adapter.ts:44-160`）：实现 `StructuredAgentSessionAdapter`，通过 `AcpSessionDispatchGates` 串行化 turn 分发，支持运行期模型回退与延迟权限模式刷新。
   - 方言插槽 `src/main/acp/acp-dialects/`（`gemini-dialect.ts`、`opencode-dialect.ts`、`antigravity-dialect.ts`、`grok-dialect.ts`、`omp-dialect.ts`、`cursor-dialect.ts`、`copilot-dialect.ts`、`devin-dialect.ts`）吸收各家 ACP 细微差异；`acpStructuredAgentDefinition`（`acp-structured-agent-definitions.ts:20-66`）声明统一能力（`handleTransport: 'acp'`、`rewind: true, portableRewind: true`、`approvalEnforcement: 'lany'`）。
2. **JSONL-RPC（非标准 JSON-RPC 的行协议）**（`src/main/jsonl-rpc/`）：
   - `JsonlRpcPeer`（`src/main/jsonl-rpc/peer.ts:41-160`）处理 `{ type: string }` 行帧与 `pauseReading`/`resumeReading` 背压；
   - `JsonlRpcAgentConnection`（`src/main/jsonl-rpc/agent-connection.ts:52-200`）用 `afterProviderOutputDrains` 保证必须等 stdout 排干并拿到进程退出证据（`exit.code`/`signal`/`outcomeLost`）后才结算悬而未决的 RPC。

### 3.2 四种典型 Agent 适配深浅梯度（源码对比）

| Agent | 传输方式 | 深度定制点（实测溯源） |
|---|---|---|
| **Claude Code**（最深） | `@anthropic-ai/claude-agent-sdk` `query()` stream-json | `src/main/claude/claude-stream-json-connection.ts:99-160`：自定义 `createClaudeCodeProcessSpawn`、`createClaudeUserMessageQueue`、`createClaudeControlSurface`；清洗继承的 `CLAUDE_CONFIG_DIR` 与被拒 API Key；直接拦截 `canUseTool` / `onUserDialog` / `onElicitation`；进程退出后留 `CLAUDE_READER_DRAIN_AFTER_EXIT_MS = 2_000` 并校验子进程树彻底关闭（`claudeChildCloseProven`）。POSIX PTY 模式下 `PreToolUse` Hook 带 `X-Lany-Hook-Decision: claude-pre-tool-use-v1` 阻塞最多 8s（Lany 6s 内应答）返回 `deny` 或 `updatedInput`（`src/main/agent-hooks/README.md:94-101`）。 |
| **Codex**（专用 App-Server） | 专用 JSON-RPC App Server（非 ACP） | `src/main/codex/app-server/codex-app-server-client.ts:1-160`：`runCodexAppServerSession`；内建 `runCodexHookTrustGrantSession`（`:91-160`）自动调 `hooks/list`、计算 hash 并通过 `config/batchWrite` 写入 `hooks.state` `trusted_hash` 后复验；带独立 rollout 历史读器与 `codex-agent-message-delta-merging.ts` 增量合并。 |
| **OpenCode**（ACP + SQLite 诊断增强） | `OpenCodeAcpConnection extends AcpAgentConnection` | `src/main/opencode/acp/opencode-acp-connection.ts:32-157`：在标准 ACP 之上直接读取 OpenCode 自己的 SQLite 数据库（`readOpenCodePromptFailure`），把 401/403 `provider.auth` 错误精准重分类为 `AcpAuthRequiredError` / `FreeTierError` / `RegionError`；并向 overlay 配置目录注入生成的 JS/TS 状态插件（`src/main/opencode/status-hooks/plugin-source/`）。 |
| **Gemini CLI**（声明式薄 ACP） | 标准 ACP (`gemini --acp --approval-mode default`) | `src/main/gemini/gemini-acp-launch-spec.ts:1-67`：仅需声明 `GEMINI_LAUNCH_SPEC`（`NO_BROWSER=true`、`directoryAccountBinding('GEMINI_CLI_HOME', ...)`、最低版本 `0.68.0`、stdout OAuth 链接解析 `readGeminiSignInLine` + `GEMINI_ACP_DIALECT`）。新增通用 ACP Agent 的标准范式。 |

---

## 4. 状态采集状态机与两通道仲裁

### 4.1 11 态 UI 优先级表（`src/shared/agent-status/`）
- Hook 线协议仅上报 4 个核心态：`AGENT_STATUS_STATES = ['working', 'blocked', 'waiting', 'done']`（`src/shared/agent-status/contracts/agent-status-types.ts:32-34,115-159`，附加 `workingMode: 'monitoring'`、`interrupted`、`sessionBoundary`、`restoredUnconfirmed`）。
- 汇总到侧边栏圆点 `AgentDotState = AgentListStatus`（`src/shared/agent-dot-state.ts:1-4`、`src/shared/agent-status/presentation/agent-list-status.ts:19-38`）共 **11 态**，按严重度/抢占优先级严格排序：

| 优先级 Rank | 状态 | 是否需要人介入 (`agentListStatusNeedsYou`) |
|---|---|---|
| `0` → `2` | `waiting` (0) → `blocked` (1) → `permission` (2) | **是（`true`）** |
| `3` → `4` | `failed` (3) → `unconfirmed` (4) | 否 |
| `5` → `6` | `working` (5) → `monitoring` (6) | 否 |
| `7` → `10` | `interrupted` (7) → `unverifiable` (8) → `done` (9) → `idle` (10) | 否 |

### 4.2 双通道优先级：Managed Hooks vs OSC 7501 & Window Title
1. **通道 1 — 本地 Loopback HTTP Hook 服务**（`src/main/agent-hooks/server/agent-hook-server.ts:20-160`、`server-status-application.ts:53-160`）：
   - `AgentHookServer` 接收各 Agent Hook/插件推来的 `state`、`prompt`、`toolName`、`toolInput`、`lastAssistantMessage`、`providerSession`、`model`、`subagents`，结合 `AgentProcessPresence` 校验进程仍在存活后才应用。
2. **通道 2 — OSC 7501（Program Status Protocol）与标题启发式**（`src/main/agent-hooks/server/program-status/hook-precedence.ts:8-156`）：
   - **仲裁铁律**：Hook 默认胜出；但若 Hook 缺失/禁用，或非完成态下 Hook 沉默超过 **`HOOK_SILENCE_BEFORE_PROGRAM_STATUS_FALLBACK_MS = 2 * 60 * 1000`（2 分钟，`hook-precedence.ts:8`）**，则自动把状态决定权让渡给 OSC 7501（`programStatusHookYieldEndsAt`，`:85-156`）；平时 OSC 7501 则作为附加信息面（`programStatus` facet）随行。
   - 对于既无 Hook 也无 OSC 7501 的老旧 TUI，`createAgentStatusTracker`（`src/shared/agent-status/title/agent-title-status.ts:58-150`、`agent-title-core.ts:24-110`）通过解析窗口标题里的 spinner 字符与关键词推导 `'working' | 'permission' | 'idle'`，且一旦收到 OSC 7501 即被 `handleProgramActivity` 覆盖。

---

## 5. Native Chat 引擎：从后端 Journal 到前端虚拟化 Slot

### 5.1 后端运行时与单写者租约（`src/main/native-chat/` & `src/shared/agent-session/`）
- **核心编排器**：`StructuredAgentSessionHost`（`src/main/native-chat/agent-session-wire/host/structured-agent-session-host.ts:34-160`）组合了运行时状态、客户端投递、对话投递、事件恢复、任务队列、Rewind 检查点与生命周期；`StructuredAgentRegistry`（`providers/structured-agent-registry.ts:30-74`）在启动期核验每个 adapter 的声明能力（`fork`/`compact`/`threadGoal`/`rewind`）与实现方法一一对应。
- **单写者租约围栏（`AgentSessionLease`）**（`src/shared/agent-session/lifecycle/agent-session-record.ts:58-160`）：
  - `AgentSessionRecord`（`schemaVersion = 2`）记录 `sessionId`、`location`、`providerHandleChain`、`accountHome`、`permissionMode`、`rewind`；
  - `AgentSessionLease`（`:99-121`）使用单调递增的 **`runtimeFence`** + `claimStatus: 'reserved' | 'live' | 'conflicted' | 'released'` + `reservedSpawnToken` + `deathEvidence`，防止两个宿主同时驱动同一个 provider 会话导致历史错乱。

```ts
// 核心持久模型精简结构 (src/shared/agent-session/lifecycle/agent-session-record.ts:58-160)
type AgentSessionRecord = {
  schemaVersion: 2
  sessionId: string
  location: { executionHostId: string; wslDistro?: string; workspaceId: string; workspaceKind: string }
  provider: string
  providerHandleChain: unknown[]   // 支持跨 fork / compact / rewind 追溯上游 handle
  permissionMode: string
  rewind?: unknown
}

type AgentSessionLease = {
  runtimeFence: number             // 单调递增围栏号，旧宿主任何迟到写操作直接失效
  claimStatus: 'reserved' | 'live' | 'conflicted' | 'released'
  ownerProcess: unknown
  reservedSpawnToken?: string
  deathEvidence?: unknown
}
```
- **追加式日志（Journal v4）与串行投递循环**：
  - `AGENT_SESSION_JOURNAL_SCHEMA_VERSION = 4`（`src/shared/agent-session/journal/agent-session-journal-types.ts:27-145`），条目覆盖 `message`、`tool-call`（`running/completed/failed` + `endedAs: interrupted/unverifiable` + `mcpApp`）、`diff`、`approval`、`question`、`turn`、`lany-card`。
  - `StructuredAgentSessionDeliveryLoop.wake(sessionId)`（`delivery/structured-agent-session-delivery-loop.ts:43-160`）按 `sessionId` 串行化，先在**锁外**等待子进程启动和就绪，再把最老的排队提交交由 `adapter.dispatch(...)`。
- **60ms 流式聚合与生命周期屏障**（`agent-session-delta-coalescer.ts:4-120`、`agent-session-subscriber-live-text.ts:88-120`）：
  - 将高频 token delta 按 **`AGENT_SESSION_DELTA_COALESCE_MS = 60` ms** 合并（单流上限 `16 MiB`、总流上限 `32 MiB`、最多 `256` 并发流）；
  - **关键屏障**：在发射完成/审批/工具条目之前必须调用 `flushAll()`（`:4`），从机制上杜绝“审批卡片先于未刷出的流式文本出现”的乱序 bug；
  - 下行给订阅者时通过 `SubscriberLiveRow` 发送 `textExtends` 增量补丁，省去全量文本重复传输。
- **审批 CAS 防双提交**（`structured-agent-session-host-mutation-wiring.ts:127-140`、`agent-session-journal-types.ts:128-145`）：
  - `respondToStructuredAgentSessionPrompt` 对 `pending` 的 `approval`/`question` 使用 CAS 状态迁移（`'pending' → 'resolved' | 'cancelled'`，记下 `resolvedBy`/`resolvedAt`），确保桌面与手机同时点击时只有首个赢家会真正回调 provider。

### 5.2 前端投影与精细化渲染组件（`src/renderer/src/components/native-chat/`）
- **状态归约与 WeakMap 记忆化投影**（`structured-agent-session-reducer.ts:68-160`、`structured-agent-session-projection.ts:75-160`）：
  - `reduceStructuredAgentSession` 维护 `epoch`/`cursor`/`fence`/`items`/`queuedMessages`/`backgroundTasks`/`liveContextUsage`/`subagentRoster`/`actionablePromptIds`；
  - `projectStructuredItemToNativeChat`（`:91-123`）用 `WeakMap`（`projectedItems`）对每条 `AgentJournalRenderItem` 做不可变引用级缓存，避免长对话每次新增一个 token 就重算前几百条消息。
- **虚拟化 Transcript Slots 与 Codex 启动警告去重**（`native-chat-transcript-slots.ts:47-180`、`native-chat-startup-warning-slots.ts:11-56`）：
  - `buildNativeChatTranscriptSlots` 计算每个 slot 的 `estimatedHeight`、`workRun`、`receipt`、`folded`、`warningOccurrences`、`forkPoint`；
  - `createMessageSlotAppender` 自动拦截重复的 Codex `config.toml` 启动警告，累加首条的 `warningOccurrences`（在 `NativeChatCodexWarning.tsx:8-95` 中以 `×N` + `<details>` 展示），防止每轮重启刷屏。
- **高频卡片微工程**：
  - `NativeChatToolRun.tsx:46-180`：把连续工具调用聚合为一句自然语言摘要（`nativeChatToolRunSentence`），把子 Agent（`NativeChatSubagentRun`）、后台任务、`AskUserQuestion`、图片与 MCP App 分别渲染。
  - `NativeChatFoldedMailCard.tsx:48-180` & `src/shared/agent-session/view/messages/folded-mail-card.ts:16-160`：把编排系统爆发的连续 worker 邮件（`worker_done`、`merge_ready`、`decision_gate`）折叠为单行卡片，头像堆叠上限 `FOLDED_MAIL_ICON_LIMIT = 5` + `+N`。
  - `NativeChatAgentMessageRow.tsx:35-180`：用 `useLayoutEffect` + `Range.getBoundingClientRect()` + `ResizeObserver` + `MutationObserver` 做亚像素截断检测，仅当文字真的被截断或有 `more` 详情时才允许展开箭头点击。

---

## 6. 不变量与踩坑实录

1. **流式文字与状态行顺序不变量**：任何向 Native Chat 写入 `approval`/`tool-call`/`turn` 结束事件的路径，必须先 `coalescer.flushAll()`，否则 60ms 窗口里的尾部文字会跑到下一条卡片后面。
2. **Claude 环境变量污染**：必须在启动子进程前剥离继承的 `CLAUDE_CONFIG_DIR` 和被拒 API Key（`claude-stream-json-connection.ts`），否则用户多账号隔离会串号。
3. **Hook 沉默接管窗口**：如果某个 Agent 长时间思考且没有发心跳 Hook，超过 2 分钟后状态权会移交给 OSC 7501；写新 Agent Hook 插件时要确保在长工具调用期间维持有效状态或支持 OSC 7501。

---

## 7. 吃透自检题

1. **追问 1**：为什么 `Gemini CLI` 的适配只需要不到 70 行声明式配置，而 `Claude Code` 和 `Codex` 都有大量专属代码？

    ??? tip "展开参考答案与源码核对"
        Gemini CLI 直接遵循标准 ACP 协议，只需声明 `GEMINI_LAUNCH_SPEC` + `GEMINI_ACP_DIALECT`（`src/main/gemini/gemini-acp-launch-spec.ts:1-67`）；而 Claude Code 深度接入了 `@anthropic-ai/claude-agent-sdk` 的 stream-json 控制面与 POSIX `PreToolUse` 8s 阻塞决策（`src/main/claude/claude-stream-json-connection.ts:99-160`），Codex 则运行在专用 JSON-RPC App Server 上并带 TOML Hook Trust Hash 授权流（`src/main/codex/app-server/codex-app-server-client.ts:1-160`）。

2. **追问 2**：桌面和手机同时看到同一个工具审批弹窗并几乎同时点了「允许」，系统怎么保证不会重复下发给 Agent？

    ??? tip "展开参考答案与源码核对"
        `respondToStructuredAgentSessionPrompt` 对 Journal 中的 `pending` 项做 CAS 状态迁移（`'pending' -> 'resolved' | 'cancelled'`，写明 `resolvedBy`/`resolvedAt`），仅首个成功迁移的请求会回调 provider。见 `src/main/native-chat/agent-session-wire/host/structured-agent-session-host-mutation-wiring.ts:127-140` 与 `src/shared/agent-session/journal/agent-session-journal-types.ts:128-145`。

3. **追问 3**：当你在侧边栏看到一个 Agent 的圆点处于 `waiting`（等你），而另一个同组事件是 `done`，最终显示谁？判断逻辑在哪？

    ??? tip "展开参考答案与源码核对"
        显示 `waiting`。状态归并严格按照 `AGENT_LIST_STATUS_RANK`（`src/shared/agent-status/presentation/agent-list-status.ts:19-38`）排序，`waiting` (0) / `blocked` (1) / `permission` (2) 优先级最高。
