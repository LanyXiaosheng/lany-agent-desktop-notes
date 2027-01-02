# 13 · 15 条反常识架构决策与工程权衡（Why Not The Obvious Way?）

> **本章吃透目标**：看懂架构不能只看“它是什么”，必须看懂**“为什么不用最直觉的做法”**。下面 15 条决策全部来自本仓库真实踩坑与源码证据，每条都拆解为：**直觉方案 → 为什么会炸 → Lany 真实方案 → 源码溯源 → 代价与边界**。

---

## 01 · 为什么拆 4 层进程（Main / Backend / Daemon / Rust PTY），而不是全放 Electron Main？

- **直觉方案**：Electron Main 直接调 `node-pty`、直连 SQLite、直接跑 RPC 服务，简单省事。
- **为什么会炸**：Main 进程还管着窗口调度、菜单、快捷键与系统事件；大仓 Git/SQLite 阻塞会拖死 UI 响应，且 Electron 升级重启必然杀光所有活跃 Agent 终端。
- **Lany 真实方案**：Electron Main 只做壳与监督者（`BackendSupervisor`）；运行时核心可托管进独立 Backend Utility Process；终端会话交由独立 Node Daemon；真正持有 OS PTY 句柄与子进程树的，是脱离式 Rust 进程 `lany-terminal-host`。
- **源码溯源**：`src/main/backend-desktop/backend-supervisor.ts:34-318`、`src/main/daemon/daemon-entry.ts:56-314`、`native/lany-terminal-host/src/server.rs:11-16`。
- **代价与边界**：多进程序列化与生命周期协调复杂度显著上升，需要 `MessageChannelMain`、`watchDesktopOwner`、`backend-service` 锁和心跳看门狗配套兜底。

---

## 02 · 为什么设计 `activateBackendRuntime` 单核双宿主，而不是给 `lany serve` 另写后端？

- **直觉方案**：桌面版写一套 Electron IPC 后端，服务器版再写一套 Express/Fastify 服务端。
- **为什么会炸**：两套代码很快语义分叉（桌面支持的功能远端不支持），维护成本翻倍。
- **Lany 真实方案**：强制运行时核心完全 **Electron-free**，桌面 Backend（`backend-runtime-host.ts:116`）与无头 `lanyd`（`core-runtime.ts:55`）从同一个函数 `activateBackendRuntime()` 进入激活，再用 `check-runtime-electron-ratchet.mjs` 零容忍锁死编译依赖图。
- **源码溯源**：`src/main/backend/core-runtime-activation.ts:47-341`、`config/scripts/static-analysis/process-boundaries/check-runtime-electron-ratchet.mjs:16-169`。
- **代价与边界**：任何想调用 Electron 能力（如原生对话框、安全存储、BrowserWindow）的运行时逻辑，都必须反转依赖抽象成 Host Port 注入。

---

## 03 · 为什么 `lany-terminal-host` 放弃成熟的 `portable-pty` 而手写 `openpty`/`fork`/`exec`？

- **直觉方案**：Rust 生态里 `portable-pty` 很成熟，直接加进 `Cargo.toml` 省心。
- **为什么会炸**：`portable-pty` 在 `fork()` 后的 `pre_exec` 回调里扫描 FD 目录会触发堆分配；在 Linux 静态链接 **musl (`mallocng`)** 的多线程并发 spawn 场景下，子进程继承了锁住的堆锁，直接死锁挂死！
- **Lany 真实方案**：从 `Cargo.toml` 彻底移除 `portable-pty`（仅保留 `serde`/`serde_json`/`libc`），手写严格异步信号安全（async-signal-safe）的 `openpty`/`fork`/`exec` + `ioctl(TIOCSWINSZ)`。
- **源码溯源**：`native/lany-terminal-host/Cargo.toml:1-32`、`native/lany-terminal-host/src/unix_pty.rs:1-3`。
- **代价与边界**：需自行维护 Unix 与 Windows ConPTY（`native/lany-terminal-host/src/windows_conpty.rs:1-4`）两套底层系统调用。

