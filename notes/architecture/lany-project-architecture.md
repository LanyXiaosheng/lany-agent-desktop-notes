# Lany Agent 项目架构解读（它是什么、为什么这样设计）

> 来源：halfbeak 工作区本地笔记（已发布到 lany-agent-desktop-notes）。最后更新：2026-12-20
> 仓库：`halfbeak` 工作区，分支 `LanyXiaosheng/commit-changes`
> 读法：先看第 0、1 节建立直觉 → 第 2 节对象模型 → 第 3 节分层 → 第 4 节「为什么」→ 第 5 节用两条真实请求把各层串起来。
> 事实口径：下面路径/数字都是 2026-12-20 在本仓库实际 `ls`/读代码得到的；标「（推断）」的是我根据代码和官方文档反推的设计意图，不是文件里的原话。第 9 节单独列了「确认 / 推断 / 未验证」。

---

## 0. 一句话与一个类比

**一句话**：Lany Agent 是一个「多智能体桌面工作台」——它不生产模型，而是把 Claude Code、Codex、Gemini CLI、Cursor CLI 这些你已经付费的 AI 编程 Agent，装进一个个互相隔离的 Git Worktree 里并行跑，并用一套统一界面（桌面 / CLI / 手机 / 远程主机）去驾驶、审阅、扩展和自动化。

**类比**：模型是**发动机**，Lany 是**车架 + 变速箱 + 仪表盘 + 车库**。
发动机再强，一次也只能装一台车；Lany 解决的是「同时开十台车、还不撞车、还能在手机上看到每台车的仪表」的问题。

---

## 1. 业务理解：它到底解决什么问题

### 1.1 真实痛点（不是「AI 不够强」）

单个 AI Agent 已经能写代码，但真实开发者的痛点在**并行**和**收口**：

1. **并行会打架**：在同一个 checkout 里同时跑 3 个 agent，它们改同一批文件，互相覆盖、互相污染，最后你分不清哪个改动是谁的。
2. **驾驶舱缺失**：终端输出、Diff 审阅、浏览器验证、Git/PR、任务追踪散落在不同工具里，人要来回切换。
3. **人被绑在电脑前**：agent 跑长任务时，你离开电脑就失联；想在手机上批一下、发一句「继续」都做不到。
4. **换机器/远程很麻烦**：想在更强的机器、服务器或云 VM 上跑 agent，又不想放弃本地 IDE 的体验。
5. **扩展和自动化难**：想换主题、加面板、写个定时任务、让 AI 从 Slack/GitHub/Linear 接活，没有统一入口。

Lany 的产品形状就是这五点的合集：**隔离（worktree）＋ 驾驶舱（统一 UI）＋ 多端（桌面/CLI/手机/远程）＋ 可扩展（插件/skill/MCP）＋ 可自动化（bots/automations）**。

### 1.2 它是什么、不是什么（边界感很重要）

官方文档 `docs/site/content/docs/index.mdx` 写得很清楚：

- **不是模型**：跑的是你已有的 Claude / Codex / OpenCode 等订阅。Lany 不卖 token。
- **不是 Git 的替代品**：每个 worktree 就是真的 `git worktree`，随时可以 `cd` 进去用原生 git。
- **不是托管 VPS**：默认跑在自己电脑；远程算力用你自己的 SSH 主机、自建 Lany Server 或你自己的云账号（`docs/site/content/docs/ways-to-run.mdx`）。

一句话：**Lany 卖的是「编排与体验」，不是「算力与模型」。**

### 1.3 谁在用、钱和成本在哪

- **用户**：靠写代码吃饭、把 AI 当杠杆的人（`docs/site/content/docs/index.mdx` 的 "Who it's for"）。不是 no-code 人群。
- **成本结构（推断）**：模型费用由用户的 Claude/Codex 订阅承担；算力由用户自己的电脑/服务器/云账号承担；Lany 自身的主要成本是**跨平台桌面工程、Agent 适配维护、云连接件（relay/push）和文档/发布**。
- **开源与商业边界**：代码 MIT；云端生产配置（Terraform、部署流水线）放在私有仓库 `LanyXiaosheng/lany-cloud`，公开仓库只放可公开的运行时代码与契约（见 `cloud/README.md`）。这是「公开源码 + 私有部署」的标准切法。

### 1.4 五个产品支柱

| 支柱 | 用户看到的东西 | 代码里的落点 |
|---|---|---|
| 工作区隔离 | 每个任务一个 Worktree，独立分支/终端/浏览器 | `src/main/workspaces`（`creation`/`removal`/`catalog`）、`src/shared/worktree` |
| 多 Agent 驾驶 | Agent 选择器、状态点（工作中/等你/完成）、原生 Chat | `src/main/<agent>` 几十个目录、`src/main/agent-launch`、`src/main/native-chat` |
| 多端 | 桌面、`lany` CLI、iOS/Android、浏览器/远程客户端 | `src/renderer`、`src/cli`、`mobile/`、`src/main/runtime/rpc` |
| 可扩展 | 插件、Skill、MCP、主题、面板、命令 | `src/shared/plugins`、`src/main/plugins`、`skills/`、`src/main/mcp-servers` |
| 可自动化 | Bot、定时/事件自动化、Slack/GitHub/Linear 连接器 | `src/main/bots`、`src/main/automations`、`src/shared/connector-*`、`cloud/apps/connector-wake` |

