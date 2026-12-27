# Lany Agent · 代码级架构图与目录地图（架构师版）

> 来源：halfbeak 工作区本地笔记（已发布到 lany-agent-desktop-notes）。最后更新：2026-12-20
> 仓库：`halfbeak` 工作区，分支 `LanyXiaosheng/commit-changes`
> 配套：业务/分层解读见 `notes/architecture/lany-project-architecture.md`；本文件专注 **代码与目录层面的架构图、依赖规则、改动落点**。
> 事实口径：图中的目录、入口文件、脚本名均来自 2026-12-20 对仓库的实测（`ls`/`find`/读脚本）。标「（推断）」的是架构观察，不是仓库原文。

---

## 0. 视图索引（4+1 架构视图）

| 视图 | 回答什么问题 | 本文位置 |
|---|---|---|
| 逻辑视图 | 代码按目录怎么组织、每个目录负责什么、依赖方向是什么 | §1 图 1（目录结构排版）· §3 职责矩阵 |
| 进程 / 部署视图 | 真正跑起来有哪些进程 / 服务、谁调用谁、用什么协议 | §2 图 2 · §6 构建产物 |
| 开发视图 | 目录怎么组织、哪些依赖是**被 CI 强制的**、改东西该落在哪 | §4 依赖规则 · §5 关键接缝 |
| 物理视图 | 桌面 / 远程服务器 / 手机 / 云端的部署边界 | 图 2 右侧 + §2 协议表 |
| 场景视图 | 一条真实请求怎样穿过各层 | §7 时序图 |

图文件（可直接在浏览器/预览里放大看，矢量图不失真）：

- `notes/architecture/assets/lany-code-architecture.svg` / `.png`（图 1）
- `notes/architecture/assets/lany-runtime-topology.svg` / `.png`（图 2）

---

## 1. 图 1 · 代码目录结构架构图（按仓库目录排版）

![Lany Agent 代码目录结构架构图](assets/lany-code-architecture.png)

矢量版：`assets/lany-code-architecture.svg`

### 怎么读这张图

- **嵌套关系 = 目录层级**：最外层 `halfbeak/`（仓库根）→ `src/` 与 `cloud/`、`mobile/`、`native/`、`config/`、`docs/`、`tests/`、`skills/`、`.github/workflows/` 并列 → 再展开到各自子目录。
- **一个矩形 = 一个真实目录/容器**；标题是目录名（等宽粗体），副行是关键入口文件，列表行是它下面的真实子目录/文件。`src/main/` 有 173 个顶层目录，所以拆成 ①–⑨ 九格聚类，格内仍全部是真实目录名。
- **颜色 = 类别**：紫=宿主/核心、蓝=客户端、青=共享契约、黄=终端/原生、玫红=云端、灰=治理/基座。
- **逐块复刻**：图里每个目录块都有对应的复刻指南，索引在 `notes/architecture/rebuild/README.md`（白话版 `00-plain-language.md` + 01–21 篇，按「地基 → 契约 → 核心 → 宿主 → 客户端 → 治理」顺序编排）。

### Mermaid 可编辑版（目录树）

```mermaid
flowchart TB
  ROOT["halfbeak/"]
  ROOT --> SRC["src/"]
  ROOT --> CLOUD["cloud/"]
  ROOT --> MOBILE["mobile/"]
  ROOT --> NATIVE["native/"]
  ROOT --> CONFIG["config/"]
  ROOT --> DOCS["docs/"]
  ROOT --> TESTS["tests/"]
  ROOT --> SKILLS["skills/"]
  ROOT --> GH[".github/workflows/"]
  SRC --> MAIN["src/main/ · 173 个顶层目录（①–⑨）"]
  SRC --> R["src/renderer/"]
  SRC --> P["src/preload/"]
  SRC --> SH["src/shared/"]
  SRC --> CLI["src/cli/"]
  SRC --> PKG["src/packages/process-host/"]
  MAIN --> M1["① 入口与宿主 · ② 运行时核心 · ③ Agent 适配"]
  MAIN --> M2["④ 终端/进程 · ⑤ 状态/安全 · ⑥ 集成"]
  MAIN --> M3["⑦ 工具面 · ⑧ 扩展 · ⑨ 平台/观测"]
```

