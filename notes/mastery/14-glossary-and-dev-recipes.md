# 14 · 核心符号辞典、二次开发配方与排错速查

> **本章吃透目标**：把前面 13 篇的知识压缩成日常开发时「手边随时可翻的工具手册」——包含 **核心符号/常量速查辞典**、**8 大高频二次开发改造配方（精确到改动文件清单）** 与 **常见构建/运行排错矩阵**。

---

## 1. 全仓核心符号与常量速查辞典

| 符号 / 常量 | 所属层 | 一句话精确含义 | 源码溯源 |
|---|---|---|---|
| `LANY_DESKTOP_CORE_OWNER` | Main / Backend | 切换桌面运行时核心归属 `'main' \| 'backend'` 的总开关 | `src/shared/backend/desktop-core-owner-switch.ts:22-28` |
| `activateBackendRuntime` | Backend / `lanyd` | 桌面 Backend 与无头 `lanyd` 共用的唯一核心激活入口 | `src/main/backend/core-runtime-activation.ts:47-341` |
| `BackendSupervisor` | Main | 监管 Backend Utility Process / Bun AOT 子进程、30s 卡死探测与 5 分钟 3 次指数退避重启 | `src/main/backend-desktop/backend-supervisor.ts:34-318` |
| `BackendDocumentPortBroker` | Main | 给受信任 Renderer 直接下发连通 Backend 的 `MessageChannelMain` 零跳端口 | `src/main/backend-desktop/backend-document-port-broker.ts:62-289` |
| `registerLazyIpcHandleGroup` | Main IPC | 启动同步占坑、首次调用动态 `import()` 且合并并发冷调用的 IPC 注册器 | `src/main/ipc/lazy-ipc-handle-group.ts:13-61` |
| `LanyRuntimeService` | Runtime Core | 组合 35+ 领域服务的运行时大脑（严格 Electron-free） | `src/main/runtime/lany-runtime.ts:67-364` |
| `RpcDispatcher` | RPC Bus | 864 方法文件的统一分发器：惰性加载 → `admitRpcRequest` → `rpcMethodFeatureWait` → 执行 | `src/main/runtime/rpc/dispatcher.ts:47-313` |
| `defineLayoutWriteMethod` | RPC Bus | 包装写布局的 RPC，确保回复等待 `WorkspaceLayoutStream` 提交并附带 `frameSeq` | `src/main/runtime/rpc/layout-write-method.ts:21-47` |
| `MOBILE_RPC_METHOD_ALLOWLIST` | RPC 安全边界 | 手机端可调用 RPC 方法的默认拒绝白名单 | `src/main/runtime/rpc/server/runtime-rpc-mobile-method-allowlist.ts:4` |
| `RpcSendParams<Method>` | Shared Contract | 客户端纯 `import type` 使用的发送参数类型（零 Zod 运行期开销） | `src/shared/rpc-contract/rpc-send-params.ts:50-53` |
| `PROTOCOL_VERSION = 74` | Terminal Daemon | Node Terminal Daemon 当前协议版本（`>= 69` 支持 Rust PTY 热交接） | `src/main/daemon/protocol/daemon-protocol-version.ts:36-37` |
| `binary-v1` | Daemon Transport | 5 字节头二进制终端流帧，规避 PTY 原始字节的 JSON 转义开销 | `src/main/daemon/transport/framing/daemon-stream-binary-framing.ts:12-108` |
| `pty-bridge-v1` | Rust PTY Host | Node ↔ Rust 线协议（`0x01` 命令 / `0x02` 写 / `0x03` 围栏写 / `0x81` 事件 / `0x82` 数据） | `native/lany-terminal-host/src/wire.rs:4-110` |
| `trySameProtocolDaemonHandover` | Terminal Daemon | 跨升级热交接编排器：冻结 Rust 4 MiB 缓冲 → 新 Daemon 接管 → 原子切 socket | `src/main/daemon/launch/daemon-live-handover.ts:75-248` |
| `useTerminalParkingPass` | Renderer Terminal | 切走工作区前抓取 xterm scrollback 快照再卸载 DOM 省内存 | `src/renderer/src/components/terminal/workspace-mounting/use-terminal-parking-pass.ts:27-199` |
| `decideAgentLaunchMode` | Agent Launch | 决定走 `'structured'` (Native Chat) 还是 `'terminal'` (PTY) 并支持失败降级 | `src/main/agent-launch/agent-launch-mode.ts:81-150` |
| `AGENT_LIST_STATUS_RANK` | Agent Status | 11 态侧边栏圆点严重度排序（`waiting=0` 至 `idle=10`） | `src/shared/agent-status/presentation/agent-list-status.ts:19-32` |
| `HOOK_SILENCE_BEFORE_PROGRAM_STATUS_FALLBACK_MS` | Agent Hooks | Hook 沉默 2 分钟后向 OSC 7501 让渡状态决定权的阈值 | `src/main/agent-hooks/server/program-status/hook-precedence.ts:8` |
| `AgentSessionLease` | Native Chat | 通过单调 `runtimeFence` 保证同一 provider 会话的单写者租约 | `src/shared/agent-session/lifecycle/agent-session-record.ts:99-121` |
| `AGENT_SESSION_DELTA_COALESCE_MS = 60` | Native Chat | 流式文本 60ms 聚合窗口（关键事件前必须 `flushAll()`） | `src/main/native-chat/agent-session-wire/publication/subscribers/agent-session-delta-coalescer.ts:4-12` |
| `cmd_clone_worktree` | Native CoW | C 原生 APFS `clonefile` / Linux `FICLONE` + 8 线程 Git Index Stat 修补 | `native/worktree-cow-clone/main.c:1312-1410` |
| `ExecutionHostId` | Execution Host | `'local' \| 'ssh:*' \| 'runtime:*' \| 'runtime:unresolved-owner'` | `src/shared/execution-host/execution-host.ts:5-9,192` |
| `BOT_MEMORY_INDEX_LINE_CAP = 200` | Resident Bots | `MEMORY.md` 会话启动加载行上限（搭配 `REMOVALS_KEPT = 256` 墓碑防复活） | `src/shared/bot-memory-lines.ts:8`、`src/main/bots/bot-memory-record.ts:28` |
| `BOT_QUIET_MARKER = 'NO_REPLY'` | Automations | 巡检无事发生时的静默吞没标记（流式前缀由 `isGrowingMarker` 挂起） | `src/shared/bot-quiet-result.ts:4,94-97` |
| `AtomicSnapshotWriter` | Persistence | 合并异步写 + 退出同步写世代围栏 + Windows 重试原子重命名 | `src/main/persistence/atomic-snapshot-writer.ts:22-214` |
| `PROFILE_STATE_DATABASE_SCHEMA_VERSION = 3` | Persistence | SQLite Profile 权威库当前版本（WAL + FULL + `checkpoint_fullfsync` + v3 拆表） | `src/main/persistence/profile-state/database/profile-state-database-schema.ts:8-73` |
| `ProtectedSecretPersistence` | Security | OS 钥匙串不可用时 `retainSealed` 保留原密文块，防保存清空密码 | `src/main/credentials/protected-secret-persistence.ts:41-200` |
| `ChunkedSnapshotTable` | Renderer Store | 32 槽分块 Copy-on-Write 状态表，避免 1,400+ 键 V8 字典浅拷贝 | `src/renderer/src/store/chunked-snapshot.ts:48-115` |
| `useAppStoreEntry` | Renderer Store | 订阅 Record 字典单项，经 `subscribeRecordEntry` 仅在该 `id` 变化时重绘 | `src/renderer/src/store/use-app-store-keys.ts:42-191` |
| `assessDiveActionRisk` | Skydive | 动作风险分级：`payment`/`delete`/`system` 强制 `requiresPhysicalClick: true` | `src/shared/skydive/skydive-safety.ts:32-74` |
| `RuntimeSourceFence` | CLI | 终端内 CLI 校验 `hostDescriptor.installationId` 防止误发到隔壁 Profile | `src/cli/runtime/connection/runtime-source-fence.ts:40-87` |
| `MobileEndpointHysteresis` | Mobile Transport | LAN/Relay 切换防抖状态机（60s 驻留 / 3 次探测 / 新网 2 次特赦 / 60s 冷却） | `mobile/src/transport/connection/mobile-endpoint-hysteresis.ts:1-136` |
| `run-ratchets.mjs` | Governance | 自动发现并并行跑全仓 `check-*-ratchet(s).mjs` 棘轮门禁 | `config/scripts/static-analysis/ratchet-runner/run-ratchets.mjs:11-128` |

