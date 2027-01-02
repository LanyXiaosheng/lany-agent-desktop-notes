# 00 · Lany Agent 全景架构总图与源码精读路线

> **文档定位**：本知识体系位于 `notes/mastery/`（已由 `.gitignore` 忽略），基于 `halfbeak` 工作区真实源码（分支 `feature-theme` / 基线 `300e85bf740`，2027-01-02 实读校验）重写。
> **核心约定**：**每个知识点均有精确到 `路径:行号` 与真实符号的源码溯源**，拒绝停留在目录名与抽象口号。凡与旧文档存在出入之处（例如终端渲染引擎实为 `@xterm/xterm` + `@xterm/addon-webgl` 而非 Ghostty；Rust PTY 宿主已移除 `portable-pty` 改为直接 `openpty`/`fork`/`exec`），均在对应章节标注实测证据。

---

## 1. 一句话本质与第一性原理

**Lany Agent 不是模型厂商，也不是传统 IDE，而是一套「单核多宿主、多端统一协议」的多智能体并行编排操作系统。**

从工程本质看，整个仓库只为解决 4 个硬问题：
1. **并发隔离**：同时跑 10 个 AI 编程 Agent 时如何互不覆盖文件？（答案：Git Worktree + APFS/reflink CoW 克隆 + Folder Workspace + 远端 Host 抽象 → 见 [05](05-workspaces-git-and-remote-hosts.md)）
2. **进程容错与跨升级保活**：Electron UI 崩溃或桌面热升级时，凭什么正在跑长任务的 Agent 终端不中断？（答案：Electron Main / Backend Utility Process / Node Terminal Daemon / Rust `lany-terminal-host` 四层解耦 + Live Handover → 见 [01](01-process-topology-and-dual-host.md)、[03](03-terminal-plane-daemon-and-rust-pty.md)）
3. **协议统一与异构客户端**：桌面、CLI、手机 App、Web 浏览器、SSH 远端如何操作同一套状态而语义一致？（答案：Electron-free 的 `LanyRuntimeService` + 双宿主同核激活 `activateBackendRuntime` + Zod 强契约统一 RPC 总线 + 端到端加密 Cloud Relay → 见 [02](02-runtime-core-and-rpc-bus.md)、[10](10-cli-cloud-relay-and-mobile-companion.md)）
4. **4 万文件级规模下的演进护城河**：多人 + 多 Agent 频繁改动如何防止性能退化、进程越界与状态撕裂？（答案：Chunked Copy-on-Write Store + 50+ Ratchet 棘轮脚本 + Oxlint/ast-grep 静态门禁 → 见 [08](08-renderer-state-and-v8-design-system.md)、[11](11-native-modules-and-governance-ratchets.md)）

---

## 2. 领域对象模型（Domain Object Model）

读任何模块代码前，先在脑中建立这张所有权树——仓库 80% 的 Store 字段、RPC 方法名与 SQLite 表都直接映射到这几个核心实体：

```mermaid
flowchart TD
    Profile["Lany Profile<br/>userData/profiles/&lt;profileId&gt;/profile-state.db"] --> Host["ExecutionHost<br/>local | ssh:&lt;id&gt; | runtime:&lt;id&gt; | WSL | Ephemeral VM"]
    Host --> Repo["Project / Repository<br/>Git Repo 或 Folder Workspace"]
    Repo --> WT["Workspace / Worktree<br/>独立分支目录 或 文件夹实例"]
    WT --> Layout["WorkspaceLayout<br/>Tabs / Split Panes / Parking Ownership"]
    Layout --> PTY["Terminal Session<br/>Node Daemon + Rust lany-terminal-host PTY"]
    Layout --> Chat["Structured Agent Session<br/>AgentSessionRecord v2 + Journal v4 + Lease Fence"]
    Layout --> Browser["Embedded Browser<br/>BrowserManager / OffscreenBrowserBackend"]

    Profile --> Bot["Resident Bot<br/>~/.lany/bots/&lt;folder&gt; (SOUL.md / MEMORY.md)"]
    Bot --> Group["Bot Group Room<br/>OrchestrationDb + 2×2 拼贴"]
    Bot --> Auto["Automation<br/>Cron / RRULE / Event Trigger / NO_REPLY"]
    Bot --> Conn["Connector<br/>Slack / GitHub / Linear / Discord / Telegram / Lark / iMessage"]

    Profile --> Ext["Extensibility<br/>Plugins (lany-plugin-frame) · Skills (11 bundled) · MCP Servers"]
```

