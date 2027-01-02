# 07 · 持久化引擎、SQLite Worker、多 Profile 与安全凭证

> **本章吃透目标**：彻底掌握 Lany 如何做到「强杀断电不丢配置、并发多开不毁 SQLite、重型数据库读不卡 UI 主线程、WSL 9P 卡死不拖累宿主机、钥匙串锁定不清空已保存密码」。

---

## 1. 核心工程问题（Why）

桌面端存储是最容易出灾难级事故的地方：
1. **半写文件损坏**：退出时 `writeFile` 写到一半进程被杀，JSON 直接变半截；或者旧的异步写晚于退出时的同步写落地，把最新状态回滚掉；
2. **主线程被 SQLite WAL 重建卡死**：打开外部工具（Codex/OpenCode/Cursor/浏览器）或 WSL 9P 文件系统上的 SQLite 时，WAL 恢复可能阻塞主线程几秒钟；
3. **遗留数据库无法安全清理**：旧版日志 SQLite 文件若还有其他进程打开着，贸然 `unlink()` 会把活进程写坏；
4. **钥匙串暂时不可用误清密码**：macOS Keychain 锁屏或 Linux Secret Service 未解锁时，如果此时触发一次常规设置保存，很容易把加密字段当空值写回磁盘，永久丢失用户 Token。

---

## 2. 原子快照写入与世代围栏（`src/main/persistence/atomic-snapshot-writer.ts`）

`AtomicSnapshotWriter`（`atomic-snapshot-writer.ts:12-214`）负责非 SQLite 快照的防损坏落盘：
- **异步合并写**（`write` `:40-48` → `drainWrites` `:138-161` → `writeToDiskAsync` `:163-213`）：高频写自动合并，先写 `durableWriteTempPath(finalPath)`，可选 `skipUnchanged`，再经 `renameFileWithWindowsRetryAsync` 原子替换；
- **Windows 重试前的世代校验**（`:180-184`）：Windows 上杀毒软件常短暂锁住目标文件，每次重试 `rename` 前都会重新检查 `!this.closed && this.lastCommittedGeneration < generation`，防止过期重试覆盖新写入；
- **退出同步写围栏 `writeSync`**（`:50-89`）：App 退出时立即 `unlink` 任何悬空的 `inFlightAsyncTmpFile`、递增 `writeGeneration` 彻底封杀旧异步写，同步写临时文件并 `renameFileWithWindowsRetry`，并定期清扫超过 `STALE_WRITE_TEMP_AGE_MS = 24h`（`:12`）的遗留临时文件。

---

## 3. SQLite Profile-State 权威库、迁移与损坏隔离

### 3.1 数据库加固与 Schema v3（`src/main/persistence/profile-state/database/`）
`openProfileStateDatabase`（`profile-state-database.ts:46-123`）执行严格的「先验后改」顺序：
1. 设置 `PROFILE_STATE_BUSY_TIMEOUT_MS = 5_000`（`:23`）并运行 `PRAGMA quick_check`（`verifyProfileStateIntegrity`，`:223-228`）；
2. **向前兼容防降级破坏**：若磁盘库版本 `storedVersion > PROFILE_STATE_DATABASE_SCHEMA_VERSION`（当前为 **`3`**，`profile-state-database-schema.ts:8`），自动以只读模式打开（`:67-87`），绝不降级写坏高版本数据；
3. **DDL/WAL 前置验真**：在改 WAL 或跑迁移前，先跑 `verifyProfileStateSchema`（`profile-state-database-validation.ts:14-66`）核对表结构与 `profile_id` 归属；
4. **最高持久度 PRAGMA 组合**（`configureProfileStatePragmas`，`:230-245`）：
   - `journal_mode = WAL`
   - `foreign_keys = ON`
   - `synchronous = FULL`
   - `checkpoint_fullfsync = ON`（macOS 上强制 `F_FULLFSYNC` 落盘到物理介质而非仅磁盘缓存）
   - `journal_size_limit = 8388608`（8 MiB WAL 上限）