### 1.5 业务 → 架构的传导（这就是「为什么这样设计」的总纲）

| 业务要求 | 架构上的回答 |
|---|---|
| 多个 agent 并行不打架 | 一任务一 worktree；再抽象出「执行主机 Host」概念（本地/SSH/远程 Server/云 VM） |
| 一个界面管所有 agent | Runtime 统一对象模型 + 全量状态追踪（hooks/OSC 标题） |
| 换设备、远程继续 | Runtime 与 UI 彻底分离；relay 打通 NAT；配对机制授权设备 |
| 手机随时盯 | 移动端只是「客户端」，桌面/服务器才是真相源；push 网关负责通知 |
| 让 AI 从聊天/工单接活 | Bot = agent + 文件夹 + 记忆 + 自动化 + connectors |
| 不锁定模型、不卖模型 | Provider 适配层，一个 agent 一个目录，深度集成分级 |
| 生态能长大 | 插件能力分级 + Skill + MCP + 版本化 manifest |
| `src` 树四万文件还能多人/多 agent 协作 | monorepo + 共享契约 + 代码生成 + ratchet 治理 |

---

## 2. 用户视角的对象模型

先把「名词」理清，后面所有架构都是为这些对象服务的。

```
Account（Lany 账号，可选）
└─ Host（执行主机：Local / SSH / Remote Lany Server / Cloud VM）
   └─ Project（Git 仓库或普通文件夹项目）
      └─ Workspace / Worktree（一个任务一个隔离目录）
         └─ Tabs（终端 / 编辑器 / 浏览器 / Diff）
            └─ Panes（可拆分、可拖动布局）
               └─ Agent Session（一个终端里跑的一个 CLI agent）
Bot（AI 队友：有名字、目的、记忆、自动化、连接器、可组队）
Automation（按 cron/RRULE/事件触发的任务）
Plugin / Skill / MCP Server（对 Agent 和界面的扩展）
```

几个容易混淆的点：

- **Worktree 是核心隔离单位，不是「标签」**：它对应磁盘上一个真实目录 + 一个真实分支（`docs/site/content/docs/model/worktrees.mdx`）。
- **Folder Workspace**：不是每个工作区都是 git worktree；普通文件夹也能作为「项目」打开（`AGENTS.md` 的 First Class Citizens 明确要求）。
- **Host 是一等公民**：同一个项目可以「Run on」本地、SSH 主机、远程 Lany Server 或按 recipe 起的云 VM。UI 不变，只是运行时换台机器。
- **Agent Session 不是 Lany 的进程**：它是 Lany 启动的一个外部 CLI 进程（`claude`、`codex`…），Lany 只负责启动、观测、转发输入输出和状态。
- **移动端/远程端不是「另一个 Lany」**：真相源永远是拥有该 host 的桌面或服务器（`docs/site/content/docs/mobile.mdx`: "the paired desktop remains the source of truth"）。

---

## 3. 从六个层面看架构

### 3.1 产品层：用户看到的形状

- **主界面**：左侧 worktree/Bot 列表；中间 Tab/Pane（终端、编辑器、浏览器、Diff）；右侧面板（插件、Git、任务）。
- **状态语言统一**：spinner=工作中、黄色问号=等你、绿点=完成、红点=失败/阻塞、灰点=空闲；来源是 agent hooks 和终端 OSC 标题（`docs/site/content/docs/model/agents-sessions.mdx`）。
- **三条入口**：桌面窗口、`lany` CLI（脚本化同一套能力）、手机 App。
- **四种跑法**：Local / SSH / Remote Lany Server / Cloud VM（`ways-to-run.mdx`）。

### 3.2 逻辑层：系统由哪些子系统组成

| 子系统 | 职责 | 主要目录/证据 |
|---|---|---|
| **界面层 Renderer** | React 19 + TS 的桌面 UI、状态管理、组件、i18n | `src/renderer/src`（约 15.4k 源文件） |
| **桌面壳 Main** | Electron 主进程：窗口、菜单、托盘、更新、生命周期、IPC 注册、启动编排 | `src/main/index.ts`、`src/main/startup`、`src/main/window` |
| **运行时 Runtime（核心）** | 拥有项目/工作区/Tab/终端/Agent 会话/持久化；对客户端提供 RPC | `src/main/backend`、`src/main/runtime`（`lany-runtime.ts`） |
| **终端守护 Daemon** | 拥有 PTY 会话、终端协议、重连/接管 | `src/main/daemon` |
| **原生宿主 Native** | 真正持有 OS PTY、文件监听、macOS/Windows 原生能力 | `native/lany-terminal-host`（Rust）、`native/lany-sidecar`（Rust）、`native/macos-*`、`native/windows-*` |
| **预加载 Preload** | 把主进程能力以白名单 API 暴露给 renderer | `src/preload`（约 284 个文件） |
| **CLI** | 把同一套运行时能力脚本化（worktree/terminal/browser/orchestration） | `src/cli`（约 754 个源文件） |
| **移动端** | Expo / React Native 伴侣 App | `mobile/`（约 4.1k 源文件） |
| **云服务** | relay（NAT 穿透）、push（APNs/FCM）、connector 入口、fence broker | `cloud/apps/*` |
| **文档站** | Next.js + Fumadocs，独立部署在 `/docs` | `docs/site` |
| **插件/技能** | 扩展界面与 Agent 能力 | `src/shared/plugins`、`src/main/plugins`、`skills/` |

