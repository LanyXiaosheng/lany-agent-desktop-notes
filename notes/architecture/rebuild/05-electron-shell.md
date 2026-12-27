# 05 · Electron 宿主壳与 Preload（src/main 入口 / startup / window / ipc + src/preload）

> 对应图 1：① `src/main/index.ts` · `startup/` · `window/` · `ipc/` + `src/preload/`
> 复刻阶段：**4 客户端** ｜ 前置：01、02、04 ｜ 被 06（renderer）依赖
> 事实来源：2026-12-20 读 `src/main/index.ts`、`startup/main-process-ipc-bootstrap.ts`、`src/preload/index.ts` 头部 + `grep exposeInMainWorld`

## 1. 这一块解决什么

Electron 主进程的「壳」：应用生命周期、单实例与 deep-link、启动前 preflight、窗口创建/路由/激活、所有 `ipcMain.handle` 处理器注册，以及 `preload` 通过 `contextBridge.exposeInMainWorld('api', api)` 暴露给 Renderer 的白名单 API。

## 2. 目录与关键文件

| 路径 | 作用（实测） |
|---|---|
| `src/main/index.ts` | 主进程入口：import `electron`（`app, clipboard, dialog, ipcMain`）；依次调 `runMainProcessPreflight`、`runMainCompileCacheGenerationPreflight`、`registerMainProcessIpcHandlers`（来自 `./startup/main-process-ipc-bootstrap`）、`initializeMainProcessReady`（`./startup/main-process-ready`）、`installMainProcessQuitHandlers`；单实例锁 `shouldActivateDesktopForSecondInstance`；deep-link（`open-routing/lany-deep-link-url`）；crash breadcrumb；profile-state 恢复对话框 |
| `startup/` | 启动编排：`main-process-preflight.ts`、`main-process-ipc-bootstrap.ts`、`main-process-ready.ts`、`main-process-state.ts`、`main-process-launchers.ts`、`main-process-observers.ts`、`main-compile-cache.ts`；子目录 `main-window/`、`profile-startup/`、`cli-launch/`、`cloud-startup/`、`diagnostics/`、`plugin-startup/`、`pty-startup/`、`windows-startup/`、`open-routing/`、`quit/`、`chromium-policy/`、`native-setting-subscriptions.ts` 等 |
| `startup/main-process-ipc-bootstrap.ts` | `registerMainProcessIpcHandlers()`：`ipcMain.handle('app:awaitFirstWindowStartupServices' | 'app:awaitGitEnvironmentStartupBarrier' | 'app:prepareTerminalStartupRestoration' …)`；用 `isFullTrustRendererSender`（`../ipc/renderer-requests/main-renderer-sender-trust`）校验发送者 |
| `window/` | `createMainWindow.ts`、`app-window-factory.ts`、`app-window-registry.ts`、`app-window-routing.ts`、`activation/`、`ownership/`、`renderer-relays/`、`renderer-recovery/`、`capture/`、`clipboard/`、`main-window/`、`presentation/`、`quit-attempt-coordinator.ts`、`renderer-focus-mirror.ts` |
| `ipc/` | 按领域分组的 IPC handler：`accounts/`、`agent-attachments/`、`agent-hooks/`、`ai-vault/`、`automations.ts`、`browser/`、`dashboard/`、`dialogs/`、`filesystem/`、`hooks/`、`jira/`、`keybindings.ts`、`keyboard/`、`pty/`… + 惰性组 `lazy-ipc-handle-group.ts` / `lazy-*-handlers.ts` + `renderer-requests/main-renderer-sender-trust.ts` |
| `src/preload/index.ts` | 组装 `api` 对象（从 `./api/*-bridge.ts` 汇总：`appApi`、`lanyProfilesApi`、`platformApi`、`wsl*Api`、`pwshApi`、`gitBashApi`、`pluginsApi`、`reposApi`、`projectsApi`、`worktreesApi`、`ptyApi`、`ghApi`、`glApi`、`linearApi`、`jiraApi`…），第 234 行 `contextBridge.exposeInMainWorld('api', api)` |
| `src/preload/api-types.ts`、`api/*-bridge.ts` | `PreloadApi` 类型 + 每个领域的 bridge（`api/workspaces/worktrees-bridge.ts`、`api/terminal/pty-bridge.ts`、`api/plugins/plugins-bridge.ts`、`api/github/gh-bridge.ts`、`api/work-items/linear-bridge.ts`…） |
| `src/preload/{browser-extension-preload.ts, plugin-frame-guest.ts, browser-guest.ts, browser-offscreen-page.ts, document-preview/, native-chat/, runtime/}` | 特殊 guest / 扩展 / 预览窗口的 preload 入口 |
| `config/scripts/desktop-build/output-contracts/sandbox-preload-imports.mjs` | sandbox preload 输出契约：只允许 `electron`、`electron/common`、`electron/renderer`、`events`、`timers`、`url`（含 `node:` 形式）；禁止 `import`/动态 `import`/间接 `require` |