---

## 2. 八大高频二次开发改造配方（How-To Recipes）

### 配方 1：接入一个新的通用 ACP Coding Agent
1. **声明 Launch Spec**：仿照 `src/main/gemini/gemini-acp-launch-spec.ts:1-67` 定义命令行参数、最低版本、账号目录绑定（`directoryAccountBinding`）与登录链接解析。
2. **添加 ACP 方言**（如有差异）：在 `src/main/acp/acp-dialects/` 新增 `<agent>-dialect.ts` 处理其特有工具/事件格式。
3. **注册到结构化定义与注册表**：经 `acpStructuredAgentDefinition()`（`src/main/acp/session/acp-structured-agent-definitions.ts:20-66`）接入 `StructuredAgentRegistry`（`src/main/native-chat/agent-session-wire/providers/structured-agent-registry.ts:30-74`）。
4. **若支持 MCP 镜像**：按需更新 `src/shared/mcp-servers/mcp-servers.ts:46-65` 中的 `MCP_SERVER_AGENTS` / `MCP_FILE_AGENTS`。
5. **验收**：`pnpm tc:node` + `pnpm run check:runtime-electron-ratchet`（确保零 `electron` 导入）。

### 配方 2：新增一个强类型 RPC 方法（并可选对手机开放）
1. **写参数 Schema**：在 `src/shared/rpc-contract/<domain>/` 使用 `src/shared/rpc-contract/rpc-param-primitives.ts` 的惰性 Zod 原语定义入参。
2. **写服务端方法**：在 `src/main/runtime/rpc/methods/<domain>/` 用 `defineMethod` / `defineStreamingMethod`（写布局时必须用 `defineLayoutWriteMethod`）实现，并挂入 `src/main/runtime/rpc/methods/lazy-rpc-method-groups.ts` 对应前缀组。
3. **生成契约目录**：运行 `pnpm run generate:rpc-params-catalog` 更新 `src/shared/rpc-contract/rpc-params-catalog.generated.ts`。
4. **手机白名单（按需）**：若手机端要调用，必须在 `src/main/runtime/rpc/server/runtime-rpc-mobile-method-routing.ts` 显式登记路由策略。
5. **前端调用**：仅 `import type` 使用 `RpcSendParams<'your.method'>`，走 `callRuntimeRpc`（`src/renderer/src/runtime/rpc/calls/runtime-rpc-call.ts:56`）。