**最重要的心智模型**：这不是「一个前端 + 一个后端」，而是 **「一个运行时核心 + 多种形态的客户端」**。桌面、CLI、手机、远程网页都只是客户端；它们说同一套 RPC 语言。

### 3.3 进程 / 部署层：谁真正在跑

#### 桌面（Electron）——不是一个进程，而是一组进程

```
Electron Main（窗口/菜单/更新/生命周期）
   │ 监管
   ├─ Backend Utility Process（运行时核心：workspaces/tabs/sessions/persistence）
   │      │
   │      └─ Terminal Daemon（Node 进程：终端会话协议、接管/重连）
   │             │
   │             └─ lany-terminal-host（Rust：真正持有 OS PTY 句柄）
   ├─ Renderer（沙箱里的 React UI，只能走 preload 白名单 API）
   ├─ Worker Threads / Utility Workers（SQLite 读、扫描、语音、插件宿主…）
   └─ 各类 Rust/Swift/ObjC 原生 helper（文件监听、computer-use、剪贴板…）
```

证据：`src/main/backend-desktop/backend-supervisor.ts`（主进程监管 backend 子进程）、`src/main/backend/backend-entry.ts`（backend 入口，必须由桌面 supervisor 启动）、`src/main/daemon/daemon-entry.ts`（终端守护独立入口）、`native/lany-terminal-host/README.md`（Rust 只做 PTY 宿主）、`config/build-plugins/main-build-entry-points.ts`（主构建有 `index`、`backend-entry`、`daemon-entry`、`plugin-host-entry`、多个 worker entry）。

#### 服务器 / headless ——同一个核心，另一个宿主

`lany serve` 跑的是 `lanyd`（`src/main/lanyd/main.ts`）。它和桌面里的 Backend 共享同一套核心激活路径：`src/main/backend/service-composition.ts` 的 `activateBackendServices()` 上就写着「Both hosts enter service activation here」（两类宿主都从这里进入服务激活）；真正被两边共同调用的是 `activateBackendRuntime`（`src/main/backend/core-runtime-activation.ts`，桌面见 `backend-runtime-host.ts`，lanyd 见 `core-runtime.ts` 的 `startBackendCore`）。`startBackendCore()` 本身是 lanyd 侧的封装（`src/main/lanyd/host-runtime/lanyd-entry.ts` 调用）。

> 这是关键设计：**同一份运行时核心，既能被 Electron 装进桌面，也能被 `lany serve` 装进 headless 服务器。** 所以「Remote Lany Server」不是另写一套服务端，而是同一核心换了个宿主。

#### 云侧 —— 按角色拆，而不是一个大后端

| 服务 | 形态 | 作用 | 证据 |
|---|---|---|---|
| `cloud/apps/relay` | Node（Docker），同一镜像按 `LANY_RELAY_ROLE` 跑 director 或 cell | 手机 ↔ 桌面的 NAT 穿透；director 分配主机到 cell，cell 拼接帧 | `cloud/README.md` |
| `cloud/apps/relay-edge` | Cloudflare Worker（`wrangler.jsonc`） | 位于 relay 前的边缘路由/分配/疏散/fence | `cloud/apps/relay-edge/src` |
| `cloud/apps/relay-ingress` | Docker 代理 | 入口转发（README 未单列，按 Dockerfile/代码判断） | `cloud/apps/relay-ingress/src/proxy.ts` |
| `cloud/apps/push` | Cloud Run（Docker） | 持有 APNs key，向 iOS/Android 推通知 | `cloud/README.md`「Mobile push gateway」 |
| `cloud/apps/connector-wake` | Cloudflare Worker（`wrangler.jsonc`） | Connector 相关事件/唤醒入口 | `cloud/apps/connector-wake` |
| `cloud/apps/relay-fence-broker` | 私有 IAM-only 服务 | 持有持久变更租约、Terraform checkout 与极窄 Compute 变更权限 | `cloud/README.md` |

生产存储：relay/push 用 PostgreSQL，测试/本地用 SQLite（`cloud/README.md`）。部署的 Terraform/流水线在私有仓库，公开仓库只跑构建、测试、依赖审计和镜像扫描。

### 3.4 通信 / 协议层：每个边界都有「合同」

