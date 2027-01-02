# 03 · 终端平面、Daemon 接管与 Rust PTY 宿主

> **本章吃透目标**：彻底看透 Lany 为什么把终端拆成「Renderer (`@xterm/xterm` + WebGL) → Node Terminal Daemon (`PROTOCOL_VERSION=74`) → Rust `lany-terminal-host` (`pty-bridge-v1`)」三层；掌握二进制帧协议、零断连热升级（Live Handover）、Rust 移除 `portable-pty` 的 musl 死锁真相，以及渲染层 WebGL/Terminal Parking 所有权机制。

---

## 1. 核心工程问题（Why）

终端是 AI 编程工作台的心脏——哪怕桌面端更新重启、渲染进程白屏、或某个子进程被 `Ctrl-S`（XOFF）堵住输出，正在跑任务的 Claude/Codex 会话也**绝不能死**。

如果直接在 Electron Main 里用 `node-pty`，会撞上四堵墙：
1. **升级必断连**：Electron 重启就杀掉所有 PTY master FD；
2. **背压拖死事件循环**：高频吐日志的命令或 `Ctrl-S`/`SIGSTOP` 阻塞写队列会拖死主进程；
3. **跨进程 FD 传递极脆弱**：Unix `SCM_RIGHTS` 在跨平台（尤其 Windows ConPTY）上不可移植；
4. **内存膨胀**：数十个隐藏终端 Tab 同时挂着 xterm DOM 与 WebGL 上下文，会迅速打爆 GPU 上下文上限（浏览器通常限 8–16 个 WebGL Context）与内存。

Lany 的解法是**三层解耦 + 独立 Rust PTY 宿主 + 热交接（Live Handover）+ 渲染层 Parking/冷驱逐**。

---

## 2. 三层终端平面架构与协议栈

> **实测纠偏**：虽然部分介绍文案常提“Ghostty 级体验”，但查阅 `package.json:304-313` 可确认，渲染层实际使用的是 **`@xterm/xterm` (`6.1.0-beta.340`) + `@xterm/addon-webgl` (`0.20.0-beta.333`)**；Daemon 侧无头模拟器使用 `@xterm/headless` + `@xterm/addon-serialize` + `@xterm/addon-unicode11`。

```mermaid
flowchart LR
    subgraph L1["Tier 1: Renderer (浏览器沙箱)"]
        XTERM["@xterm/xterm + @xterm/addon-webgl<br/>延迟挂载 WebGL / 切 Tab 释放画布"]
        PARK["Terminal Parking Ownership<br/>切工作区前抓快照 -> 卸载 DOM 省内存"]
    end

    subgraph L2["Tier 2: Node Terminal Daemon (独立进程)"]
        DS["DaemonServer (daemon-server.ts)<br/>PROTOCOL_VERSION = 74"]
        TH["TerminalHost + Session + HeadlessEmulator<br/>5,000 行默认回滚 (1k~50k) + HistoryManager 落盘"]
    end

    subgraph L3["Tier 3: Rust lany-terminal-host (独立脱离进程)"]
        RS["pty-bridge-v1 Server (server.rs)<br/>512 KiB 环形回放 + 4 MiB 交接缓冲"]
        OS["OS PTY Master FD / Windows ConPTY<br/>直接 openpty/fork/exec · Win32 Job Object"]
    end

    L1 <-- "TerminalStreamFrame (0x74 't', Opcode 1~20)<br/>经 RPC / MessagePort" --> L2
    L2 <-- "Unix Socket / Named Pipe<br/>binary-v1: [kind u8][len u32 BE]" --> L2
    L2 <-- "pty-bridge-v1: [len u32 BE][kind u8][payload]<br/>0x01 CMD_JSON · 0x02 WRITE · 0x03 FENCED · 0x81/0x82 EVT" --> L3
    L3 <--> OS
```

---

## 3. Tier 2：独立 Node Terminal Daemon（`src/main/daemon/`）

### 3.1 入口隔离与登录态看守（`src/main/daemon/daemon-entry.ts:56-314`）
- `main()`（`:56`）首先尝试申请独立 cgroup/systemd scope（`ownFreshDaemonScope`，`:85`）与终端进程上限（`initializeTerminalScopes`，`:88`），并调用 `configureDetachedRustPtyHost(runtimeDir, ...)`（`:101-109`）将脱离式 Rust PTY 宿主安排在独立 scope 中。
- 屏蔽原生 PTY 异常避免整个 Daemon 崩盘（`isNativePtyException`，`:120-132`）；
- 在 macOS 上挂载 `MacosLoginSessionDeathWatch`（`:180-221`）：当审计会话失效时以退出码 `1` 退出且**故意不拆毁 PTY**，以便新拉起的 Daemon 冷恢复磁盘 scrollback。
- 启动 `DaemonServer`（`src/main/daemon/server/daemon-main.ts:47-98`、`daemon-server.ts:44-250`）后通过 `reportDaemonReady()`（`:305`）向拉起方报告就绪。

