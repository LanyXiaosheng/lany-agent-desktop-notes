# 11 · 原生模块全景（24 个 Native 模块）与工程治理棘轮体系

> **本章吃透目标**：一网打尽仓库下全部 **24 个 `native/*` 原生扩展 + `@lany/process-host`** 的语言、系统 API 与跨 Worktree 安全预编译机制；彻底掌握 Lany 在 4 万文件超大规模下维持代码质量不腐烂的秘密武器——**50+ Ratchet 棘轮自动门禁、Oxlint `@shadcn/lint`、15 条 ast-grep 规则与 Bun AOT 单文件编译/多平台发版流水线**。

---

## 1. 核心工程问题（Why）

为什么一个 Electron + TypeScript 项目里要写 **24 个** Rust / Swift / Objective-C / C++ / C / Python / PowerShell 原生模块，还要配 **50+ 个静态分析与棘轮脚本**？
1. **操作系统能力盲区**：Electron/Node 拿不到无死锁脱离式 PTY、APFS `clonefile`、不触发恢复的 SQLite 字节范围锁、macOS `NSEvent` 触控板回退抬手、Windows DPAPI 原生调用、Wayland 无输入序列剪贴板发布；
2. **多 Worktree 并发编译踩踏**：开发者同时在 5 个 Worktree 里跑构建，因为 pnpm 硬链接共享 `node_modules`，直接原地编 `node-pty` 会把隔壁正在运行的 `.node` 二进制覆盖崩溃；
3. **大仓防“破窗效应”**：单靠 Code Review 管不住 4 万文件里谁偷偷在 Runtime 引了 `electron`、谁写了 `useAppStore(s => s.worktrees)` 整表订阅、谁在 Daemon 写了 `spawnSync`、或者新版本不小心破坏了旧版终端热交接协议——必须用**只降不升的自动化棘轮（Ratchet）**锁死底线。

---

## 2. 原生模块全景地图（24 个 `native/*` + 1 个 `src/packages/`）

### 2.1 共享子进程基础设施包
- **`src/packages/process-host`**（`@lany/process-host`，TypeScript → CJS `dist/` + `lany-source` 导出条件，`package.json:1-153`）：全仓统一子进程层（`runProcess` / `spawnProcess` / `forkProcess`、有界输出缓冲、POSIX 进程组 + Windows 进程树强杀、Windows cmd-shim 引号转义、WSL 白名单锁存）。

### 2.2 24 个 `native/*` 模块按领域分类总表（全量实测溯源）