**对象边界溯源**：
- ExecutionHost 标识联合类型：`src/shared/execution-host/execution-host.ts:5-9,192`（`'local'` / `` `ssh:${string}` `` / `` `runtime:${string}` `` / `'runtime:unresolved-owner'`）
- Profile 与 SQLite 持久化权威：`src/main/lany-profiles/profile-storage-paths.ts:9-97`、`src/main/persistence/profile-state/database/profile-state-database-schema.ts:8-73`
- Structured Agent Session 持久化与租约围栏：`src/shared/agent-session/lifecycle/agent-session-record.ts:58-160`
- Bot 完整 Schema：`src/shared/bots/bot-record-schemas.ts:144-250`

---

## 3. 全局进程与部署拓扑

> 配套矢量图：[lany-code-architecture.svg](assets/lany-code-architecture.svg) · [lany-runtime-topology.svg](assets/lany-runtime-topology.svg)

```mermaid
flowchart LR
    subgraph Desktop["桌面端 (Electron 45 / Bun AOT)"]
        R1["Renderer Windows (5 入口)<br/>index · popout · space · dive · web"]
        P["Preload Sandbox<br/>contextBridge -> window.api"]
        M["Electron Main<br/>窗口 / 托盘 / 协议 / Supervisor"]
        B["Backend Utility Process<br/>(或 LANY_DESKTOP_CORE_OWNER=main)<br/>LanyRuntimeService + RpcDispatcher"]
        W["Worker Threads (20+ 角色)<br/>SQLite 读写 / 扫描 / 搜索 / 插件宿主"]
        D["Terminal Daemon (Node)<br/>PROTOCOL_VERSION=74 · Headless xterm"]
        T["lany-terminal-host (Rust)<br/>pty-bridge-v1 · OS PTY / Job Object"]
        R1 <--> P <--> M
        M <-- "MessageChannelMain / BackendPortRpc" --> B
        B <--> W
        B <-- "Unix Socket / Named Pipe (binary-v1)" --> D
        D <-- "pty-bridge-v1 (0x01/0x02/0x03/0x81/0x82)" --> T
    end

    subgraph Headless["远端 / Headless (lany serve)"]
        LD["lanyd (无 Electron)<br/>共享 activateBackendRuntime()"]
        LD_RPC["LanyRuntimeRpcServer<br/>Unix Socket + WebSocket"]
        LD <--> LD_RPC
    end

    subgraph Clients["其他客户端"]
        CLI["lany CLI (src/cli)"]
        MOB["Mobile Companion (Expo RN)<br/>LAN 直连 / E2EE v2 / WebView Shell"]
    end

    subgraph Cloud["Cloud (cloud/apps/*)"]
        ING["relay-ingress (TLS 终结)"]
        EDGE["relay-edge (CF Worker + DO)<br/>HostRelay / SpliceRelay / UserHosts"]
        REL["relay (Docker)<br/>Director / Cell"]
        PUSH["push (Cloud Run)<br/>APNs HTTP/2 + FCM v1"]
        WAKE["connector-wake (CF Worker DO)<br/>Webhook 唤醒"]
        FENCE["relay-fence-broker<br/>GCS Lease + Terraform/GCE"]
        ING --> EDGE --> REL
    end

    CLI -- "lany-runtime.json + authToken" --> B
    CLI -- "WS / Pairing" --> LD_RPC
    MOB <-- "E2EE 密文直连 (LAN)" --> B
    MOB <-- "E2EE 密文帧 (中继不可解密)" --> ING
    B <-- "出站 WS /v1/host/control" --> ING
    B -- "X25519 Session" --> PUSH
    B <-- "出站 WS /v1/connector/wake" --> WAKE
```

---

## 4. 十二篇深度精读路线图（从内核到全链路）

建议按 **四个阶段** 顺序精读；每篇包含 **核心问题（Why）→ 机制与图解（How）→ 源码行级溯源（Provenance）→ 不变量与坑（Invariants）→ 自检题（Mastery Check）**：

