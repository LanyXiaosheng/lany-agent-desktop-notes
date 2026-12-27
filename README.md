# lany-agent-desktop-notes

lany-agent-desktop 项目架构与技术方案学习笔记 —— 业务理解、代码架构、架构图、逐块复刻指南。

> **在线阅读**：<https://LanyXiaosheng.github.io/lany-agent-desktop-notes/>
> **源码仓库**：<https://github.com/LanyXiaosheng/lany-agent-desktop-notes>
>
> 来源：本机工作区 `halfbeak/notes/architecture/`（原为本地 git 忽略笔记，2026-12-20 实测）。
> 路径与数字若与仓库漂移，以仓库实测为准。

---

## 这是什么项目（先建立直觉）

**一句话**：Lany Agent 是一个「多智能体桌面工作台」——它不生产模型，而是把 Claude Code、Codex、Gemini CLI、Cursor CLI 这些你已经付费的 AI 编程 Agent，装进一个个互相隔离的 Git Worktree 里并行跑，并用一套统一界面（桌面 / CLI / 手机 / 远程主机）去驾驶、审阅、扩展和自动化。

**类比**：模型是**发动机**，Lany 是**车架 + 变速箱 + 仪表盘 + 车库**。
发动机再强，一次也只能装一台车；Lany 解决的是「同时开十台车、还不撞车、还能在手机上看到每台车的仪表」的问题。

**它不是什么**：

- **不是模型**：跑的是你已有的 Claude / Codex / OpenCode 等订阅，Lany 不卖 token。
- **不是 Git 的替代品**：每个 worktree 就是真的 `git worktree`，随时可以 `cd` 进去用原生 git。
- **不是托管 VPS**：默认跑在自己电脑；远程算力用你自己的 SSH 主机、自建 Lany Server 或你自己的云账号。

**五个产品支柱**：工作区隔离（一任务一 worktree）· 多 Agent 驾驶（统一 UI / 状态 / 原生 Chat）· 多端（桌面 / CLI / 手机 / 远程）· 可扩展（插件 / Skill / MCP / 主题 / 面板）· 可自动化（Bot / 定时与事件自动化 / Slack·GitHub·Linear 连接器）。

---

## 架构图（配套图片）

两张图均提供 **2x PNG（3360 宽，可直接放大看）+ SVG 矢量版**，源文件在 [`notes/architecture/assets/`](notes/architecture/assets/)。

### 图 1 · 代码目录结构架构图

[![Lany Agent 代码目录结构架构图](notes/architecture/assets/lany-code-architecture.png)](notes/architecture/assets/lany-code-architecture.svg)

> 矢量版：[`lany-code-architecture.svg`](notes/architecture/assets/lany-code-architecture.svg) · PNG 943 KB（3360×2540）

**怎么读这张图**：

- **嵌套关系 = 目录层级**：最外层 `halfbeak/`（仓库根）→ `src/` 与 `cloud/`、`mobile/`、`native/`、`config/`、`docs/`、`tests/`、`skills/`、`.github/workflows/` 并列 → 再展开到各自子目录。
- **一个矩形 = 一个真实目录/容器**；标题是目录名（等宽粗体），副行是关键入口文件，列表行是它下面的真实子目录/文件。`src/main/` 有 173 个顶层目录，所以拆成 ①–⑨ 九格聚类，格内仍全部是真实目录名。
- **颜色 = 类别**：紫=宿主/核心、蓝=客户端、青=共享契约、黄=终端/原生、玫红=云端、灰=治理/基座。
- **逐块复刻**：图里每个目录块都有对应的复刻指南，见下方「拆解复刻指南」一节。

### 图 2 · 运行时拓扑与协议（进程 / 部署级）

[![Lany Agent 运行时拓扑与协议](notes/architecture/assets/lany-runtime-topology.png)](notes/architecture/assets/lany-runtime-topology.svg)

> 矢量版：[`lany-runtime-topology.svg`](notes/architecture/assets/lany-runtime-topology.svg) · PNG 581 KB（3360×2060）

**读图要点**：