| 边界 | 协议 | 在哪定义 | 为什么要有 |
|---|---|---|---|
| Renderer ↔ Main | Electron IPC（`contextBridge` 白名单） | `src/preload`（`PreloadApi`、`worktrees-bridge.ts` 等） | renderer 不可信，只给显式暴露的方法 |
| 所有客户端 ↔ Runtime | Runtime RPC（统一方法 + 能力协商） | `src/shared/rpc-contract`、`src/shared/remote-runtime/rpc`、`src/main/runtime/rpc/methods`（864 个 `.ts`） | 本地/远程/手机/CLI 共用一个语义面，避免各写一套 |
| Runtime ↔ Daemon | 本地 socket + 分帧协议 + 版本 | `src/main/daemon/protocol` | 终端会话可以跨 daemon 升级存活 |
| Daemon ↔ Rust PTY | `pty-bridge-v1` 分帧（16 MiB 上限，Unix socket / Named Pipe，token + 对端 UID） | `native/lany-terminal-host/README.md` | 原生进程只做 PTY，语义留在 TS |
| 桌面/手机 ↔ Relay | 出站 WebSocket 帧 + close codes + splice 状态机 | `cloud/packages/relay-contract` | 手机和桌面从不直连，靠 relay 配对拼接 |
| 桌面 ↔ Push | X25519 挑战 → 24h 会话 → APNs/FCM | `cloud/packages/push-contract`、`cloud/apps/push` | 手机不持有 Lany 凭据，推送走网关 |
| 云端 Connector | `connector-contract` 签名事件 | `cloud/packages/connector-contract` | Slack/Linear/GitHub 事件安全进入 |

两个贯穿全局的原则：

1. **单一真相的共享契约**：能在 `src/shared` 里放的类型/纯逻辑就放这里，`main`、`renderer`、`cli`、`mobile` 都引用它；云侧契约放 `cloud/packages/*-contract`，由桌面和手机共同引用。
2. **能力协商，而不是要求同版本**：`src/shared/remote-runtime/protocol/protocol-version.ts` + 一堆 `*-runtime-capabilities.ts` + `src/shared/remote-runtime/protocol/runtime-capability-degradation.ts` + CLI 侧的 `src/cli/runtime/connection/remote-runtime-compat-gate.ts`。因为手机在应用商店、远程主机版本各异，**不可能要求全端永远同版本**，只能逐能力降级。

### 3.5 数据 / 状态层：谁拥有状态

- **Worktree 的文件**：真相在磁盘上的 Git（Lany 不另存一份代码）。
- **运行时状态**（项目、Tab、布局、会话、Bot、设置）：存在用户 profile 目录；`src/main/persistence` 里有 `atomic-snapshot-writer.ts`、`persistence-flush-and-save-scheduling.test.ts` 等，说明是「快照 + 原子写 + 关停刷新」的路子。
- **热数据/SQLite**：Bot 数据库、orchestration 读库、缓存等用 SQLite（`src/main/sqlite`、`src/main/bots/db-worker`、`src/main/runtime/orchestration/db`）。
- **Profile 隔离**：`src/main/lany-profiles` 支持多个 profile（开发版、安装版、每个 worktree 一个 dev profile），并通过 `src/main/lanyd/instance-lock` 保证「同一 profile 不会被两个进程同时写」。
- **密钥**：系统钥匙串（macOS Keychain、Windows DPAPI、Linux secret service），不是明文配置文件（`src/main/macos-keychain`、`windows-dpapi`、`linux-secret-service`）。
- **云端**：relay/push 用 PostgreSQL；测试和本地开发用 SQLite（`cloud/README.md`）。
- **生成物**：插件 schema、插件参考文档、Skill 指南、RPC 参数目录都是**生成出来的**（`pnpm generate:plugin-schemas` 等），避免文档和代码漂移。

### 3.6 代码 / 仓库层：为什么是一个大仓库 + 几个嵌套小仓库

根目录 `pnpm-workspace.yaml` 只列了两类成员：`native/windows-*`（Windows 原生插件）和 `src/packages/*`。**`mobile/`、`cloud/`、`docs/site/` 都是各自独立的 pnpm workspace，有自己的 lockfile**；`docs/site` 甚至刻意不是根 workspace 成员（`docs/site/README.md`：「intentionally not a root monorepo workspace member」）。

原因（`pnpm-workspace.yaml` 注释 + 常理推断）：

- Electron 依赖、Expo 依赖、Next/Fumadocs 依赖、Cloudflare Workers 依赖彼此冲突且体积大；一个 lockfile 会互相污染、拖慢安装。
- 但又要「一次提交改遍桌面 + 手机 + 云 + 文档」，所以放在**同一个 git 仓库**里，只是依赖图隔离。

文件规模（2026-12-20 实测 `find`，**排除 `node_modules`**，仅用于建立体量感）：

| 目录 | 文件数 |
|---|---|
| `src/main` | 19,028 |
| `src/renderer` | 15,575 |
| `src/shared` | 5,682 |
| `cloud` | 405 |
| `mobile` | 4,441 |
| `src/cli` | 811（其中 `.ts/.tsx` 754） |
| `config` | 1,009 |
| `tests` | 401 |
| `src/preload` | 284 |
| `native` | 161 |

