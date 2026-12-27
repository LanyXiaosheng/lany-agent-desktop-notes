# 14 · 手机端（mobile/ · Expo React Native）

> 对应图 1：`mobile/`（4,441 files（排除 node_modules）· Expo / React Native 伴侣 App · 独立 lockfile）
> 复刻阶段：**4 客户端** ｜ 前置：02（契约）、13（relay / push） ｜ 与 03（mobile allowlist）对齐
> 事实来源：2026-12-20 读 `mobile/package.json`、`ls mobile`、`ls mobile/src`、`ls mobile/rpc-foundation`

## 1. 这一块解决什么

手机上的 Lany Agent 伴侣 App：配对桌面/服务器 → 通过 relay（出站 WSS）或局域网直连 → 用同一套 Runtime RPC 看会话/终端/工作区 → 接 APNs/FCM 推送。手机只能调 03 白名单里的方法。

## 2. 目录与关键文件

| 路径 | 作用（实测） |
|---|---|
| `mobile/package.json` | 包名 `lany-mobile`；scripts：`start`（`node scripts/start-expo.mjs`）、`android`（`expo run:android`）、`ios`（`expo run:ios`）、`native`、`postinstall`（构建 terminal webview engine / katex page style / terminal document script / compressed locale catalogs）、`test`（`vitest run`）、`typecheck`（`config/scripts/typecheck/project-execution/run-typecheck-projects-in-parallel.mjs --project=mobile/tsconfig.json`）、`typecheck:tests`、`rpc:record`、`rpc:diff`、`lint`、`format` |
| `mobile/app/` + `app.config.js` / `app.json` | Expo Router 路由与 App 配置 |
| `mobile/src/pairing/`、`host-credentials/`、`host-catalog/`、`host-descriptors/`、`host-folders/`、`host-screen/`、`host-update-notice/` | 配对、主机凭证、主机目录与主机界面 |
| `mobile/src/transport/` | 传输层：直连（局域网）或 relay（出站 WSS、relay-contract 帧） |
| `mobile/src/session/`、`new-workspace/`、`agents/`、`agent-history/`、`bots/`、`automations/`、`activity/`、`browser/`、`files/`、`mcp-servers/`、`drafts/` | 各业务屏与 RPC 调用 |
| `mobile/src/notifications/` | 推送 token 注册 / 通知（对接 13 的 push 网关） |
| `mobile/src/device-store/`、`platform/`、`hooks/`、`i18n/`、`layout/`、`navigation/`、`components/`、`onboarding/`、`diagnostics/`、`app-update/`、`app-move/`、`accounts/`、`mobile-web-shell/` | 设备存储、平台适配、i18n、导航与通用组件 |
| `mobile/rpc-foundation/` | RPC 基础（含 `goldens/`、`live-probe/`、`pilot-scenarios.json`、`settings-recording-coverage.json` 等录制/回归资产） |
| `mobile/{modules,packages,patches,scripts,fastlane,locales,assets}` | 原生模块、本地包（如 `expo-two-way-audio`）、patch、脚本、发布（Fastlane）、本地化 |
| `mobile/scripts/rpc-recording.mts` / `rpc-diff.mts` | RPC 录制与差异工具（`rpc:record` / `rpc:diff`） |

## 3. 复刻步骤

1. 建 `mobile/` 独立项目：`package.json`（`lany-mobile`）、`app.config.js`、`app.json`、`metro.config.js`、`babel.config.js`、自己的 `pnpm-lock.yaml`；`postinstall` 脚本先做占位。
2. 写 `mobile/src/transport/`：先实现直连（局域网地址 + 配对 token），再加 relay 出站 WSS（帧格式来自 13 的 `relay-contract`，与 `src/shared/remote-runtime/relay/` 对齐）。
3. 写 `mobile/src/pairing/` + `host-credentials/`：扫码/输入配对票据 → 存设备凭证 → 调 `pairing/*` RPC。
4. 写 `mobile/src/host-catalog/` + `host-screen/` + `session/`：列主机 → 进主机 → 列会话/终端/工作区（方法限于 03 的 `runtime-rpc-mobile-method-allowlist.ts`）。
5. 写 `mobile/src/notifications/`：向 push 网关注册 native push token（配对后由桌面/网关流程完成会话）。
6. 补 `device-store/`、`i18n/`、`navigation/`、`components/`、`app/` 路由与各功能屏。
7. 加 `rpc-foundation/` 的 goldens 与 `scripts/rpc-recording.mts` / `rpc-diff.mts` 做契约回归；`modules/`、`packages/`、`patches/` 放原生依赖。

## 4. 验收

- `cd mobile && pnpm typecheck` exit 0。
- `cd mobile && pnpm test`（或 `pnpm test <file>` 定点）通过。
- 桌面/服务器配对后，手机能连上并看到主机列表；断 relay 时直连可用。

## 5. 约束 / 坑

- **独立 lockfile / workspace**：不要把它加进根 `pnpm-workspace.yaml`（见 `pnpm-workspace.yaml` 顶部注释）。
- **方法白名单**：手机只能调 `src/main/runtime/rpc/server/runtime-rpc-mobile-method-allowlist.ts` 里的方法；桌面新增能力要同步 allowlist + 能力协商。
- **契约回归**：改 RPC 相关代码要跑 `rpc:record` / `rpc:diff`，保持 `rpc-foundation` goldens 一致。
- 构建要在真实设备/模拟器上验证时注意不抢桌面焦点（先建模拟器再跑；不 `app.focus()` 桌面窗口）。
- 原生依赖改动走 `modules/` / `packages/` + `patches/`，别直接改 `node_modules`。

## 6. 源码索引

- `mobile/package.json`
- `mobile/src/transport/`、`mobile/src/pairing/`、`mobile/src/session/`、`mobile/src/host-screen/`
- `mobile/rpc-foundation/`
- `src/main/runtime/rpc/server/runtime-rpc-mobile-method-allowlist.ts`
- `src/main/runtime/rpc/server/runtime-rpc-mobile-pairing.ts`