### 第一阶段：骨架、进程与协议中枢（吃透“它怎么跑起来、怎么通信”）
| 编号 | 模块文档 | 核心吃透点 | 关键源码地标 |
|---|---|---|---|
| **01** | [进程拓扑、启动编排与双宿主同核](01-process-topology-and-dual-host.md) | 5 个渲染入口、42+ 主/Worker 构建入口、`LANY_DESKTOP_CORE_OWNER` 双模式、Backend Supervisor 崩溃恢复与 `MessageChannelMain`、`activateBackendRuntime` 桌面与 `lanyd` 同核接缝、Preload 沙箱与惰性 IPC | `electron.vite.config.ts`, `src/main/index.ts`, `src/main/backend-desktop/backend-supervisor.ts`, `src/main/backend/core-runtime-activation.ts`, `src/main/lanyd/main.ts`, `src/preload/index.ts` |
| **02** | [统一运行时核心与 RPC 协议总线](02-runtime-core-and-rpc-bus.md) | `LanyRuntimeService` 多层继承与构造注入、`RpcDispatcher` 准入围栏与惰性组加载、`LanydFeatureReadiness`、UnixSocket/WebSocket 双传输、Mobile 白名单与 Zod 契约生成、一条 `worktree.create` 完整穿越 | `src/main/runtime/lany-runtime.ts`, `src/main/runtime/rpc/dispatcher.ts`, `src/main/runtime/rpc/server/runtime-rpc.ts`, `src/shared/rpc-contract/rpc-send-params.ts` |
| **03** | [终端平面、Daemon 接管与 Rust PTY 宿主](03-terminal-plane-daemon-and-rust-pty.md) | 为什么拆三层、`PROTOCOL_VERSION=74` 与 `binary-v1` 帧编码、`HeadlessEmulator` + 磁盘 Scrollback、Live Handover 零断连热升级、`lany-terminal-host` 移除 `portable-pty` 的 musl 死锁真相、WebGL 延迟挂载与 Terminal Parking 所有权 | `src/main/daemon/daemon-entry.ts`, `src/main/daemon/launch/daemon-live-handover.ts`, `native/lany-terminal-host/src/{unix_pty,wire,server}.rs`, `src/renderer/src/store/terminals/parking/` |

### 第二阶段：AI 核心引擎、隔离工作区与常驻自动化（吃透“它怎么驾驶 Agent”）
| 编号 | 模块文档 | 核心吃透点 | 关键源码地标 |
|---|---|---|---|
| **04** | [Agent 适配层、启动器、Hooks 与 Native Chat](04-agent-adapters-hooks-and-native-chat.md) | Structured vs PTY 自动决策与降级、ACP JSON-RPC 2.0 与 JSONL-RPC、Claude/Codex/OpenCode/Gemini 四类适配深浅对比、11 态状态机与 Hook vs OSC 7501 2 分钟优先级接管、Journal v4 / Lease Fence / 60ms Delta Coalescer / 虚拟化 Slot 渲染 | `src/main/agent-launch/`, `src/main/acp/`, `src/main/claude/`, `src/main/codex/`, `src/main/agent-hooks/`, `src/main/native-chat/`, `src/shared/agent-session/`, `src/renderer/src/components/native-chat/` |
| **05** | [工作区隔离、CoW 克隆、Git 与远端执行主机](05-workspaces-git-and-remote-hosts.md) | 预热 Checkout 池与 APFS `clonefile` / Linux `FICLONE` 原生 CoW 克隆（含 8 线程 index stat 修补与 `RENAME_EXCL` 原子发布）、Folder Workspace 一等公民、崩溃安全回收站与 `lany.yaml` Hooks、Local/SSH/lanyd/WSL/Ephemeral VM 统一路由 | `src/main/workspaces/`, `src/main/git/worktrees/creation/`, `native/worktree-cow-clone/main.c`, `src/shared/execution-host/`, `src/main/ssh/`, `src/wsl-guest/`, `src/main/ephemeral-vm/` |
| **06** | [常驻 Bots、持久化记忆、Automations 与连接器](06-bots-memory-automations-and-connectors.md) | Bot 实体与 `~/.lany/bots/` 落盘规则、`SOUL.md` 与 `MEMORY.md`（200 行上限、CAS 写 + 256 墓碑防复活）、Bot Group `OrchestrationDb` 编排、Cron/RRULE/21 种 GitHub 事件与 `NO_REPLY` 静默协议、云连接器与飞书/Telegram/iMessage 本地路由 | `src/main/bots/`, `src/shared/bot-memory-lines.ts`, `src/main/automations/`, `src/main/connector-cloud/`, `src/main/local-connectors/`, `src/main/lark/`, `src/main/telegram/`, `src/main/imessage/` |