### 3.2 Socket 路径缩短与连接鉴权
- **防 `sun_path` 超长**（`src/main/daemon/endpoint/publication/daemon-socket-endpoint-path.ts:11-46`）：Unix Domain Socket 路径有 ~104 字节硬限制，`resolveDaemonUnixSocketPath`（`:18-31`）在路径过长时自动迁至 `/tmp/.lany-daemon-<uid>/<sha256-prefix>/`，并用 `ensureOwnedPrivateDir`（`:34-46`）强制 `0o700` 权限与 UID 归属校验。
- **三角色连接握手**（`src/main/daemon/server/daemon-client-connections.ts:74-96`、`daemon-hello-protocol.ts:1-14`）：每个接入的 socket 先发一条 NDJSON `HelloMessage`（含 `version`、`token`、`clientId`、`role: 'control' | 'stream' | 'tool-relay'` 及可选 `streamFraming: 'binary-v1'`）。

### 3.3 协议版本与路由（`PROTOCOL_VERSION = 74`）
- `src/main/daemon/protocol/daemon-protocol-version.ts:36-51` 定义演进里程碑：
  - `PROTOCOL_VERSION = 74`（`:36`）
  - `RUST_PTY_HANDOVER_PROTOCOL_VERSION = 69`（`:37`，支持 Rust PTY 宿主热交接的最低版本）
  - `FENCED_TERMINATION_PROTOCOL_VERSION = 51`（`:42`，带围栏的终止协议）
  - `HISTORY_SEED_TRANSFER_PROTOCOL_VERSION = 30`（`:51`）
- `DaemonRequestRouter.route()`（`src/main/daemon/server/daemon-request-router.ts:49-227`）处理 `createOrAttach`、`write`、`resize`、`pausePty`/`resumePty`、`kill`（经 `handleDaemonFencedTermination`）、`signal`、`getCwd`、`inspectProcess`、`listSessions`、`getSnapshot`、`takePendingOutput`、`clearScrollback`、`resetInputModes`、`requestRepaint`、`startHistorySeedTransfer` 等；而 provider/relay/handover 请求则在进入 router 前被拦截（`:53-77`、`daemon-handover-requests.ts:70-98`）。

### 3.4 `binary-v1` 二进制流帧与背压（`daemon-stream-binary-framing.ts`）
- **为什么不用纯 JSON 推终端输出？** JSON 转义海量 ANSI 控制序列与 UTF-8 字节开销极高。
- `BINARY_STREAM_FRAMING = 'binary-v1'`（`src/main/daemon/transport/framing/daemon-stream-binary-framing.ts:12-108`）：
  - 5 字节帧头：`[kind: u8][body_len: u32 BE]`；
  - `EVENT_FRAME = 1`：UTF-8 JSON 控制事件；
  - `DATA_FRAME = 2`：`[meta_len: u16 BE][meta JSON][raw UTF-8 bytes]`（`:15-18,87-105`），PTY 原始输出零转义直通；
- `createDaemonSessionStreams`（`src/main/daemon/server/daemon-session-streams.ts:19-48`）通过 `DaemonStreamDataBatcher` 与背压回调 `host.pauseProducer(sessionId, 'stream', onStallTimeout)` / `resumeProducer` 反向节流 PTY 读端，防止慢客户端把 Daemon 内存撑爆。

### 3.5 会话注册表、无头模拟与磁盘回滚
- `TerminalHost`（`src/main/daemon/terminal-host/terminal-host.ts:59-160`）维护 `sessions: Map<string, Session>`、`pendingCreations`、`killedTombstones`、`agentSessionOwners`（`ClaimedAgentPtyOwnerRegistry`）、`agentSessionGenerations` 与 `retiredIncarnations`。
- `HeadlessEmulator`（`src/main/daemon/emulation/headless-emulator.ts:62-120`）内嵌 `@xterm/headless` + `SerializeAddon` + `Unicode11Addon`，开启 `vtExtensions: { kittyKeyboard: true }`，默认保留 `DESKTOP_TERMINAL_SCROLLBACK_ROWS_DEFAULT = 5_000` 行（区间 `[1_000, 50_000]`，`src/shared/terminal/replay/terminal-scrollback-policy.ts:1-28`），保证任何客户端随时重连都能拿到完整序列化屏幕快照。
- `HistoryManager`（`src/main/daemon/history/storage/history-manager.ts:36-200`）按会话维护落盘目录（`TerminalHistorySessionWriter`），支持 `freezeForRecovery`、`appendIncrements` 增量日志与原子 `takePendingOutput` + 快照检查点。

