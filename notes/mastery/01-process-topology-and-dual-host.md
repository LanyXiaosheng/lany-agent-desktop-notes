# 01 · 进程拓扑、启动编排与双宿主同核

> **本章吃透目标**：彻底搞懂 Lany Agent 启动时到底拉起了哪些进程、Electron Main 与 Backend Utility Process 的权责切换机制（`LANY_DESKTOP_CORE_OWNER`）、桌面与 `lany serve`（`lanyd`）如何共享同一套运行时核心、以及 Preload 沙箱与多窗口的隔离边界。

---

## 1. 核心工程问题（Why）

如果像普通 Electron 应用一样把所有业务逻辑、SQLite 读写、PTY、RPC 服务全塞进 Electron Main 进程，会立刻遇到三个致命问题：
1. **UI 卡顿与崩溃传染**：主进程事件循环负责窗口调度、原生菜单与 IPC；任何同步文件/SQLite/Git 扫描都会拖慢窗口响应，Backend 崩了整个壳也跟着挂。
2. **Headless 服务器双份代码**：如果要支持 `lany serve` 跑在无桌面的 Linux 服务器上，业务代码一旦直接 `import 'electron'` 就彻底无法复用。
3. **多窗口信任越界**：主工作区、Dashboard 浮窗、Workspace Space、Skydive 透明浮岛与 Web 客户端需要的权限完全不同，必须按窗口信任等级隔离。

Lany 的解法是：**Electron-free 运行时内核 + 双宿主同核激活（`activateBackendRuntime`） + 多入口构建 + 分级窗口沙箱**。

---

## 2. 构建产物与多进程入口全景

### 2.1 三端构建配置（`electron.vite.config.ts`）
- **Main 进程与独立进程入口**（`electron.vite.config.ts:154-224`）：
  - 输入表指向 `MAIN_BUILD_ENTRY_POINTS`（`electron.vite.config.ts:174`），输出 CommonJS（`format: 'cjs'`、`entryFileNames: '[name].js'`、`preserveEntrySignatures: 'exports-only'`，`electron.vite.config.ts:177-186`）。
  - 通过 `externalizeDeps: { exclude: [...BUNDLED_MAIN_DEPENDENCIES] }`（`:170-172`）选择性打入核心依赖，并通过 `define` 注入 `LANY_BUILD_IDENTITY`、`LANY_BUILD_COMMIT`、`DARK_BUILD_DEFINES`（`:201-207`）。
- **Preload 构建**（`electron.vite.config.ts:225-232`）：
  - `externalizeDeps: false`，将所有 preload 桥接代码打成独立无外部依赖包，确保 Electron `sandbox: true` 环境下零 `require()` 风险。
- **Renderer 5 大 HTML 入口**（`electron.vite.config.ts:311-317`）：

| 入口键 | HTML 文件 | 用途 | 宿主创建位置 |
|---|---|---|---|
| `index` | `src/renderer/index.html` | 主工作区及次级全功能窗口（`main`/`project`/`bot`/`workspace`/`tab`） | `src/main/window/createMainWindow.ts:57-64` |
| `popout` | `src/renderer/popout.html` | Agent Dashboard 独立浮窗（companion 隔离分区 `lany-dashboard-popout`） | `src/main/window/dashboard-popout-window.ts:30-56` |
| `space` | `src/renderer/space.html` | Workspace Space 磁盘/清理伴侣窗口（`lany-workspace-space-window`） | `src/main/window/workspace-space-window.ts:9-28` |
| `dive` | `src/renderer/dive.html` | Skydive 悬浮岛（`?view=island`）与全屏防截屏透明覆盖层（`?view=overlay`） | `src/main/skydive/skydive-windows.ts:14-21` |
| `web` | `src/renderer/web-index.html` | 由 `LanyRuntimeRpcServer` 直接托管的浏览器 Web 客户端 | `src/main/runtime/rpc/transports/websocket/static-web-client-handler.ts:8` |

