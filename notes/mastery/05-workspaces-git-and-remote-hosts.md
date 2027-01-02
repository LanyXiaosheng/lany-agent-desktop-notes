# 05 · 工作区隔离、CoW 克隆、Git 与远端执行主机

> **本章吃透目标**：彻底掌握 Lany 如何把「开一个新 Git Worktree」从几十秒优化到亚秒级（预热 Checkout 池 + 原生 C 的 APFS `clonefile` / Linux `FICLONE` + 8 线程 Git Index Stat 修补）；理解 Folder Workspace 一等公民设计、崩溃安全回收站、`lany.yaml` Hooks，以及 Local / SSH / Remote `lanyd` / WSL / Ephemeral VM 五类执行主机的统一抽象。

---

## 1. 核心工程问题（Why）

大型仓库（数万个文件、`node_modules` 几个 GB）里每开一个并行 Agent 任务就跑一次常规 `git worktree add`，用户要干等十几到几十秒，还会频繁触发磁盘写放大与依赖重装；删工作区如果中途 Electron 崩溃，目录会残留在磁盘或锁死 Git worktree 引用；再叠加「普通非 Git 文件夹项目」「Windows + WSL」「SSH 远端机」「临时云 VM」，如果不做清晰的 Host 与 Workspace 抽象，上层代码会被 `if (isWsl) ... else if (isSsh)` 彻底淹没。

---

## 2. Worktree 极速创建：预热池 + 原生 CoW 克隆全链路

```mermaid
flowchart TD
    Req["创建新 Worktree<br/>addWorktree() (worktree-add.ts:36-186)"] --> Pool{"1. 尝试命中预热池?<br/>consumePreparedWorktreeCreate()<br/>(worktree-create-preparation.ts:228)"}
    Pool -- "Hit (毫秒级)" --> Adopt["claimPreparedWorktree() 直接认领<br/>后台 deferRearmPreparation() 补槽"]
    Pool -- "Miss" --> Pause["withRepoRefMaintenancePaused('worktree-add')<br/>+ runWithGitReadCacheInvalidation()<br/>+ assertNoPendingWorktreeRemovalConflict()"]
    Pause --> CowCheck{"2. 满足 CoW 模板条件?<br/>getReadyCowTemplate() && supportsGitHookRun()"}
    CowCheck -- "Yes (APFS / Btrfs / XFS / bcachefs)" --> CowAdd["addWorktreeWithCowTemplate() (worktree-cow-add.ts:25)<br/>git worktree add --no-checkout --lock"]
    CowAdd --> Seed["trySeedWorktreeFromReadyCowTemplate()<br/>校验 lock / configFingerprint / divergence / .gitattributes"]
    Seed --> Native["native/worktree-cow-clone/main.c<br/>并发上限 3 · 超时 180s<br/>1. 拒绝已初始化 submodule<br/>2. clonefile(APFS) / FICLONE(Linux) 到 .lany-cow-stage<br/>3. 8 线程校验 stat 并修补 Git Index + 重算 SHA1/256<br/>4. renamex_np(RENAME_EXCL) / renameat2(RENAME_NOREPLACE) 原子发布"]
    CowCheck -- "No (跨盘/不支持/WSL/sparse)" --> Normal["标准 git worktree add"]
```

### 逐层源码溯源
1. **预热 Checkout 池**（`src/main/workspaces/creation/preparation/worktree-create-preparation.ts:90-246`）：
   - `prepareWorktreeCreateForRepo`（`:90-100`）在后台串行队列 `worktreePreparationGit` 中提前建好干净 checkout；
   - 用户真正点击新建时 `consumePreparedWorktreeCreate`（`:228-246`）尝试 `claimPreparedWorktree` 认领（`'hit' | 'miss'`），用完后 `deferRearmPreparation`（`:184-226`）在 `warmCowTemplateInBackground` 之后悄悄补齐下一个预热槽。
2. **CoW 模板生命周期**（`src/main/git/worktrees/creation/worktree-cow-template.ts:52-247`）：
   - `isCowWorktreeEligible`（`:59-84`）：仅 Darwin/Linux、非 WSL、通过 `probeCowSupport` 且关闭 `sparseCheckout` 的仓库启用；
   - 在 `<workspaceRoot>/.lany-preparing/<pid>-<uuid>` 创建带锁干净模板，强制关闭 `core.untrackedCache=false` 与 `core.fsmonitor=false`（`TEMPLATE_CLEAN_INDEX_GIT_ARGS`，`:52-57`），并计算 `configFingerprint` 与 `headOid`。
