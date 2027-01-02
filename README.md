# lany-agent-desktop-notes

**Lany Agent（`lany-agent-desktop`）全链路架构与源码行级溯源精读笔记** —— 15 篇系统化深度学习文档、350+ 处真实 `文件:行号` 源码溯源、协议字节布局、架构与时序图、15 条反常识工程权衡、8 大二次开发改造配方与可折叠自检题。

> **在线文档站（MkDocs Material）**：<https://LanyXiaosheng.github.io/lany-agent-desktop-notes/>
> **笔记仓库**：<https://github.com/LanyXiaosheng/lany-agent-desktop-notes>
> **目标源码仓库**：<https://github.com/LanyXiaosheng/lany-agent-desktop>

---

## 一句话理解 Lany Agent

**Lany Agent 不是模型厂商，也不是传统 IDE，而是一套「单核多宿主、多端统一协议」的多智能体并行编排操作系统。**

它围绕 4 个硬工程问题构建：
1. **并发隔离**：一任务一 Git Worktree + APFS `clonefile` / Linux `FICLONE` 零拷贝 CoW 克隆（8 线程修补 Git Index）+ Folder Workspace + 5 类 ExecutionHost 抽象。
2. **进程容错与跨升级保活**：Electron Main / Backend Utility Process / Node Terminal Daemon (`PROTOCOL_VERSION=74`) / Rust `lany-terminal-host` (`pty-bridge-v1`) 四层解耦 + Live Handover 零断连热升级。
3. **单核多端统一协议**：Electron-free 的 `LanyRuntimeService` 经同一个 `activateBackendRuntime()` 驱动桌面与无头 `lany serve`（`lanyd`），向桌面、CLI、Web 与 Mobile Companion（E2EE v2 + Cloud Relay）暴露统一 Zod 强契约 RPC 总线。
4. **超大规模治理护城河**：32 槽分块写时复制 Store（`ChunkedSnapshotTable`）+ 24 个跨平台原生模块 + 50+ 只降不升 Ratchet 棘轮与 Oxlint/ast-grep 静态门禁。

---

## 架构图（2x PNG + SVG 矢量）

源文件位于 [`notes/mastery/assets/`](notes/mastery/assets/)。

### 图 1 · 代码目录结构架构图

[![Lany Agent 代码目录结构架构图](notes/mastery/assets/lany-code-architecture.png)](notes/mastery/assets/lany-code-architecture.svg)

### 图 2 · 运行时拓扑与协议（进程 / 部署级）

[![Lany Agent 运行时拓扑与协议](notes/mastery/assets/lany-runtime-topology.png)](notes/mastery/assets/lany-runtime-topology.svg)

---

## 15 篇源码溯源精读地图