### 2.2 42+ 主进程与后台 Worker 入口（`config/build-plugins/main-build-entry-points.ts:6-127`）
所有重量级后台能力均被拆为独立编译入口，按职责分 3 组：
1. **核心宿主与守护**：`index`（`src/main/index.ts`）、`backend-entry`（`src/main/backend/backend-entry.ts`）、`daemon-entry`（`src/main/daemon/daemon-entry.ts`）、`daemon-relay-entry`、`LANYD_LOCAL_SERVE_SELECTION_ENTRY`（`src/main/lanyd/lanyd-local-serve-selection-entry.ts`）、`main-thread-hang-watchdog-entry`、`utility-worker-host-entry`（`:7-37,116-123`）。
2. **Sidecar 与扩展宿主**：`plugin-host-entry`、`plugin-source-transpile-worker-entry`、`computer-sidecar`、`stt-worker`、`browser-extension-native-host-supervisor-entry`、`runtime-environment-store-worker-entry`（`:8-26`）。
3. **25+ 专用 Worker 入口**：覆盖 SQLite 读写（`profile-state-writer-worker-entry`、`foreign-sqlite-reader-entry`、`journal-sql-reader-entry`、`journal-sql-worker-entry`、`bots-db-worker-entry`、`orchestration-reader-entry`）、目录与会话扫描（`worktree-catalog-worker-entry`、`session-scanner-service-entry`、`session-search-worker-entry`、`usage-scan-worker-entry`、`workspace-space-scan-worker-entry`）、文档/截图/文件监听（`google-pdf-text-worker-entry`、`cdp-screenshot-stitch-worker-entry`、`parcel-watcher-process-entry`）（`:21-114`）。

---

## 3. Electron Main 启动编排（从进程零点到首窗渲染）

```mermaid
sequenceDiagram
    participant OS as 操作系统
    participant Main as Electron Main (src/main/index.ts)
    participant Pre as Preflight (main-process-preflight.ts)
    participant Ready as main-process-ready.ts
    participant Sup as BackendSupervisor
    participant Win as MainWindowController

    OS->>Main: 启动进程
    Main->>Main: 早期保护: fatal signal / stdio sink / worker diag / native sha256
    Main->>Main: Windows 句柄继承清理 + WSL gate 隔离
    Main->>Pre: runMainProcessPreflight()
    Pre->>Pre: CLI 重定向 / --serve 判定 / userData 重定向 (dev -> lany-dev)
    Pre->>Pre: acquireSingleInstanceLock() + profileLock + profileStateAdmission
    Pre->>Pre: SecretStore + NativeServices + captureBackendBootstrap()
    Main->>Main: 注册 open-url / open-file / lany:// 协议 + IPC + Quit handlers
    Main->>Ready: app.whenReady() -> initializeMainProcessReady()
    alt LANY_DESKTOP_CORE_OWNER === 'backend' && !isServeMode
        Ready->>Sup: new BackendSupervisor(null, { role: 'runtime' })
        Ready->>Ready: 挂载 Runtime/CoreIpc/Terminal 三大转发器
        par 并行启动
            Ready->>Win: openMainWindow() 立即开窗
        and
            Ready->>Ready: initializeMainProcessI18nAndMenu()
        end
    else LANY_DESKTOP_CORE_OWNER === 'main' (或 --serve)
        Ready->>Ready: initializeReadyFoundation() + initializeReadyRuntimeServices()
        Ready->>Win: openMainWindow() + attachMainWindowCoreServices()
    end
```

### 3.1 启动前检查链（`src/main/index.ts` → `src/main/startup/main-process-preflight.ts`）
1. **零子进程前守卫**（`src/main/index.ts:74-86,154-157`）：
   - 先安装 `installFatalSignalListenerGuard()`、`installStdioWriteErrorSink()`、`installWorkerThreadDiagnostics()`、`installNativeSha256Digest()`；
   - Windows 上立即调用 `clearWindowsStdHandleInheritance()` + `installWindowsIsolatedSpawner()`，防止 Electron 句柄泄漏给子进程导致文件/管道无法关闭。
2. **短路式 Preflight 链**（`src/main/index.ts:159-167`）：
   - 依次执行编译缓存生成、WSL holder 卸载、Agent hooks 卸载，若非特殊维护模式才进入 `runMainProcessPreflight()`。