---

## 4. 零断连热升级：Live Handover 完整状态机

当新版本桌面 App 启动、发现旧版 Node Daemon 仍在运行且 `protocolVersion >= 69` 时，`trySameProtocolDaemonHandover()`（`src/main/daemon/launch/daemon-live-handover.ts:75-248`）执行 6 步无缝接管，**OS PTY 全程留在 Rust 进程里不挪窝**：

```mermaid
sequenceDiagram
    participant Launcher as Daemon Launcher (daemon-live-handover.ts)
    participant Old as 旧 Daemon (Incumbent)
    participant New as 新 Daemon (Staged)
    participant Rust as lany-terminal-host (Rust)

    Launcher->>New: 1. 在临时 staging socket 拉起新 Daemon
    Launcher->>Old: 2. exportHandoverState()
    Old->>Rust: prepareHandover (冻结输出流，开启每 PTY 4 MiB 缓冲)
    Old-->>Launcher: 返回会话元数据快照包 (HandoverBundle)
    Launcher->>New: 3. importHandoverState(bundle)
    New->>Rust: hello { claimController: true, startBuffered: true }
    New->>Rust: resumeStream (排空交接期间缓冲的所有 PTY 字节，绝不丢 Exit/InputClosed)
    Launcher->>Old: 4. completeHandoverRetirement() (旧 Daemon 优雅退场)
    Launcher->>New: 5. rebindEndpoint() (原子接管规范 socket 与 PID 归属)
    Launcher->>Launcher: 6. 清理 staging 临时目录
```

**溯源**：`src/main/daemon/launch/daemon-live-handover.ts:68-250`、`src/main/daemon/server/daemon-handover-requests.ts:31-160`、`native/lany-terminal-host/src/server.rs:11-16,150-204`。
此外，CI 专门设了跨版本协议门禁 `config/scripts/daemon-protocol/admission/check-daemon-protocol-crossing.mjs:30-109`，强制校验当前候选 Daemon 能接管上一个 `vX.Y.Z` 正式发布版的活跃终端。

---

## 5. Tier 3：Rust `lany-terminal-host` 深度剖析（`native/lany-terminal-host/`）

### 5.1 关键源码真相：为什么移除了 `portable-pty`？
- 查看 `native/lany-terminal-host/Cargo.toml:1-32`，依赖仅有 **`serde = "1"`、`serde_json = "1"` 与 Unix 下的 `libc = "0.2"`**，并**没有** `portable-pty`！
- `native/lany-terminal-host/src/unix_pty.rs:1-3` 明确交代了踩坑真相：**`portable-pty` 在 `fork()` 之后的 `pre_exec` 里扫描 FD 目录时会做堆分配，在多线程并发 spawn 下会与静态链接的 musl `mallocng` 发生死锁**；因此 Lany 改写为严格异步信号安全（async-signal-safe）的直接 `openpty` + `fork` + `exec` + `libc::ioctl(TIOCSWINSZ)`。
- Windows 侧（`native/lany-terminal-host/src/windows_conpty.rs:1-4`）则直接通过 Win32 `LoadLibraryExW` 加载新版 `conpty.dll` + `OpenConsole.exe`（或回退系统 `kernel32.dll` `CreatePseudoConsole`），并用 kill-on-close 的 Windows **Job Object**（`assignHostJob`、`terminateJob`、`listJobPids`）保证子进程树清理干净。

### 5.2 `pty-bridge-v1` 二进制线协议（`native/lany-terminal-host/src/wire.rs:4-110` & `src/main/pty/rust-pty-host/rust-pty-wire.ts:4-250`）
帧头统一 5 字节：`[u32 BE payload_len][u8 kind][payload]`，单帧上限 `MAX_FRAME_PAYLOAD_BYTES = 16 MiB`（`wire.rs:4`），单次写分块上限 `64 KiB`（`rust-pty-wire.ts:5`）：