---

## 2. 图 2 · 运行时拓扑与协议（进程 / 部署级）

![Lany Agent 运行时拓扑与协议](assets/lany-runtime-topology.png)

矢量版：`assets/lany-runtime-topology.svg`

### 读图要点

1. **Electron 桌面不是一个进程**：Renderer（沙箱）→ Preload（白名单桥）→ Main（窗口/系统集成）→ Backend Utility Process（运行时核心）→ Terminal Daemon（终端会话）→ `lany-terminal-host`（Rust，真正持有 OS PTY）→ Agent CLI。Worker Threads 由 Backend 派发，避免阻塞主循环。
2. **同一个运行时核心有两个宿主**：桌面里的 `backend/backend-entry.ts` 和 headless 的 `src/main/lanyd/main.ts`（`lany serve`）都走 `activateBackendRuntime`（`src/main/backend/core-runtime-activation.ts`；共同入口 `activateBackendServices` 在 `service-composition.ts`）。图中紫色虚线即「同核心」关系。
3. **云的箭头就是协议边界**：
   - 桌面 ↔ 手机：双方各自向 relay 开出站 WebSocket，relay 拼接帧（`cloud/packages/relay-contract`）。
   - 桌面 ↔ 推送：`cloud/apps/push` 用 X25519 挑战换 24 小时会话，再走 APNs / FCM（`cloud/README.md`）。
   - 连接器事件：Slack / GitHub / Linear → `cloud/apps/connector-wake`（`connector-contract`）。
   - 边缘路由：`cloud/apps/relay-edge`（Cloudflare Worker）与 `relay`（director/cell，`LANY_RELAY_ROLE`）。
4. **本地优先**：整块 Cloud 是可选连接件；没有云，桌面 / CLI / `lany serve` 仍然完整工作。

---

## 3. 目录级职责矩阵

### 3.1 顶层目录

| 目录 | 层 | 职责 | 关键入口 / 约束 |
|---|---|---|---|
| `src/main` | L2–L4 | Electron 主进程 + 运行时核心 + daemon + 全部 Agent 适配 + 平台集成（173 个顶层子目录） | `index.ts`、`backend/backend-entry.ts`、`lanyd/main.ts`、`daemon/daemon-entry.ts` |
| `src/renderer` | L1 | React 19 桌面 UI、store、i18n、组件 | `src/renderer/src/main.tsx`、`src/renderer/src/App.tsx`、`src/renderer/src/app-shell/`；store 读写必须走 `@/store/use-app-store-keys` 与 `appStoreActions`（`src/renderer/src/store/AGENTS.md`） |
| `src/preload` | L1 | contextBridge 白名单 API | `index.ts`、`api-types.ts`、`api/*-bridge.ts`；sandbox preload 只允许白名单导入（见 §4） |
| `src/shared` | 基座 | 跨端契约与纯逻辑（141 个顶层子目录） | `rpc-contract/`、`remote-runtime/`、`plugins/`、`worktree/`、`orchestration/`；**Electron-free** |
| `src/cli` | L1 | `lany` CLI（客户端角色接运行时） | `index.ts`、`cli-main.ts`、`specs/`、`runtime/client.ts`；产物 `out/cli/index.js`（`package.json` `bin`） |
| `src/packages/process-host` | 基座 | 子进程执行 / 取消 / 终止共享包 | 根 workspace 成员；外部只能从 `@lany/process-host` 公共导出导入（见 §4） |
| `mobile` | L1 | Expo / React Native 伴侣 App | 独立 workspace + 独立 lockfile；`mobile/src/{pairing,transport,session,…}` |
| `cloud` | L5 | relay / push / relay-edge / connector-wake / fence-broker + 契约与数据包 | 独立 workspace；`cloud/apps/*`（6 个）、`cloud/packages/*`（5 个：`relay-contract`、`push-contract`、`connector-contract`、`cloud-database`、`postgres-schema`） |
| `docs/site` | 文档 | Next.js + Fumadocs 文档站（`/docs`） | 独立安装；刻意不是根 workspace 成员（`docs/site/README.md`） |
| `docs/reference`、`docs/schemas` | 文档 | 插件 manifest / host API / 主题 token 等参考与 JSON Schema | 其中 `docs/schemas/plugins/*.json` 与 4 个 `plugin-*.md` 是**生成物**（`pnpm generate:plugin-schemas`，别手改）；其余 `plugin-*.md` 为手写 |
| `native` | L4 | Rust / Swift / ObjC / Windows 原生模块（24 个目录） | `lany-terminal-host`（PTY）、`lany-sidecar`（文件监听）、`computer-use-*`、`windows-*` |
| `config` | 治理 | 构建、代码生成、静态分析、棘轮、CI 选择脚本（1009 个文件） | `config/scripts/`、`config/*-baseline.txt`、`config/build-plugins/` |
| `tests` | 验证 | Playwright E2E、golden journeys、组件 fixture | `tests/e2e`、`tests/component-fixtures` |
| `skills` | 扩展 | 可安装的 Agent Skill | `skills/lany-cli`、`skills/lany-plugin-authoring`、`skills/orchestration` 等 |
| `.github/workflows` | 治理 | 59 条 workflow（58 个 `.yml` + 1 个 `.yaml`） | PR、unit、e2e、mobile release、release-cut、docs、cloud-verify… |