`src/main` 里那几十个以 agent 命名的目录（`claude`、`codex`、`gemini`、`cursor`、`grok`、`opencode`、`qwen-code`、`droid`…）就是「provider 适配层」：一个 agent 一个目录，处理它的启动参数、hooks、状态、用量、结构化 Chat。

---

## 4. 关键设计决策：为什么这样设计

下面每条按「设计 → 为什么 → 代价/约束」写。这些是这个项目最值得学的部分。

### 4.1 一任务一 Worktree，而不是在一个 checkout 里开分支

- **设计**：每次新建任务 = 一个新的 `git worktree` + 新分支 + 独立目录。
- **为什么**：这是「并行 agent 不打架」的物理基础。Agent 会直接改文件、跑构建、起服务；同一个工作目录必然互相踩。Worktree 让每个 agent 有独立文件系统视图，失败了一个直接删掉，不污染主分支。
- **代价**：新 worktree 是干净检出，依赖/缓存/`.env` 都没有。于是有了三套补齐机制：Worktree Shared Paths、`lany.yaml` 的 `worktree.sharedDirectories`、`.worktreeinclude`（仓库根由用户自建，见 `worktrees.mdx`）。

### 4.2 Runtime 与 UI 彻底分离（同一核心，两种宿主）

- **设计**：核心运行时既可以跑在桌面 Electron 的 backend 子进程里，也可以跑在 `lany serve` 的 headless 进程中；UI 只是客户端。
- **为什么**：一旦运行时和窗口绑死，就无法支持「关掉笔记本、agent 继续在服务器上跑」「手机连同一台运行时」「远程客户端接管」。分离之后，Remote Lany Server 几乎是免费得到的（复用同一核心）。
- **代价**：多了一层 RPC 边界，必须处理连接、断线重连、版本兼容、授权（配对）。这也解释了为什么 `src/shared/remote-runtime` 和 `src/main/runtime/rpc` 这么大。

### 4.3 不内嵌模型，只适配外部 CLI Agent

- **设计**：Agent 就是 Lany 在终端里启动的外部进程；Lany 负责启动、观测（hooks/OSC）、结构化 Chat、用量与账号切换。
- **为什么**：商业模式上不与模型厂商竞争、不承担推理成本；用户已有订阅直接复用；新 agent 出现时只需加一个适配目录。
- **代价**：每个 agent 的集成质量不同（有的只有「能启动」，有的有深度集成），维护成本高；文档里用表格区分「Deep integration / Auto-setup」（`docs/site/content/docs/agents/supported.mdx`）。

### 4.4 Local-first + BYO 算力与账号

- **设计**：默认本地跑；远程只支持用户自己的 SSH / 自建 Server / 自己的云账号（recipe 化）。云只做本地做不了的连接件（relay、push、connector）。
- **为什么**：隐私、低延迟、信任，以及不用背托管成本。用户代码和密钥不出自己的机器（除非用户主动接远程）。
- **代价**：Bot 要「电脑常开」才在线（`bots/index.mdx` 明确写了）；多端场景必须自己解决 NAT 穿透（relay）和设备授权（pairing）。

### 4.5 进程隔离：Main / Backend / Daemon / Rust PTY / Worker 各司其职

- **设计**：窗口和系统集成在主进程；业务运行时在 backend 子进程；终端会话在 daemon 进程；真正 PTY 在 Rust 宿主；重活丢 worker。
- **为什么**：PTY 读写、SQLite、目录扫描这些阻塞操作如果放主进程，会直接卡 UI；任何一个组件崩溃也不该拖死整个应用。Rust 持有 PTY 还有一个关键好处：**JS 侧的 daemon 可以升级/重启，而 PTY 和子进程不中断**（`lany-terminal-host/README.md` 的 live handover）。
- **代价**：跨进程协议、句柄所有权、崩溃恢复的复杂度暴涨。

> **案例：一个被真实故障逼出来的设计（值得一读）**
> `src/main/daemon/AGENTS.md` 记录了终端 socket 路径的所有权协议：`net.Server.close()` 会无脑 unlink 路径，导致离开的 daemon 删掉了「刚接替它的新 daemon」的 socket，用户表现是「终端能敲字但命令不执行」。围绕旧的「启动器回收死进程名字」方案，7 轮评审出了 23 个缺陷，全是同一个并发交错。最终协议改成：先绑私有名 → `link` 排他 → 证明旧主已死 → 重查没换手 → `rename` 一步替换 → 再验证。结论写成了铁律：「**只有把自己发布到规范端点的 daemon，才能改这个目录项，且只能替换它自己刚证明已死的项**」「没人删自己没创建的路径名」。
> 这说明这套架构不是「设计得漂亮」，而是**被线上故障一轮轮打磨出来的**。

### 4.6 一套 RPC + 能力协商，而不是每个客户端一套 API