```text
# binary-v1 (Daemon <-> Client, daemon-stream-binary-framing.ts:12-108)
+-----------+------------------+------------------------------------------------+
| kind (1B) | body_len (4B BE) | payload (body_len bytes)                       |
+-----------+------------------+------------------------------------------------+
  kind = 1 (EVENT_FRAME): UTF-8 JSON 控制事件
  kind = 2 (DATA_FRAME):  [meta_len (2B BE)][meta JSON][raw UTF-8 PTY bytes]

# pty-bridge-v1 (Daemon <-> Rust lany-terminal-host, wire.rs:4-110)
+---------------------+-----------+---------------------------------------------+
| payload_len (4B BE) | kind (1B) | payload (max 16 MiB)                        |
+---------------------+-----------+---------------------------------------------+
  0x01 CMD_JSON      -> JSON CommandEnvelope { id, op }
  0x02 CMD_WRITE     -> [pty_id (4B BE)][raw bytes]
  0x03 CMD_FENCED    -> [pty_id (4B BE)][expected_fg_pgid (4B BE)][raw bytes]
  0x81 EVT_JSON      -> JSON HostEvent (Reply / Exit / InputClosed)
  0x82 EVT_DATA      -> [pty_id (4B BE)][fg_pgid (4B BE)][raw PTY bytes]
```

| `kind` | 方向 | 载荷格式 | 关键作用 |
|---|---|---|---|
| `0x01` `KIND_CMD_JSON` | Node → Rust | JSON `CommandEnvelope { id, op }` | 21 种控制指令：`Hello` / `Ping` / `AssignHostJob` / `Spawn` / `Resize` / `Pause` / `Resume` / `Clear` / `Signal` / `Kill` / `TerminateJob` / `ListJobPids` / `Inspect` / `Dispose` / `GetReplayBuffer` / `PrepareHandover` / `AbortHandover` / `ResumeStream` / `Detach` / `ShutdownIfIdle` / `Shutdown` |
| `0x02` `CMD_WRITE` | Node → Rust | `[u32 BE pty_id][raw bytes]` | 向指定 PTY 写入原始输入 |
| `0x03` `CMD_FENCED_WRITE` | Node → Rust | `[u32 BE pty_id][i32 BE expected_fg_pgid][raw bytes]` | **前台进程组围栏写**：仅当前台 pgid 匹配预期时才写入，防止把给 Agent 的指令误注入已退回的 Shell！ |
| `0x81` `EVT_JSON` | Rust → Node | JSON `HostEvent` | 命令应答、`HostEvent::Exit`、`HostEvent::InputClosed` |
| `0x82` `EVT_DATA` | Rust → Node | `[u32 BE pty_id][i32 BE fg_pgid][raw bytes]` | 携带实时前台 `fg_pgid` 的原始 PTY 输出块 |

- **写队列与缓冲上限**（`native/lany-terminal-host/src/pty_session.rs:28-39`、`native/lany-terminal-host/src/server.rs:11-12`）：
  - 每个 PTY 写队列设 `MAX_PENDING_WRITE_BYTES = 16 MiB` + `O_NONBLOCK` master I/O，遇到 `Ctrl-S`/XOFF 不会拖死宿主；
  - 常态维护 `REPLAY_RING_BUFFER_BYTES = 512 KiB` 环形回放缓冲；交接期每 PTY 缓冲最高 `MAX_RECONNECT_BUFFER_BYTES = 4 MiB` 且永不丢弃 `Exit`/`InputClosed`。
- **回退策略**（`src/main/pty/rust-pty-host/pty-backend.ts:81-196`）：非 Bun 独立运行环境下若找不到 Rust 二进制或设 `LANY_USE_RUST_PTY_HOST=0`，自动回退到 `node-pty`（`spawnNodePtyFallback`）；但 Bun AOT `lanyd` 强制依赖 Rust PTY 宿主。

---

## 6. Tier 1：共享流协议、WebGL 延迟挂载与 Terminal Parking

1. **共享终端流协议**（`src/shared/terminal/stream/terminal-stream-protocol.ts:3-99`）：
   - 16 字节帧头（`kind = 0x74` `'t'`，`version = 1`），定义 20 个 `TerminalStreamOpcode`：`Output`、`SnapshotStart/Chunk/End`、`Resized`、`Error`、`Input`、`Resize`、`Subscribe`、`Unsubscribe`、`SnapshotRequest`、`Metadata`、`Ack`、`ClaimViewport`（多端视口竞争归属）、`OutputSpan`、`SetOutputPaused`、`WriteUnavailable`、`InputAck`、`PausedOutputDropped`、`SetOutputCadence`。
