# 02 · 统一运行时核心与 RPC 协议总线

> **本章吃透目标**：看清 `LanyRuntimeService` 是如何把 35+ 领域能力拼装成「大脑」的；掌握统一 RPC 总线（864 个方法文件）的契约生成、惰性加载、准入安全围栏、Feature Readiness 门控、Streaming 推送以及一条 `worktree.create` 请求从按钮点击到落盘返回的完整穿越链。

---

## 1. 核心工程问题（Why）

Lany 面临 5 种完全不同的调用方：**桌面 Renderer（IPC / MessagePort）、本地 CLI（Unix Socket / Named Pipe）、手机 App（WebSocket + E2EE）、浏览器 Web 客户端（WebSocket）、以及同机/跨机 Agent 编排调用者**。
如果为每端各写一套接口，很快会出现 3 种灾难：
1. 语义分裂：桌面建 worktree 做了的事，CLI 或手机端漏做；
2. 800+ 方法冷启动爆炸：启动时把所有领域 handler 全部 `import` 进来，启动耗时直接翻倍；
3. 安全边界失控：手机端、受限 Bot 分享设备、或旧版本 CLI 越权调用高危方法，或把未完成布局提交的中间态读走。

解法是：**单一 `LanyRuntimeService` + 强生成 Zod 契约 + 前缀分组惰性 `RpcDispatcher` + 统一安全边界 `LanyRuntimeRpcServer`**。

---

## 2. `LanyRuntimeService`：分层继承与依赖注入装配

`LanyRuntimeService`（`src/main/runtime/lany-runtime.ts:67`）并非一个 2 万行的上帝文件，而是通过**纵向单继承链 + 构造期原型混入（Command Surface）+ 外部依赖端口注入（Host Ports）**三管齐下拆分的（受 `max-lines` 棘轮约束）：

### 2.1 继承装配链（自底向上溯源）
1. **底层契约与基础状态**：
   - `RuntimeAgentStatusReadContract` → `RuntimeConstructionServices`（`src/main/runtime/construction/runtime-construction-services.ts:51`）→ `RuntimeBotConstructionHooks`（`runtime-bot-construction-hooks.ts:13`）
   - `LanyRuntimeWithRuntimeId`（`runtime-identity-state.ts:81`）：持有 `runtimeId = randomUUID()`、`startedAt`、`store`、`clientSettings`、`automation`、`artifacts: RuntimeArtifactController`、`orchestrationEnvironmentTransport`
   - `LanyRuntimeWithStopRequestedPtyIds`（`runtime-service-state.ts:49`）：持有 `terminalAgentPresence`、`notifier`、`clientEvents: RuntimeClientEventBus`、`worktreeLifecycleEvents`、`agentBrowserBridge`、`offscreenBrowserBackend`
2. **领域命令与状态层**：
   - `LanyRuntimeAgentStatusSources` → `LanyRuntimeWithPreservedBranchCleanup` → `LanyRuntimeWithFileCommands` → `LanyRuntimeWithRepositoryCommands` → `LanyRuntimeWithTerminalWorkerRestartResume` → `LanyRuntimeWithAgentTransitions` → `LanyRuntimeWithAgentQuestions` → `LanyRuntimeWithRelayHostNotices` → `LanyRuntimeWithBotTeamShare` → `LanyRuntimeWithBots` → `LanyRuntimeWithBotSessionHost`
   - `LanyRuntimeWithStateFields`（`src/main/runtime/construction/runtime-construction.ts:65,144-314`）：**真正的核心构造器**。接收 `(store: RuntimeStore | null, stats?: StatsCollector, deps?: RuntimeConstructionDependencies)`（`runtime-construction-dependencies.ts:32-128`），在构造期安装 7 组命令表面（`installRuntimeFileCommandSurface`、`Git`、`Repository`、`Review`、`Service`、`Skill`、`edgeCommands.surface`，`:154-231`），创建 `RuntimeClientSettingsController`、`RuntimeAutomationController`、`LazyRuntimeOrchestrationFederation`（`:232-246`），并绑定外部宿主回调（PTY provider、agent hooks/status、Codex/Claude 认证准备、`agentSessionClaimSigner`，`:247-307`）。