---

## 04 · 为什么向 PTY 写入要专门做一个 `CMD_FENCED_WRITE`（`0x03`）带前台进程组校验？

- **直觉方案**：发一条命令或 prompt 给终端里的 Agent，直接往 PTY fd `write()` 就行。
- **为什么会炸**：并发环境下，如果 Agent 恰好在写入前一毫秒崩溃退出回到 `bash`/`zsh`，无围栏写入会把一段自然语言或按键序列直接当 Shell 命令执行，后果不可控！
- **Lany 真实方案**：`pty-bridge-v1` 在 `EVT_DATA`（`0x82`）回传实时前台 `fg_pgid`，并设 `CMD_FENCED_WRITE`（`0x03`）携带 `expected_fg_pgid`，Rust 宿主在内核层核对当前前台进程组一致才放行写入。
- **源码溯源**：`native/lany-terminal-host/src/wire.rs:6-11`。
- **代价与边界**：仅用于需要严格目标归属的自动化/编排注入；人工键盘敲击仍走常规 `CMD_WRITE`（`0x02`）。

---

## 05 · 为什么用 `esbuild.buildSync` 打包反查对象引用来生成 RPC 契约目录？

- **直觉方案**：用 TypeScript Compiler API 或正则扫描源码里的 `defineMethod`，拼出参数表；或者让客户端直接 import Zod schema。
- **为什么会炸**：正则/AST 很难追踪跨文件重导出、别名和组合 schema；而客户端直接 import Zod schema 值会把服务端校验逻辑和 coercing transform 带进前端包体。
- **Lany 真实方案**：`generate-rpc-params-catalog.mjs` 把 `ALL_RPC_METHODS` 和全部 schema 模块一次性打进同一个内存 bundle，利用 JS 对象引用相等（`index.get(method.params)`）零误差匹配，生成 `rpc-params-catalog.generated.ts`；客户端则通过 `RpcSendParams<Method>`（读取 `_zod.optin`）做到**纯 `import type` 零运行期开销**。
- **源码溯源**：`config/scripts/plugin-authoring/rpc-catalog/generate-rpc-params-catalog.mjs:75-118`、`src/shared/rpc-contract/rpc-send-params.ts:1-54`。
- **代价与边界**：新增/改动 RPC 参数后必须跑一次 `pnpm run generate:rpc-params-catalog`（由 CI `verify:rpc-params-catalog` 兜底）。

---

## 06 · 为什么 APFS `clonefile` 零拷贝完 Worktree 后，还要用 8 个 C 线程重写 Git Index？

- **直觉方案**：`clonefile` 把模板目录瞬时克隆过去，`git worktree` 就大功告成了。
- **为什么会炸**：CoW 克隆出来的新文件虽然共享磁盘数据块，但每个文件的 `inode` 和 `ctime` 都是全新的；Git Index 里还记着模板旧的 stat，导致第一次 `git status` 把全仓上万文件重新读盘做 SHA 校验，瞬间抹杀 CoW 速度优势。
- **Lany 真实方案**：`native/worktree-cow-clone/main.c` 克隆到 `.lany-cow-stage` 后，开 `MAX_WORKERS = 8` 线程并行 `lstat` 修正新目录的 Git Index stat 字段并重算 SHA-1/SHA-256 尾校验和，最后用 `renamex_np(RENAME_EXCL)` / `renameat2(RENAME_NOREPLACE)` 原子发布。
- **源码溯源**：`native/worktree-cow-clone/main.c:75,178-190,765,1312-1410`。
- **代价与边界**：要求同文件系统且非 WSL、无已初始化 submodule、非 sparse-checkout；不满足时自动无缝回退标准 `git worktree add`。

---

## 07 · 为什么 Native Chat 要引入 60ms Delta Coalescer + `flushAll()` 屏障 + CAS 审批？

