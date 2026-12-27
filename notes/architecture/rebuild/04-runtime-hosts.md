# 04 · 运行时宿主（backend / backend-desktop / lanyd / server）

> 对应图 1：① `src/main/backend/` · `backend-desktop/` · `lanyd/` · `server/` · `core-desktop/` · `managed-server/`
> 复刻阶段：**3 宿主** ｜ 前置：01、02、03、08、09 ｜ 被 05（Main 拉起 backend）依赖
> 事实来源：2026-12-20 读 `backend-entry.ts`、`core-runtime.ts`、`core-runtime-activation.ts`、`service-composition.ts`、`backend-supervisor.ts`、`lanyd/main.ts`、`lanyd/host-runtime/lanyd-entry.ts`

## 1. 这一块解决什么

同一个运行时核心（03）有**两个宿主**：

- **桌面 hosted**：Electron Main 用 `BackendSupervisor` 起一个 **Utility Process**（`backend/backend-entry.ts`），把核心放进独立进程，渲染进程卡死/重启不拖垮它。
- **headless**：`lanyd`（`lany serve`）直接以 Node/独立可执行文件方式跑核心（`lanyd/main.ts` → `lanyd/host-runtime/lanyd-entry.ts` → `startBackendCore`）。

两条路最终都在 `activateBackendServices`（`service-composition.ts:42`）汇合（文件注释：「Both hosts enter service activation here」）。

## 2. 目录与关键文件

| 路径 | 作用（实测） |
|---|---|
| `backend/backend-entry.ts` | Utility Process 入口。要求被 supervisor 拉起（`process.parentPort ?? createBackendChildIpcParent()`，否则抛错）；启动即装平台 guard（fatal signal、stderr flags、WSL 等）；第 198 行调用 `activateBackendServices({...})` |
| `backend/service-composition.ts` | `BackendServiceLifetime`（清理栈，`stop()` 按注册逆序执行并聚合错误）+ `activateBackendServices(options)`（第 42 行） |
| `backend/core-runtime-activation.ts` | `activateBackendRuntime(...)`（第 49 行）：daemon 准备、worktree removal 生命周期、lanyd schedulers、RPC 挂载、清理注册 |
| `backend/core-runtime.ts` | `startBackendCore(host: BackendCoreHost)`（第 43 行）：**lanyd 专用**封装（被 `lanyd/host-runtime/lanyd-entry.ts:23` 调用）；`BackendCoreHost` 含 `userDataPath`、`supervised`、`prepareSecrets`、`exposeRuntime` 等钩子 |
| `backend/{backend-ipc-port,backend-message-port,backend-runtime-host,backend-core-ipc-host,backend-terminal-ipc-host,backend-document-peers,node-service-environment}.ts` | Host ↔ Backend 的 port/IPC 适配、文档 peer 代理、环境变量准备 |
| `backend-desktop/backend-supervisor.ts` | `BackendSupervisor`（第 36 行）：Electron Main 侧监管者；`BACKEND_RPC_STALL_TIMEOUT_MS = 30_000`（第 34 行）；`child: UtilityProcess`、`control: BackendPortRpc`、重启/空闲停止/文档 port broker |
| `backend-desktop/backend-supervisor-child.ts`、`backend-bootstrap.ts`（`captureBackendBootstrap`） | 拉起 child 进程、bootstrap 参数采集 |
| `lanyd/main.ts` | headless 入口：native preflight、`serve-startup/lanyd-command-startup.ts` 的 `main`、stdout 保留给 readiness（`../server/serve-stdout-boundary`） |
| `lanyd/serve-startup/`、`host-lifecycle/`、`host-runtime/`、`instance-lock/`、`runtime-launch/`、`daemon/`、`updates/`、`profile-state/`、`native-runtime/`、`launcher.ts` | 命令解析、生命周期（受管停止、idle exit）、调度器、实例锁、分发（bun AOT）、daemon/更新/证书 |
| `server/` | `serve-stdout-boundary.ts`、`serve-readiness.ts`、`serve-pairing-readiness.ts`、`serve-pairing-output.ts` |
| `core-desktop/`、`managed-server/` | 桌面核心宿主与受管 server 生命周期 |

## 3. 复刻步骤

1. 在 02 的 `shared/backend/` 契约之上，写 `backend/service-composition.ts`：`BackendServiceLifetime`（add / stop，逆序清理、错误聚合）+ `activateBackendServices`（激活基础服务并注册 cleanup）。
2. 写 `backend/core-runtime-activation.ts`：`activateBackendRuntime`——`prepareBackendDaemon`、worktree removal 恢复、lanyd schedulers、启动 03 的 RPC server、注册关闭步骤。
3. 写 `backend/core-runtime.ts`：`startBackendCore(host)` 给 `lanyd` 用（构造 `BackendCoreHost` → `activateBackendServices` → 返回 `LanydHandle`）。
4. 写 `backend/backend-entry.ts`：读 parent port（`process.parentPort` / `createBackendChildIpcParent()`）、按需取 `BackendPortRpc`、调 `activateBackendServices`、装 fatal signal / 平台启动 guard。
5. 写 `backend-desktop/backend-supervisor.ts`：`BackendSupervisor` 用 `spawnBackendChild` 起 `utilityProcess`，用 `BackendPortRpc` 发控制请求；实现 ready/reload/stall（`BACKEND_RPC_STALL_TIMEOUT_MS = 30_000`）/restart/idle-stop 状态机。
6. 写 `lanyd/main.ts` → `serve-startup/lanyd-command-startup.ts` → `host-runtime/lanyd-entry.ts`（调 `startBackendCore`）；补 `instance-lock/lanyd-instance-lock.ts`、`serve-startup`、`host-lifecycle`。
7. 写 `server/serve-stdout-boundary.ts` 与 `serve-readiness.ts`：stdout 只留给 readiness 行，日志走 stderr。

## 4. 验收

- `pnpm build:electron-vite` 后 `ls out/main/backend-entry.js` 存在。
- `pnpm build:lanyd`（或 `build:lanyd:bun` / `build:lanyd:bun-aot`）exit 0。
- `pnpm check:runtime-electron-ratchet` exit 0（`src/main/backend` 在 Electron-free lane；`backend-desktop` 才可用 Electron）。
- 用 12 的 CLI 连上本地 runtime（本地 socket）能拿到响应。

## 5. 约束 / 坑

- `backend-entry.ts` 必须由 supervisor 启动；直接 `node out/main/backend-entry.js` 会抛「Backend must be launched by its desktop supervisor.」
- 桌面路径不要调 `startBackendCore`（那是 lanyd 专用）；桌面是 `activateBackendServices`。
- 清理必须走 `BackendServiceLifetime.add`，不要自己写 try/finally 散落各处；`stop()` 逆序执行并收集所有错误（单个抛单错，多个 `AggregateError`）。
- `lanyd/instance-lock/` 防同一 data root 双开；backend-entry 也获取该锁（`acquireLanydInstanceLock`）。
- Electron-free lane 覆盖 `src/main/backend`（及其子 lane），不要把 `electron` 漏进来。

## 6. 源码索引

- `src/main/backend/backend-entry.ts:17,198`
- `src/main/backend/service-composition.ts:6,42`
- `src/main/backend/core-runtime.ts:43`
- `src/main/backend/core-runtime-activation.ts:49`
- `src/main/backend-desktop/backend-supervisor.ts:34,36`
- `src/main/lanyd/host-runtime/lanyd-entry.ts:2,23`
