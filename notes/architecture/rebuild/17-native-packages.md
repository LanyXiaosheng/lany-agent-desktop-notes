# 17 · 原生模块与共享包（native/* · src/packages/process-host）

> 对应图 1：`native/`（24 个目录）· `src/packages/process-host/`
> 复刻阶段：**3 宿主** ｜ 前置：01 ｜ 被 08（terminal host）、05/06（Windows/macOS 原生能力）、11（computer-use 等）使用
> 事实来源：2026-12-20 `ls native`、`ls src/packages`、读 `pnpm-workspace.yaml`、`package.json` scripts、`check-process-host-imports.mjs`（经 16）

## 1. 这一块解决什么

- `native/`：跨平台原生能力，24 个目录（Rust / Swift / ObjC / Windows 原生）：PTY 宿主、文件监听 sidecar、Computer Use、Windows 通知/电源/注册表/安全、macOS 菜单栏/手势/调度、剪贴板、worktree COW clone 等。
- `src/packages/process-host/`：包 `@lany/process-host`——子进程执行 / 取消 / 终止的共享实现；外部只能从公共导出导入，受 `check:process-host-imports` 强制。

## 2. 目录与关键文件

| 路径 | 作用（实测） |
|---|---|
| `native/lany-terminal-host/` | Rust PTY 宿主（`pty-bridge-v1`、live handover、detached server / stdio bridge）——详见 08 |
| `native/lany-sidecar/` | 文件监听 sidecar |
| `native/computer-use-{macos,windows,linux}/` | Computer Use 平台实现（`src/main/computer/computer-sidecar.ts` 是 JS 侧入口） |
| `native/windows-notifications/`、`windows-power/`、`windows-registry/`、`windows-security/` | **根 workspace 成员**（`pnpm-workspace.yaml` 显式列出；不是 glob） |
| `native/windows-agent-hook/`、`windows-cli-launcher/` | Windows 其它原生 helper |
| `native/macos-{history-swipe,menu-dead-key,shipit-scheduling}/`、`menu-bar-macos/`、`notification-status-macos/`、`process-footprint-macos/`、`socket-owner-macos/`、`keyboard-layout-macos/`、`linux-launcher-badge/`、`wayland-clipboard/` | 各平台小原生模块 |
| `native/journal-file-lock/`、`worktree-cow-clone/`、`provider-exec/` | 文件锁、worktree copy-on-write clone、provider 执行器 |
| `src/packages/process-host/` | `@lany/process-host` 包；公共导出与子路径 exports；baseline `config/process-host-direct-import-baseline.txt` |
| `config/scripts/native-build/`（`rust-clippy.mjs`、`node-addons/ensure-native-runtime.mjs`） | 原生构建/测试（`pnpm test:rust` → `rust-clippy.mjs --test`；`ensure-native-runtime.mjs --runtime=node|electron`） |
| `config/scripts/workspace-package-build/build-workspace-packages.mjs`（`pnpm build:packages`） | 构建 workspace 包（process-host 等） |
| `config/scripts/workspace/source-exports/workspace-source-exports.mjs` | `lany-source` 条件解析（dev/test 直接吃源码） |
| `docs/agents-md-refs/cross-platform-support.md` | 改平台相关代码前必读 |

## 3. 复刻步骤

1. 建 `src/packages/process-host/`：`package.json`（name `@lany/process-host`、exports 公共入口）、实现子进程执行/取消/终止；外部代码只允许 `import '@lany/process-host'`（或列出的子路径）。
2. 在 `pnpm-workspace.yaml` 的 `packages:` 加 `src/packages/*`（01 已写）；写 `config/scripts/workspace/source-exports/workspace-source-exports.mjs` 解析 `lany-source` 条件。
3. 建 `config/scripts/workspace-package-build/build-workspace-packages.mjs`（`pnpm build:packages`）与 `config/scripts/native-build/`（`rust-clippy.mjs`、`node-addons/ensure-native-runtime.mjs`）。
4. 需要 Windows npm 原生包时，在 `pnpm-workspace.yaml` **显式**加 `native/windows-notifications` 等 4 个（不要用 glob——顶部注释说明原因）。
5. 再按需建其它 `native/<name>/` crate/module；`native/lany-terminal-host/` 的协议与实现见 08（08 依赖本节建好的 Rust 构建/测试脚本，所以先做 17 再做 08）。
6. 加边界检查：`config/scripts/static-analysis/process-boundaries/check-process-host-imports.mjs` + `config/process-host-direct-import-baseline.txt`（见 16）。
7. 在 `electron-builder` 打包配置（`config/electron-builder.config.cjs`）里登记需要随包分发的原生资源（如 `config/packaged-*.cjs` 列出的资源清单）。

## 4. 验收

- `pnpm build:packages` exit 0。
- `pnpm check:process-host-imports` exit 0。
- `pnpm test:rust` exit 0（动了 Rust）。
- `pnpm tc:node` exit 0；`native/windows-*` 的 4 个 workspace 能 `pnpm -r list` 看到（在对应平台）。

## 5. 约束 / 坑

- **平台分支必须在运行时 guard**（跨平台一等公民）；改平台特定代码前读 `docs/agents-md-refs/cross-platform-support.md`。
- `@lany/process-host` 边界：包外只能公共导出，包内不能 import 包外源码；`child_process` 直接使用受 baseline 限制（只降不升）。
- `native/windows-*` 用显式 workspace 条目（顶部注释：避免 `file:` 依赖重链删掉 `binding.gyp`）。
- Rust 宿主保持「瘦」：`lany-terminal-host` 不做 VT 模拟 / 领域概念 / FD 传递（`daemon-protocol-bump.test.ts` 守卫）。
- 打包资源清单在 `config/packaged-*.cjs`，新增原生二进制要登记，否则发布包缺文件。

## 6. 源码索引

- `pnpm-workspace.yaml`（`packages:`、`allowBuilds:`）
- `src/packages/process-host/package.json`
- `config/scripts/native-build/rust-clippy.mjs`
- `config/scripts/static-analysis/process-boundaries/check-process-host-imports.mjs`
- `docs/agents-md-refs/cross-platform-support.md`