| 类别 | 模块目录 | 实现语言 / 机制 | 解决的核心系统问题（溯源） |
|---|---|---|---|
| **核心运行时（2）** | `native/lany-terminal-host` | **Rust** (`serde`/`libc`) | 独立 PTY 宿主（`pty-bridge-v1`），Unix 直接 `openpty`/`fork`/`exec`，Win32 ConPTY + Job Object（见 [03](03-terminal-plane-daemon-and-rust-pty.md)） |
| | `native/lany-sidecar` | **Rust** | 跨平台文件系统监听 sidecar，NDJSON 聚合输出（macOS FSEvents + `SeenCreatedCache`、Linux `inotify` + `eventfd`、Windows `ReadDirectoryChangesW`、浅层 `.git` 模式，`Cargo.toml:1-15`） |
| **存储与进程底盘（3）** | `native/worktree-cow-clone` | **C** | APFS `clonefile` / Linux `FICLONE` 零拷贝克隆 + 8 线程 Git Index Stat 修补 + `RENAME_EXCL` 原子发布（见 [05](05-workspaces-git-and-remote-hosts.md)） |
| | `native/journal-file-lock` | **C** | 直接 `fcntl(F_SETLK)` 抢占 SQLite `0x40000000` 字节锁（Win 用 `FILE_SHARE_DELETE`）安全退役旧日志库（见 [07](07-persistence-sqlite-profiles-and-security.md)） |
| | `native/provider-exec` | **C** | `lany-provider-exec` POSIX 包装器：新建会话、父管道看门狗、fd-7 CLI 输入协议（`--cli-input-fd7`、`--exec-without-inherited-fds`，`provider-exec.c:1-12`） |
| **Computer-Use（3）** | `native/computer-use-macos` | **Swift 6.0 SPM** | `Lany Computer Use.app`，AX + CoreGraphics + ScreenCaptureKit，走带令牌 Unix Socket |
| | `native/computer-use-linux` | **Python 3** | Linux AT-SPI 无障碍树与桌面操作桥（`runtime.py:1-12`） |
| | `native/computer-use-windows` | **PowerShell + 内联 C#** | `-Serve` 持久模式 Windows UI 自动化（`runtime.ps1:1-12`） |
| **macOS 专项（8）** | `native/macos-history-swipe` | **ObjC / N-API** | `lany_history_swipe.node`：监听 AppKit `NSEvent` 触控板历史滑动 `begin/lift/cancel` |
| | `native/macos-menu-dead-key` | **ObjC / N-API** | `lany_menu_dead_key.node`：swizzle `-[NSMenu performKeyEquivalent:]` 修复 macOS 27+ 小键盘死键 `NSInvalidArgumentException` |
| | `native/macos-shipit-scheduling` | **ObjC / N-API** | `lany_shipit_scheduling.node`：hook `+[SQRLShipItLauncher shipItJobDictionary]` 注入 `ProcessType: Interactive` 加速 Squirrel 更新 |
| | `native/menu-bar-macos` | **Swift (AppKit)** | `lany-menu-bar` 状态栏独立进程，stdio JSON 驱动菜单快照与退出指令 |
| | `native/keyboard-layout-macos` | **Swift (Carbon TIS)** | `lany-keyboard-layout` 抓取当前键盘输入源与键位映射 |
| | `native/notification-status-macos` | **Swift (`UserNotifications`)** | 在签名 Bundle 上下文中查询系统通知授权状态 |
| | `native/process-footprint-macos` | **Swift (`libproc`)** | `proc_pid_rusage(RUSAGE_INFO_V0)` 输出进程真实物理内存占用 `phys_footprint` |
| | `native/socket-owner-macos` | **Swift (`libproc`)** | `proc_pidfdinfo(socket_fdinfo)` 按当前 UID 判定本地 TCP 四元组归属（`"own" | "none"`） |
| **Windows 专项（6）** | `native/windows-agent-hook` | **Rust** | `lany-agent-hook.exe` 原生 Hook 客户端，免 `cmd.exe`/`curl.exe` 启动开销 |
| | `native/windows-cli-launcher` | **Rust** | `lany.exe` + `lany-administrator-restart.exe`，绕开 `cmd.exe` `%*` 换行截断与 MSIL 误报 |
| | `native/windows-notifications` | **C++ / N-API v8** | `@lany/windows-notifications` 读取系统专注助手（Focus Assist）抑制状态 |
| | `native/windows-power` | **C++ / N-API (`powrprof`)** | `@lany/windows-power` 管理进程内电源请求与 Modern Standby 探测 |
| | `native/windows-registry` | **C++ / N-API (`advapi32`)** | `@lany/windows-registry` 只读枚举注册表键值 |
| | `native/windows-security` | **C++ / N-API (`crypt32`/`iphlpapi`)** | `@lany/windows-security`：DACL、隔离子进程句柄继承、TCP 属主查询、DPAPI `CryptUnprotectData` |
| **Linux 专项（2）** | `native/wayland-clipboard` | **C (`libwayland-client`)** | 经 `ext_data_control_v1` / `zwlr_data_control_v1`（及 X11 回退）无需 Chromium input serial 发布剪贴板 |
| | `native/linux-launcher-badge` | **Python 3 (D-Bus)** | 持久会话 D-Bus 发布 `com.canonical.Unity.LauncherEntry.Update` 角标数 |

### 2.3 跨 Worktree 零踩踏的原生编译加载机制
- **平台编排**（`config/scripts/native-build/composition/build-native-for-platform.mjs:10-76`）：按 `win32`/`linux`/`darwin` 并行构建对应 helper（macOS 支持 `LANY_REUSE_MACOS_NATIVE_HELPERS=1` 复用缓存）。
- **子进程隔离验活 + 临时目录原子发布**（`config/scripts/native-build/node-addons/ensure-native-runtime.mjs:47-97,179-210,311-381`、`shared-native-build.mjs:89-160`）：
  1. 先起一个干净子进程跑 `--check-only` 试加载（避免原生 `.node` 崩溃污染主脚本）；
  2. 对 pnpm 跨 Worktree 共享的原生包（`node-pty`、`@vscode/windows-process-tree`），在**临时 scratch 目录编译**（`compileInScratchCopy`）→ 子进程验证加载成功（`checkNativeBuildDirLoads`）→ 原子发布到 `build/lany-napi-<platform>-<arch>`（`publishSharedTree`），彻底避免多 Worktree 并发构建互相踩碎正在加载的 `.node` 文件！