3. **窗口所有权与顶层汇总**：
   - `LanyRuntimeWithClosedTabReopen` → `LanyRuntimeWithWindowOwnership`（`src/main/runtime/window-ownership/lany-runtime-window-ownership.ts:41-67`）：管理 `windowOwnership`、`remoteServerLayouts`、`splitWorkspaces`、`pendingCreatedWorktrees`、`layoutReadyWindowCounts`。
   - `LanyRuntimeService`（`src/main/runtime/lany-runtime.ts:67-364`）：合并 `RuntimeLinearCommandSurface`（`:356,364`），挂载 `sidebarFacts`、`pairedServerRows`、`repoIconDataUrls`、`workspaceRows`、`sidebarInputsFeed`、`references`、`structuredAgentAvailability`、`workspaceLayoutStream`（`:116-296`），并在构造器中串联目录失效器、视图发布器、Bot 宿主钩子与 PR 自动刷新节拍（`:191-220`）。

---

## 3. 共享 RPC 契约与编译期 Catalog 生成

为了保证服务端校验与所有客户端类型定义**永远不漂移**，Lany 建了一条「源码即契约 → 打包提取身份 → 生成类型目录」的自动化管线：

1. **Zod v4 惰性原语**（`src/shared/rpc-contract/rpc-param-primitives.ts:10-113`）：
   - 通过 `lazyZodSchema` 定义 `OptionalFiniteNumber`、`OptionalPositiveInt`、`OptionalString`、`TriStateLinkedIssue`、`BrowserTarget`、`requiredString` 等，避免冷启动一次性构造成百上千个 Zod schema 对象。
2. **契约目录生成器**（`config/scripts/plugin-authoring/rpc-catalog/generate-rpc-params-catalog.mjs`）：
   - 读取 `ALL_RPC_METHODS`（`src/main/runtime/rpc/methods/rpc-method-registry.ts`，`:21,75-97`）和所有 `src/shared/rpc-contract/**` schema 模块；
   - 通过单次 `esbuild.buildSync`（`:88-98`）将注册表和 schema 模块打包到同一模块图里，用对象引用相等 `index.get(method.params)`（`:104-118`）精确反查每个 RPC 方法对应的导出 schema 符号；
   - 经 `oxfmt` 格式化输出 `src/shared/rpc-contract/rpc-params-catalog.generated.ts`，导出 `RPC_PARAMS_BY_METHOD`、`RpcMethodName`、`RpcParams<Method>`（`:2649-2675`）。
3. **仅类型导入的客户端发送类型**（`src/shared/rpc-contract/rpc-send-params.ts:1-54`）：
   - 推导 `RpcSendParams<Method>`（`:50-53`）——利用 Zod 内部 `_zod.optin` 标记（`SendOptionalSchema`，`:11`），让客户端**仅做 `import type`**，绝不在渲染层/CLI 侧引入运行期 Zod schema 代码与 transform 副作用。

---

## 4. `RpcDispatcher` 与安全准入管线

`RpcDispatcher`（`src/main/runtime/rpc/dispatcher.ts:47-313`）是所有 RPC 请求（无论来自桌面 IPC、Unix Socket 还是 WebSocket）的唯一裁决中枢。

