# 12 · 端到端核心链路实战追踪手册（5 条真实场景单步穿透）

> **本章吃透目标**：前 11 篇是「按模块纵切」，本章是「按场景横穿」——通过 5 条你在日常开发和排障中最常遇到的完整业务链路，把所有进程、协议、存储、UI 和治理脚本串成一张真正活的脑图。每一步都标明真实 `文件:行号`。

---

## 链路 1：双击图标冷启动 → 首窗亮屏 → 运行时与终端就绪

```text
[Step 1] Electron Main 零点启动
  src/main/index.ts:74-86,154-167
  ├─ 装 fatal signal / stdio sink / worker diag / native sha256
  ├─ Windows 清理标准句柄继承 (clearWindowsStdHandleInheritance)
  └─ 进入 runMainProcessPreflight() (src/main/startup/main-process-preflight.ts:96-335)
       ├─ Dev 路径重定向 -> <appData>/lany-dev (configure-process.ts:201-230)
       ├─ acquireSingleInstanceLock() + profileLock + profileStateAdmission (:227-254)
       ├─ setSecretStore(new ElectronSecretStore()) + captureBackendBootstrap() (:280-287)
       └─ 注册 lany:// 协议、open-url/open-file、懒加载 IPC 组 (lazy-setup-ipc-handlers.ts:74-132)

[Step 2] app.whenReady() 双核分叉
  src/main/startup/main-process-ready.ts:10-96
  ├─ 若 LANY_DESKTOP_CORE_OWNER === 'backend' (非 serve):
  │    └─ BackendSupervisor (backend-supervisor.ts:34-318) 用 MessageChannelMain
  │       拉起 backend-entry.js (utilityProcess.fork 或 Bun AOT lany-runtime)
  │       -> backend-runtime-host.ts:65 -> activateBackendRuntime() (core-runtime-activation.ts:47-341)
  └─ 若 LANY_DESKTOP_CORE_OWNER === 'main':
       └─ Main 内直接跑 initializeReadyFoundation() + initializeReadyRuntimeServices()

[Step 3] 统一运行时激活 (桌面 Backend 与 lanyd 共享)
  src/main/backend/core-runtime-activation.ts:47-341
  ├─ prepareBackendDaemon() -> 启动/热接管 Node Terminal Daemon (daemon-entry.ts:56)
  │    └─ 若已有旧 Daemon (protocol >= 69) -> trySameProtocolDaemonHandover() (daemon-live-handover.ts:75)
  │       经 Rust lany-terminal-host 4 MiB 缓冲无缝交接活跃 PTY
  ├─ 打开 Profile SQLite (profile-state-database.ts:46: quick_check + WAL + FULL + checkpoint_fullfsync)
  ├─ 实例化 LanyRuntimeService (shared-runtime-construction.ts:115)
  ├─ 启动 LanyRuntimeRpcServer (Unix Socket 0600 + WebSocket) -> 写 lany-runtime.json
  └─ 健康检查提交 -> rpc.openCommittedAdmission() + agentHookServer.openHeldIngress()

[Step 4] 渲染进程零闪烁首帧
  src/main/startup/main-window/main-window-controller.ts:64-305 (deferLoad: true)
  -> src/preload/index.ts:233-239 (contextBridge.exposeInMainWorld('api', api))
  -> src/renderer/src/main.tsx:43-60 (首帧前同步套用 windowMaterial + Lany 光学表面 + 缓存主题)
  -> src/renderer/src/App.tsx:95-285 (ChunkedSnapshotTable Store 水合 + subscribeRuntimeClientEvents)
  -> ready-to-show 之后才延迟创建系统托盘与注册 Skydive 全局快捷键
```

---

## 链路 2：新建 Worktree 并启动 Claude/Codex → 流式输出 + 状态圆点 + 审批