---

## 3. 工程治理护城河：50+ Ratchet 棘轮、Oxlint 与 ast-grep

### 3.1 棘轮原理（Ratchet = 历史债冻结，新债零容忍，只降不升）
- **统一并行调度器**（`config/scripts/static-analysis/ratchet-runner/run-ratchets.mjs:11-128`）：自动发现 `config/scripts` 下全部 `check-*-ratchet(s).mjs`，重任务（React Compiler、Legacy Relay Fence）优先调度，按 `availableParallelism()` 并发执行，支持 Bun 加速。

| 核心门禁脚本 | 锁死的工程不变量 | 精确溯源 |
|---|---|---|
| `check-runtime-electron-ratchet.mjs` | **零基线**：用 `esbuild` 元文件追踪 `lany-runtime.ts`、`runtime-rpc.ts`、`lanyd/main.ts`、`src/cli/index.ts` 及所有 `STRUCTURED_CHAT_LANES`，任何传递导入 `electron` 即红灯 | `config/scripts/static-analysis/process-boundaries/check-runtime-electron-ratchet.mjs:16-169` |
| `check-daemon-protocol-crossing.mjs` | 对比最新 `vX.Y.Z` Git Tag，强保新版本 Daemon 能热接管上一正式版的活跃终端（`canAttach(candidate, release)`） | `config/scripts/daemon-protocol/admission/check-daemon-protocol-crossing.mjs:30-109` |
| `check-daemon-blocking-call-ratchet.mjs` | 扫描 `daemon`/`pty`/`runtime`/`lanyd` 的同步阻塞调用（`execFileSync`/`spawnSync`/`writeSync` 等），只降不升 | `config/scripts/static-analysis/ratchets/runtime-lifecycle/check-daemon-blocking-call-ratchet.mjs:8-70` |
| `check-whole-hot-map-selector-ratchet.mjs` | 禁止前端组件订阅整个 Record Map 或通配符 Store（`app-store-performance`），强迫使用 `useAppStoreEntry`/`Key` | `config/scripts/static-analysis/ratchets/renderer-state/check-whole-hot-map-selector-ratchet.mjs:10-75` |
| `check-layout-writer-ratchets.mjs` | 用 TypeScript AST 强控只有 3 个授权模块允许直接写布局/选择状态，杜绝状态撕裂 | `config/scripts/static-analysis/ratchets/renderer-state/check-layout-writer-ratchets.mjs:19-145` |
| `check-max-lines-ratchet.mjs` | 冻结单文件行数超标豁免（默认上限：`.ts` 300 / `.tsx` 400 / `.mjs` 600 / 测试 800） | `config/scripts/static-analysis/ratchets/source-budget/check-max-lines-ratchet.mjs:15-115` |

### 3.2 Oxlint、Design System 与 ast-grep
- **`.oxlintrc.json`**：启用 `typescript`/`react`/`react-hooks`/`react-perf`/`unicorn`；强制 `type` 优于 `interface`、禁 `any`、用 `no-restricted-imports` 阻断急切导入重依赖（`@linear/sdk`、`ssh2`、`@hugeicons` 根包）与在 `backend/**` 引 `electron`。
- **`config/oxlint-design-system.json:1-54`**：加载 `@shadcn/lint` 插件强制 `shadcn/no-restyle`（仅放行 layout）、`shadcn/no-raw-colors`（禁止写死十六进制色值破坏主题切换）、`shadcn/require-static-classes`。
- **`config/sgconfig.yml:1-9`**：运行 15 条 `ast-grep` 结构化规则（`bots-no-local-target`、`claude-chat-entrypoint`、`main-worker-thread-spawn`、`no-bare-ripgrep-spawn`、`no-bare-taskkill`、`no-eager-qrcode-import`、`profile-full-save-callers`、`renderer-intl-ui-locale` 等）并自带 `rule-tests`。
- **`pnpm lint`**（`config/scripts/preflight/changed-checks/run-lint.mjs:11-66`）：一次性并发执行 **54 步检查（`LINT_STEPS`）**；日常本地开发则跑 `pnpm check:changed` 只校验改动文件，且 `AGENTS.md:1-60` 明确**禁止裸跑 `tsc`**，必须用 `pnpm tc:node | tc:web | tc:cli`。