1. **Electron 桌面不是一个进程**：Renderer（沙箱）→ Preload（白名单桥）→ Main（窗口/系统集成）→ Backend Utility Process（运行时核心）→ Terminal Daemon（终端会话）→ `lany-terminal-host`（Rust，真正持有 OS PTY）→ Agent CLI。Worker Threads 由 Backend 派发，避免阻塞主循环。
2. **同一个运行时核心有两个宿主**：桌面里的 `backend/backend-entry.ts` 和 headless 的 `src/main/lanyd/main.ts`（`lany serve`）都走同一套 `activateBackendRuntime`。
3. **云的箭头就是协议边界**：
   - 桌面 ↔ 手机：双方各自向 relay 开出站 WebSocket，relay 拼接帧（`cloud/packages/relay-contract`）。
   - 桌面 ↔ 推送：`cloud/apps/push` 用 X25519 挑战换 24 小时会话，再走 APNs / FCM（`cloud/README.md`）。
   - 连接器事件：Slack / GitHub / Linear → `cloud/apps/connector-wake`（`connector-contract`）。
   - 边缘路由：`cloud/apps/relay-edge`（Cloudflare Worker）与 `relay`（director/cell，`LANY_RELAY_ROLE`）。
4. **本地优先**：整块 Cloud 是可选连接件；没有云，桌面 / CLI / `lany serve` 仍然完整工作。

---

## 文档地图