5. **6 张核心表**（`profile-state-database-schema.ts:8-73`）：`profile_state_meta`、`profile_state_documents`、`profile_state_automation_runs_meta`、`profile_state_automation_runs`，以及 v3 新增的拆域分片表 `profile_state_document_parts_meta` 与 `profile_state_document_parts`（避免改单个大文档字段触发整块 JSON 重写）。

### 3.2 旧版 JSON 迁移与 `0o700` 损坏隔离恢复
- **无缝接管旧 JSON**（`profile-state-authority-bootstrap.ts:53-116`、`profile-state-legacy-import.ts:10-75`）：
  - 启动分类 `'json-only' | 'sqlite-only' | 'both' | 'neither'`；
  - 迁库时先写入临时库 `.migration.<pid>.<uuid>.tmp` → 关闭触发 checkpoint → 原子发布（`publishProfileStateDatabase`）→ 写权威标记；若主 JSON 损坏，自动遍历 5 文件旧备份环（`prepareLegacyProfileState`）。
- **损坏隔离恢复**（`profile-state-database-recovery.ts:50-108`、`profile-state-database-quarantine.ts:19-89`）：
  - 启动检出损坏时抛出带可修复区块清单的 `ProfileStateRecoveryRequiredError`；
  - 恢复备份时先暂存并 `fsync` 备份文件 → 校验 `journal_mode === 'delete'` 与快照合法性 → 把坏库连同 `-wal`/`-shm` 全部复制进 `0o700` 权限目录 `profile-state-corrupt-<ts>-<uuid>` 并生成 `manifest.json` 留证 → 清理旧文件 → 原子重命名就位。

---

## 4. SQLite Worker 线程隔离与原生字节范围文件锁

### 4.1 为什么 SQLite 必须放 Worker Thread？（`src/main/sqlite/` & `src/main/worker-threads/`）
- **`SyncDatabase`**（`src/main/sqlite/sync-database.ts:36,69-112,162-168`）：封装 Node 原生 `node:sqlite` `DatabaseSync`，内置 256 条 prepared statement LRU 缓存（`STATEMENT_CACHE_LIMIT = 256`）与主线程同步耗时埋点；打开外部数据库时启用 `foreignReadOnly` 防御加固：**`defensive: true`、`limits: { attach: 0 }`、`PRAGMA query_only = ON`、`PRAGMA trusted_schema = OFF`**（`:69-88`），堵死恶意 SQLite 触发器/视图/ATTACH 注入。
- **12+ 专用持久化 Worker 角色**（`src/main/worker-threads/worker-thread-roles.ts:2-40`）：`lany-foreign-sqlite-reader`、`lany-profile-state-writer`、`lany-profile-state-backup`、`lany-journal-sql-reader`、`lany-journal-sql-writer`、`lany-orchestration-reader`、`lany-orchestration-checkpoint`、`lany-row-cache-checkpoint`、`lany-bots-db`、`lany-session-search`、`lany-worktree-catalog`、`lany-imessage`。
- **关键工程亮点**：
  1. **WSL 9P 通道与宿主通道物理隔离**（`src/main/foreign-sqlite-readers/foreign-sqlite-reader-client.ts:53-160`）：源码注释一针见血——外部 SQLite 打开时可能阻塞在 WAL 重建上，而 WSL 9P 跨系统文件锁经常假死，因此刻意拆分 `codexStateDbBackfillWsl` 与 `Host` 独立通道（`:62-66`），确保 WSL 卡死绝不拖累宿主机读取；
  2. **空闲自动瘦身**（`profile-state-writer-worker-entry.ts:26-160`）：写 Worker 在空闲 `IDLE_SHRINK_MS = 15_000` 后执行 `PRAGMA incremental_vacuum(256)` + `PRAGMA shrink_memory`，5 分钟后释放域缓存，压低长驻内存。