```text
[Step 1] 点击新建任务 -> 走统一 RPC 契约
  host-planned-agent-launch.ts:36-47
  -> callRuntimeRpc('worktree.create', params) (runtime-rpc-call.ts:56)
  -> Preload runtime:call -> Dispatcher 惰性加载 worktree.ts (lazy-rpc-method-groups.ts:199)
  -> Zod 校验 WorktreeCreate (worktree-create-params.ts:28-228)
  -> defineLayoutWriteMethod (layout-write-method.ts:21-47) 包装回复以同步 frameSeq

[Step 2] 极速 Worktree 物化
  worktree-add.ts:36-186
  ├─ 先试 consumePreparedWorktreeCreate() (预热池毫秒级命中)
  └─ 未命中则试 addWorktreeWithCowTemplate() (worktree-cow-add.ts:25)
       -> native/worktree-cow-clone/main.c:
          APFS clonefile / Linux FICLONE -> 8 线程修补 Git Index stat -> RENAME_EXCL 原子发布

[Step 3] Agent 双轨决策与拉起
  executeAgentLaunch() (agent-launch-execution.ts:56-200)
  -> decideAgentLaunchMode() (agent-launch-mode.ts:81-150)
  ├─ Structured 轨道:
  │    ├─ Claude -> claude-stream-json-connection.ts:99 (@anthropic-ai/claude-agent-sdk query)
  │    ├─ Codex  -> codex-app-server-client.ts:1 (JSON-RPC App Server + hook trust hash)
  │    └─ Gemini/OpenCode -> AcpStructuredSessionAdapter (acp-structured-session-adapter.ts:44)
  │    *(若遇确定性拒绝错误 -> 自动无感降级到 PTY 终端轨道)*
  └─ PTY 轨道:
       -> Daemon createOrAttach -> Rust lany-terminal-host Spawn (0x01) -> openpty/fork/exec

[Step 4] 流式渲染、状态灯与审批防双写
  ├─ Native Chat 流式文字:
  │    Provider stdout -> createAgentSessionDeltaCoalescer (60ms 窗口聚合, agent-session-delta-coalescer.ts:75)
  │    -> flushAll() 生命周期屏障 -> SubscriberLiveRow (textExtends 增量)
  │    -> 前端 reduceStructuredAgentSession -> WeakMap 记忆化投影 (structured-agent-session-projection.ts:91)
  │    -> buildNativeChatTranscriptSlots (虚拟化 Slot + Codex 重复警告折叠 ×N)
  ├─ 侧边栏圆点状态:
  │    AgentHookServer (HTTP loopback) 优先；若沉默 > 2 分钟则 hook-precedence.ts:8 让渡给 OSC 7501
  │    -> 按 AGENT_LIST_STATUS_RANK (waiting=0 > blocked=1 > permission=2 > ... > idle=10) 映射
  │    -> 前端组件仅通过 useAppStoreEntry('agentStatus', id) 局部更新那一行
  └─ 审批动作:
       点击「允许」-> respondToStructuredAgentSessionPrompt (CAS: pending -> resolved) -> 回调 provider
```

---

## 链路 3：出门在外用手机经 Cloud Relay 审批一次桌面工具调用

```text
[Step 1] 桌面产生审批请求 -> 触发云推送
  Desktop Native Chat 写入 pending approval 条目
  -> Desktop 用 X25519 24h Bearer Session 调 cloud/apps/push POST /v1/send (push-server.ts:258)
  -> DurablePushStore 落库 -> PushDispatcher:
     ├─ iOS: HTTP/2 APNs (priority 10 + apns-collapse-id)
     └─ Android: FCM v1 HIGH 优先级纯 data 消息 (Expo 本地渲染)

[Step 2] 手机点开通知 -> 连接选择与 E2EE 建链
  MobileEndpointSupervisor (mobile-endpoint-supervisor.ts:36)
  ├─ 若在外面 (无 LAN) -> 走 Cloud Relay 出站 WS:
  │    Mobile -> relay-ingress (TLS 终结 + 签 x-lany-ingress, proxy.ts:47)
  │    -> relay-edge WS /v1/connect/:hostId (index.ts:242)
  │    -> HostRelay DO 选最闲 SpliceRelay 槽位 -> 经桌面控制连接发 conn-open + connTicket
  │    -> 桌面开出站 WS /v1/host/data/:connId 到同一 SpliceRelay DO
  │    -> SpliceRelay (splice-relay.ts:39) 透明拼接双端帧 (不解密内层载荷)
  └─ Mobile 与 Desktop 用 react-native-libsodium 完成 E2EE v2 会话密钥派生 (mobile-paired-e2ee-primitives.ts:19)

[Step 3] 手机发出审批 RPC -> 桌面白名单 + CAS 落盘
  Mobile 发送 E2EE 加密 RPC 帧 -> SpliceRelay 透传 -> Desktop WebSocketTransport 解密
  -> RuntimeRpcDeviceDispatch (校验 MOBILE_RPC_METHOD_ALLOWLIST 白名单!)
  -> RpcDispatcher -> respondToStructuredAgentSessionPrompt (CAS 防与桌面端重入)
  -> 写 Journal v4 -> 回调 Agent 继续执行 -> 新流式输出经同一条加密通道回传手机屏幕
```