### 3.2 `src/main` 内部聚类（173 个顶层目录怎么记）

| 聚类 | 代表目录 | 说明 |
|---|---|---|
| 入点与宿主 | `index.ts`、`startup/`、`window/`、`ipc/`、`backend/`、`backend-desktop/`、`core-desktop/`、`lanyd/`、`server/`、`managed-server/` | Main 入口、IPC、backend supervisor、headless 宿主 |
| 运行时核心 | `runtime/`（35 个顶层子目录：`rpc/`、`construction/`、`session-*`、`terminal/`、`orchestration/`、`mobile-*-relay/`…）、`workspaces/`、`workspace-hooks/`、`project-groups/`、`automations/`、`bots/` | `lany-runtime.ts` 组合服务；`runtime/rpc/methods` 有 864 个 `.ts` 文件（含 210 个 `*.test.ts`） |
| Agent 适配 | `agent-launch/`、`agent-hooks/`、`native-chat/`、`acp/`、`jsonl-rpc/`、`provider-process/`、`provider-relay/`、`providers/`，以及 `claude/`、`codex/`、`gemini/`、`cursor/`、`grok/`、`opencode/`、`qwen-code/`、`droid/` 等几十个 provider 目录 | 一个 agent 一个目录：启动参数、hooks、状态、用量、结构化 Chat |
| 终端 / 原生 | `daemon/`、`pty/`、`worker-threads/`、`utility-worker-host/`、`worker-thread-child-process/` | daemon 拥有终端语义；Rust 只持有 PTY |
| 状态 / 安全 | `persistence/`、`sqlite/`、`lany-profiles/`、`credentials/`、`macos-keychain/`、`windows-dpapi/`、`linux-secret-service/` | 原子快照、SQLite、profile 隔离、系统钥匙串 |
| 集成 | `git/`、`github/`、`gitlab/`、`gitea/`、`bitbucket/`、`jira/`、`linear/`、`google/`、`composio/`、`webhooks/`、`local-connectors/`、`connector-cloud/` | 代码托管 / 工单 / 外部服务 |
| 工具面 | `browser/`、`computer/`、`emulator/`、`notebook/`、`editor/`、`media/`、`speech/`、`text-generation/`、`ai-vault/`、`ai-vault-search/`、`memory/` | 内置浏览器、Computer Use、模拟器、AI Vault |
| 扩展 | `plugins/`、`theme/`、`warp-themes/`、`mcp-servers/`、`mcp-skills/`、`skills/` | 插件宿主、MCP、Skill |
| 平台 / 观测 | `network/`、`filesystem/`、`ports/`、`system/`、`wsl/`、`ssh/`、`windows/`、`updater/`、`notifications/`、`observability/`、`diagnostics/`、`crash-reporting/`、`telemetry/`、`usage/`、`rate-limits/`、`stats/` | 跨平台、更新、遥测、诊断 |