- **直觉方案**：Provider 每吐一个 token 就立刻推一条 IPC/WS 给前端；审批按钮谁点就调一次回调。
- **为什么会炸**：高频 token 逐字广播会打爆 IPC 和 React 渲染；若审批事件走快车道而文字还在 60ms 缓冲里，审批卡会插队到文字前面；手机和桌面同时点允许会双触发工具执行。
- **Lany 真实方案**：用 `AGENT_SESSION_DELTA_COALESCE_MS = 60` ms 聚合流式文字（单流 16 MiB / 总计 32 MiB 上限），并在任何生命周期事件前强制调用 `flushAll()` 守住顺序；审批采用 Journal Item CAS 状态机（`pending → resolved | cancelled`），只允许首位胜出者回调 provider。
- **源码溯源**：`src/main/native-chat/agent-session-wire/publication/subscribers/agent-session-delta-coalescer.ts:4-120`、`src/shared/agent-session/journal/agent-session-journal-types.ts:128-145`。
- **代价与边界**：人眼对 60ms 聚合无感知，但大幅降低了 CPU 与带宽占用。

---

## 08 · 为什么 `MEMORY.md` 要限制 200 行 + 3 次 CAS + 256 条删除墓碑？

- **直觉方案**：把所有 Bot 记忆都追加进一个 Markdown 文件，每次对话结束直接 `fs.writeFile` 覆写。
- **为什么会炸**：文件无限膨胀会吃光上下文窗口；更隐蔽的是「僵尸复活」——用户在 UI 删掉一条旧偏好，此时正在跑的聊天轮次手握旧快照写回磁盘，刚删的记忆立刻死灰复燃。
- **Lany 真实方案**：硬限启动加载 `BOT_MEMORY_INDEX_LINE_CAP = 200` 行（细项拆至 `memory/<topic>.md`）；写入走按 Bot 串行 + `fs.replaceText` 乐观 CAS（最多 3 次重试），同时维护最近 `REMOVALS_KEPT = 256` 条 `removedAt` 墓碑，`removedSince` 拦截任何并发轮次重新带回已忘却的事实。
- **源码溯源**：`src/shared/bot-memory-lines.ts:8,21,36-42`、`src/main/bots/bot-memory-record.ts:26-72,141-180`。
- **代价与边界**：需通过 `BotMemoryRecord` API 读写，外部手动编辑需遵循行格式与 ` · from: ` 溯源约定。

---

## 09 · 为什么自动化巡检用 `NO_REPLY` + `isGrowingMarker` 挂起前缀？

- **直觉方案**：每次 Cron/Webhook 巡检完，没发现问题就回复一句“一切正常，无需处理”。
- **为什么会炸**：每小时弹出一条“一切正常”，两天后用户就会把通知全关了；而且如果只在结束时判定 `NO_REPLY`，流式渲染时屏幕上会先闪出 `"NO_RE"` 再突然消失，极其割裂。
- **Lany 真实方案**：约定静默标记 `BOT_QUIET_MARKER = 'NO_REPLY'`；流式输出遇到潜在前缀时由 `isGrowingMarker` 暂挂不渲染，确认命中后直接静默吞掉通知与冗余对话卡片。
- **源码溯源**：`src/shared/bot-quiet-result.ts:4,20-22,94-97,108-131`。
- **代价与边界**：若模型偶尔在非静默回复里以 `NO` 开头，会有几十毫秒的前缀缓冲延迟直到第 3 个字符否定匹配。

---

## 10 · 为什么外部 SQLite 读必须进独立 Worker、拆 WSL 9P 队列，且旧库退役要锁 `0x40000000`？