| 文档 | 内容 | 适合谁 | 在线版 |
|---|---|---|---|
| [`notes/architecture/rebuild/00-plain-language.md`](notes/architecture/rebuild/00-plain-language.md) | 大白话版：不用代码术语讲清它由哪些部分组成、为什么这么分 | 第一次接触的人 | [打开](https://LanyXiaosheng.github.io/lany-agent-desktop-notes/rebuild/00-plain-language/) |
| [`notes/architecture/lany-project-architecture.md`](notes/architecture/lany-project-architecture.md) | 业务理解 + 对象模型 + 六层架构 + 13 条设计决策 + 两条真实请求的旅程 | 想懂「为什么这样设计」 | [打开](https://LanyXiaosheng.github.io/lany-agent-desktop-notes/lany-project-architecture/) |
| [`notes/architecture/lany-code-architecture.md`](notes/architecture/lany-code-architecture.md) | 4+1 架构视图 + 目录职责矩阵 + CI 强制依赖规则 + 关键接缝 + 构建入口→产物 + Mermaid 时序图 + 改动落点 | 要改代码 / 做架构设计 | [打开](https://LanyXiaosheng.github.io/lany-agent-desktop-notes/lany-code-architecture/) |
| [`notes/architecture/rebuild/README.md`](notes/architecture/rebuild/README.md) | 拆解复刻指南索引：6 个阶段 21 篇，每篇对应图 1 的一个目录块 | 想照着搭一遍 | [打开](https://LanyXiaosheng.github.io/lany-agent-desktop-notes/rebuild/) |
| [`notes/architecture/assets/`](notes/architecture/assets/) | 架构图源文件（SVG + 2x PNG）：目录结构图、运行时拓扑图 | 看图 | [首页](https://LanyXiaosheng.github.io/lany-agent-desktop-notes/) |

### 建议阅读顺序

1. [**00 · 大白话版**](notes/architecture/rebuild/00-plain-language.md) — 普通人也能看懂，先知道每块是干嘛的
2. [**项目架构解读**](notes/architecture/lany-project-architecture.md) — 解决什么问题、为什么这样设计
3. [**代码级架构图与目录地图**](notes/architecture/lany-code-architecture.md) — 代码怎么组织、依赖规则、改东西落在哪
4. [**拆解复刻指南**](notes/architecture/rebuild/README.md) — 按 6 个阶段 21 篇逐块复刻

> 更具体地：先看《项目架构解读》第 0、1 节建立直觉 → 第 2 节对象模型 → 第 3 节分层 → 第 4 节「为什么」→ 第 5 节用两条真实请求把各层串起来；再看《代码级架构图》的图 1 / 图 2 / 职责矩阵 / 依赖规则。

---

## 拆解复刻指南（6 个阶段，21 篇）

入口：[`notes/architecture/rebuild/README.md`](notes/architecture/rebuild/README.md)。按路线表顺序读（不是按编号大小），每篇对应图 1 的一个目录块，照着「复刻步骤」一步步搭，跑通「验收」再进下一篇。

| 阶段 | 篇 | 目录块（图 1） | 做完能跑什么 |
|---|---|---|---|
| 0 地基 | [01 workspace-build](notes/architecture/rebuild/01-workspace-build.md) | `halfbeak/` 根 · `electron.vite.config.ts` · `config/build-plugins/` | 编译出 `out/main` + `out/preload` + `out/renderer` + `out/cli` 空壳 |
| 0 地基 | [16 governance-ci](notes/architecture/rebuild/16-governance-ci.md) | `config/` · `.github/workflows/` · `tests/` | 边界检查 / 棘轮 / `check:changed` 能跑（先立规则再写代码） |
| 1 契约 | [02 shared-contracts](notes/architecture/rebuild/02-shared-contracts.md) | `src/shared/` | RPC 参数契约 + 远程协议 + 能力协商 + 插件 manifest |
| 2 核心 | [03 runtime-core](notes/architecture/rebuild/03-runtime-core.md) | ② `src/main/runtime/` | `LanyRuntimeService` + dispatcher + `LanyRuntimeRpcServer` |
| 2 核心 | [09 state-storage](notes/architecture/rebuild/09-state-storage.md) | ⑤ `persistence/` `sqlite/` `lany-profiles/` `credentials/` | 原子快照 / SQLite / profile 隔离 / 钥匙串 |
| 2 核心 | [10 workspaces-integrations](notes/architecture/rebuild/10-workspaces-integrations.md) | ⑥ `workspaces/` `git/` `github/` `jira/` `linear/` `bots/` `automations/` | worktree 生命周期 + 外部集成 |
| 2 核心 | [11 tools-extensions-platform](notes/architecture/rebuild/11-tools-extensions-platform.md) | ⑦ `browser/` `computer/` `ai-vault/` · ⑧ `plugins/` `mcp-servers/` `skills/` · ⑨ `network/` `observability/` … | 工具面 + 插件宿主 + 平台能力 |
| 2 核心 | [19 skills](notes/architecture/rebuild/19-skills.md) | `skills/` · `src/cli/skills/{guides,stubs}/` | 内置 Agent Skill 包 + 生成管线（指南 / stub 投影 / 清单） |
| 2 核心 | [20 example-plugins](notes/architecture/rebuild/20-example-plugins.md) | `examples/plugins/` | 6 个示例插件 + hostile-panel 安全夹具 |
| 3 宿主 | [17 native-packages](notes/architecture/rebuild/17-native-packages.md) | `native/*` · `src/packages/process-host/` | 原生模块 + `@lany/process-host`（先装 Rust 工具链） |
| 3 宿主 | [08 terminal-plane](notes/architecture/rebuild/08-terminal-plane.md) | ④ `daemon/` `pty/` `worker-threads/` + `native/lany-terminal-host/` | 终端会话 + Rust PTY 托管 + live handover |
| 3 宿主 | [07 agent-adapters](notes/architecture/rebuild/07-agent-adapters.md) | ③ `agent-launch/` `agent-hooks/` `native-chat/` `claude/` `codex/` … | 能拉起一个 Agent CLI 并回传状态 |
| 3 宿主 | [04 runtime-hosts](notes/architecture/rebuild/04-runtime-hosts.md) | ① `backend/` `backend-desktop/` `lanyd/` `server/` | 桌面 backend 与 `lany serve` 共用核心 |
| 4 客户端 | [05 electron-shell](notes/architecture/rebuild/05-electron-shell.md) | ① `src/main/index.ts` `startup/` `window/` `ipc/` + `src/preload/` | Electron 窗口 + IPC 桥（`window.api`） |
| 4 客户端 | [06 renderer-ui](notes/architecture/rebuild/06-renderer-ui.md) | `src/renderer/` | React UI + store + RPC 客户端 |
| 4 客户端 | [12 cli](notes/architecture/rebuild/12-cli.md) | `src/cli/` | `lany` 命令行（本地 socket / 远程 RPC） |
| 4 客户端 | [13 cloud](notes/architecture/rebuild/13-cloud.md) | `cloud/` | relay / relay-edge / push / connector-wake |
| 4 客户端 | [14 mobile](notes/architecture/rebuild/14-mobile.md) | `mobile/` | Expo 伴侣 App（配对 / relay / 推送） |
| 4 客户端 | [21 resources-casks-root](notes/architecture/rebuild/21-resources-casks-root.md) | `resources/` · `Casks/` · 根文件（`README` `AGENTS` `LICENSE` `lany.yaml` `components.json` `opencode.json`） | 打包资源 + Homebrew cask + 根配置 |
| 5 治理 | [15 docs-site](notes/architecture/rebuild/15-docs-site.md) | `docs/site/` · `docs/reference/` · `docs/schemas/` | 文档站 + 生成物 |
| 5 治理 | [18 docs-remaining](notes/architecture/rebuild/18-docs-remaining.md) | `docs/styleguide/` · `connectors/` · `readme/` · `assets/` · `bug-reproductions/` · `relay-region-correction/` · `telemetry/` · `development.md` | README 多语言 + 开发/连接器/历史文档 + 读链检查 |

> 阶段 0–2 = 单进程内跑通的运行时核心（契约 → 核心 → 状态 / 工作区 / 工具面 / Skill / 示例插件）；阶段 3 按依赖顺序补原生包 → 终端平面 → Agent 适配，再把它拆成独立宿主进程（backend / lanyd）；阶段 4 接客户端并产出打包资源 / Cask / 根配置；阶段 5 补文档站与文档周边。

**每篇统一模板**：这一块解决什么 → 目录与关键文件 → 复刻步骤 → 验收 → 约束 / 坑 → 源码索引。

---

## 核心设计决策（速览）

完整论证见《[项目架构解读](notes/architecture/lany-project-architecture.md)》第 4 节，共 13 条：

1. **一任务一 Worktree**，而不是在一个 checkout 里开分支
2. **Runtime 与 UI 彻底分离**（同一核心，两种宿主：桌面 backend / headless `lany serve`）
3. **不内嵌模型，只适配外部 CLI Agent**
4. **Local-first + BYO 算力与账号**
5. **进程隔离**：Main / Backend / Daemon / Rust PTY / Worker 各司其职
6. **一套 RPC + 能力协商**，而不是每个客户端一套 API
7. **共享契约 + 代码生成**，防止「文档 / 类型 / 实现」三头漂移
8. **嵌套 workspace / 独立 lockfile**（`mobile/`、`cloud/`、`docs/site/` 各自独立）
9. **插件能力阶梯**：data < declarative < sandboxed-ui < trusted-worker
10. **数据**：SQLite + 原子快照 + Profile 隔离 + 系统钥匙串
11. **治理靠 Ratchet（棘轮）**，而不是一次性大扫除
12. **公开发行与私有部署分离**（MIT 代码 + 私有云部署仓库）
13. **安全边界被显式建模**

---

## 仓库结构

```
lany-agent-desktop-notes/
├── README.md                        # 本文件（总入口）
├── mkdocs.yml                       # MkDocs Material 站点配置（导航 / 主题 / Mermaid）
├── .github/workflows/pages.yml      # push master → 自动构建并发布 GitHub Pages
└── notes/architecture/
    ├── index.md                     # 文档站首页
    ├── lany-project-architecture.md # 业务理解 + 六层解读 + 13 条设计决策（通俗版）
    ├── lany-code-architecture.md    # 代码级架构图 + 职责矩阵 + 依赖规则 + 改动落点（架构师版）
    ├── assets/                      # 架构图源文件（SVG + 2x PNG）
    │   ├── lany-code-architecture.svg / .png
    │   └── lany-runtime-topology.svg / .png
    └── rebuild/                     # 拆解复刻指南：README + 00 白话版 + 01–21
```

---

## 在线文档站怎么来的

- 工具：**MkDocs + Material for MkDocs**（中文界面、浅/深色切换、全文搜索、侧边导航；Mermaid 图直接渲染）。
- 构建：`.github/workflows/pages.yml` 在每次 push 到 `master` 时运行 `mkdocs build --strict` 并发布到 GitHub Pages（Pages 来源：GitHub Actions）。
- 本地预览：

  ```bash
  python3 -m venv .venv && source .venv/bin/activate
  pip install mkdocs-material
  mkdocs serve        # 打开 http://127.0.0.1:8000
  mkdocs build --strict
  ```

- 新增/改名笔记时，记得同步更新 `mkdocs.yml` 的 `nav`。

---

## 事实口径

- 笔记基于 2026-12-20 对 `halfbeak` 工作区（分支 `LanyXiaosheng/commit-changes`）的实测：`ls` / `find` / 读代码 / 读脚本。
- 标「（推断）」的是根据代码和文档反推的设计意图，不是文件里的原话；《项目架构解读》第 9 节单列了「确认 / 推断 / 未验证」。
- 文件计数口径为 `find` 实测、排除 `node_modules`；计数会随仓库漂移，以实测为准。
