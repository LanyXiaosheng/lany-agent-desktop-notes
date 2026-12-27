# 10 · 工作区与外部集成（workspaces / bots / automations / git·github·jira·linear…）

> 对应图 1：⑥ `workspaces/` · `workspace-hooks/` · `project-groups/` · `automations/` · `bots/` · `git/` · `github/` · `gitlab/` · `gitea/` · `bitbucket/` · `jira/` · `linear/` · `google/` · `composio/` · `webhooks/` · `local-connectors/` · `connector-cloud/`
> 复刻阶段：**2 核心** ｜ 前置：01、02、03、09 ｜ 与 05/06 的 IPC/UI、11 的工具面配合
> 事实来源：2026-12-20 `ls src/main/workspaces/{catalog,cleanup,creation,execution-host,removal,space-analysis}`、`ls src/main | grep` 各集成目录、`core-runtime.ts` 导入

## 1. 这一块解决什么

- **Workspaces**：一个任务一个 worktree（或一个普通文件夹 workspace）的完整生命周期：创建、编目、清理、移除、空间分析、执行宿主（本地/WSL/SSH/远程）。
- **Bots / Automations**：常驻 Bot 与触发器自动化（定时、GitHub/Google 触发等）。
- **集成**：代码托管（GitHub / GitLab / Gitea / Bitbucket）、工单（Jira / Linear）、Google、Composio、webhook 与连接器。

## 2. 目录与关键文件

| 路径 | 作用（实测） |
|---|---|
| `src/shared/worktree/`、`workspace/`、`workspace-layout/`、`workspace-attachments/`、`workspace-cleanup/`、`folder-workspaces/`、`orchestration/` | 工作区共享契约与纯逻辑 |
| `workspaces/creation/` | worktree / workspace 创建（git worktree add、`.worktreeinclude` 等） |
| `workspaces/catalog/` | 编目与列举：`folder-workspace-listing.ts`、`local-project-record.ts`、`local-worktree-metadata-prune-gate.ts`、`folder-workspace-meta-presence.ts`、`repo-worktree-catalog-owner.ts`（03 `lany-runtime.ts` 引用） |
| `workspaces/removal/` | 移除：`worktree-removal-records-load.ts`、`worktree-removal-lifetime.ts`（04 `core-runtime-activation.ts` 引用） |
| `workspaces/cleanup/`、`space-analysis/`、`execution-host/` | 清理、磁盘空间分析、执行宿主抽象（本地 / WSL / SSH / 远程主机） |
| `workspace-hooks/`、`project-groups/` | 工作区 hooks、项目分组 |
| `src/shared/bots/`、`src/shared/automations/`（`automation-runtime-capabilities.ts` 等） | Bot / 自动化契约 |
| `bots/` | Bot 运行时；`bots/db-worker/bots-db-worker-entry.ts` 是主构建入口之一（向量见 01） |
| `automations/automation-service.ts` | `AutomationService`（`core-runtime.ts` 的 `BackendExposedCoreServices` 暴露它） |
| `git/`、`github/`（含 `pull-requests/refresh/pr-auto-refresh-cadence-sync.ts`）、`gitlab/`、`gitea/`、`bitbucket/` | 源码管理：状态/diff、PR/MR、自动刷新节奏 |
| `jira/`、`linear/`、`google/`、`composio/` | 工单与第三方集成（`runtime/integrations/linear/runtime-linear-command-surface.ts` 等） |
| `webhooks/`、`local-connectors/`、`connector-cloud/` | 入站 webhook、本地连接器、云连接器 |
| `ipc/worktrees/…`、`ipc/lazy-automations-handlers.ts`、`ipc/jira/`、`ipc/linear/` 等 | 对应 IPC 处理器（05） |

## 3. 复刻步骤

1. 契约：`src/shared/worktree/`（worktree 元数据、命名）、`src/shared/workspace-layout/`、`src/shared/workspace-cleanup/`、`src/shared/folder-workspaces/`；`src/shared/automations/`、`src/shared/bots/`。
2. `workspaces/creation/`：解析项目 → `git worktree add` 建任务 worktree（非 git 目录则退化为 folder workspace）；创建后写元数据（`host-qualified-worktree-meta.ts`，见 09）。
3. `workspaces/catalog/`：列举本地项目/文件夹/worktree；用 `local-worktree-metadata-prune-gate.ts` 修剪失效元数据；`repo-worktree-catalog-owner.ts` 对外发目录变更。
4. `workspaces/removal/`：删除登记（`worktree-removal-records-load.ts`）→ 生命周期跟踪（`worktree-removal-lifetime.ts`）→ 实际清理；启动时 `prepareWorktreeRemovalsForStore` 恢复未完成的移除。
5. `cleanup/`、`space-analysis/`、`execution-host/`：按需补齐。
6. `bots/` + `automations/`：先写 `automation-service.ts`（`AutomationService`）再写 `bots/db-worker/bots-db-worker-entry.ts` worker；触发源在 `src/shared/automation-{github,google}-triggers.ts` 等。
7. 集成：`git/`（基础 status/diff）→ `github/`（PR 列表 + 刷新节奏）→ `gitlab/`/`gitea/`/`bitbucket/` → `jira/`/`linear/` → `google/`/`composio/`/`webhooks/`/`local-connectors/`/`connector-cloud/`。
8. 把 03 的 RPC 方法接上（`runtime/rpc/methods/` 下对应 domain）。

## 4. 验收

- `pnpm tc:node` exit 0。
- 用 06 的 UI 新建一个 workspace：`git worktree list` 能看到新 worktree，移除后消失。
- 改动相关单测：`pnpm test src/main/workspaces/<file>.test.ts --maxWorkers=2`。

## 5. 约束 / 坑

- **First Class Citizen（`AGENTS.md`）**：不要假设每个 workspace 都是 git worktree——folder workspace 是一等公民（`folder-workspace-*`）。
- 远程主机/WSL：workspace 可能跑在远程/ WSL，路径与命令要走 11 的 `wsl/`、`ssh/` 抽象，别写死本地路径。
- 删除 worktree 前要按记录清理（`removal/` 两段式），避免半删状态。
- 集成 API 凭据走 09 的 `credentials/`，不要明文存。
- 新增 provider/集成时把网络调用与解析逻辑分开（解析纯函数更好测）。

## 6. 源码索引

- `src/main/workspaces/creation/`、`catalog/`、`removal/`
- `src/main/automations/automation-service.ts`
- `src/main/bots/db-worker/bots-db-worker-entry.ts`
- `src/main/github/pull-requests/refresh/pr-auto-refresh-cadence-sync.ts`
- `src/shared/automation-github-triggers.ts`、`automation-google-triggers.ts`