> 统计口径：`find src/main -maxdepth 1 -mindepth 1 -type d | wc -l` = **173**；`src/main/runtime` = **35**；`src/shared` = **141**；`src/renderer/src/components` = **101**。

### 3.3 仓库目录树（精简）

```text
halfbeak/
├─ src/
│  ├─ main/                  # Electron Main + Runtime Core + Daemon + Agent 适配
│  │  ├─ index.ts            # Electron 主进程入口
│  │  ├─ backend/            # backend-entry.ts / core-runtime-activation.ts / service-composition.ts
│  │  ├─ backend-desktop/    # BackendSupervisor（utility process 监管）
│  │  ├─ lanyd/              # headless 宿主：lany serve
│  │  ├─ runtime/            # LanyRuntimeService + rpc/{server,methods} + mobile-*-relay
│  │  ├─ ipc/                # renderer → main 的 IPC handlers
│  │  ├─ daemon/             # 终端守护进程（daemon-entry.ts）
│  │  ├─ workspaces/         # worktree 生命周期（creation/removal/catalog/…）
│  │  ├─ claude/ codex/ gemini/ cursor/ grok/ …   # provider 适配
│  │  ├─ persistence/ sqlite/ lany-profiles/      # 状态与隔离
│  │  └─ …（共 173 个顶层目录）
│  ├─ renderer/src/          # React 19 UI（app-shell / components / store / runtime/rpc）
│  ├─ preload/               # contextBridge 白名单（PreloadApi）
│  ├─ shared/                # 跨端契约（Electron-free）
│  ├─ cli/                   # lany CLI
│  └─ packages/process-host/ # 子进程宿主共享包
├─ mobile/                   # Expo RN（独立 lockfile）
├─ cloud/                    # relay / push / connector workers + contracts（独立 lockfile）
├─ docs/site/                # Next.js 文档站（独立安装）
├─ native/                   # Rust / Swift / ObjC / Windows 原生
├─ config/                   # build / codegen / ratchet / preflight 脚本
├─ tests/                    # Playwright E2E
└─ .github/workflows/        # 59 条 CI 流水线
```

---

## 4. 依赖规则：哪些是**代码里真的被强制**的

这一节是「代码级架构」最硬的部分：规则不是口头约定，而是脚本 + CI 检查。