3. **Preflight 关键里程碑**（`src/main/startup/main-process-preflight.ts:96-335`）：
   - **CLI / Serve 模式分流**：`maybeRedirectCliLaunch`（`:117-124`）、检测 `state.isServeMode = process.argv.includes('--serve')`（`:126-130`）并调用 `reserveServeStdoutForReadiness()`（`:136-138`）把 stdout 留给机器可读的 readiness 信号。
   - **单实例与 Profile 锁**：在 `configureDevUserDataPath(isDev)` 重定向路径之后，调用 `acquireSingleInstanceLock()`（`:227-254`）；若已有实例运行，则带参数激活旧窗口后以 `SINGLE_INSTANCE_ALREADY_RUNNING_EXIT_CODE` 退出（`:245-248`）；紧接着获取 `acquireDesktopProfileLockOrExplain`（`:251`）和 `acquireProfileStateRuntimeAdmission`（`:254`）。
   - **安全与引导快照**：注入 `setSecretStore(new ElectronSecretStore())`（`:280` 附近）、`installElectronNativeServices()`、**`captureBackendBootstrap()`**（`:287`，把环境变量/路径/构建信息冻成给 Backend 子进程的引导载荷）、注册 `registerDocPreviewSchemePrivileges`（`:289`）。
4. **深度链接与协议注册**（`src/main/index.ts:190-217`）：
   - 绑定 `app.on('open-url')`、`app.on('open-file')` 与 `registerLanyProtocolClient(app, ...)`，同时收集冷启动 `process.argv` 中的 deep link / 插件安装链接，避免在窗口未就绪时丢失。

### 3.2 双核所有权开关（`LANY_DESKTOP_CORE_OWNER`）
在 `app.whenReady()` 后的 `initializeMainProcessReady`（`src/main/startup/main-process-ready.ts:10-96`）中，系统依据 `LANY_DESKTOP_CORE_OWNER_IS_BACKEND`（`src/shared/backend/desktop-core-owner-switch.ts:22-28`，读取 `'main' | 'backend'`）走两条路径：
- **Backend-Owned 路径**（`LANY_DESKTOP_CORE_OWNER === 'backend' && !state.isServeMode`，`src/main/startup/main-process-ready-backend.ts:44-203`）：
  - Main 进程完全跳过 `Store` 和 `LanyRuntimeService` 构造；
  - 拉起 `new BackendSupervisor(null, { role: 'runtime', onRuntimeControl })`；
  - 挂载 `createBackendRuntimeForwarder`、`createBackendCoreIpcForwarder`、`createBackendTerminalForwarder` 将主进程 IPC 透传给 Backend；
  - 窗口无需等待重型运行时初始化即可与 i18n/菜单并行开启。
- **Main-Owned / Serve 路径**（默认 `LANY_DESKTOP_CORE_OWNER === 'main'`，`main-process-ready.ts:36-74`）：
  - 在 Main 进程内顺序执行 `initializeReadyFoundation()` → `initializeReadyRuntimeServices()` → `openMainWindow()`，此时 `BackendSupervisor` 仅以 `role: 'usage'` 按需启动并在空闲时自动回收。

### 3.3 主窗口控制与崩溃恢复（`main-window-controller.ts` & `main-window-actions.ts`）
- `openMainWindow`（`src/main/startup/main-window/main-window-controller.ts:64-305`）：
  - 使用 `deferLoad: true` 先创建窗口（`:111-189`），注册渲染进程崩溃恢复回调（`onRendererProcessGone`、`shouldRecoverRenderer`、`onRendererRecoveryExhausted`）和 `onSessionEnd` 冻结。
  - 将系统托盘创建推迟到 `ready-to-show`（带 `TRAY_CREATE_FALLBACK_MS = 12_000` 兜底），并在 `setImmediate` 注册 Skydive 全局快捷键（`:192-211`），避免阻塞首屏绘制。
  - 挂载核心服务监听后才调用 `loadMainWindow(window, ...)`（`:263-304`）。
- 退出语义差异（`src/main/startup/main-window/main-window-actions.ts:139-246`）：
  - `quitFromUserCommand`（`:139-153`）：若处于 `isServeMode`，仅关闭桌面窗口而保留 headless serve 运行；否则真正 `app.quit()`。
  - `quitAndStopAllSessionsFromUserCommand`（`:177-246`）：通知 Renderer 停止所有会话，经 `confirmNoDaemonSessionsRemain()` 确认终端守护已清空后才退出。

---

## 4. Backend Supervisor：进程监管、MessagePort 建连与崩溃退避