| 阶段 | 文档 | 核心吃透内容 | 在线阅读 |
|---|---|---|---|
| **总览** | [00 · 全景架构总图与精读路线](notes/mastery/00-master-map.md) | 领域对象模型、全局进程拓扑、精读路线与排错第一落点 | [打开](https://LanyXiaosheng.github.io/lany-agent-desktop-notes/00-master-map/) |
| **一、骨架与协议** | [01 · 进程拓扑、启动编排与双宿主同核](notes/mastery/01-process-topology-and-dual-host.md) | 5 渲染入口、42+ 构建入口、`LANY_DESKTOP_CORE_OWNER`、Backend Supervisor、`activateBackendRuntime`、惰性 IPC | [打开](https://LanyXiaosheng.github.io/lany-agent-desktop-notes/01-process-topology-and-dual-host/) |
| | [02 · 统一运行时核心与 RPC 协议总线](notes/mastery/02-runtime-core-and-rpc-bus.md) | `LanyRuntimeService`、Zod + `esbuild` 契约生成、864 方法惰性分发、`LanydFeatureReadiness`、Mobile 白名单与 `worktree.create` 全链路 | [打开](https://LanyXiaosheng.github.io/lany-agent-desktop-notes/02-runtime-core-and-rpc-bus/) |
| | [03 · 终端平面、Daemon 接管与 Rust PTY 宿主](notes/mastery/03-terminal-plane-daemon-and-rust-pty.md) | `@xterm/xterm` WebGL → Node Daemon (`binary-v1`) → Rust `lany-terminal-host` (`pty-bridge-v1`)、Live Handover、musl 死锁真相与 Parking 所有权 | [打开](https://LanyXiaosheng.github.io/lany-agent-desktop-notes/03-terminal-plane-daemon-and-rust-pty/) |
| **二、AI 与隔离** | [04 · Agent 适配层、启动器、Hooks 与 Native Chat](notes/mastery/04-agent-adapters-hooks-and-native-chat.md) | Structured/PTY 决策、ACP/JSONL-RPC、Claude/Codex/OpenCode/Gemini 对比、11 态状态机、Journal v4 / Lease / 60ms Delta Coalescer / CAS 审批 | [打开](https://LanyXiaosheng.github.io/lany-agent-desktop-notes/04-agent-adapters-hooks-and-native-chat/) |
| | [05 · 工作区隔离、CoW 克隆、Git 与远端执行主机](notes/mastery/05-workspaces-git-and-remote-hosts.md) | 预热 Checkout 池、原生 C CoW 克隆 + 8 线程 Index 修补、Folder Workspace、崩溃安全回收站、`lany.yaml` Hooks 与 5 类 Host | [打开](https://LanyXiaosheng.github.io/lany-agent-desktop-notes/05-workspaces-git-and-remote-hosts/) |
| | [06 · 常驻 Bots、持久化记忆、Automations 与连接器](notes/mastery/06-bots-memory-automations-and-connectors.md) | Resident Bot、`SOUL.md` & `MEMORY.md`（200 行 + CAS + 256 墓碑）、Bot Group、Cron/事件与 `NO_REPLY`、云与本地 IM 连接器 | [打开](https://LanyXiaosheng.github.io/lany-agent-desktop-notes/06-bots-memory-automations-and-connectors/) |
| **三、安全与扩展** | [07 · 持久化引擎、SQLite Worker、多 Profile 与安全凭证](notes/mastery/07-persistence-sqlite-profiles-and-security.md) | `AtomicSnapshotWriter`、SQLite WAL/FULL/v3/隔离恢复、Worker 与 WSL 9P 隔离、`0x40000000` 字节锁、Multi-Profile 与三端密钥桥 | [打开](https://LanyXiaosheng.github.io/lany-agent-desktop-notes/07-persistence-sqlite-profiles-and-security/) |
| | [08 · 渲染层状态机、多窗口、Skydive 与 v8 主题系统](notes/mastery/08-renderer-state-and-v8-design-system.md) | `ChunkedSnapshotTable` 32 槽分块 Store、`subscribeRecordEntry`、Skydive 防截屏双窗与物理点击审批、v8 五层 Token + 4 套光学表面 + 像素萌宠 | [打开](https://LanyXiaosheng.github.io/lany-agent-desktop-notes/08-renderer-state-and-v8-design-system/) |
| | [09 · 扩展平台：Plugins、Skills、MCP 与工具面](notes/mastery/09-extensibility-plugins-skills-mcp-and-tools.md) | 插件 Worker + `hostile-panel` 攻击夹具、11 个内置 Skill Thin Stub + SHA-256 防覆盖、MCP 治理、CDP Browser、Computer-Use 与 4×4MiB 并行 STT | [打开](https://LanyXiaosheng.github.io/lany-agent-desktop-notes/09-extensibility-plugins-skills-mcp-and-tools/) |
| **四、生态与治理** | [10 · CLI、Cloud 中继拓扑与 Mobile Companion 全链路](notes/mastery/10-cli-cloud-relay-and-mobile-companion.md) | `lany` CLI 与 `RuntimeSourceFence`、Cloud 六大服务（CF DO / Push / Wake）、Mobile 并发竞速配对、E2EE v2、60s 迟滞防抖与 Mobile-Web Bundle | [打开](https://LanyXiaosheng.github.io/lany-agent-desktop-notes/10-cli-cloud-relay-and-mobile-companion/) |
| | [11 · 原生模块全景与工程治理棘轮体系](notes/mastery/11-native-modules-and-governance-ratchets.md) | 24 个 `native/*` 模块与跨 Worktree 安全编译、50+ Ratchet 棘轮、Oxlint `@shadcn/lint` + 15 条 ast-grep 规则、Bun AOT 与 CI 发版 | [打开](https://LanyXiaosheng.github.io/lany-agent-desktop-notes/11-native-modules-and-governance-ratchets/) |
| **五、贯通与速查** | [12 · 端到端核心链路实战追踪手册](notes/mastery/12-end-to-end-trace-playbook.md) | 5 条高频业务场景的逐进程、逐文件单步穿透手册 | [打开](https://LanyXiaosheng.github.io/lany-agent-desktop-notes/12-end-to-end-trace-playbook/) |
| | [13 · 15 条反常识架构决策与工程权衡](notes/mastery/13-design-decisions-and-tradeoffs.md) | 直觉做法 vs Lany 真实方案 vs 源码实证与代价边界 | [打开](https://LanyXiaosheng.github.io/lany-agent-desktop-notes/13-design-decisions-and-tradeoffs/) |
| | [14 · 核心符号辞典、二次开发配方与排错速查](notes/mastery/14-glossary-and-dev-recipes.md) | 30+ 核心类/常量辞典 + 8 大改造配方 + 10 项高频故障/CI 排错表 | [打开](https://LanyXiaosheng.github.io/lany-agent-desktop-notes/14-glossary-and-dev-recipes/) |

---

## 本地预览与自动发布

每次 push 到 `master`，[`.github/workflows/pages.yml`](.github/workflows/pages.yml) 会自动执行 `mkdocs build --strict` 并发布到 GitHub Pages。

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install mkdocs-material
mkdocs serve            # http://127.0.0.1:8000
mkdocs build --strict
```