| 规则 | 具体内容 | 执行器（`package.json` script） |
|---|---|---|
| **运行时 / CLI / 结构化 Chat 必须 Electron-free** | `runtime/lany-runtime.ts`、`runtime/rpc/server/runtime-rpc.ts`、`lanyd/main.ts`、`cli/index.ts` 以及 `src/main/{backend,native-chat,claude,codex,provider-process,acp,jsonl-rpc}`、`src/shared`、`src/packages/process-host/src` 等 lane 的依赖图里出现 `electron` 即失败（baseline 为零） | `config/scripts/static-analysis/process-boundaries/check-runtime-electron-ratchet.mjs`；`pnpm check:runtime-electron-ratchet` |
| **`src/shared` 是纯契约层** | 被上面 lane 覆盖：不导入 Electron，可被 Node / worker / headless 直接加载；`main` / `renderer` / `cli` / `mobile` 都可引用它，但它不反向引用 UI 或 main | 同上 |
| **process-host 只能走公共导出** | 包外代码必须 `import '@lany/process-host'`（或 `exports` 列出的子路径），不能深引 `src/packages/process-host/src/...`；包内代码不能导入包外源码；`child_process` 直接使用被 baseline 限制 | `check-process-host-imports.mjs`、`config/process-host-direct-import-baseline.txt`；`pnpm check:process-host-imports` |
| **兼容目录只能经入口导入** | `src/shared/workspace-layout/old-client` 与 `src/main/remote-layout-snapshot` 只允许列出的 entry 和 importer 导入，防止旧实现继续扩散 | `check-compat-boundary-imports.mjs`；`pnpm check:compat-boundary-imports` |
| **合并入口检查** | 上面两条汇总为 `check-import-boundaries.mjs` | `pnpm check:import-boundaries`（用 `bun` 执行） |
| **sandbox preload 必须自包含 CJS** | 不允许 `import`/动态 `import`/间接 `require`；只允许 `electron`、`electron/common`、`electron/renderer`、`events`、`timers`、`url`（含 `node:` 形式） | `config/scripts/desktop-build/output-contracts/sandbox-preload-imports.mjs`（由 `preload-output-contract.mjs` 调用） |
| **daemon 协议跨版本可接管** | 新版本 daemon 必须能 attach 上一个 stable release 的 daemon（升级不丢活终端）；协议版本递增要进 `PREVIOUS_DAEMON_PROTOCOL_VERSIONS` | `config/scripts/daemon-protocol/admission/check-daemon-protocol-crossing.mjs`；`pnpm check:daemon-protocol-crossing` |
| **主进程 / daemon 不阻塞** | `config/main-blocking-{atomics,crypto,ipc,compression,helper,sqlite}-baseline.txt`、`daemon-blocking-call-baseline.txt` 冻结历史阻塞调用，只许降不许升 | `config/scripts/static-analysis/ratchets/*`；`pnpm check:ratchets` |
| **仓库级棘轮** | `max-lines-baseline.txt`、`host-list-render-baseline.txt`、`path-literal` 等：新代码不得让指标变差 | `config/scripts/static-analysis/ratchet-runner/run-ratchets.mjs`；`pnpm check:ratchets` |
| **workspace 包解析规则** | 根 `pnpm-workspace.yaml` 只收 `native/windows-*` 与 `src/packages/*`；包源码通过 `exports` 的 `lany-source` 条件直接解析（dev/test 不依赖构建产物） | `pnpm-workspace.yaml`、`config/scripts/workspace/source-exports/workspace-source-exports.mjs` |
| **本地只查改动、CI 查全量** | 推送前 `pnpm check:changed`；CI 跑全量 | `config/scripts/preflight/changed-checks/check-changed.mjs`；`pnpm check:changed` |

> 结论：**这个项目的分层主要靠静态检查脚本兜底，而不是靠目录约定**。加一个跨层 import，CI 的 `check:*` 会直接报出来；改 daemon 协议或 RPC 能力，也有对应的脚本兜底。

---

## 5. 关键接缝（Seams）：要改什么，从哪下手