- **设计**：本地 IPC、CLI 的 Unix socket、手机的 WebSocket/relay、远程客户端，最终都归一到同一套 runtime 方法与能力模型。
- **为什么**：否则桌面、手机、CLI 会各自漂移，同一个功能改三遍还不同步。统一之后，新增能力只写一次；旧客户端通过 capability 判断「这个宿主支不支持」并优雅降级。
- **代价**：RPC 面非常大（`src/main/runtime/rpc/methods` 864 个 `.ts`），需要严格的权限/作用域（`callers/rpc-method-permission.ts`、mobile method allowlist）。

### 4.7 共享契约 + 代码生成，防止「文档/类型/实现」三头漂移

- **设计**：`src/shared` 放跨端共享的类型和纯逻辑；插件 schema/参考文档、Skill 指南、ACP 协议、RPC 参数目录都由脚本生成，并有 `verify:*` 校验。
- **为什么**：几万源文件的仓库，靠人肉同步必然漂移。生成 + 校验把「真相」收敛到一处。
- **代价**：改契约要跑生成器，CI 会拦截不一致（`generate:plugin-schemas`、`verify:bundled-skill-guides` 等）。

### 4.8 嵌套 workspace / 独立 lockfile

- **设计**：桌面、手机、云、文档各自独立安装与依赖图，但同一个 git 仓库。
- **为什么**：Electron / Expo / Next / Workers 的依赖冲突且体积巨大；同时又要跨端原子提交。
- **代价**：安装步骤更多（`pnpm install`、`pnpm -C mobile install`、`cd cloud && pnpm install`、`cd docs/site && pnpm install`），CI 要分别构建。

### 4.9 插件能力阶梯：data < declarative < sandboxed-ui < trusted-worker

- **设计**：插件 manifest 必须声明最高需要的执行档位：`data`（主题/语法/翻译）、`declarative`（命令/快捷键/recipe）、`sandboxed-ui`（隔离 iframe 面板）、`trusted-worker`（可跑 Node、全权限）。超出档位的贡献直接校验失败（`docs/reference/plugin-manifest.md`）。
- **为什么**：最小权限。换主题不该有执行代码的能力；只有明确信任的插件才允许跑本机 Node。
- **代价**：插件作者要理解档位；不同档位能力不同，文档和校验要跟上（`engines.lany` 版本门控）。

### 4.10 数据：SQLite + 原子快照 + Profile 隔离 + 系统钥匙串

- **设计**：热数据进 SQLite，应用状态用原子快照，profile 之间互相隔离，密钥进系统钥匙串，单 profile 加实例锁。
- **为什么**：本地优先应用最怕「写到一半崩了」「两个进程同时写」「开发版污染安装版」「密钥明文泄露」。这几条分别对应崩溃一致性、并发安全、环境隔离、密钥安全。
- **代价**：持久化代码复杂，关停时要按顺序 flush；profile 迁移（`migrating-lanyd-catalog`）要小心。

### 4.11 治理靠 Ratchet（棘轮），而不是一次性大扫除

- **设计**：`config/scripts/static-analysis/ratchets/*` + 一堆 `config/*-baseline.txt`（如 `max-lines-baseline.txt`、`daemon-blocking-call-baseline.txt`、`host-list-render-baseline.txt`）。规则是「已有债务冻结在 baseline，新代码不许再增加」。
- **为什么**：几万文件不可能一次清干净；直接开 `--deny-warnings` 会淹没在历史债里。棘轮让质量只升不降，且能增量推进。
- **代价**：理解 baseline 机制有学习成本；`pnpm check:changed` 只查改动，全量在 CI。

### 4.12 公开发行与私有部署分离

- **设计**：源码 MIT 公开；云的生产 Terraform、部署流水线、broker 组装在私有仓库；文档站只在「稳定版 release tag」时经授权部署（`.github/workflows/docs.yml` 有 release gate + Vercel 凭据校验）。
- **为什么**：开源赢得信任与生态，但生产凭据与基础设施不能公开；发布要有闸门，避免任意 PR 触发线上部署。
- **代价**：开源用户不能一键复刻官方云；两套仓库要同步提交版本。

### 4.13 安全边界被显式建模

- **设计**：renderer 走 preload 白名单 + 发送者可信校验（`src/main/ipc/renderer-requests/main-renderer-sender-trust.ts`）；配对产生设备令牌并支持吊销；远程 RPC 有 E2EE（`src/shared/remote-runtime/e2ee`）；插件按档位授权；密钥进钥匙串。
- **为什么**：桌面应用一旦被网页内容/第三方插件突破，就能读你全部代码和密钥。移动端又意味着设备可能丢失，必须能吊销。
- **代价**：每加一个能力都要想清楚「谁可以调、在哪一层校验」，开发速度会慢一点——但这是必要的。

---

## 5. 两条请求的旅程（把各层串起来）

### 5.1 桌面：新建一个 Worktree 并启动 Claude Code