- **直觉方案**：主进程直接 `new DatabaseSync(path)` 读取 Codex/OpenCode/Cursor 的 SQLite；删旧日志库直接 `rmSync`。
- **为什么会炸**：外部 SQLite 若存在未 checkpoint 的 WAL，只读打开也可能触发长达数秒的 WAL 重建卡死主线程；WSL 9P 跨文件系统锁更可能永久挂起；直接删正在被其他进程打开的 SQLite 文件会导致活进程损坏。
- **Lany 真实方案**：全部外库读进 `lany-foreign-sqlite-reader` Worker，开启 `defensive: true, attach: 0, query_only = ON, trusted_schema = OFF`，并将 WSL 与 Host 队列物理隔离；退役旧日志库则由 C 辅助程序直接 `fcntl(F_SETLK)` 抢占 SQLite 官方字节区间 `0x40000000`（512 字节）后核对 `-wal` 大小再原子 `unlink`。
- **源码溯源**：`src/main/sqlite/sync-database.ts:69-88`、`src/main/foreign-sqlite-readers/foreign-sqlite-reader-client.ts:53-66`、`native/journal-file-lock/main.c:227-288`。
- **代价与边界**：需要为每个平台编发极轻量的 `journal-file-lock` 原生可执行文件。

---

## 11 · 为什么手写 32 槽 `ChunkedSnapshotTable` Proxy Store，而不是直接用原生 Zustand？

- **直觉方案**：标准 `create((set) => ({ ...1400 fields }))`，更新时 `set({ activeId })`。
- **为什么会炸**：原生 Zustand 每次 `setState` 做 `Object.assign({}, state, next)`。当顶层字段膨胀到 1,400+ 个时，V8 会退化到 dictionary mode，高频状态更新会造成严重 CPU 与 GC 抖动；同时组件若订阅整个 Record Map 会导致无辜行全量重渲染。
- **Lany 真实方案**：`ChunkedSnapshotTable` 按 `CHUNK_BITS = 5`（32 槽/块）组织快照，更新时只拷贝命中的小块，对外由只读 Proxy + `WeakMap` 暴露；配合 `subscribeRecordEntry` 的单键差分与 `check-whole-hot-map-selector-ratchet` 强制所有组件只用 `useAppStoreEntry`/`Key`/`Fields`。
- **源码溯源**：`src/renderer/src/store/create-chunked-store.ts:11-160`、`src/renderer/src/store/chunked-snapshot.ts:48-115`、`src/renderer/src/store/keyed-subscriptions/record-entry-subscriptions.ts:16-82`。
- **代价与边界**：禁止直接突变 Proxy 或绕过规范选择器，新成员需要适应 `useAppStoreEntry` 写法。

---

## 12 · 为什么内置 Skill 要做 Thin Stub 投影 + 只追加 SHA-256 历史清单？

- **直觉方案**：把 11 份完整 `SKILL.md` 全文直接拷贝到 Agent 目录，每次发版直接覆盖升级。
- **为什么会炸**：11 份长文档直接塞进目录既膨胀发现上下文，又会在 App 自动升级时把用户自己微调过的 Skill 改写覆盖掉。
- **Lany 真实方案**：给外部目录安装仅保留完整 YAML frontmatter 的 **Thin Stub**，正文引导 Agent 触发时调 `LANY skills get <name>` 获取与当前版本匹配的全文；同时维护只追加的 `resources/skills/released-digests.json`，自动更新前计算磁盘文件 SHA-256，**仅当哈希属于历代原版时才自动升级**，用户魔改版绝对保留。
- **源码溯源**：`config/scripts/skills/bundle-generation/generate-bundled-skill-guides.mjs:15-115`、`generate-skill-bundle-manifest.mjs:10-120`、`src/main/skills/bundled-skill-install/bundled-skill-installation.ts:24-44`。
- **代价与边界**：`released-digests.json` 只能追加不可清理，否则老版本升级会误判为“用户改过”而跳过自动更新。

---

## 13 · 为什么 Skydive 强制 `setContentProtection(true)` 且禁止语音放行高危操作？