```mermaid
flowchart TD
    Req["RpcRequest<br/>{ id, authToken, method, params, orchestration* }"] --> Trace["traceTrackedRpcCall()"]
    Trace --> Lazy["LazyRpcMethodLoader<br/>按前缀动态 import() 对应方法组"]
    Lazy --> Admit["admitRpcRequest() (rpc-request-admission-prologue.ts:51-235)<br/>1. callerScope 权限校验<br/>2. runtimeSourceFence 来源围栏<br/>3. managedAuthRpcFence 托管认证门<br/>4. orchestrationMigrationFence 编排迁移门<br/>5. Orchestration Peer / Worker 身份恢复<br/>6. Zod parseRpcRequestParams 强校验<br/>7. Bot Share / Teammate 准入"]
    Admit --> Ready["rpcMethodFeatureWait()<br/>等待 lanyd 4 大特性就绪 (上限 10s)"]
    Ready --> Branch{"method.stream?"}
    Branch -- "Unary" --> Route["invokeUnary() (dispatcher.ts:193-307)<br/>Browser Bridge / Legacy / RemoteOwned 路由<br/>+ runWithMutationReceipt + afterRequestWrites"]
    Branch -- "Streaming" --> Stream["dispatchStreamingObjects() (dispatcher.ts:110-175)<br/>StreamingFeatureEmitter 持续 emit 帧"]
    Route --> Res["RpcResponse<br/>{ id, ok, result | error, _meta: { runtimeId } }"]
```

### 关键机制逐项溯源
- **方法定义与强制编排检查**（`src/main/runtime/rpc/core.ts:88-378`）：
  - `defineMethod`（`:266-284`）声明一元方法，`defineStreamingMethod`（`:287-304`）声明流式方法；
  - `buildRegistry(methods)`（`:365-378`）强制校验方法名唯一，且**所有 `orchestration.*` 方法必须显式声明编排访问检查（`runsOrchestrationAccessCheck`）**，防止漏鉴权。
- **864 个方法文件的惰性分组加载**（`src/main/runtime/rpc/dispatcher.ts:47-63`、`src/main/runtime/rpc/methods/lazy-rpc-method-groups.ts`）：
  - 启动时不静态加载 864 个 `.ts`（含 210 个测试）方法文件，而是由 `LazyRpcMethodLoader` 按方法名前缀（如 `'worktree.'` 位于 `lazy-rpc-method-groups.ts:199`）在首次调用时按组 `import()`。
- **`LanydFeatureReadiness` 特性就绪门控**（`src/main/runtime/rpc/startup/lanyd-readiness.ts:8-100`）：
  - 定义 4 个启动期异步就绪特性：`accounts`、`sessionSearch`、`orchestration`、`unshownPlacement`（`:8-15`）；
  - 桌面端默认全开；`lanyd` / `activateBackendRuntime` 调用 `installLanydFeatureReadiness()`（`:65-68`）先关闭，各阶段完成时再逐项打开；
  - 若早期请求命中未就绪特性，`rpcMethodFeatureWait`（`:88-100`）最多阻塞等待 `LANYD_FEATURE_WAIT_MS = 10_000` ms，超时则抛 `runtime_unavailable` 而非返回脏数据。
- **布局写提交同步（`defineLayoutWriteMethod`）**（`src/main/runtime/rpc/layout-write-method.ts:21-47`）：
  - 凡修改工作区/Tab 布局的 RPC 方法（如 `worktree.create`）标记 `answersLayoutWrite: true`，在 `ctx.runtime.answerLayoutWrite(...)` 中等待 `WorkspaceLayoutStream.replyAfterCommit(...)`（`lany-runtime-window-ownership.ts:333-334`）落定后携带单调 `frameSeq` 返回（对 Agent 调用者剥离），防止 UI 收到旧布局快照覆盖新操作。

---

## 5. `LanyRuntimeRpcServer`：双传输与安全边界

`LanyRuntimeRpcServer`（`src/main/runtime/rpc/server/runtime-rpc.ts:20-130`）继承了 11 层职责单一的基类（`RuntimeRpcState` → `BinaryRouting` → `RequestAdmission` → `MobileDevices` → `BotShareDevices` → `DeviceDispatch` → `WebSocketDispatch` → `Lifecycle` → `NetworkExposure` → `Pairing` → `BotShareOffers` → `MobilePairing`），作为 CLI 与外部设备的**唯一安全边界**：