### 第三阶段：数据安全、前端性能与扩展平台（吃透“它为什么快、稳、可扩展”）
| 编号 | 模块文档 | 核心吃透点 | 关键源码地标 |
|---|---|---|---|
| **07** | [持久化引擎、SQLite Worker、多 Profile 与安全凭证](07-persistence-sqlite-profiles-and-security.md) | `AtomicSnapshotWriter` 与退出同步围栏、SQLite WAL + `synchronous=FULL` + v3 拆表 + `0o700` 损坏隔离恢复、为什么 SQLite 必须放 Worker Thread 且隔离 WSL 9P 通道、`journal-file-lock` 精确锁 `0x40000000` 字节区间、Multi-Profile 与 Keychain/DPAPI/SecretService | `src/main/persistence/`, `src/main/sqlite/`, `src/main/foreign-sqlite-readers/`, `native/journal-file-lock/main.c`, `src/main/lany-profiles/`, `src/main/credentials/` |
| **08** | [渲染层状态机、多窗口、Skydive 与 v8 主题系统](08-renderer-state-and-v8-design-system.md) | `ChunkedSnapshotTable`（32 槽分块 Proxy 避免 V8 字典克隆）、`subscribeRecordEntry` 细粒度订阅、`MutableWorkspaceLayoutCache`、`usePersistedUIWriter` 世代防覆盖、Skydive 浮岛/防截屏/物理点击高危审批、v8 五层表面 Token + 4 套光学表面 + 动态像素萌宠 | `src/renderer/src/store/`, `src/renderer/src/app-shell/storage/`, `src/main/skydive/`, `src/renderer/src/assets/lany-*.css`, `src/renderer/src/components/bots/PorcelainBotGlyph.tsx` |
| **09** | [扩展平台：Plugins、Skills、MCP 与工具面](09-extensibility-plugins-skills-mcp-and-tools.md) | `PluginWorkerManager` + `lany-plugin-frame://` 摘要校验 + `hostile-panel` 攻击夹具、11 个内置 Skill 的 Thin Stub 投影与只追加 SHA-256 清单、MCP Server 作用域/自动发现/OAuth `/mcp` 面板、嵌入式浏览器与 CDP Element Grab、三端 Computer-Use、镜像分片并行 STT 模型下载 | `src/main/plugins/`, `examples/plugins/test-fixtures/hostile-panel/`, `config/scripts/skills/`, `src/main/mcp-servers/`, `src/main/browser/`, `src/main/computer/`, `src/main/speech/` |

### 第四阶段：全生态闭环、治理护城河与实战串联
| 编号 | 模块文档 | 核心吃透点 | 关键源码地标 |
|---|---|---|---|
| **10** | [CLI、Cloud 中继拓扑与 Mobile Companion 全链路](10-cli-cloud-relay-and-mobile-companion.md) | `lany` CLI 懒加载与 `RuntimeSourceFence`、Cloud 六大服务（`relay` / `relay-edge` CF DO / `relay-ingress` / `relay-fence-broker` / `push` / `connector-wake`）、Mobile QR 配对并发竞速、E2EE v2 密文边界、LAN/Relay 防抖迟滞状态机与 Mobile-Web Bundle | `src/cli/`, `cloud/apps/*`, `mobile/src/pairing/`, `mobile/src/transport/`, `mobile/src/mobile-web-shell/` |
| **11** | [原生模块全景与工程治理棘轮体系](11-native-modules-and-governance-ratchets.md) | 24 个 `native/*` 模块 + `@lany/process-host` 全表（Rust/Swift/ObjC/C++/C/Python/PS）与跨 worktree 安全预编译、50+ Ratchet 棘轮自动发现与核心门禁、Oxlint `@shadcn/lint` + 15 条 ast-grep 规则、Bun AOT 单文件编译与多平台发版流水线 | `native/*`, `config/scripts/native-build/`, `config/scripts/static-analysis/`, `.oxlintrc.json`, `config/sgconfig.yml`, `.github/workflows/` |
| **12** | [端到端核心链路实战追踪手册](12-end-to-end-trace-playbook.md) | 5 条高频场景的逐函数、逐进程全链路单步追踪（冷启动 → 建 Worktree 跑 Agent → 手机经 Relay 审批 → Webhook/Cron 唤醒写记忆 → 改代码过门禁发版），把 01–11 串成一张活图 | 跨全仓 5 条端到端 Trace |
| **13** | [15 条反常识架构决策与工程权衡](13-design-decisions-and-tradeoffs.md) | 逐条对比「直觉做法 vs Lany 真实方案 vs 踩坑证据与代价边界」，彻底吃透每个关键设计背后的 Why | 15 项全仓核心架构权衡 |
| **14** | [核心符号辞典、二次开发配方与排错速查](14-glossary-and-dev-recipes.md) | 30+ 全仓关键类/常量辞典 + 8 大实战改造配方（加 Agent / 加 RPC / 加主题 / 加 Skill / 加 Worker）+ 10 项高频 CI/运行故障速查 | 日常开发与排障工具手册 |