1. **UI**：用户点「New Workspace」→ renderer 调 `window.api.worktrees.create(...)`（`src/preload/api/workspaces/worktrees-bridge.ts` → `ipcRenderer.invoke('worktrees:create')`）。
2. **Main → Runtime**：主进程的 IPC 处理器把请求转给运行时方法（`src/main/runtime/rpc/methods/*`）。运行时根据「这个项目在哪台 host」决定：本地就走 IPC 进 backend 进程；远程就走 WebSocket/relay 到目标 runtime。
3. **建目录**：运行时执行 `git fetch` + `git worktree add`。注意设计细节：**创建在后台进行，对话框立刻关闭**，进度通过 `createWorktree:progress` 事件回流（`worktrees.mdx`「Creation runs in the background」）。
4. **起 Agent**：运行时创建一个终端会话 → daemon 分配 PTY → `lany-terminal-host`（Rust）打开 OS PTY 并 spawn `claude` 进程。输出字节经 daemon → runtime → renderer 的终端流渲染。
5. **状态**：Claude 的 hooks / 终端 OSC 标题告诉 Lany「工作中 / 等你输入 / 完成」；状态进 renderer store，worktree 卡片上的点随之变化（`agents-sessions.mdx`）。
6. **关窗/重开**：关掉窗口，backend 与 daemon 仍在，agent 继续跑；重新打开时按持久化的布局快照恢复 Tab/Pane（`session-restore`、`persistence`）。

这条链路同时用到了：preload 白名单、IPC、RPC 路由、host 抽象、worktree、daemon、Rust PTY、状态追踪、持久化——**一条请求穿过六层**。

### 5.2 手机：配对、发指令、收推送

1. **配对**：桌面 Settings → Mobile 生成二维码/配对码；手机扫码或粘贴。优先走 **Lany Relay**（需要桌面登录 Lany），也支持局域网直连（`ws://<桌面IP>:6768`，Android 模拟器用 `10.0.2.2`）（`mobile/README.md`、`mobile.mdx`）。
2. **连接**：桌面和手机各自向 relay cell 开**出站** WebSocket，relay 把两端会话拼起来转发帧（`cloud/README.md`）。手机不直连桌面，因此能穿过 NAT/蜂窝网络。
3. **调用**：手机发的是同一套 runtime RPC，但受 mobile method allowlist 限制（`src/main/runtime/rpc/server/runtime-rpc-mobile-method-allowlist.ts`），只能做「伴侣该做的事」：看状态、读 scrollback、发短回复、看文件/源码管理。
4. **真相源**：所有操作最终落在桌面/服务器运行时上；手机只是视图（`mobile.mdx`: "Desktop still owns the agent"）。
5. **通知**：agent 完成 → 桌面通过 push 网关（`cloud/apps/push`）用 APNs/FCM 推到手机；手机不持有 Lany 凭据，靠 X25519 挑战换 24h 会话（`cloud/README.md`「Mobile push gateway」）。

---

## 6. 仓库地图（按目录认职责）

| 目录 | 一句话职责 | 备注 |
|---|---|---|
| `src/main` | Electron 主进程 + 运行时核心 + daemon + 所有 agent 适配 + 平台集成 | 最大的一块（18.6k 文件） |
| `src/renderer` | React 桌面 UI、store、组件、i18n | 15.4k 文件；store 有专门 `AGENTS.md` 约束订阅粒度 |
| `src/shared` | 跨端共享契约与纯逻辑（RPC 参数、worktree、plugins、remote-runtime…） | 5.5k 文件；**改契约先看这里** |
| `src/preload` | `PreloadApi` 白名单桥 | renderer 唯一合法出口 |
| `src/cli` | `lany` 命令，客户端角色接运行时 | 754 文件；很多子命令是 lazy load |
| `src/packages/process-host` | 进程宿主共享包 | 根 workspace 成员 |
| `mobile` | Expo/RN 手机 App | 独立 workspace/lockfile |
| `cloud` | relay / push / relay-edge / connector-wake / fence-broker + 契约包 | 独立 workspace/lockfile |
| `docs/site` | Next.js + Fumadocs 文档站（`/docs`） | 独立安装；Vercel 部署 |
| `docs/reference` | 生成的插件/主题/协议参考文档 | 由脚本生成，别手改 |
| `docs/STYLEGUIDE.md` | UI 设计规范（颜色/字号/间距 token） | 所有 UI 改动必须遵守 |
| `native` | Rust / Swift / ObjC / Windows 原生模块 | PTY 宿主、文件监听、computer-use 等 |
| `config` | 构建、测试、代码生成、静态检查、棘轮、CI 选择脚本 | 734 文件；`pnpm check:changed` 的底座 |
| `tests` | Playwright E2E、golden journeys、组件 fixture | 与单元测试分离 |
| `resources` | 图标、通知音、内置插件/技能资源 | 打包进应用 |
| `skills` | 可安装的 Agent Skill（`lany-cli`、`orchestration`、`lany-plugin-authoring`…） | 发给外部 Agent 的「使用说明」 |
| `.github/workflows` | 59 条 workflow（58 个 `.yml` + 1 个 `.yaml`）：PR、单测、E2E、移动发布、mac/win/js 发布、文档、云验证… | CI 才是全量质量闸门 |