3. **CoW 注入与校验**（`worktree-cow-add.ts:25-171`、`worktree-cow-template-seed.ts:69-227`、`worktree-cow-clone-helper.ts:14-17,255-311`）：
   - 先执行 `git worktree add --no-checkout --lock` 拿到 Git 合法元数据，移走空目录与 `.git` 文件；
   - `trySeedWorktreeFromReadyCowTemplate` 校验锁归属、配置指纹、提交偏离度（`measureRetargetDivergence`）与 `.gitattributes` 稳定性（`hasGitAttributesChanged`）；
   - 调用原生 helper（并发限流 `MAX_CONCURRENT_COW_WORKTREE_CLONES = 3`，超时 `COW_CLONE_TIMEOUT_MS = 180_000`）。
4. **C 原生 CoW 引擎**（`native/worktree-cow-clone/main.c`）：
   - **文件系统探针 `cmd_probe`**（`:502-550`）：macOS 检查同 `f_fsid` 且 `f_fstypename == "apfs"` 输出 `"apfs"`；Linux 检查同 `st_dev` + Btrfs/XFS/bcachefs magic 并实测 `ioctl(dfd, FICLONE, sfd)` 输出 `"reflink"`。
   - **零拷贝树克隆 + 8 线程 Index 修补**（`:75,765,1312-1410`）：
     - macOS 调用 `clonefile(src_path, dst_path, CLONE_NOFOLLOW | CLONE_NOOWNERCOPY)`（`:765`）；
     - 为什么必须修补 Git Index？因为 CoW 克隆出来的文件 `ino`/`ctime` 变了，不修补的话 `git status` 会把全仓上万文件重新哈希一遍！
     - `cmd_clone_worktree` 启动 `MAX_WORKERS = 8` 个线程并发读取克隆后文件的真实 stat，经 `apply_stat_patch_and_write_index`（`:1393`）原地修正 Git Index 条目并重算 SHA-1/SHA-256 校验和；
     - 最后通过 `rename_exclusive`（macOS `renamex_np(..., RENAME_EXCL)`、Linux `SYS_renameat2(..., RENAME_NOREPLACE)`，`:178-190`）原子发布到目标目录。退出码严格区分：`10` 不支持、`11` 目标已存在、`12` Index 格式不支持（`:64-71`）。

---

## 3. Folder Workspace、目录扫描、崩溃安全删除与 `lany.yaml` Hooks

### 3.1 Folder Workspace 一等公民
- 创建（`src/main/ipc/worktrees/create/folder-workspace-creation.ts:19-138`）：生成 UUID `instanceId` → `worktreeId = getFolderWorkspaceInstanceId(repo, instanceId)`（`:26`），可选物化伴随任务目录（`:34-43`），通过 `store.setWorktreeMeta(hostWorktreeTargetForRepo(worktreeId, repo), ...)` 落盘（`:46-98`），并支持与 Git 同样的一等 Diff 批注存储（`folder-workspace-diff-comments.ts:5-37`）。
- 列表路由（`src/main/workspaces/catalog/repo-worktrees.ts:37-94`、`folder-workspace-listing.ts:12-38`）：Folder 仓库直接返回 `[createFolderWorktree(repo)]` 及实例列表；Git 仓库通过 `assertLocalGitRoute(repo)` 拒绝把远端/断连 SSH 当本地扫描，并把重型目录比对卸载到 `lany-worktree-catalog` Worker 线程（`worktree-catalog-worker-entry.ts:31-114`）做路径去重与归属分类。

### 3.2 崩溃安全的后台删除与回收站
- `startBackgroundWorktreeRemoval`（`src/main/workspaces/removal/worktree-background-removal.ts:96-250`）：**先写删除意图日志** `WorktreeRemovalRecord`（`recordWorktreeRemoval`），再脱离 IPC 生命周期异步删除；若中途崩溃，下次启动 `resumeInterruptedWorktreeRemovals`（`:171-181`）会续跑，失败支持 `retryFailedWorktreeRemoval`（`:125-169`）。
- `sweepStaleWorktreeTrash`（`src/main/workspaces/removal/worktree-trash.ts:40-124`）：清理 `.lany-worktree-trash/wt-<ts>-<8hex>` 遗留目录时，通过 `verifyDirectoryChain`（`:64`）校验固定 `dev:ino` 链，防止符号链接替换攻击（TOCTOU）误删宿主目录。