---

## 4. Bun AOT 单文件编译与多端发版流水线

1. **Bun AOT 统一运行时二进制**（`config/scripts/desktop-build/build-desktop-bun-aot-runtime.mjs:1-200`、`lany-runtime-bun-entry.ts:1-48`）：
   - 通过 `bun build --compile --aot --minify --trim` 把 `lany` CLI、`daemon-entry`、`daemon-relay-entry`、`backend-entry`、`session-scanner-service-entry`、`computer-sidecar` 与 7 个高频 Worker 打包成**单个原生可执行文件 `lany-runtime`**，并自带 `--version`、`--lany-internal-child` 与 IPC 冒烟测试。
2. **Electron-Vite 生产防泄漏校验**（`config/scripts/desktop-build/execution/run-electron-vite-build.mjs:1-88`）：
   - 构建后自动执行 `verifyPreloadOutput`、`verifyProductionTestSeamsInTarget`（确保生产包绝不泄漏测试后门）与 `verifyRendererBootGraph`。
3. **CI & Release 矩阵（`.github/workflows/`）**：
   - **PR 门禁**（`pr.yml`）：稀疏检出路由变更范围 + 32 分片单元测试矩阵 + `preflight` / `typecheck:ci` / `preflight_generated` / `preflight_ratchets`；
   - **Cloud 安全门禁**（`cloud-verify.yml`）：Gitleaks + TruffleHog 密钥扫描 + `pnpm audit` + Trivy 容器漏洞/SBOM 阻断 + Postgres 16 集成测试；
   - **发版管线**：`release-cut.yml`（自动化 `rc/patch/minor/major` 发版编排，联动 macOS Intel/arm64 签名公证）、`desktop-release.yml`（个人多端发行 + 可选 Android APK 侧载构建）、`release-windows-azure-twin.yml`（Azure 签名并发布至 R2 `downloads.lanyxiaosheng.com`）。

---

## 5. 吃透自检题

1. **追问 1**：如果在 `src/main/native-chat/` 里不小心 `import { app } from 'electron'`，为什么不用等部署 `lany serve` 就能立刻被抓出来？

    ??? tip "展开参考答案与源码核对"
        `check-runtime-electron-ratchet.mjs` 用 `esbuild` 元文件追踪 `STRUCTURED_CHAT_LANES`（包含 `native-chat`、`claude`、`codex`、`acp` 等）的完整依赖图，基线为零，任何直接或间接 `electron` 导入都会直接让 CI 红灯。见 `config/scripts/static-analysis/process-boundaries/check-runtime-electron-ratchet.mjs:16-169`。

2. **追问 2**：多个 Worktree 同时执行 `pnpm test` 时，怎么防止大家同时编译 `node-pty` 把共享的 pnpm store 写坏？

    ??? tip "展开参考答案与源码核对"
        `ensureSharedNativeBuild` 先在临时 scratch 目录编译（`compileInScratchCopy`），起独立子进程校验可加载（`checkNativeBuildDirLoads`），通过后再原子发布到 `build/lany-napi-<platform>-<arch>`（`publishSharedTree`）。见 `config/scripts/native-build/node-addons/shared-native-build.mjs:89-160`。

3. **追问 3**：`lany-runtime` Bun AOT 单文件二进制里到底装了哪些子入口？怎么区分当前启动的是 CLI 还是 Daemon？

    ??? tip "展开参考答案与源码核对"
        内嵌 `lany` CLI（默认入口）、`daemon-entry`、`daemon-relay-entry`、`backend-entry`、`session-scanner-service-entry`、`computer-sidecar` 与 7 个高频 Worker，通过 `--lany-internal-child` 参数分发到对应内部子进程入口。见 `config/scripts/desktop-build/build-desktop-bun-aot-runtime.mjs:1-200` 与 `lany-runtime-bun-entry.ts:1-48`。