### 配方 3：安全新增 Renderer 状态字段与组件订阅
1. 在 `src/renderer/src/store/` 对应 slice 增加字段，并在 `src/renderer/src/store/index.ts` 组合；切勿直接在业务组件写布局状态（受 `check-layout-writer-ratchets.mjs` 约束）。
2. 组件读取单字段用 `useAppStoreKey('field')`，读多字段用 `useAppStoreFields(['a', 'b'], selector)`，读字典项用 `useAppStoreEntry('mapField', id)`。
3. 若需落盘保存 UI 偏好，接入 `usePersistedUIWriter`（`src/renderer/src/app-shell/storage/use-persisted-ui-writer.ts:31-244`），自动享受 150ms 防抖与世代防覆盖。

### 配方 4：新增一套 v8 光学表面或强调色
1. 在 `src/renderer/src/lib/lany-prism-presets.ts:1-61` 注册新 surface 或 accent 枚举值。
2. 在 `src/renderer/src/assets/lany-optics.css` 定义对应 `[data-lany-surface="..."]` 的 `--background`/`--card`/`--worktree-sidebar`/`--lany-prism-glass` 变量。
3. 若需微调弹窗/设置画布层次，同步调整 `src/renderer/src/assets/lany-surface-tokens.css:14-142` 的 5 层语义变量（严禁在 `.tsx` 中写死十六进制色值，否则 `config/oxlint-design-system.json` 报错）。
4. 在 `src/renderer/src/components/lany/LanyAppearanceStudioSection.tsx:31-150` 暴露切换卡片。

### 配方 5：新增一个内置 Agent Skill
1. 在 `skills/<skill-name>/SKILL.md` 编写规范全文指南（含标准 YAML frontmatter）。
2. 在 `config/scripts/skills/bundle-generation/generate-bundled-skill-guides.mjs` 的 `CANONICAL_GUIDE_NAMES` 注册。
3. 运行 `pnpm run generate:bundled-skill-guides` 与 `pnpm run generate:skill-bundle-manifest` 生成 Thin Stub 投影、更新 `current-manifest.json` 并追加 `released-digests.json`。
4. 验收：`pnpm run verify:bundled-skill-guides && pnpm run verify:skill-bundle-manifest`。