### 3.3 `lany.yaml` Workspace Hooks（`src/main/workspace-hooks/`）
- `inspectWorkspaceHooks`（`workspace-hook-inspection.ts:15-67`）：受 `PrioritySemaphore(2)` 并发保护，拦截离线 WSL 路径，限长读取 `lany.yaml` 并校验 6 个顶层合法键：`scripts`、`setupAgentStartupPolicy`、`issueCommand`、`defaultTabs`、`environmentRecipes`、`worktree`。
- `runHook`（`hooks.ts:38-54,146-247`）：合并 `yaml` / `local` 脚本源，超时 `HOOK_TIMEOUT = 120_000` ms，输出上限 `10 MiB`；WSL 目标自动走 `runWslProcess` 并用 `toLinuxPath` 转换环境变量，本地走 bash / `windowsComSpec`。删除前若配置了 `archive` 脚本，先经 `gateFolderWorkspaceRemovalOnArchiveHook`（`folder-workspace-archive-hook.ts:19-54`）卡口执行。

---

## 4. Source Control、Settled Diff 缓存与外部工作项

- **防并发撕裂的 Diff 缓存**（`src/main/git/source-control/diffs/file-diff.ts:43-236`）：
  - `getDiff` 先经 `gitDiffReadDedupe` 合并同路径并发读，再在 `settledDiffCache.beginRead()` 变更围栏内计算由文件路径 + `.gitattributes`/textconv 驱动共同决定的 `readFileDiffStamp`，命中直接返回，避免 Diff 面板反复拉起 `git diff`。
- **托管评审探测与 4 大工作项平台**：
  - `getHostedReviewForBranch`（`src/main/source-control/hosted-review.ts:43-155`）按优先级调用 `getForgeProviderForRepository`（`forge-provider-detection.ts:15-31`）识别 GitHub / GitLab / Bitbucket；
  - `registerBackendIntegrationIpcHandlers`（`src/main/backend/backend-integration-ipc-registration.ts:107-205`）惰性注册 `github:*`（调用 `gh` CLI，`src/main/github/client/fetch/work-item-fetch.ts:47-146`）、`linear:*`（直连 `https://api.linear.app/graphql`，`linear-graphql-client.ts:75-120`）、`jira:*`（多站点 Cloud + Server PAT，`src/main/jira/client.ts:38-120`）、`gitlab:*`（`branch-review-source.ts:10-66`）与 `bitbucket:*`。

---

## 5. 五类 ExecutionHost 统一抽象（Local / SSH / `lanyd` / WSL / Ephemeral VM）

### 5.1 统一 ID 与注册表（`src/shared/execution-host/`）
- `ExecutionHostId`（`execution-host.ts:5-9,57,69,192`）：`'local'` | `` `ssh:${string}` `` | `` `runtime:${string}` `` | `'runtime:unresolved-owner'`。
- `buildExecutionHostRegistry`（`execution-host-registry.ts:111-160`）汇总 5 类主机；
- **SSH 与托管 `lanyd` 合并视图**（`managed-lanyd-execution-host.ts:37-68`）：当一台 SSH 主机同时托管了 `lanyd` 服务时，`annotateManagedLanydExecutionHosts` 通过 `aliasHostIds` / `mergedIntoHostId` 将它们在选择器中合并为同一行，展示 SSH 标签但底层按 `relay`/`runtime` 路由。
- **Windows vs WSL 判定**（`project-execution-runtime.ts:69-146`）：自动判定 `'local-host'` / `'windows-host'` / `'wsl'`，在目标发行版缺失或未安装时输出结构化 `repair-required` 状态而非静默报错。

