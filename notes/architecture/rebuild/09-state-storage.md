# 09 · 状态与存储（persistence / sqlite / lany-profiles / credentials）

> 对应图 1：⑤ `persistence/` · `sqlite/` · `lany-profiles/` · `credentials/` · `macos-keychain/` · `windows-dpapi/` · `linux-secret-service/`
> 复刻阶段：**2 核心** ｜ 前置：01、02 ｜ 被 03、04、10 依赖
> 事实来源：2026-12-20 `ls src/main/{persistence,sqlite,lany-profiles,credentials,macos-keychain,windows-dpapi,linux-secret-service}`、读 `index.ts` / `core-runtime.ts` / `dispatcher.ts` 的导入

## 1. 这一块解决什么

- **持久化**：JSON 状态用原子快照写；缓存/大表用 SQLite；多套 profile（账号、组织、受管策略）隔离。
- **凭证**：API key / token 加密存储（`credentials/`），密钥交系统钥匙串：macOS Keychain、Windows DPAPI、Linux Secret Service。
- **实例锁**：`lanyd/instance-lock/` 保证同一个 data root 不会被两个进程同时写。

## 2. 目录与关键文件

| 路径 | 作用（实测） |
|---|---|
| `persistence/atomic-snapshot-writer.ts` | 原子快照写（配 `.test.ts`）；状态落盘走它 |
| `persistence/loading-store/store.ts` | `Store` 类型（被 `backend/core-runtime.ts` 的 `BackendCoreHost`/`prepareFirstRunEducation` 等引用） |
| `persistence/request-write-scope`（被 `runtime/rpc/dispatcher.ts` 导入 `afterRequestWrites`） | 请求级写后动作（RPC 请求完成后统一刷新/落盘） |
| `persistence/closed-terminal-tab-write-fence.ts`、`persistence/profile-state/…` | 写入围栏；`profile-state/startup/profile-state-startup-failure.ts` 被 `main/index.ts` 用于启动恢复 |
| `persistence/{migrating-lanyd-catalog,moving-wsl-projects,leasing-ssh-ptys,host-qualified-worktree-meta,github-cache-*}` | 迁移与专项存储 |
| `sqlite/sync-database.ts` + `sync-database-runtime.ts` | 同步 SQLite 访问层（Node / Bun 运行时差异；有 `sync-database-portability.test.ts`、`sync-database-bun-read-only.test.ts`） |
| `sqlite/versioned-cache-database.ts`、`harden-database-files.ts`、`node-sqlite-statement.ts`、`sqlite-statement.ts`、`sqlite-schema-write-floor.ts`、`row-cache/` | 版本化缓存库、文件权限加固、语句封装、行缓存、schema 写底线 |
| `lany-profiles/profile-index-schema.ts` + `profile-index-store.ts` | profile 索引 schema + 存储 |
| `lany-profiles/{catalog,cloud-auth,cloud-console,cloud-org,cloud-session,managed-policy}` + `lany-account-service.ts`、`profile-account-user-id.ts` | profile 目录、Lany 账号/云登录/组织/受管策略 |
| `credentials/` | `encrypted-api-key-file-store.ts`、`integration-credential-file.ts`、`credential-file-io.ts`、`credential-file-protection.ts`、`api-key-file-unreadable-error.ts` |
| `macos-keychain/`、`windows-dpapi/`、`linux-secret-service/` | 三个平台的系统钥匙串适配 |
| `lanyd/instance-lock/lanyd-instance-lock.ts`、`lanyd-data-root-privacy.ts` | 实例锁与 data root 隐私检查（第 04 篇 `backend-entry.ts` 用 `acquireLanydInstanceLock`） |

## 3. 复刻步骤

1. 写 `persistence/atomic-snapshot-writer.ts`：写临时文件 → fsync → rename 覆盖（并配 `atomic-snapshot-writer.test.ts` 验证中断场景）；再写 `persistence/loading-store/store.ts` 的 `Store` 类型。
2. 写 `persistence/request-write-scope`（`afterRequestWrites`）：让 RPC 请求结束后统一触发写后回调（03 的 `dispatcher.ts` 已在用）。
3. 写 `sqlite/sync-database.ts` + `sync-database-runtime.ts`：按运行时选 `node:sqlite` / Bun 实现；`versioned-cache-database.ts` 做 schema 版本迁移；`harden-database-files.ts` 收紧文件权限（0o600）。
4. 写 `lany-profiles/profile-index-schema.ts` + `profile-index-store.ts`：zod schema 定版本，store 负责读写 profile 索引；再加 `catalog/`、`cloud-auth/`、`cloud-org/`、`cloud-session/`、`managed-policy/`。
5. 写 `credentials/encrypted-api-key-file-store.ts`、`integration-credential-file.ts`：密文落盘（`credential-file-protection.ts` 定权限）；平台适配分别放 `macos-keychain/`、`windows-dpapi/`、`linux-secret-service/`。
6. 写 `lanyd/instance-lock/lanyd-instance-lock.ts`：启动时拿锁（pid/owner 校验），失败抛 `LanydInstanceLockError`；配 `lanyd-data-root-privacy.ts`。

## 4. 验收

- `pnpm tc:node` exit 0。
- `pnpm test src/main/persistence/atomic-snapshot-writer.test.ts --maxWorkers=2` 通过。
- 同 data root 启两个 `lanyd` → 第二个因实例锁失败（报错路径 `lanyd-instance-lock`）。
- 平台分支用运行时 guard（不是打包期 ifdef）。

## 5. 约束 / 坑

- **原子写**：任何状态文件不要直接 `writeFile` 覆盖，走 `atomic-snapshot-writer`。
- **profile 隔离**：不同 profile 的 data/证书/凭证目录不能串；受管策略在 `lany-profiles/managed-policy/`。
- **跨平台凭证**：三个平台各一套钥匙串适配，必须在运行时检测平台（`docs/agents-md-refs/cross-platform-support.md`）。
- 主进程/daemon 阻塞调用棘轮（`config/main-blocking-*.txt`）：SQLite 同步调用要放 worker 或加进 baseline（只降不升）。
- 实例锁防止同一 data root 双开——`backend-entry.ts` 与 `lanyd` 都会拿锁。

## 6. 源码索引

- `src/main/persistence/atomic-snapshot-writer.ts`
- `src/main/sqlite/sync-database.ts`、`src/main/sqlite/versioned-cache-database.ts`
- `src/main/lany-profiles/profile-index-schema.ts`、`profile-index-store.ts`
- `src/main/credentials/encrypted-api-key-file-store.ts`
- `src/main/lanyd/instance-lock/lanyd-instance-lock.ts`