| 需求 | 首选落点 | 同时要看的契约 / 检查 |
|---|---|---|
| 新增一个 Agent provider | `src/main/<agent>/`（参照 `claude/`、`codex/`）+ `src/main/agent-launch/`、`providers/`、`agent-hooks/` | `src/shared/agent-launch/`、`src/shared/agent-status/`；`docs/site/content/docs/agents/supported.mdx` |
| 新增 / 修改一个 RPC 方法 | `src/shared/rpc-contract/<domain>/` 定义 params + `src/main/runtime/rpc/methods/<domain>/` 实现 + `runtime/rpc/server` 注册 | 若新增能力：`src/shared/remote-runtime/protocol/protocol-version.ts`（`RuntimeCapability`）、`runtime-capability-degradation.ts` 与各 `*-runtime-capabilities.ts`（如 `src/shared/remote-runtime/protocol/mobile-runtime-capabilities.ts`）；若开放给手机：`runtime/rpc/server/runtime-rpc-mobile-method-allowlist.ts` |
| 新增 UI 功能 / 面板 | `src/renderer/src/components/<feature>/` + `src/renderer/src/store/` + `src/renderer/src/i18n/` | `docs/STYLEGUIDE.md`、`src/renderer/src/store/AGENTS.md`（`useAppStoreKey` / `useAppStoreEntry` / `useAppStoreFields` + `appStoreActions`）、`src/renderer/src/assets/main.css` token |
| 插件新字段 / 新贡献点 | `src/shared/plugins/manifest/`（`plugin-manifest.ts`、`plugin-manifest-v2-rules.ts`） | 跑 `pnpm generate:plugin-schemas`（生成 `docs/schemas/plugins/*.json` 与 4 个 `docs/reference/plugin-{manifest,catalog,host-api,theme-tokens}.md`；其余 `plugin-*.md` 为手写）；保持四档 `execution` 权限（`data < declarative < sandboxed-ui < trusted-worker`） |
| 持久化 / 状态字段 | `src/main/persistence/`、`src/main/sqlite/`、`src/main/lany-profiles/` | 原子快照（`atomic-snapshot-writer.ts`）、profile 隔离、实例锁（`src/main/lanyd/instance-lock/`） |
| 终端会话 / PTY 相关 | `src/main/daemon/`（TS 语义）+ `native/lany-terminal-host/`（Rust PTY 句柄） | `src/main/daemon/AGENTS.md`（socket 所有权协议）；`pty-bridge-v1`；改协议必须跑 `pnpm check:daemon-protocol-crossing` |
| 云端协议 / 新服务 | `cloud/packages/<name>-contract/` 定义契约 + `cloud/apps/<name>/` 实现 | `cloud/README.md`、`cloud/pnpm-workspace.yaml`、`cloud/packages/{relay,push,connector}-contract`；生产 Terraform 在私有 `lany-cloud` 仓库 |
| 内置 Skill | `skills/<name>/` + `src/cli/skills/guides/...` | 跑 `pnpm generate:bundled-skill-guides`（生成 `src/cli/skills/bundled-skill-guides.ts`）；`pnpm verify:bundled-skill-guides` |
| 原生 helper（Rust/Swift/ObjC/Win） | `native/<name>/` | `config/scripts/native-build/`、`docs/agents-md-refs/cross-platform-support.md`；平台分支必须在运行时 guard |
| 文档 / 站点 | `docs/site/content/docs/**/*.mdx`、`docs/reference/` | `docs/site/scripts/check-seo.mjs`、`check-media-budget.mjs`；`docs/site` 构建与部署在 `.github/workflows/docs.yml` |

---

## 6. 构建入口 → 产物映射

| 目标 | 入口 | 产物 / 说明 |
|---|---|---|
| Electron 主进程（多入口） | `config/build-plugins/main-build-entry-points.ts` 的 `MAIN_BUILD_ENTRY_POINTS` | `out/main/*.js`：`index.js`、`backend-entry.js`、`daemon-entry.js`、`daemon-relay-entry.js`、`plugin-host-entry.js`、大量 `*-worker-entry.js` 等（`package.json` `main` = `./out/main/index.js`） |
| Preload | `electron.vite.config.ts` → `preload` | `out/preload`（sandbox preload 受 `sandbox-preload-imports.mjs` 约束） |
| Renderer | `src/renderer/src/main.tsx`（另有 `popout.tsx`、`space.tsx`、`web/`） | `out/renderer`（React Compiler、Tailwind、`@/` → `src/renderer/src`） |
| CLI | `src/cli/index.ts` | `out/cli/index.js`（`package.json` `bin.lany`） |
| `lanyd` headless | `src/main/lanyd/main.ts` | `pnpm build:lanyd` / `build:lanyd:bun` / `build:lanyd:bun-aot`（`config/scripts/lanyd-distribution/`） |
| 移动端 | `mobile/`（Expo） | 独立工具链（Metro / EAS / Fastlane）；`.github/workflows/mobile-*.yml` |
| 云端 | `cloud/apps/*` | Docker 镜像或 Cloudflare Worker（`wrangler.jsonc`）；`.github/workflows/cloud-verify.yml` |
| 文档站 | `docs/site`（Next.js） | Vercel；`.github/workflows/docs.yml`（稳定 tag 门控） |
| 构建命令 | `pnpm build:electron-vite`、`pnpm build:cli`、`pnpm build:lanyd`、`pnpm dev` | `package.json` scripts；`electron.vite.config.ts` 配置三端 |