### 4.2 不打开 SQLite 就抢占 SQLite 锁：`native/journal-file-lock/main.c`
为了安全退役旧版 Journal SQLite 文件（避免开库触发 WAL 恢复或删掉正在被其他进程占用的库），Lany 用纯 C 写了一个极精巧的工具 `native/journal-file-lock/main.c`（由 `src/main/native-chat/agent-session-journal/journal-legacy-file-lock.ts:69-200` 调用）：
- **POSIX 实现**（`main.c:165-177,227-288`）：
  1. 校验本地文件系统（macOS `apfs`/`hfs`；Linux `ext4`/`xfs`/`btrfs`/`zfs`）且硬链接数 `st_nlink == 1`、`dev:ino` 一致；
  2. 用 `fcntl(fd, F_SETLK, &lock)` 直接申请 **SQLite 官方字节范围写锁 `0x40000000` 起 512 字节**（覆盖 SQLite 的 pending/reserved/shared 锁字节，`:234-236`），成功后打印 `"locked"`；
  3. 收到父进程 `"retire <wal bytes>"` 指令后，核对 `-wal` 字节数精确匹配且不存在 `-journal` 回滚日志（`:265-275`），原子 `unlink()` 主库并对父目录 `F_FULLFSYNC`/`fsync`，输出 `"retired"`。
- **Windows 实现**（`main.c:81-140`）：以仅允许 `FILE_SHARE_DELETE` 打开句柄（校验 NTFS + `DRIVE_FIXED` + 单链接），核对伴随文件后经 `SetFileInformationByHandle(..., FileDispositionInfo)` 标记关闭即删。

---

## 5. Multi-Profile 隔离与 Dev/Prod 身份边界

| 维度 | 生产环境（Prod） | 开发环境（Dev） | 溯源位置 |
|---|---|---|---|
| **App 名称 & Bundle ID** | `Lany Agent` / `com.lany.agent` | `Lany Agent Dev` / `com.lany.agent.dev.<sha1_10>`（共享同一 dev Keychain 键，但标题含分支/worktree 名） | `src/main/startup/profile-startup/dev-instance-identity.ts:4-5,45-92`、`managed-policy-paths.ts:10` |
| **UserData 根目录** | `<appData>/lany` | `LANY_DEV_USER_DATA_PATH` 或 `<appData>/lany-dev`（E2E 隔离到 `e2eConfig.userDataDir`） | `src/main/startup/configure-process.ts:201-230` |
| **多 Profile 索引与目录** | `<userData>/lany-profile-index.json`（带 `.bak` + `.tmp` + `fsync` 原子更新）；每个 Profile 独立隔离在 `<userData>/profiles/<profileId>/{lany-profile-data.json, profile-state.db, browser-session-meta.json}` | 同左 | `src/main/lany-profiles/profile-storage-paths.ts:9-97`、`profile-index-store.ts:80-150` |
| **Bot 状态根目录** | 标准路径映射到 `~/.lany`；自定义/隔离路径自包含于 `<userData>` | 同左 | `src/main/bots/profile-state-root.ts:43-58` |

> **关键细节**：`src/main/persistence/loading-store/user-data-path.ts:11-39` 中的 `initDataPath()` 必须在 `app.setName(...)` 之前捕获 `_userDataDir`，防止在大小写不敏感的文件系统上路径大小写漂移。

---

## 6. 跨平台安全凭证体系与防清零保护