## 3. 复刻步骤

1. 写 `src/main/index.ts`：`app.whenReady()` 前跑 preflight；单实例锁（`startup/profile-startup/single-instance-lock.ts`）；调 `registerMainProcessIpcHandlers()`；`initializeMainProcessReady()`；`installMainProcessQuitHandlers()`；创建主窗口；处理 deep-link / second-instance 激活策略（`window/activation/foreground-activation-policy.ts`、`isBackgroundLaunch`）。
2. 写 `startup/main-process-state.ts`（`mainProcessState`：各种 ready barrier promise），再写 `startup/main-process-ipc-bootstrap.ts` 的 `registerMainProcessIpcHandlers()`，每个 handle 先 `isFullTrustRendererSender(event.sender)`。
3. 写 `startup/main-process-ready.ts`：按阶段 resolve barriers（first window startup services / git barrier / terminal restoration / plugin startup …）。
4. 写 `window/createMainWindow.ts` + `window/app-window-registry.ts`（`mainWindow`）+ `window/app-window-routing.ts`（`sendToMainWindow`）；多窗口（dashboard popout 等）走 `app-window-factory.ts`。
5. 写 `src/main/ipc/<domain>/` handler 组，用 `lazy-ipc-handle-group.ts` 惰性注册；每个 IPC 通道名与 06 的 renderer 调用一一对应。
6. 写 `src/preload/index.ts`：每个领域一个 `api/*-bridge.ts`，导出 `PreloadApi` 类型（`api-types.ts`），最后 `contextBridge.exposeInMainWorld('api', api)`。
7. 遵守 sandbox preload 契约（只 import 白名单模块）；不要写成 ESM import 动态加载。

## 4. 验收

- `pnpm tc:node` exit 0。
- `pnpm build:electron-vite` 后 `ls out/main/index.js out/preload` 存在；preload 输出契约脚本通过（`config/scripts/desktop-build/output-contracts/preload-output-contract.mjs`）。
- 跑应用用 `LANY_BACKGROUND_LAUNCH=1 pnpm dev`（后台，不弹焦点）。

## 5. 约束 / 坑

- **绝不抢焦点**（`AGENTS.md`）：测试/启动应用用 `LANY_BACKGROUND_LAUNCH=1`；不要 `show()`/`showInactive()`/`bringToFront()`/`app.focus()`。
- preload 只能白名单导入（`sandbox-preload-imports.mjs`）；不要在 preload 里引第三方库。
- IPC 发送者必须校验（`isFullTrustRendererSender`），不要开无校验通道。
- 启动阶段阻塞调用有棘轮（`config/main-blocking-*.txt`）；新代码避免同步 fs/spawn 等阻塞调用。
- 多窗口注册/路由统一走 `window/app-window-*`，不要在 `index.ts` 里直接操作 `BrowserWindow` 实例。

## 6. 源码索引

- `src/main/index.ts:1`
- `src/main/startup/main-process-ipc-bootstrap.ts:19`（`registerMainProcessIpcHandlers`）
- `src/main/startup/main-process-ready.ts`
- `src/main/window/createMainWindow.ts`
- `src/preload/index.ts:234`
- `config/scripts/desktop-build/output-contracts/sandbox-preload-imports.mjs`
