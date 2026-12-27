# 06 · 桌面 UI（src/renderer）

> 对应图 1：`src/renderer/`（15,575 files · `components/` 101 个目录）
> 复刻阶段：**4 客户端** ｜ 前置：01、02、05 ｜ 与 03 的 RPC 契约对齐
> 事实来源：2026-12-20 `ls src/renderer/src`、读 `main.tsx` / `App.tsx` 头部、`ls src/renderer/src/store`、`src/renderer/src/store/AGENTS.md`（经 AGENTS.md 转述）

## 1. 这一块解决什么

React 19 桌面界面：入口 `main.tsx` → `App.tsx` → `app-shell/` 布局壳（`AppWorkspaceShell`、`AppRootSurfaces`、`AppBackgroundServices`）→ `components/` 下的各业务面板。状态读写统一走 `store/` 的 hooks + actions；与主进程/远端通信用 `runtime/rpc/`。

## 2. 目录与关键文件

| 路径 | 作用（实测） |
|---|---|
| `src/renderer/index.html` + `src/renderer/src/main.tsx` | 入口：先装 diagnostics commit hook、`assets/renderer.css`、`StrictMode`、`RecoverableRenderErrorBoundary`、`I18nProvider`、`getOrCreateRendererRoot()`，安装键盘路由 `lib/keyboard/app-keyboard-router` 等 |
| `src/renderer/src/App.tsx` | 顶层组件：providers（`Toaster`、`TooltipProvider`、`ConfirmationDialogProvider`…）、`AppBackgroundServices`、`AppRootSurfaces`、`AppWorkspaceShell`、`WindowControls`、`TitleBarOverlaySync` |
| `src/renderer/src/app-shell/` | `AppWorkspaceShell.tsx`、`AppRootSurfaces.tsx`、`AppBackgroundServices.tsx`、`AppShellDeferredServices.tsx`、`AppWorkspaceShellLazyHosts.tsx`；子目录 `chrome/`、`platform/`、`root-surfaces/`、`shutdown/`、`startup/`、`storage/`、`updates/`、`appearance/` |
| `src/renderer/src/store/` | `use-app-store-keys.ts`（`useAppStoreKey` / `useAppStoreEntry` / `useAppStoreFields`）、`actions.ts`（`appStoreActions`）、`create-chunked-store.ts`、`chunked-snapshot.ts`、`shallow.ts`、`slices/`、`record-transitions/`、`retained-views/`、`keyed-subscriptions/`；**`store/AGENTS.md` 规定读 store 必须用这些 hooks** |
| `src/renderer/src/runtime/` | 前端运行时集成：`rpc/`（本地 IPC 与远端 Runtime RPC 客户端）、`hosts/`、`workspace-layout/`、`agent-status/`、`agent-orchestration/`、`native-chat/`、`browser/`、`source-control/`、`mcp/`、`skills/` 等 |
| `src/renderer/src/components/` | 101 个顶层目录：`terminal-pane/`、`browser-pane/`、`sidebar/`、`bots/`、`automations/`、`plugins/`、`ui/`（shadcn 原语）、`error-boundaries/`、`editor/`、`emulator-pane/`、`dashboard/` … |
| `src/renderer/src/{i18n,hooks,lib,assets,constants,attention,diagnostics,ssh,startup,web,test-support,component-fixtures}` | i18n（`I18nProvider` / `useTranslate`）、hooks、通用库、`assets/main.css`（design tokens 的规范源）、web 客户端入口（`web/`） |
| `src/renderer/src/{popout.tsx,space.tsx}` | 额外窗口入口（popout 窗口 / space 窗口） |
| `docs/STYLEGUIDE.md` | 所有 UI 工作的规范：布局、颜色、字号、间距、组件选择；token 在 `src/renderer/src/assets/main.css`，原语在 `components/ui/` |

## 3. 复刻步骤

1. 建 `src/renderer/index.html` 与 `src/renderer/src/main.tsx`：先装 diagnostics / error boundary / i18n，最后 `createRoot(getOrCreateRendererRoot()).render(<App />)`。
2. 建 `src/renderer/src/App.tsx`：套 providers，渲染 `AppBackgroundServices` + `AppRootSurfaces` + `AppWorkspaceShell` + 窗口 chrome（`WindowControls`、`TitleBarOverlaySync`）。
3. 建 `src/renderer/src/app-shell/`：`AppWorkspaceShell.tsx` 管主布局；`AppRootSurfaces.tsx` 挂模态/浮层；`AppBackgroundServices.tsx` 跑后台订阅。
4. 建 `store/`：`create-chunked-store.ts` → `use-app-store-keys.ts`（只读 hooks）→ `actions.ts`（`appStoreActions` 命令）；按领域拆 `slices/`。**组件里不许绕过 hooks 直接读 store**。
5. 建 `runtime/rpc/`：封装 `window.api` 的调用与 Remote Runtime RPC 客户端，方法名与 02 的 `src/shared/rpc-contract`、03 的 `runtime/rpc/methods` 对齐。
6. 建 `components/ui/` 原语（照 `docs/STYLEGUIDE.md` 与 `assets/main.css` token），再建业务目录（`terminal-pane/`、`sidebar/`…）。
7. 建 `i18n/`（`I18nProvider` + `useTranslate`），所有文案走翻译 key。
8. 建 `web/` 入口（浏览器客户端复用同一套组件）、`popout.tsx`、`space.tsx`。

## 4. 验收

- `pnpm tc:web` exit 0。
- 组件视觉检查：`pnpm fixtures:shot <id>`（不需要 Electron 就能截表现型组件，见 `docs/agents-md-refs/component-fixtures.md`）。
- 单测改动文件：`pnpm test src/renderer/src/<file>.test.tsx --maxWorkers=2`。
- 真实界面用 `$electron` skill + Playwright CDP 截图（见 `AGENTS.md`）。

## 5. 约束 / 坑

- **Store 规则**（`AGENTS.md` + `src/renderer/src/store/AGENTS.md`）：读用 `useAppStoreKey` / `useAppStoreEntry` / `useAppStoreFields`，写用 `appStoreActions`；不要直接 `useStore` 整表订阅（有 host-list-render / whole-hot-map-selector 等棘轮）。
- **设计系统**：不新造颜色/字号/阴影，用 `docs/STYLEGUIDE.md` + `assets/main.css` token + `components/ui/` 原语。
- React Compiler 有 baseline（`config/react-compiler-bailout-baseline.txt`、`react-compiler-hazard-baseline.txt`、`react-compiler-uncompiled-files.txt`），新组件要能被编译。
- 截图只用 dev + 种子数据 / fixtures / mockup，**不要真实数据**。
- 不抢焦点：后台启动用 `LANY_BACKGROUND_LAUNCH=1`。

## 6. 源码索引

- `src/renderer/src/main.tsx:1`
- `src/renderer/src/App.tsx:1`
- `src/renderer/src/app-shell/AppWorkspaceShell.tsx`
- `src/renderer/src/store/use-app-store-keys.ts`、`src/renderer/src/store/actions.ts`、`src/renderer/src/store/AGENTS.md`
- `docs/STYLEGUIDE.md`、`src/renderer/src/assets/main.css`