2. **WebGL 上下文节能治理**（`src/renderer/src/lib/pane-manager/terminal-rendering/pane-webgl-renderer.ts:53-112`）：
   - 通过 `panesAwaitingWebglAddon`、`shouldUseTerminalWebgl`、`attachWebglAndRefit` 懒挂载 `@xterm/addon-webgl`；隐藏时调用 `releaseXtermWebglContext` 释放底层 GPU 画布资源，避免多开终端触发 WebGL Context Lost。
3. **Terminal Parking 所有权与冷驱逐**（切工作区/切 Tab 不丢屏也不爆内存）：
   - **Store 同步输入归属**（`src/renderer/src/store/terminals/parking/terminal-parking-input-owner.ts:98-200`）：`acceptTerminalParkingInputs` 同步维护 `tabIdsByPtyId` / `ptyIdsByTabId` / `tabIdsByEnvironmentId`，防止在 Store 写事务中途误启观察者。
   - **工作区级 Parking Pass**（`src/renderer/src/components/terminal/workspace-mounting/use-terminal-parking-pass.ts:27-199`）：在卸载隐藏工作区 xterm DOM **之前**，调用 `captureParkedTerminalBuffers(..., { localOnly: true })` 冻结当前 scrollback 快照。
   - **单 Tab 级冷休眠**（`src/renderer/src/components/terminal-pane/parking/lifecycle/use-terminal-tab-cold-parking.ts:54-199`）：通过 `terminalTabHiddenSinceRef` 计时，按策略选出可休眠的隐藏 Tab（`selectColdParkedTerminalTabs`），捕获状态后卸载 DOM；用户点回时再从快照与 Daemon 增量流无缝唤醒。

---

## 7. 不变量与踩坑实录

1. **`CMD_FENCED_WRITE`（`0x03`）不可省**：自动化脚本或并发 Agent 编排向终端注入输入时，若恰好子进程退出回到了 bash/zsh，无围栏写会把自然语言 prompt 当 shell 命令执行；`expected_fg_pgid` 从 OS 内核层面杜绝该风险。
2. **Daemon 层严格禁止同步阻塞调用**：`src/main/daemon`、`src/main/pty` 受 `config/scripts/static-analysis/ratchets/runtime-lifecycle/check-daemon-blocking-call-ratchet.mjs` 棘轮监管，严禁新增 `execFileSync` / `spawnSync` / `writeSync`。
3. **不要轻信旧 README 里的 `portable-pty` 描述**：遇到 Linux static musl 下 PTY spawn 卡死时，直接看 `native/lany-terminal-host/src/unix_pty.rs`。

---

## 8. 吃透自检题

1. **追问 1**：为什么 `lany-terminal-host` 放弃了成熟的 Rust `portable-pty` crate 而手写 `openpty`/`fork`/`exec`？

    ??? tip "展开参考答案与源码核对"
        `portable-pty` 在 `fork()` 后的 `pre_exec` 回调里扫描 FD 目录会做堆分配，在 Linux 静态链接 musl (`mallocng`) 的多线程并发 spawn 下会直接死锁。见 `native/lany-terminal-host/src/unix_pty.rs:1-3` 与 `native/lany-terminal-host/Cargo.toml:1-32`。

2. **追问 2**：桌面升级重启时，正在跑 `pnpm test` 的终端为什么一个字都不会丢？Live Handover 里 4 MiB 缓冲由谁持有？

    ??? tip "展开参考答案与源码核对"
        OS PTY 句柄全程留在脱离式 Rust 宿主 `lany-terminal-host` 中；旧 Daemon 调 `prepareHandover` 冻结输出并在 Rust 侧开启每 PTY `4 MiB` 缓冲（且永不丢弃 `Exit`/`InputClosed`），新 Daemon `claimController` 后再 `resumeStream` 排空。见 `src/main/daemon/launch/daemon-live-handover.ts:75-248` 与 `native/lany-terminal-host/src/server.rs:11-16,150-204`。

3. **追问 3**：`binary-v1` 与 `pty-bridge-v1` 分别是哪两段进程之间的协议？各自怎么规避 JSON 转义开销？

    ??? tip "展开参考答案与源码核对"
        `binary-v1` 用于 Node Daemon ↔ Client（`DATA_FRAME = 2` 直接跟原始 UTF-8 字节，`src/main/daemon/transport/framing/daemon-stream-binary-framing.ts:12-108`）；`pty-bridge-v1` 用于 Node Daemon ↔ Rust PTY Host（`0x02`/`0x03`/`0x82` 均把原始字节直接拼接在定长整数头之后，`native/lany-terminal-host/src/wire.rs:4-110`）。
