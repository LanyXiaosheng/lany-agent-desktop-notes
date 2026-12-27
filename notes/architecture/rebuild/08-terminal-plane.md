# 08 · 终端平面（daemon / pty / worker-threads + native/lany-terminal-host）

> 对应图 1：④ `src/main/daemon/` · `pty/` · `worker-threads/` · `utility-worker-host/` · `worker-thread-child-process/` + `native/lany-terminal-host/`
> 复刻阶段：**3 宿主** ｜ 前置：01、02、17（Rust 工具链） ｜ 被 07（agent 启动）、03（terminal RPC）依赖
> 事实来源：2026-12-20 读 `src/main/daemon/AGENTS.md`、`src/main/daemon/daemon-entry.ts` 头部、`native/lany-terminal-host/README.md`

## 1. 这一块解决什么

终端有**两级所有权**：

- `src/main/daemon/`（TypeScript，Node 进程）是**唯一会话所有者**：会话 ID、shell 启动计划、headless VT 模拟、scrollback/快照、attach/replay、live handover 编排。
- `native/lany-terminal-host/`（Rust）是**瘦 PTY 宿主**：只持有 OS PTY 句柄、子进程 I/O、进程树检查——不做 VT 模拟、不懂 worktree/tab/agent 等领域概念。

两者用 `pty-bridge-v1` 帧协议通信；daemon 升级时可以 live handover（Protocol v69+）而不丢活终端。

## 2. 目录与关键文件

| 路径 | 作用（实测） |
|---|---|
| `src/main/daemon/daemon-entry.ts` | daemon 进程入口：`startDaemon`（`./server/daemon-main`）、`createPtySubprocess`（`./pty-subprocess/pty-subprocess`）、`configureDetachedRustPtyHost`（`../pty/rust-pty-host/pty-backend`）、`PROTOCOL_VERSION`（`./protocol/daemon-protocol-version`）、endpoint 发布错误（`./endpoint/publication/daemon-endpoint-ownership`） |
| `src/main/daemon/AGENTS.md` | **必读**：socket 路径所有权协议 + 历史 23 个缺陷的坑（`net.Server.close()` 会无所有权检查地 unlink 路径；`link` → 证明旧主已死 → 复查 → 单次 `rename`；绝不 `unlink`-then-`link`；绝不把 timeout/`EPERM` 当「死」） |
| `src/main/daemon/{server,protocol,transport,endpoint,sessions,terminal-host,pty-subprocess,launch,admission,health,history,observability,permissions,process-scopes,providers,provider-relay,tool-relay-front,shell-readiness,emulation,executable-host}` | `server/daemon-server.ts`（`DaemonServer`）、`server/daemon-main.ts`（`startDaemon`）；`protocol/daemon-protocol-version.ts`（`PROTOCOL_VERSION`）、`protocol/daemon-protocol-bump.test.ts`（守卫 host 边界）；`launch/daemon-live-handover.ts` |
| `src/main/daemon/daemon-relay-entry.ts` | daemon 的 relay 入口（`MAIN_BUILD_ENTRY_POINTS` 里的 `daemon-relay-entry`） |
| `src/main/pty/rust-pty-host/pty-backend.ts` | daemon 侧 Rust PTY host 客户端（`configureDetachedRustPtyHost` / `warmDetachedRustPtyHost` / `shutdownSharedRustPtyHostClient`） |
| `native/lany-terminal-host/` | Rust crate；`native/lany-terminal-host/src/server.rs`（detached controller claim）；两种模式：**detached server**（`--listen <endpoint> --token-file <path>`，默认给 `daemon-entry.ts` 用）与 **stdio bridge**（`--pty-bridge`） |
| `src/main/worker-threads/`、`utility-worker-host/`、`worker-thread-child-process/` | 把阻塞工作挪出主循环：`utility-worker-host/utility-worker-host-entry.ts`（chat reader 线程等）；主进程多入口里的大量 `*-worker-entry` |

### `pty-bridge-v1` 帧格式（来自 README）