---

## 链路 4：外部 GitHub/飞书事件或 Cron 唤醒 Bot → 执行 → 静默或写记忆

```text
[Step 1] 触发进入桌面
  ├─ 云端 Webhook (GitHub 21 种事件 / Slack / Linear):
  │    cloud/apps/connector-wake POST /__admin/wake (50 并发 fan-out)
  │    -> ConnectorHost DO 下发无内容唤醒帧 -> 桌面 ConnectorCloud 主动拉取投递
  │    -> dispatchDelivery() (connector-deliveries.ts:99) -> runtime.runAutomationForEvent()
  ├─ 本地 IM (飞书 / Telegram / iMessage):
  │    LarkRouter / TelegramRouter / iMessage selfchat-engine (HMAC 回声防环)
  │    -> LocalConnectorAdmission (owner / member / group 白名单 + 1h 冷却)
  └─ 定时调度:
       AutomationService 60s Tick (automation-service.ts:46) -> 确定性 spread 错峰 -> runDueAutomations()

[Step 2] 串行去重与执行
  admitEvent() (automation-trigger-runs.ts:172):
  ├─ ctx.inLane 按 automationId 串行
  ├─ 按 event.key 去重，按 event.subject 折叠风暴
  └─ 在 ~/.lany/bots/<folder> (加载 SOUL.md + 前 200 行 MEMORY.md) 执行 Bot Turn

[Step 3] 结果沉淀
  ├─ 若输出命中 NO_REPLY (bot-quiet-result.ts:4): 静默收口，零打扰
  ├─ 若更新记忆: BotMemoryRecord (bot-memory-record.ts:76) 串行执行 CAS replaceText (最多 3 次)
  │    + 用 256 条 removedAt 墓碑拦截已遗忘事实复活 + 追加 ' · from: ' 溯源标签
  └─ Run History: createAutomationRunWriter() -> flushPendingOrThrowAsync() 强落盘后 publish UI
```

---

## 链路 5：你修改一个核心功能 → 本地验证 → 安全过 CI 发版

```text
[Step 1] 编码期红线自查 (先看 AGENTS.md)
  ├─ 改 Runtime/Backend/NativeChat? -> 绝不直接或间接 import 'electron'
  ├─ 改 Renderer 组件订阅? -> 只用 useAppStoreKey / useAppStoreEntry / useAppStoreFields
  ├─ 改样式? -> 走 lany-surface-tokens.css / 主题变量，不写死 raw color
  ├─ 新增 RPC 方法? -> 同步改 rpc-contract + lazy group + pnpm run generate:rpc-params-catalog
  └─ 控制单文件行数 (ts <= 300 / tsx <= 400)，不新增同步阻塞 IO

[Step 2] 本地快速验证 (严禁裸 tsc!)
  ├─ 类型检查: pnpm tc:node / pnpm tc:web / pnpm tc:cli
  ├─ 精准单测: LANY_BACKGROUND_LAUNCH=1 pnpm test <path/to/file.test.ts> --maxWorkers=2
  └─ 推送前必跑: pnpm check:changed (自动跑受影响的 lint / ast-grep / ratchets)

[Step 3] 构建与多端发版
  ├─ 桌面打包预检: pnpm run build:electron-vite (run-electron-vite-build.mjs 校验 preload/无测试后门/启动图)
  ├─ 原生模块安全编: ensure-native-runtime.mjs (scratch 临时编译 + 子进程验活 + 原子发布)
  ├─ Bun AOT 单文件: pnpm run build:desktop:bun-aot (build-desktop-bun-aot-runtime.mjs)
  └─ CI 发布: pr.yml (32 分片单测 + ratchets) -> release-cut.yml / desktop-release.yml (含 macOS 公证、Windows 签名、Android 侧载 APK)
```