`BackendSupervisor`（`src/main/backend-desktop/backend-supervisor.ts:34-318`）是 Main 进程和 Backend Utility Process 之间的「看门狗 + 端口掮客」：

1. **双形态拉起**（`src/main/backend-desktop/backend-supervisor-child.ts:38-86`）：
   - 若存在 Bun AOT 单文件二进制（`resolveDesktopBunAotRuntimePath()`），通过 `spawnProcess` + `createBackendParentIpcBridge` 拉起；
   - 否则使用 Electron `utilityProcess.fork(entry, [], { serviceName: BACKEND_UTILITY_PROCESS_NAME, execArgv: ['--js-flags=--max-semi-space-size=4' | '8'] })` 运行 `backend-entry.js`（`:53-86`），通过限制 V8 新生代大小降低常驻内存。
2. **控制通道与卡死探测**（`backend-supervisor-child.ts:52,121-139,178-215`）：
   - 创建 `MessageChannelMain()`，把 `port1` 封装为 `BackendPortRpc(backendMessagePort(port1), 'desktop', { stallTimeoutMs: 30_000 })`（`BACKEND_RPC_STALL_TIMEOUT_MS = 30_000`，`:32,131`），若心跳/调用卡死超 30 秒触发 `onStall -> killAndWatch()`；
   - 把 `port2` 连同 bootstrap 配置通过 `sendBackendBootstrap(child, port2, ..., role)` 发送给子进程（`:215`）；
   - 监听 `child.on('message')`（`:178-199`）：收到 `startup-progress` 重置启动超时器，收到 `ready` 且满足 `requiredCaps`（`['usage', 'runtime']` 或 `['usage']`）后标记就绪并记录 `incarnation` UUID。
3. **窗口期指数退避自愈**（`backend-supervisor.ts:42,200-317`）：
   - 使用滑动时间窗 `ManagedLanydEventWindow(5 * 60_000)` 统计 5 分钟内崩溃次数，默认上限 `maxRestarts = 3`（`:202`）；
   - 子进程异常退出时 `handleChildExit`（`:293-317`）更新连接相位（`'stopped' | 'unavailable' | 'reconnecting'`），并以 `(restartBaseDelayMs ?? 250) * 2 ** recentFailures` 指数退避重启（`:217`）。
4. **Renderer 直连 Backend 的零跳端口掮客**（`src/main/backend-desktop/backend-document-port-broker.ts:62-289`）：
   - 当 Renderer 请求直连 Backend 时（`ipcMain.handle(BACKEND_PORT_REQUEST)`），`handlePortRequest`（`:129-165`）验证来源帧并按 `frameToken` 登记文档；
   - 创建一对新的 `MessageChannelMain()`，将 `port1` 通过 `child.postMessage({ type: 'client', incarnation, document }, [port1])` 交给 Backend，将 `port2` 通过 `document.frame.postMessage(BACKEND_PORT_DELIVERY, { token, incarnation }, [port2])` 交给 Renderer（`:254-288`）；
   - 文档导航、崩溃或销毁时立即回收旧端口，彻底避免消息跨 Main 进程二次序列化拷贝。

---

## 5. 双宿主同核接缝：`activateBackendRuntime`（桌面 & `lanyd` 的唯一真相源）

这是整个项目最精妙的架构设计之一：**桌面 Backend Utility Process 与 Headless `lany serve`（`lanyd`）走完全相同的核心激活代码**。

```mermaid
flowchart TD
    A["桌面 Backend Utility Process<br/>src/main/backend/backend-entry.ts:184<br/>-> startDesktopBackendRuntimeHost()<br/>(backend-runtime-host.ts:65)"] --> S["activateBackendServices()<br/>(service-composition.ts:39)"]
    B["Headless lany serve (无 Electron)<br/>src/main/lanyd/main.ts:102<br/>-> startLanyd() (lanyd-entry.ts:13)<br/>-> startBackendCore() (core-runtime.ts:43)"] --> S
    S --> Core["activateBackendRuntime()<br/>src/main/backend/core-runtime-activation.ts:47-341"]
    Core --> P1["1. WSL 环境探针 + prepareBackendDaemon()"]
    P1 --> P2["2. Observability / Secrets / Profile SQLite / Usage / Stats / AgentHookServer"]
    P2 --> P3["3. 打开 AgentSessionRecordStore + 等待 Daemon 就绪"]
    P3 --> P4["4. installLanydFeatureReadiness() + createSharedLanyRuntime() -> new LanyRuntimeService()"]
    P4 --> P5["5. 注册 Headless PTY / 挂载 Host Ports / 恢复 Terminal Authority / 绑定 Hooks & Connector"]
    P5 --> P6["6. 创建并启动 LanyRuntimeRpcServer -> commitLanydCandidateWithHealth()"]
    P6 --> P7["7. openCommittedAdmission() + 启动调度器/Relay/Push + 发布 ServeReadinessPublisher"]
```