- 每帧：`[u32 BE payload_len][u8 kind][payload]`，上限 **16 MiB**，JSON 载荷 camelCase。
- `0x01 CMD_JSON`（daemon→host 命令信封）、`0x02 CMD_WRITE`（`[u32 BE pty_id][raw]`）、`0x03 CMD_FENCED_WRITE`（`[u32 BE pty_id][i32 BE expected_fg_pgid][raw]`）、`0x81 EVT_JSON`、`0x82 EVT_DATA`（`[u32 BE pty_id][i32 BE fg_pgid][raw]`）。
- Detached server：Unix 0o600 socket（`getpeereid`/`SO_PEERCRED` 校验对端 UID）或 Windows owner-only SID-DACL Named Pipe；0o600 token 文件、常量时间 bearer 认证。
- Live handover（v69+）：`prepareHandover` 冻结流 → 新 daemon `hello { claimController: true, startBuffered: true }` 原子驱逐旧 controller → 接管 PTY → `resumeStream` 排空缓冲（每 PTY 最多 4 MiB，不丢 `exit`/`inputClosed`）。
- 空闲回收：`shutdownIfIdle` / idle reaper（最后一个 PTY 退出且 exit 事件送达后默认 15 s）。

## 3. 复刻步骤

1. 协议：`src/main/daemon/protocol/daemon-protocol-version.ts` 导出 `PROTOCOL_VERSION`；加 `daemon-protocol-bump.test.ts` 守卫「Rust host 不得出现 VT/领域概念」。
2. Endpoint 所有权：按 `daemon/AGENTS.md` 实现 `endpoint/publication/daemon-endpoint-ownership.ts`：绑定私有 `.p<hex>` → 排他 `link` → `EEXIST` 时 connect 证明旧主已死 → 复查条目未换手 → 再探测 → 单次 `rename` → 验证。只把 `connected` 当占用，只把 `refused`/`missing` 当死亡。
3. daemon server：`server/daemon-main.ts`（`startDaemon`）+ `server/daemon-server.ts`（`DaemonServer`：会话、VT、scrollback、attach/replay、handover 编排）。
4. PTY 后端：`pty-subprocess/pty-subprocess.ts`（`createPtySubprocess`）与 Rust host；`daemon-entry.ts` 用 `configureDetachedRustPtyHost` 接上 detached 模式。
5. 写 `native/lany-terminal-host/`（Rust）：实现 `pty-bridge-v1` 五种帧；detached server（Unix socket + peer UID / Windows Named Pipe + bearer token）；stdio bridge；`prepareHandover` / `resumeStream`；`shutdownIfIdle`；每会话 16 MiB 写队列、Unix master `O_NONBLOCK`。
6. `daemon-entry.ts`：解析参数（`launch/daemon-command-arguments.ts`）、`startDaemon`、cgroup/scope 处理、文件日志。
7. worker 线程：需要在主循环外跑的活，新建 `*-worker-entry.ts` 并登记进 `MAIN_BUILD_ENTRY_POINTS`（01），宿主放 `utility-worker-host/`。

## 4. 验收

- `pnpm build:electron-vite` 后 `ls out/main/daemon-entry.js out/main/daemon-relay-entry.js` 存在。
- `pnpm check:daemon-protocol-crossing` exit 0（新 daemon 能接管上一个 stable release 的 daemon；`PREVIOUS_DAEMON_PROTOCOL_VERSIONS`）。
- `pnpm test:rust`（`config/scripts/native-build/rust-clippy.mjs --test`）exit 0。
- 在应用里开一个终端，跑 `echo ok`，输出正常；关掉再开仍在（scrollback）。

## 5. 约束 / 坑

- **socket 所有权铁律**（`daemon/AGENTS.md`）：只有把自身发布到 canonical endpoint 的 daemon 才能改那个目录项，且只能替换刚证明死掉的条目；**任何角色都不删不是自己创建的名字**。
- 不要给 Rust host 加 VT 模拟 / 屏幕快照 / 领域概念 / `SCM_RIGHTS` FD 传递（README Ownership Contract + `daemon-protocol-bump.test.ts`）。
- daemon 协议改动必须经 `check-daemon-protocol-crossing`（与上一 stable release 兼容）。
- daemon 阻塞调用有 `config/daemon-blocking-call-baseline.txt` 棘轮；`unproven-pty-retirement-baseline.txt`、`raw-tab-list-read-baseline.txt` 等也在 `.github` 检查里。
- 终端数据帧大（16 MiB 上限），注意限长与背压。

## 6. 源码索引

- `src/main/daemon/AGENTS.md`
- `src/main/daemon/daemon-entry.ts:1`
- `src/main/daemon/server/daemon-main.ts:1`
- `native/lany-terminal-host/README.md`
- `config/scripts/daemon-protocol/admission/check-daemon-protocol-crossing.mjs`