---

## 5. 全仓事实速查与排错第一落点

| 你想排查的问题 | 第一落点源码 | 对应精读章 |
|---|---|---|
| 桌面启动卡死 / 双开冲突 / `--serve` 模式异常 | `src/main/index.ts` → `src/main/startup/main-process-preflight.ts` | [01](01-process-topology-and-dual-host.md) |
| 某个 RPC 方法报错、超时、手机端报无权限 | `src/main/runtime/rpc/dispatcher.ts` · `runtime-rpc-mobile-method-allowlist.ts` | [02](02-runtime-core-and-rpc-bus.md) |
| 终端重启丢失、输出卡顿、WebGL 黑屏、切 Tab 丢滚动历史 | `src/main/daemon/launch/daemon-live-handover.ts` · `native/lany-terminal-host/src/server.rs` · `use-terminal-parking-pass.ts` | [03](03-terminal-plane-daemon-and-rust-pty.md) |
| Agent 状态灯不准、Native Chat 掉字、审批重复提交 | `src/main/agent-hooks/server/program-status/hook-precedence.ts` · `agent-session-delta-coalescer.ts` | [04](04-agent-adapters-hooks-and-native-chat.md) |
| 建 Worktree 慢、APFS CoW 失败、SSH/WSL 断连 | `src/main/git/worktrees/creation/worktree-cow-add.ts` · `native/worktree-cow-clone/main.c` · `ssh-connection-manager.ts` | [05](05-workspaces-git-and-remote-hosts.md) |
| Bot 记忆被旧对话覆盖、定时任务没跑、飞书/TG 没响应 | `src/main/bots/bot-memory-record.ts` · `src/main/automations/automation-service.ts` · `src/main/local-connectors/admission.ts` | [06](06-bots-memory-automations-and-connectors.md) |
| 配置保存丢失、SQLite 锁死/损坏、macOS 钥匙串弹框超时 | `src/main/persistence/atomic-snapshot-writer.ts` · `profile-state-database.ts` · `src/main/credentials/protected-secret-persistence.ts` | [07](07-persistence-sqlite-profiles-and-security.md) |
| UI 掉帧卡顿、改主题颜色不生效、Skydive 快捷键/审批异常 | `src/renderer/src/store/create-chunked-store.ts` · `lany-surface-tokens.css` · `src/main/skydive/skydive-coordinator.ts` | [08](08-renderer-state-and-v8-design-system.md) |
| 插件加载失败、Skill 更新覆盖本地修改、MCP 鉴权、STT 下载慢 | `src/main/plugins/panels/plugin-frame-protocol.ts` · `bundled-skill-installation.ts` · `src/main/speech/speech-model-mirror.ts` | [09](09-extensibility-plugins-skills-mcp-and-tools.md) |
| 手机连不上桌面、LAN/Relay 频繁抖动、推送收不到 | `mobile/src/transport/connection/mobile-endpoint-hysteresis.ts` · `cloud/apps/relay-edge/src/host-relay.ts` · `cloud/apps/push/` | [10](10-cli-cloud-relay-and-mobile-companion.md) |
| CI 报棘轮失败、Electron 误导入、跨版本守护不兼容 | `config/scripts/static-analysis/ratchet-runner/run-ratchets.mjs` · `check-runtime-electron-ratchet.mjs` | [11](11-native-modules-and-governance-ratchets.md) |