1. **本地传输 `UnixSocketTransport`**（`src/main/runtime/rpc/transports/unix-socket-transport.ts:11-41,118`、`runtime-rpc-lifecycle.ts:46-98`）：
   - 监听 `0600` 权限 Unix Socket / Windows Named Pipe；
   - 连接数上限 `MAX_RUNTIME_RPC_CONNECTIONS = 32 + AGENT_WAIT_LONG_POLL_CAP`（`:16`），单连接空闲 30s 自动断开但在请求分发期间挂起超时计时（`:11,118`）；
   - 每条消息必须携带与 `lany-runtime.json` 匹配的 `authToken`，经 `RuntimeRpcRequestAdmission.handleMessage`（`runtime-rpc-request-admission.ts:25-70`）交由 `dispatcher.dispatch()`。
2. **远端/移动端传输 `WebSocketTransport`**（`runtime-rpc-lifecycle.ts:99-145`）：
   - 开启 `enableWebSocket` 时挂载 `MobileSocketWiring`（每设备鉴权 + E2EE），经 `RuntimeRpcWebSocketDispatch.handleWebSocketMessage` → 若目标为远端 `executionHost` 则走 `relayMobileRequest` 转发，否则经 `RuntimeRpcDeviceDispatch.dispatchForDevice`（`runtime-rpc-device-dispatch.ts:144-250`）执行流式或一元分发。
3. **移动端方法白名单**（`src/main/runtime/rpc/server/runtime-rpc-mobile-method-allowlist.ts:4`、`runtime-rpc-mobile-method-routing.ts:13`）：
   - `MOBILE_RPC_METHOD_ALLOWLIST = new Set(MOBILE_RPC_METHOD_ROUTES.keys())`——采用**默认拒绝（Default Deny）**策略，任何未在 `MOBILE_RPC_METHOD_ROUTES` 中显式声明路由模式（`'execution-host' | 'paired-desktop' | 'default-scope-host'`）的方法，手机端一律不可调用。
4. **生命周期围栏**（`runtime-rpc.ts:60-129`）：
   - 启动时可开启 `fenceUntilCommitted`，待健康检查通过才 `openCommittedAdmission()`（`:70-76`）；
   - 空闲准备停机前调用 `fenceForIdleStop()`（`:79-86`）拒绝新流量，通过 `readClientActivity()` 确认无活跃客户端后有序 `stop()`。

---

## 6. 实战全链路溯源：一条 `worktree.create` 如何穿越 7 层

```text
[1] 共享契约
    src/shared/rpc-contract/workspaces/worktree-create-params.ts:28-228 (WorktreeCreate Zod schema)
    └─ generate-rpc-params-catalog.mjs -> rpc-params-catalog.generated.ts ('worktree.create')

[2] 渲染层发起
    src/renderer/src/store/slices/worktrees/create/host-planned-agent-launch.ts:36-47
    └─ callRuntimeRpc(..., 'worktree.create', params)
       └─ src/renderer/src/runtime/rpc/calls/runtime-rpc-call.ts:56-63,241-247
          └─ window.api.runtime.call({ method: 'worktree.create', params })

[3] Preload 沙箱桥
    src/preload/index.ts:212 -> src/preload/api/runtime/runtime-bridge.ts:23-27
    └─ ipcRenderer.invoke('runtime:call', args)

[4] Electron Main 宿主分流（双核接缝）
    ├─ LANY_DESKTOP_CORE_OWNER === 'main':
    │    src/main/ipc/runtime.ts:147-180 (校验 senderFrame === mainFrame + 窗口归因) -> dispatcher.dispatch(...)
    └─ LANY_DESKTOP_CORE_OWNER === 'backend':
         src/main/ipc/runtime-client/backend-runtime-forwarding.ts:117-137
         └─ BackendSupervisor.callRuntimeControl() (MessageChannelMain / BackendPortRpc)
            └─ src/main/backend/backend-runtime-host.ts:231-249 -> dispatcher.dispatch(...)

[5] Dispatcher 惰性加载 + 准入 + 特性门
    src/main/runtime/rpc/dispatcher.ts:64-108
    ├─ LazyRpcMethodLoader 匹配前缀 'worktree.' (lazy-rpc-method-groups.ts:199)
    │  └─ 动态 import src/main/runtime/rpc/methods/workspaces/worktree.ts
    ├─ admitRpcRequest() (rpc-request-admission-prologue.ts:51-116):
    │  检查 notShared('workspace') + 围栏 + WorktreeCreate Zod 校验
    └─ rpcMethodFeatureWait() 等待依赖特性就绪

[6] Handler 执行与布局写提交围栏
    src/main/runtime/rpc/layout-write-method.ts:21-47 (defineLayoutWriteMethod)
    └─ ctx.runtime.answerLayoutWrite() -> WorkspaceLayoutStream.replyAfterCommit()
       └─ src/main/runtime/rpc/methods/workspaces/worktree.ts:116-168:
          context.runtime.dedupeWorktreeCreate(...) -> createWorktreeWithStartupAgent(...)
          返回 { ...result, catalogVersion, agentTerminalHandle }

[7] 原路回传
    dispatcher.ts:99 -> successResponse(id, { runtimeId }, result)
    -> BackendPortRpc (如有) -> ipcRenderer Promise -> runtime-rpc-call.ts:62 解包 .result
```