1. **统一抽象 `SecretStore`**（`src/shared/secure-storage/secret-store.ts:38`）：以全局 `Symbol.for('lany.host.secretStore')` 注册，桌面启动时注入 `ElectronSecretStore`（`main-process-preflight.ts:56`）。
2. **防钥匙串锁定时误清密码：`ProtectedSecretPersistence`**（`src/main/credentials/protected-secret-persistence.ts:41-200`）：
   - 保护嵌入在 Profile 里的敏感字段（`settings.opencodeSessionCookie`、`settings.httpProxyUrl`、`ui.browserKagiSessionLink`、`sshPtyConsumerRecoveries.ownerLease:<targetId>`）；
   - 当 OS 加密暂不可用时，通过 `retainSealed` / `sealedBlob` **原样保留磁盘上已有的密文块**，绝不把未解封字段当作空值覆盖保存；并支持 `unsealAhead`/`sealAhead` 异步预热缓存。
3. **API Key 加密文件与项目级外部密钥解析**：
   - `createEncryptedApiKeyFileStore`（`encrypted-api-key-file-store.ts:28-200`）：落盘 `~/.lany/<fileName>` 为 `<prefix>encrypted:<base64>`（降级 `<prefix>plaintext:<base64>`），附 `hardenCredentialFile` 权限收紧；
   - `ProjectSecretResolver`（`project-secrets/project-secret-resolver.ts:54-150`）：统一解析 Host Vault、环境变量、AWS Secrets Manager、1Password CLI，强制 `allowedRefPrefixes` 与 `stage`（`build`/`runtime`/`all`）过滤 + 5 分钟 TTL 缓存。
4. **三大操作系统原生密钥桥**：
   - **macOS Keychain**（`src/main/macos-keychain/generic-password.ts:3,10-22,80-108`）：调用 `/usr/bin/security find-generic-password` 并设 **`KEYCHAIN_COMMAND_TIMEOUT_MS = 3_000`** 硬超时防弹窗挂死，精准识别退出码 `44`（未找到）。
   - **Windows DPAPI**（`src/main/windows-dpapi/current-user-unprotect.ts:11-18`）：调用 C++ 原生 `windows-security` addon 的 `dpapiUnprotectData`（`CryptUnprotectData`），规避企业机 PowerShell Constrained Language Mode 下 `Add-Type` 报错（`#18670`）。
   - **Linux Secret Service**（`src/main/linux-secret-service/secret-service-unlock.ts:13-98`）：直连 D-Bus `org.freedesktop.secrets` 的 `Unlock`，订阅 `Prompt.Completed` 信号并返回解锁路径或用户取消标记 `dismissed: true`。

---

## 7. 吃透自检题

1. **追问 1**：为什么 `native/journal-file-lock/main.c` 要专门去锁文件偏移 `0x40000000` 处的 512 字节，而不是普通的 `flock`？

    ??? tip "展开参考答案与源码核对"
        `0x40000000` 起 512 字节是 SQLite POSIX 文件锁协议的精确字节区间（PENDING/RESERVED/SHARED），直接用 `fcntl(F_SETLK)` 抢占该区可在**不打开 SQLite（不触发 WAL 恢复）**的前提下与所有活跃 SQLite 连接安全互斥。见 `native/journal-file-lock/main.c:234-236`。

2. **追问 2**：为什么 `ForeignSqliteReaderClient` 要把 WSL 读请求和宿主机读请求分到不同的队列通道？

    ??? tip "展开参考答案与源码核对"
        WSL 9P 跨文件系统锁和 WAL 重建极易阻塞挂起，拆分为 `codexStateDbBackfillWsl` 与 `Host` 独立通道可防止 WSL 挂起堵死宿主机本地读队列。见 `src/main/foreign-sqlite-readers/foreign-sqlite-reader-client.ts:53-66`。

3. **追问 3**：macOS 刚唤醒且 Keychain 尚未解锁时，用户在设置页改了一个字体大小并保存，为什么原来存的代理密码和 Cookie 不会被清空？

    ??? tip "展开参考答案与源码核对"
        `ProtectedSecretPersistence` 在加密能力暂不可用时，通过 `retainSealed` / `sealedBlob` 原样保留磁盘上的既有密文块，绝不把未解封字段覆写为空。见 `src/main/credentials/protected-secret-persistence.ts:41-200`。