---

## 7. 场景时序图（Mermaid）

### 7.1 桌面：新建 Worktree 并启动 Agent

```mermaid
sequenceDiagram
  autonumber
  participant U as Renderer (src/renderer/src)
  participant P as Preload (src/preload)
  participant M as Main / IPC (src/main/ipc)
  participant R as Runtime (backend / lanyd)
  participant D as Daemon (src/main/daemon)
  participant H as lany-terminal-host (Rust)
  participant A as Agent CLI (claude / codex …)

  U->>P: window.api.worktrees.create(...)
  P->>M: ipcRenderer.invoke('worktrees:create')
  M->>R: runtime 方法（本地 IPC；远程 host 走 Runtime RPC）
  R-->>U: createWorktree:progress 事件
  R->>R: git fetch + git worktree add（后台进行）
  R->>D: 创建终端会话
  D->>H: pty-bridge-v1 分配 PTY
  H->>A: fork/exec agent 进程
  A-->>R: 输出流 + hooks / OSC 状态
  R-->>U: terminal stream + 状态更新（store → UI 徽标）
```

### 7.2 手机：配对、走 Relay、收推送

```mermaid
sequenceDiagram
  autonumber
  participant Ph as Mobile App (mobile/src)
  participant Edge as relay-edge (CF Worker)
  participant Cell as relay (director / cell)
  participant R as 桌面 / 服务器 Runtime
  participant Push as push gateway (cloud/apps/push)
  participant OS as APNs / FCM

  Ph->>Cell: 出站 WSS（relay-contract 帧）
  R->>Cell: 出站 WSS（X25519 认证）
  Note over Cell: director 分配 cell，cell 拼接两端
  Ph->>R: Runtime RPC（受 mobile method allowlist 限制）
  R-->>Ph: 状态 / scrollback / 结果
  R->>Push: X25519 挑战 → 24h 会话 → 注册推送 token
  R->>Push: 触发通知（agent 完成等）
  Push->>OS: 发送推送
  OS-->>Ph: 系统通知
```

---

## 8. 架构师观察（含推断）

1. **「大而平」的模块靠脚本守住边界**：`src/main` 173 个顶层目录、`src/shared` 141 个、`src/renderer/src/components` 101 个。没有靠「每个包一个 package.json」来隔离（根 workspace 只收少数包），而是靠 `process-boundaries` + ratchet 脚本守关键红线。
2. **RPC 是最大的接缝也是最大的面**：`src/main/runtime/rpc/methods` 有 864 个 `.ts` 文件（含 210 个 `*.test.ts`），所有客户端共享同一套方法。好处是本地/远程/手机/CLI 语义一致；代价是权限、作用域、能力协商、mobile allowlist 必须持续治理。
3. **Provider 适配是典型「一带一」目录**：`claude/`、`codex/`、`gemini/`… 几十个目录，加上 `agent-launch`、`agent-hooks`、`native-chat`、`acp` 等公共层。新增 provider 的边际成本主要在这里（推断：集成深度不同导致维护成本不均）。
4. **债务管理是「冻结 + 只降不升」**：`config/*-baseline.txt` 与 `check:ratchets` 表明仓库承认历史债（阻塞调用、超长文件、store 选择器等），用棘轮而不是一次性大扫除。
5. **跨 workspace 的版本漂移是天然风险**：`mobile/`、`cloud/`、`docs/site/` 各自 lockfile；跨端契约放在 `src/shared`（桌面/手机）与 `cloud/packages/*-contract`（云/桌面/手机），改契约时必须同步这套「双份契约」（桌面侧 `src/shared` + 云侧 `cloud/packages/*-contract`）——这是（推断）最容易漏的地方。
6. **运行时的宿主抽象做得很干净**：桌面 backend 与 `lanyd` 都在 `activateBackendServices`（`src/main/backend/service-composition.ts`）汇合（核心激活在 `core-runtime-activation.ts` 的 `activateBackendRuntime`）；这使 Remote Lany Server / `lany serve` / 手机 / CLI 都能落在同一套 RPC 上。验证入口：`src/main/backend/core-runtime-activation.ts` + `src/main/lanyd/main.ts`。