### 5.2 远端执行三大底层引擎
1. **SSH 连接池与多路复用**（`src/main/ssh/`）：
   - `SshConnectionManager`（`ssh-connection-manager.ts:14-160`）管理连接池、用户主动断开/休眠 VM/凭据拒绝门控，按 `signInEndpoint` 复用登录态，并用 `Symbol` token 取消重叠建连；
   - `SshChannelMultiplexer`（`ssh-channel-multiplexer.ts:31-150`）在 SSH 信道上跑 JSON-RPC 2.0（`REQUEST_TIMEOUT_MS = 30_000`），支持 `rpc.cancel` 与结果不可验证标记（`isSshRequestOutcomeUnverifiable`）；
   - `ssh-target-registry.ts:15-105` 显式把 SSH 目标管理与 Electron IPC 解耦，在 headless `lanyd` 下抛出 `SshTargetManagementUnservedError`。
2. **WSL Guest 反向桥**（`src/wsl-guest/wsl-agent-hook-relay.ts:31-135`）：
   - 在 WSL Linux 子系统内运行，以 `RELAY_SENTINEL`（`:132`）通过 framed stdio 反向对接 Windows 宿主，挂起 `RelayAgentHookServer`（接住 WSL 内 Agent 的 loopback Hook）、`PreflightHandler`、`InstallPluginsHandler` 与 `WslHookFsHandlers`。
3. **Ephemeral / Cloud VM 生命周期**（`src/main/ephemeral-vm/runtime-service.ts:95-200`）：
   - 依据 `lany.yaml` 的 `environmentRecipes`，先预写记录（`beginEphemeralVmProvisioning`），经 `ShellRecipeDriver.runCreate()` 拉起一次性环境并落盘 `EphemeralVmRuntimeRecord`；清理时经 `runControlledEphemeralVmRuntimeCleanup` 串行执行 `'cleanup_pending' → 'cleaned' | 'cleanup_failed'`。

---

## 6. 不变量与踩坑实录

1. **CoW 克隆必须拒绝已初始化 Submodule**：`native/worktree-cow-clone/main.c:1312+` 在克隆前显式校验，若存在已初始化 submodule 则返回退出码交回标准 `git worktree add`，防止子模块 `.git` 相对指针失效。
2. **跨盘或 WSL 禁用 CoW**：`clonefile` 与 `FICLONE` 均要求源与目标位于同一文件系统（同 `f_fsid` / `st_dev`），所以 `cmd_probe` 会实测双路径同设备；WSL 9P 桥同样被 `isCowWorktreeEligible` 排除。
3. **删除工作区绝不直接 `rm -rf` 裸跑**：必须先持久化 `WorktreeRemovalRecord` 且回收站清理要校 `dev:ino` 链，既防崩溃半残也防 symlink 逃逸。

---

## 7. 吃透自检题

1. **追问 1**：APFS `clonefile` 已经把整个工作目录零拷贝克隆出来了，为什么 `native/worktree-cow-clone/main.c` 还要开 8 个线程去修补 Git Index 并重算校验和？

    ??? tip "展开参考答案与源码核对"
        克隆后每个文件的 `ino`/`ctime` 与模板不同，不重写 stat 字段会导致首次 `git status` 重新读取并哈希全仓文件，彻底抵消 CoW 加速红利。见 `native/worktree-cow-clone/main.c:75,1393`。

2. **追问 2**：在 Windows 上把一个项目放进 WSL 里跑 Agent，WSL 里的 Claude Hook 请求 `127.0.0.1` 是怎么传回 Windows 桌面主进程的？

    ??? tip "展开参考答案与源码核对"
        通过运行在 WSL 内的 `src/wsl-guest/wsl-agent-hook-relay.ts:31-135`：由 `RelayAgentHookServer` 接住 guest loopback 请求，经 framed stdio（`RELAY_SENTINEL` 握手）反向桥回 Windows 宿主。

3. **追问 3**：普通非 Git 文件夹（Folder Workspace）是如何复用和 Git Worktree 同一套存储与 Diff 批注基础设施的？

    ??? tip "展开参考答案与源码核对"
        创建时分配 UUID `instanceId` 拼出虚拟 `worktreeId`，写入相同的 `store.setWorktreeMeta`，并在写盘时把 `folderWorkspaces` 里的 Diff 批注统一归一化存储。见 `src/main/ipc/worktrees/create/folder-workspace-creation.ts:19-138` 与 `src/main/workspaces/catalog/folder-workspace-diff-comments.ts:5-37`。