### 配方 6：新增一个后台 Worker 线程（避免阻塞主线程）
1. 在 `src/main/worker-threads/worker-thread-roles.ts:2-40` 注册新的 `WorkerThreadRole`。
2. 编写 `<name>-worker-entry.ts`，并在 `config/build-plugins/main-build-entry-points.ts:6-127` 注册编译入口。
3. 若需打进 Bun AOT 单文件二进制，同步在 `config/scripts/desktop-build/build-desktop-bun-aot-runtime.mjs` 与 `lany-runtime-bun-entry.ts` 注册 `--lany-internal-child` 分发。

### 配方 7：调试终端 Live Handover 或 Rust PTY 宿主
- 强制回退 `node-pty` 排查是否为 Rust 宿主问题：启动时设 `LANY_USE_RUST_PTY_HOST=0`（仅非 Bun AOT 生效，`src/main/pty/rust-pty-host/pty-backend.ts:81`）。
- 校验跨版本 Daemon 协议兼容性：`pnpm run check:daemon-protocol-crossing`（对比最新 `vX.Y.Z` tag）。
- 终端实时抓录：`pnpm run capture:agent-transcript`。

### 配方 8：日常开发最小化验证与发版命令速查
```bash
# 1. 类型检查（禁止裸跑 tsc！）
pnpm run tc:node
pnpm run tc:web
pnpm run tc:cli

# 2. 跑单个测试文件（不抢窗口焦点）
LANY_BACKGROUND_LAUNCH=1 pnpm test src/main/runtime/rpc/dispatcher.test.ts --maxWorkers=2

# 3. 推送前一次性跑变更关联的 lint / ast-grep / ratchets
pnpm run check:changed

# 4. 仅编译 Electron Main / Preload / Renderer（含 preload 与防测试后门校验）
pnpm run build:electron-vite

# 5. 全量 54 步静态治理检查
pnpm run lint
```

---

## 3. 常见故障与 CI 红灯速查表

| 报错 / 症状 | 根因 | 第一排查文件 |
|---|---|---|
| CI 报 `check-runtime-electron-ratchet` 失败 | 运行时/Backend/NativeChat/CLI 代码直接或间接 import 了 `electron` | `config/scripts/static-analysis/process-boundaries/check-runtime-electron-ratchet.mjs` |
| CI 报 `no-whole-hot-map-selector` | React 组件订阅了整个 Record Map 而非单项 | 改为 `useAppStoreEntry(field, id)`（`src/renderer/src/store/use-app-store-keys.ts`） |
| CI 报 `shadcn/no-raw-colors` | `.tsx` 中写了原始颜色类或硬编码色值 | 改为 `lany-surface-tokens.css` 语义变量（`config/oxlint-design-system.json`） |
| CI 报 `check-daemon-blocking-call-ratchet` | 在 `daemon`/`pty`/`runtime`/`lanyd` 中新增了 `*Sync` 阻塞调用 | 改异步或卸载到 Worker Thread（`check-daemon-blocking-call-ratchet.mjs`） |
| CI 报 `check-daemon-protocol-crossing` | 修改了 Daemon 协议导致无法热接管上一正式版终端 | 检查 `src/main/daemon/protocol/daemon-protocol-version.ts` 向后兼容逻辑 |
| CI 报 `verify:rpc-params-catalog` 失败 | 改了 RPC 方法或参数但没重新生成目录 | 运行 `pnpm run generate:rpc-params-catalog` |
| 本地多 Worktree 同时跑测试报 `.node` 加载失败 | 并发改写了共享 `node-pty` 编译产物 | 运行 `node config/scripts/native-build/node-addons/ensure-native-runtime.mjs --runtime=node` |
| 手机端调某 RPC 返回无权限 | 该方法未加入手机端白名单 | 检查 `src/main/runtime/rpc/server/runtime-rpc-mobile-method-routing.ts` |
| 终端切 Tab 回来中文输入法失效 | `NSTextInputContext` 未在 guest/window 切换后重置 | 检查 `src/renderer/src/components/terminal-pane/input/focus/regular-terminal-focus-ownership.ts` |
| 本地 STT 模型下载卡住或极慢 | `huggingface.co` 直连不通或镜像被 302 回源 | 检查 `HF_ENDPOINT` 与 `src/main/speech/speech-model-mirror.ts` |
