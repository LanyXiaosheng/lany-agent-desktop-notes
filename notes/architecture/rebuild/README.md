# Lany Agent · 拆解复刻指南（rebuild/）

> 配套：`notes/architecture/lany-code-architecture.md`（架构总览）· `notes/architecture/assets/lany-code-architecture.png`（图 1 目录结构图）
> **先读白话版**：[00-plain-language.md](00-plain-language.md) — 普通人也能看懂，先知道每块是干嘛的，再看下面的动手步骤。
> 用法：按下面路线表的顺序读（不是按编号大小）；每篇对应图 1 里的一个目录块，照着「复刻步骤」一步步搭，跑通「验收」再进下一篇。
> 事实来源：2026-12-20 对 halfbeak 工作区的实测（`ls` / 读文件 / 读脚本）。路径若与仓库漂移，以仓库为准。

---

## 复刻路线（6 个阶段，21 篇）

| 阶段 | 篇 | 目录块（图 1） | 做完能跑什么 |
|---|---|---|---|
| 0 地基 | [01 workspace-build](01-workspace-build.md) | `halfbeak/` 根 · `electron.vite.config.ts` · `config/build-plugins/` | 编译出 `out/main` + `out/preload` + `out/renderer` + `out/cli` 空壳 |
| 0 地基 | [16 governance-ci](16-governance-ci.md) | `config/` · `.github/workflows/` · `tests/` | 边界检查 / 棘轮 / `check:changed` 能跑（先立规则再写代码） |
| 1 契约 | [02 shared-contracts](02-shared-contracts.md) | `src/shared/` | RPC 参数契约 + 远程协议 + 能力协商 + 插件 manifest |
| 2 核心 | [03 runtime-core](03-runtime-core.md) | ② `src/main/runtime/` | `LanyRuntimeService` + dispatcher + `LanyRuntimeRpcServer` |
| 2 核心 | [09 state-storage](09-state-storage.md) | ⑤ `persistence/` `sqlite/` `lany-profiles/` `credentials/` | 原子快照 / SQLite / profile 隔离 / 钥匙串 |
| 2 核心 | [10 workspaces-integrations](10-workspaces-integrations.md) | ⑥ `workspaces/` `git/` `github/` `jira/` `linear/` `bots/` `automations/` | worktree 生命周期 + 外部集成 |
| 2 核心 | [11 tools-extensions-platform](11-tools-extensions-platform.md) | ⑦ `browser/` `computer/` `ai-vault/` · ⑧ `plugins/` `mcp-servers/` `skills/` · ⑨ `network/` `observability/` … | 工具面 + 插件宿主 + 平台能力 |
| 2 核心 | [19 skills](19-skills.md) | `skills/` · `src/cli/skills/{guides,stubs}/` | 内置 Agent Skill 包 + 生成管线（指南 / stub 投影 / 清单） |
| 2 核心 | [20 example-plugins](20-example-plugins.md) | `examples/plugins/` | 6 个示例插件 + hostile-panel 安全夹具 |
| 3 宿主 | [17 native-packages](17-native-packages.md) | `native/*` · `src/packages/process-host/` | 原生模块 + `@lany/process-host`（先装 Rust 工具链） |
| 3 宿主 | [08 terminal-plane](08-terminal-plane.md) | ④ `daemon/` `pty/` `worker-threads/` + `native/lany-terminal-host/` | 终端会话 + Rust PTY 托管 + live handover |
| 3 宿主 | [07 agent-adapters](07-agent-adapters.md) | ③ `agent-launch/` `agent-hooks/` `native-chat/` `claude/` `codex/` … | 能拉起一个 Agent CLI 并回传状态 |
| 3 宿主 | [04 runtime-hosts](04-runtime-hosts.md) | ① `backend/` `backend-desktop/` `lanyd/` `server/` | 桌面 backend 与 `lany serve` 共用核心 |
| 4 客户端 | [05 electron-shell](05-electron-shell.md) | ① `src/main/index.ts` `startup/` `window/` `ipc/` + `src/preload/` | Electron 窗口 + IPC 桥（`window.api`） |
| 4 客户端 | [06 renderer-ui](06-renderer-ui.md) | `src/renderer/` | React UI + store + RPC 客户端 |
| 4 客户端 | [12 cli](12-cli.md) | `src/cli/` | `lany` 命令行（本地 socket / 远程 RPC） |
| 4 客户端 | [13 cloud](13-cloud.md) | `cloud/` | relay / relay-edge / push / connector-wake |
| 4 客户端 | [14 mobile](14-mobile.md) | `mobile/` | Expo 伴侣 App（配对 / relay / 推送） |
| 4 客户端 | [21 resources-casks-root](21-resources-casks-root.md) | `resources/` · `Casks/` · 根文件（`README` `AGENTS` `LICENSE` `lany.yaml` `components.json` `opencode.json`） | 打包资源 + Homebrew cask + 根配置 |
| 5 治理 | [15 docs-site](15-docs-site.md) | `docs/site/` · `docs/reference/` · `docs/schemas/` | 文档站 + 生成物 |
| 5 治理 | [18 docs-remaining](18-docs-remaining.md) | `docs/styleguide/` · `connectors/` · `readme/` · `assets/` · `bug-reproductions/` · `relay-region-correction/` · `telemetry/` · `development.md` | README 多语言 + 开发/连接器/历史文档 + 读链检查 |

> 阶段 0–2 = 单进程内跑通的运行时核心（契约 → 核心 → 状态 / 工作区 / 工具面 / Skill / 示例插件）；阶段 3 按依赖顺序补原生包 → 终端平面 → Agent 适配，再把它拆成独立宿主进程（backend / lanyd）；阶段 4 接客户端并产出打包资源 / Cask / 根配置；阶段 5 补文档站与文档周边。
> 图 1 目录块 → 文档对照：`halfbeak/` 根 01 · ① 04/05 · ② 03 · ③ 07 · ④ 08 · ⑤ 09 · ⑥ 10 · ⑦⑧⑨ 11 · `src/renderer` 06 · `src/preload` 05 · `src/shared` 02 · `src/cli` 12 · `src/packages` 17 · `cloud` 13 · `mobile` 14 · `native` 17/08 · `docs` 15/18 · `config`/`tests`/`.github` 16 · `skills` 19（07/11 也提）· `examples` 20 · `resources`/`Casks`/根文件 21。

---

## 每篇统一模板

1. **这一块解决什么** — 一句话职责。
2. **目录与关键文件** — 真实路径表（带实测事实）。
3. **复刻步骤** — 可照着敲的顺序；每步只依赖前面已建的东西。
4. **验收** — 能跑的命令 / 能看到的现象。
5. **约束 / 坑** — 被 CI 强制的规则、历史踩过的坑。
6. **源码索引** — 回到真实仓库的入口。

## 通用约束（所有篇都适用）

- 改文件前先备份；不可逆动作（删/覆盖）先确认。
- 本地检查只跑改动：`pnpm test <file> --maxWorkers=2`、`pnpm tc:node|tc:web|tc:cli`、`oxlint`/`oxfmt`；**禁止裸 `tsc`**；推送前跑一次 `pnpm check:changed`。
- 跑测试/启动应用用 `LANY_BACKGROUND_LAUNCH=1`，不抢焦点。
- 每步要有**这一回合新产生的证据**（命令输出 / `ls` / 读回），不是嘴上「已完成」。
- 各篇里的 `files` 文件计数口径：2026-12-20 对 halfbeak 工作区 `find` 实测、**排除 `node_modules`**（`cloud/`、`mobile/` 等独立 workspace 同口径）；计数会随仓库漂移，以实测为准。