---

## 9. 证据与核对（本回合实测）

- 图文件已生成并确认：`ls -lh notes/architecture/assets` → `lany-code-architecture.png`（943 KB，3360×2540，目录结构排版）、`lany-code-architecture.svg`（42 KB）、`lany-runtime-topology.png`（581 KB，3360×2060）、`lany-runtime-topology.svg`（30 KB）。
- 计数（`find` 排除 `node_modules`，2026-12-20 实测）：`src/` 41,594、`src/main/` 19,028、`src/shared/` 5,682、`src/renderer/` 15,575、`cloud/` 405、`mobile/` 4,441、`config/` 1,009；`src/main` 173 个顶层目录、`runtime` 35、`shared` 141、`renderer/src/components` 101、`native` 24、`cloud/apps` 6、`cloud/packages` 5、`runtime/rpc/methods` 864 个 `.ts`（含 210 个 `*.test.ts`）、workflows 59（58 yml + 1 yaml）。
- 依赖规则脚本与命令存在性：`package.json` 第 81 行（`check:runtime-electron-ratchet`）、86（`check:daemon-protocol-crossing`）、233（`check:process-host-imports`）、238（`check:compat-boundary-imports`）、239（`check:import-boundaries`）；`config/process-host-direct-import-baseline.txt`、`config/daemon-blocking-call-baseline.txt` 存在。
- 关键入口/路径已核对存在：`src/main/backend/{core-runtime.ts,core-runtime-activation.ts,service-composition.ts,backend-entry.ts}`、`src/main/backend-desktop/backend-supervisor.ts`、`src/main/lanyd/main.ts`、`src/main/daemon/daemon-entry.ts`、`config/build-plugins/main-build-entry-points.ts`、`config/scripts/desktop-build/output-contracts/sandbox-preload-imports.mjs`。
- 图 1 已改为**目录嵌套排版**（`halfbeak/ → src/（含 src/main ①–⑨ 聚类）+ cloud/ · mobile/ · native/ · config/ · docs/ · tests/ · skills/ · .github/workflows/`），并已按实测校正计数（`src/` 41,594 · `src/main/` 19,028 · `src/shared/` 5,682）与 ⑧ 扩展路径（`plugins/{commands,contributions}/`）；1x 预览目视确认无文字溢出；`sips` 确认 PNG 3360×2540。
- 复刻指南：`notes/architecture/rebuild/` 23 篇（README + 00 白话版 + 01–21，1477 行；18–21 补齐 `docs/` 其余、`skills/`、`examples/plugins/`、`resources/`+`Casks/`+根文件）；脚本按仓库目录前缀抽取反引号内非通配路径（564 处 / 去重 260 个）逐一核对存在 → 0 缺失。
- **未验证**：私有 `lany-cloud` 仓库里的 Terraform / 部署细节；`cloud/apps/relay-ingress`、`relay-edge`、`connector-wake` 未在 `cloud/README.md` 的 Packages 列表单列（`relay-ingress` 按 Dockerfile + `cloud/apps/relay-ingress/src/proxy.ts` 判断为入口代理；`relay-edge`、`connector-wake` 为 Cloudflare Worker，见各自 `wrangler.jsonc`）。