**关键源码溯源**：
- `src/main/backend/service-composition.ts:6-53`：`BackendServiceLifetime` 管理逆序清理栈（LIFO），`activateBackendServices` 统一拉起事件循环 watchdog（`startLanydEventLoopWatchdog`）并进入激活回调。
- `src/main/backend/core-runtime-activation.ts:47-341`：
  - `:54-60` 并行准备终端 Daemon（`prepareBackendDaemon`）；
  - `:160-163` 打开结构化会话日志库并等待 Daemon 就绪；
  - `:172` 调用 `installLanydFeatureReadiness()` 将 4 个慢特性门（`accounts`/`sessionSearch`/`orchestration`/`unshownPlacement`）置于待开状态，边就绪边放行；
  - `:180` 附近调用 `createSharedLanyRuntime()`（`src/main/backend/shared-runtime-construction.ts:115-128`）实例化 `LanyRuntimeService`；
  - `:254-273` 启动 `LanyRuntimeRpcServer`，经健康检查提交候选者（`commitLanydCandidateWithHealth`）后，才原子打开 RPC 准入（`rpc.openCommittedAdmission()`）和 Hook 入口（`agentHookServer.openHeldIngress()`），防止半初始化状态接收外部流量。
- `src/main/backend/backend-entry.ts:90-112`：启动时抢占 `<userDataPath>/backend-service` 独占实例锁（`acquireLanydInstanceLock`），并通过 `watchDesktopOwner`（`:135-138`）监视 Electron Main 存活，主进程意外消失时自动优雅退出避免僵尸进程。
- `src/main/lanyd/main.ts:62-162` & `src/main/lanyd/host-runtime/lanyd-entry.ts:13-31`：纯 Node/Bun 启动，零 `electron` 导入（由 `check-runtime-electron-ratchet.mjs` 强保零违例），通过 `installLanydHostAdapters` 注入 headless 适配器后进入 `startBackendCore`。

---

## 6. 多窗口信任分层与 Preload 沙箱边界

### 6.1 窗口信任模型（`src/main/window/app-window-registry.ts` & `app-window-factory.ts`）
- **Full Trust 窗口**（`app-window-registry.ts:4,30-38`）：`'main' | 'project' | 'bot' | 'workspace' | 'tab'`，启用 `sandbox: true`、`webviewTag: true`、`zoomMode: 'isolated'`（`createMainWindow.ts:145-162`）。
- **Companion 窗口**（`app-window-registry.ts:5,36-37`）：`'dashboard' | 'space'`，禁用 `webviewTag`、使用独立 session `partition`，且强制拒绝一切 Web 权限申请（`setPermissionRequestHandler(() => false)`，`app-window-factory.ts:199-203`）。
- **Skydive 窗口**（`src/main/skydive/skydive-windows.ts:14-160`）：独立于 `app-window-registry`，两扇窗口（`islandWindow` 480×512 浮岛、`overlayWindow` 全屏 `screen-saver` 级透明覆盖层）均开启 `setContentProtection(true)`（防录屏/防 AI 截图自拍形成递归环），并受 `assertAuthorizedSender`（`src/main/skydive/skydive-ipc.ts:34-36`）校验。

### 6.2 Preload 白名单暴露与惰性 IPC 组（`src/preload/` & `src/main/ipc/`）
- **Preload 统一契约**（`src/preload/index.ts:127-241`、`src/preload/api-types.ts:112-237`）：
  - 汇总约 85 个领域桥接对象（`worktrees`、`pty`、`runtime`、`skydive`、`automations`、`mobile`、`speech` 等），经 `satisfies PreloadApi` 静态约束；
  - 隔离模式下仅通过 `contextBridge.exposeInMainWorld('api', api)` 暴露（`src/preload/index.ts:233-239`），同时安装 `installHiddenWindowFramePump`（`:243-254`）与 macOS 触控板返回手势监听 `installHistorySwipeWheel`（`:256-261`）。