---

## 7. 工程治理与发布（为什么这个仓库「不好糊弄」）

- **本地只查改动，CI 查全量**：`pnpm check:changed` 在推送前跑一次；日常只跑碰到的测试/类型检查（`AGENTS.md`）。
- **测试分层**：Vitest 单元（node/web/cli 三套 tsconfig）、Playwright E2E/golden journeys、性能合同（`*.performance.test.*`）、移动端 Vitest、云端 Vitest（SQLite，可选 Postgres）、Rust clippy。
- **「测试是例外」哲学**：`AGENTS.md` 明确「用真跑应用来证明改动，而不是提交测试」；只对「静默回归代价高」的逻辑写测试（解析器/编解码/安全边界/持久化/并发）。避免一堆脆弱的 UI 测试。
- **代码生成 + 校验**：插件 schema/文档、Skill 指南、ACP 协议、RPC 参数目录都有 `generate:*` 和 `verify:*` 成对出现。
- **棘轮**：见 4.11，用 baseline 冻结历史债、阻止新增。
- **发布**：Electron 打包（`config/electron-builder.config.cjs`）+ Homebrew `Casks/`；移动端 Fastlane + App Store/Google Play；文档站按稳定 tag 经 Vercel 发布；云按私有仓库 Terraform 发布。发布流水线在 `.github/workflows/release-*.yml`、`mobile-*.yml`、`docs.yml`。

---

## 8. 建议的读代码路线（别从四万文件的 `src` 树里乱翻）

1. **先读「产品是什么」**：`README.md`、`docs/site/content/docs/index.mdx`、`ways-to-run.mdx`、`model/worktrees.mdx`。
2. **再读「规则」**：根 `AGENTS.md`、`.github/CONTRIBUTING.md`、`docs/development.md`。
3. **建立共享心智**：`src/shared/rpc-contract`（请求形状）、`src/shared/remote-runtime/protocol`（版本/能力）、`src/shared/worktree`、`src/shared/plugins/manifest`。
4. **看运行时主干**：`src/main/backend/core-runtime.ts` → `src/main/runtime/lany-runtime.ts` → 随便挑 2–3 个 `src/main/runtime/rpc/methods/*` 看一个请求怎么落地。
5. **看终端链路**：`src/main/daemon/daemon-entry.ts` + `src/main/daemon/server` + `native/lany-terminal-host/README.md`。
6. **看界面怎么接**：`src/renderer/src/App.tsx`、`src/renderer/src/app-shell`、`src/renderer/src/runtime/rpc`、`src/renderer/src/store/AGENTS.md`。
7. **看一个端到端场景**：`mobile/README.md` 的配对 + `cloud/README.md` 的 relay/push。
8. **看治理**：`config/scripts` 里随便挑一个 ratchet，以及 `config/scripts/preflight/changed-checks/check-changed.mjs`。

---

## 9. 事实核对（确认 / 推断 / 未验证）

**确认（本回合实际读到/命令输出）**
- 仓库描述 `"Next-gen IDE for parallel agentic development"`、版本 `1.4.214`（`package.json`）。
- 目录结构、文件规模、59 条 workflow：见第 3.6 节与 `ls`/`find` 结果。
- 桌面 backend 与 `lanyd` 共用 `activateBackendServices` / `activateBackendRuntime` 这条核心激活路径（`src/main/backend/service-composition.ts`、`src/main/backend/core-runtime-activation.ts`；`startBackendCore` 只是 lanyd 侧封装）。
- daemon socket 所有权 7 轮 23 缺陷的故事（`src/main/daemon/AGENTS.md`）。
- Rust `lany-terminal-host` 只做 PTY、支持 live handover（`native/lany-terminal-host/README.md`）。
- relay 的 director/cell/splice、push 的 X25519+APNs/FCM（`cloud/README.md`）。
- 插件四档执行模型（`docs/reference/plugin-manifest.md`）。
- `docs/site` 刻意不是根 workspace 成员（`docs/site/README.md`）。

**推断（合理但文件没直说）**
- 「Lany 的收入/成本结构」：仓库里没有商业模型代码，以上是基于开源 + BYO + 私有云配置的推断。
- 具体性能指标、用户规模、团队规模：未在仓库中找到。
- 某些「为什么」的动机（如某目录拆分的确切历史原因）是从注释和提交习惯推断的。

**未验证 / 需要时再查**
- `agent.lanyxiaosheng.com` 的实际 DNS/部署状态（此前记录为 NXDOMAIN；未在本笔记重新验证）。
- 生产 Cloudflare/Terraform 的具体资源（在私有仓库）。
- 各 agent 集成的实时质量差异（文档有分级，但未逐一验证）。

---

> 一句话收尾：**Lany 的架构不是「技术炫技」，而是把「并行、隔离、多端、扩展、可维护」五个业务约束，逐条翻译成了 worktree、独立运行时、统一 RPC、插件能力阶梯和棘轮治理。** 理解这层映射，比记住目录结构更重要。