---

## 7. 不变量与踩坑实录

1. **新增一个 RPC 方法的完整五件套**：
   - ① 在 `src/shared/rpc-contract/` 定义参数 schema；
   - ② 在 `src/main/runtime/rpc/methods/<domain>/` 编写方法并挂入对应 lazy group；
   - ③ 运行 `pnpm run generate:rpc-params-catalog` 更新 `rpc-params-catalog.generated.ts`（CI 用 `verify:rpc-params-catalog` 强校验）；
   - ④ 若需对手机开放，必须显式加入 `runtime-rpc-mobile-method-routing.ts`（默认拒绝）；
   - ⑤ 若会改动工作区/Tab 布局，必须用 `defineLayoutWriteMethod` 包装以同步 `frameSeq`。
2. **禁止客户端直接导入 Zod schema 值**：客户端必须只用 `RpcSendParams<Method>`（`import type`），否则会把服务端 Zod 校验与 transform 逻辑拖进前端包体。

---

## 8. 吃透自检题

1. **追问 1**：`generate-rpc-params-catalog.mjs` 为什么要先用 `esbuild.buildSync` 把注册表和 schema 打包一次再建索引，而不是直接正则解析 TypeScript？

    ??? tip "展开参考答案与源码核对"
        打进同一个内存 bundle 后可直接利用 JS 对象引用相等 `index.get(method.params)` 精确反查导出符号，哪怕 schema 经过重导出、别名或组合也 100% 零误差。见 `config/scripts/plugin-authoring/rpc-catalog/generate-rpc-params-catalog.mjs:88-118`。

2. **追问 2**：如果手机 App 调用一个不在 `MOBILE_RPC_METHOD_ALLOWLIST` 里的桌面方法，会在哪一层被拦下？

    ??? tip "展开参考答案与源码核对"
        在 `LanyRuntimeRpcServer` 的设备分发层（`src/main/runtime/rpc/server/runtime-rpc-device-dispatch.ts:144-250`）对照 `MOBILE_RPC_METHOD_ALLOWLIST`（`src/main/runtime/rpc/server/runtime-rpc-mobile-method-allowlist.ts:4`）默认拒绝。

3. **追问 3**：`worktree.create` 为什么要在 `invokeUnary` 中跳过默认的 `afterRequestWrites` 而改用 `defineLayoutWriteMethod`？

    ??? tip "展开参考答案与源码核对"
        `defineLayoutWriteMethod` 通过 `ctx.runtime.answerLayoutWrite()` 等待 `WorkspaceLayoutStream.replyAfterCommit()` 提交完毕并附带单调递增的 `frameSeq`，避免前后端布局快照顺序错位。见 `src/main/runtime/rpc/dispatcher.ts:193-307` 与 `src/main/runtime/rpc/layout-write-method.ts:21-47`。