- **无竞态的惰性 IPC 注册**（`src/main/ipc/lazy-ipc-handle-group.ts:13-61`、`src/main/ipc/register-core-handlers/lazy-setup-ipc-handlers.ts:74-132`）：
  - 为什么不在首次需要时才 `ipcMain.handle`？因为那样存在前端早于注册发请求的竞态，且 `removeHandler` 易错。
  - `registerLazyIpcHandleGroup` 在启动时**同步占坑**所有通道名，首次调用任意通道时才执行一次动态 `import()` 并用 `loadingPromise` 合并并发冷调用，之后直接命中 `loadedHandlers` Map。
  - `lazy-setup-ipc-handlers.ts` 用此机制延迟加载 CLI、Preflight、Onboarding、Shell、Dashboard Popout、Skydive 等 8 组通道（其中 `oauthLoopback:open` 因需在动态 import 前捕获 `abortWhenRendererGone(event.sender)` 而刻意即时注册，`:103-116`）。

---

## 7. 不变量与踩坑实录

1. **禁止在运行时核心中导入 `electron`**：`src/main/backend/**`、`src/main/runtime/lany-runtime.ts`、`src/main/lanyd/main.ts` 受 `config/scripts/static-analysis/process-boundaries/check-runtime-electron-ratchet.mjs` 零基线硬门禁保护，任何间接传递依赖引入 `electron` 都会令 CI 红灯。
2. **Backend 启动必须持有两重围栏**：`backend-entry.ts` 既要拿 `backend-service` 独占锁，也要通过 `watchDesktopOwner` 盯紧父进程，避免异常强杀导致孤儿进程占着 SQLite 与 Socket。
3. **Skydive 必须开启 `setContentProtection(true)`**：否则 `overlayWindow` 的引导框与 `islandWindow` 的审批卡片会被 Computer-Use 截屏读回，造成视觉闭环污染或 AI 自点审批按钮。

---

## 8. 吃透自检题

1. **追问 1**：当 `LANY_DESKTOP_CORE_OWNER=backend` 时，Renderer 调用 `window.api.runtime.call` 会经过哪几个进程与通道？和 `main` 模式有什么区别？

    ??? tip "展开参考答案与源码核对"
        `backend` 模式下：Renderer → Preload (`ipcRenderer.invoke('runtime:call')`) → Electron Main (`createBackendRuntimeForwarder` 校验 `mainFrame`) → `MessageChannelMain` (`BackendPortRpc`) → Backend Utility Process (`backend-runtime-host.ts:231-249`) → `RpcDispatcher`。而 `main` 模式在 Main 进程内直接 `dispatcher.dispatch(...)`。见 `src/main/startup/main-process-ready.ts:20-24`、`src/main/ipc/runtime-client/backend-runtime-forwarding.ts:117-137`。

2. **追问 2**：为什么 `lany serve` 能在完全没有 Electron 的 Linux 服务器上跑起来，而且功能与桌面端几乎一致？

    ??? tip "展开参考答案与源码核对"
        因为运行时核心完全 Electron-free（受 `check-runtime-electron-ratchet.mjs` 零基线保护），桌面 Backend 与 `lanyd` 从同一个函数 `activateBackendRuntime()` 进入服务激活。见 `src/main/lanyd/host-runtime/lanyd-entry.ts:13-31` → `src/main/backend/core-runtime.ts:43-78` → `src/main/backend/core-runtime-activation.ts:47-341`。

3. **追问 3**：`registerLazyIpcHandleGroup` 如何同时做到「减少冷启动模块加载」和「消除冷启动通道竞态」？

    ??? tip "展开参考答案与源码核对"
        启动时就同步为组内全部通道注册 `ipcMain.handle` 占坑（零竞态），直到任意通道首次被调用才执行一次动态 `import()`，并用 `loadingPromise` 合并并发冷调用。见 `src/main/ipc/lazy-ipc-handle-group.ts:13-61`。