- **直觉方案**：透明悬浮窗直接置顶，语音交互全程支持说“允许”来确认任何操作。
- **为什么会炸**：如果 Skydive 窗口能被截屏看到，AI 观察屏幕时会把自己画的审批框和引导高亮拍进去（甚至尝试点击自己的“允许”按钮！）；而语音识别在嘈杂环境下极易误触发支付、删除或系统命令。
- **Lany 真实方案**：`islandWindow` 与 `overlayWindow` 均强制开启 `setContentProtection(true)`；`isProtectedApprovalTarget` 封杀对 Lany 自身窗口的任何 AI 点击；`assessDiveActionRisk` 把 `payment`/`delete`/`system` 标记为 `requiresPhysicalClick: true`，并在 `SkydiveCoordinator.approvePending` 中硬拒绝非物理点击放行，同时挂载 `SkydiveTakeoverMonitor` 让用户动鼠标/按 `Esc` 瞬时抢断。
- **源码溯源**：`src/shared/skydive/skydive-safety.ts:32-80`、`src/main/skydive/skydive-windows.ts:55-162`、`src/main/skydive/skydive-coordinator.ts:23-44,154-174`。
- **代价与边界**：录屏演示 Skydive 自身界面时需要特殊处理，因为系统录屏会默认隐身受内容保护的窗口。

---

## 14 · 为什么 Cloud Relay 永不解密、LAN/Relay 设 60s 迟滞，且手机 WebUI 由桌面动态分发？

- **直觉方案**：云端中继解密做消息转换；手机检测到 Wi-Fi 就秒切局域网；手机端所有页面全部打死在 App Store 包里。
- **为什么会炸**：云端能解密意味着中继服务器成为高价值攻击靶点且无法自证零知识；弱 Wi-Fi 边缘秒切会导致终端流疯狂乒乓重连；App Store 审核周期太慢，桌面端刚发新功能手机端要等一周才能看。
- **Lany 真实方案**：
  1. `relay-ingress` / `relay-edge` (`SpliceRelay`) / `relay` 只拼接密文帧与不透明 `e2eeHello`，密钥只存在于桌面与手机 `react-native-libsodium` 之间；
  2. `MobileEndpointHysteresis` 设 60s 驻留 + 3 次/10s 探测（新网络到达特赦为 2 次/3s）+ 60s 失败冷却；
  3. 复杂视图打成 `mobile-web-bundle` 随桌面端分发，手机连上后按哈希差分 4 并发拉取渲染，实现桌面升级手机零审核同步。
- **源码溯源**：`cloud/apps/relay-edge/src/splice-relay.ts:76-80,144-149`、`mobile/src/transport/connection/mobile-endpoint-hysteresis.ts:1-136`、`mobile/src/transport/web-bundle/mobile-web-bundle-fetch.ts:86-200`。
- **代价与边界**：云端无法做明文内容检索或服务端消息历史缓存，一切以配对桌面为唯一真相源。

---

## 15 · 为什么靠 50+ Ratchet 棘轮治理大仓，而不是等有空“一次性大重构”？

- **直觉方案**：写一份长长的团队代码规范文档，期望大家自觉遵守，攒够债再花两周专项重构。
- **为什么会炸**：在 4 万文件、多 Agent 高频并发提交的仓库里，纯口头规范两周就会被冲垮，专项重构永远排不上期。
- **Lany 真实方案**：**历史债冻结进 baseline 文件，新增代码零容忍，只降不升**——`run-ratchets.mjs` 自动发现全部 `check-*-ratchet(s).mjs`，把进程边界（禁 `electron`）、终端跨版协议兼容、Daemon 零同步阻塞、前端热 Map 订阅、布局写入者白名单、单文件行数上限全部变成可执行的 CI 硬门禁。
- **源码溯源**：`config/scripts/static-analysis/ratchet-runner/run-ratchets.mjs:11-128`、`config/scripts/preflight/changed-checks/run-lint.mjs:11-66`。
- **代价与边界**：每次修改跨界代码可能触发基线门禁，迫使开发者按正确分层架构落子，而非“先 hack 一下以后再改”。
