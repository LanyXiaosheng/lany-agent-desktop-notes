# 08 · 渲染层状态机、多窗口、Skydive 与 v8 主题系统

> **本章吃透目标**：真正理解为什么一个包含 1,400+ 状态键、多窗口、高频终端/流式对话的 React 19 桌面应用依然顺滑不掉帧（Chunked Copy-on-Write Store + 细粒度 Keyed Subscriptions + 世代防覆盖持久化）；看透全新 Skydive 悬浮岛的安全与交互链路；以及全面掌握你自己主导打磨的 **v8 Porcelain & Obsidian Prism 光学表面设计系统** 的五层 Token 架构与动态像素萌宠实现。

---

## 1. 核心工程问题（Why）

大型桌面端 React 应用有四个经典性能与设计杀手：
1. **Zustand 大对象浅拷贝雪崩**：全局 Store 塞进 40+ slice、超过 1,400 个顶层键之后，每次 `setState` 做一次 `{ ...state, ...patch }` 会把 V8 对象打成慢速字典模式（dictionary mode），每秒 60 帧的终端/状态更新会制造海量 GC 停顿；
2. **整张 Record Map 订阅导致全屏重绘**：如果组件写 `useAppStore(s => s.worktrees)`，任意一个工作区状态点闪一下，所有工作区行都会重渲染；
3. **前端防抖持久化覆盖远端/手机端更新**：桌面端 150ms 防抖写回 UI 状态时，如果恰好手机端刚刚切换了状态或刚做完 hydration，无版本保护的写回会把新状态覆盖掉；
4. **主题与组件样式漂移**：数十个弹窗、菜单、选择器各写各的圆角、毛玻璃与边框色，一换浅色/深色主题就“补丁感”十足。

---

## 2. 渲染层 4 大窗口入口（`src/renderer/src/`）

| 入口文件 | 宿主页面 | 首屏前同步动作（防闪烁） | 渲染职责 |
|---|---|---|---|
| `main.tsx:4-104` → `App.tsx:95-285` | `index.html` | 装 React commit 级联观测器 + 崩溃诊断 + 键盘路由 + IME 焦点保护 + 同步应用窗口材质/Lany 偏好/插件缓存主题（`:43-60`） | 完整工作区壳（`AppWorkspaceShell`、`AppRootSurfaces`、Space 状态发布、全局快捷键、Agent-First 与 v6 一次性迁移） |
| `popout.tsx:31-127` | `popout.html` | 同步调用 `window.api.settings.getSync()` 写进 `useAppStore`，首帧前执行 `applyStartupAppTheme` + `applyPopoutFonts` | Agent Dashboard 独立浮窗（`DashboardPopoutRoot`），订阅 `settings`/`keybindings` 变更 |
| `space.tsx:30-107` | `space.html` | 立即 `applyDocumentTheme('system')` | Workspace Space 磁盘分析与批量分支清理伴侣窗（订阅 `workspaceSpace.onWindowState`） |
| `dive.tsx:14-76` | `dive.html?view=island\|overlay` | 同步读 `settings.getSync()` 应用主题与 `--app-font-family` | `view=island` 渲染 `<DiveIslandApp />`；`view=overlay` 渲染 `<DiveOverlayApp />` |

---

## 3. Zustand 5 极致性能架构（`src/renderer/src/store/`）

### 3.1 分块写时复制 Store：`ChunkedSnapshotTable`（`create-chunked-store.ts` & `chunked-snapshot.ts`）
- **版本与组合**（`package.json:398`、`src/renderer/src/store/index.ts:107-177`）：基于 `zustand ^5.1.0`，`useAppStore` 组合 40+ 领域 slice，并按顺序包 6 层策略中间件：`withStatusTransaction` → `withBrowserInitializationPresentations` → `withEditorBufferRecords` → `withAgentConversationRetention` → `withDevelopmentStoreProbes`（身份抖动探测）→ `withReactCommitCascadeWriteProbe`（检测 React commit 期连环写）。
- **核心黑科技**（`src/renderer/src/store/create-chunked-store.ts:11-160`、`src/renderer/src/store/chunked-snapshot.ts:48-115`）：
  - 用 `ChunkedSnapshotTable<T>` 将上千个 Store 字段按 **`CHUNK_BITS = 5`（每块 `CHUNK_SIZE = 32` 槽）** 切分成固定大小的小块，对外通过只读 `Proxy` 暴露并在 `WeakMap`（`snapshotRegistry`）登记；
  - 每次更新某几个字段，**只复制命中的 32 槽小块**，彻底消灭 `O(N)` 字典拷贝；
  - 提供 `subscribeKeys(keys, listener)` 精准按字段名通知，无需遍历全部订阅者。

```text
# ChunkedSnapshotTable 写时复制原理 (chunked-snapshot.ts:48-115)
keyIndex -> chunkIdx = keyIndex >> 5 (CHUNK_BITS = 5)
         -> slotIdx  = keyIndex & 31 (CHUNK_SIZE - 1)

旧快照 chunks: [ Chunk 0 (32槽) ] [ Chunk 1 (32槽) ] ... [ Chunk 43 (32槽) ]
更新 key #35:  复用引用 ────────►  仅浅拷贝 Chunk 1!      复用引用 ────────►
对外暴露:      只读 Proxy -> WeakMap(snapshotRegistry) -> O(1) 读取 + O(32) 写入
```

### 3.2 规范化热 Map 细粒度订阅（受 Ratchet 强制）
- **四把标准选择器**（`src/renderer/src/store/use-app-store-keys.ts:42-191`）：`useAppStoreKey(key)`、`useAppStoreKeyWhen(...)`、`useAppStoreFields(keys, selector)`（内置 `Object.is` 逐字段缓存）以及针对 Record 字典的 **`useAppStoreEntry(field, id, selector?)`**。
- **Record 单项差分引擎**（`src/renderer/src/store/keyed-subscriptions/record-entry-subscriptions.ts:16-82`）：`subscribeRecordEntry()` 为每个 Record 字段仅挂 1 个 `store.subscribeKeys([field])` 监听，变化时用 `readRecordChanges(after, before)` 找出真正变动的 `id`，只唤醒订阅了该 `id` 且 `!Object.is(before[id], after[id])` 的组件！
- **反索引布局缓存**（`src/renderer/src/store/workspace-layout/workspace-layout-cache.ts:37-150`）：`MutableWorkspaceLayoutCache` 以 `O(变更键数)` 原地更新布局，并用 `ReverseIndexedMap`（`tabEntityWorkspaces`）将「某 Tab 归属哪些工作区」的反查降至 `O(owners)`。

### 3.3 世代防覆盖 UI 持久化与焦点治理
- **150ms 防抖 + 世代栅栏**（`src/renderer/src/app-shell/storage/use-persisted-ui-writer.ts:31-244`）：
  - 每次持久化只差分 `diffPersistedUIWriteFields` 对比基线；
  - 通过 `persistedUIWriteBaselineGeneration` 跟踪每个在途写字段（`notePersistedUIWriteStarted` / `notePersistedUIWriteSettled`），确保并发来自移动端/Web/Hydration 的更新绝不被旧防抖回写覆盖；`activeView` 仅在 `isMainWindow()` 时单独持久化（`:238-243`）。
- **终端 IME 与焦点归属**（`src/renderer/src/components/terminal-pane/input/focus/regular-terminal-focus-ownership.ts:15-195`）：
  - 监听窗口拖动（`onWindowWillMove` 主动 blur `.xterm-helper-textarea`）、页面失焦（标记 browser-guest 切换以重建 macOS `NSTextInputContext` 防中文输入法失灵）、窗口外部点击释放及激活下一帧夺回。
- **Renderer RPC 客户端与 i18n**：
  - `callRuntimeRpc`（`src/renderer/src/runtime/rpc/calls/runtime-rpc-call.ts:50-156`）区分人工触发（`wake`）与后台轮询（`background`），遇中继 WSL 漂移（`relayedRuntimeMoved`）自动清兼容性缓存重试一次；`subscribeRuntimeClientEvents`（`runtime-client-events.ts:27-160`）处理断线重放与 SSH/MCP/Settings 广播。
  - `i18n`（`src/renderer/src/i18n/i18n.ts:4-182`）仅把 `en-runtime-required.json` 内联打包，10 种非英文语言按 `?url` 懒拉取（5s 超时兜底回退英文），缓存最多 5,000 条纯文本翻译并支持插件语言包注入。

---

## 4. Skydive（Lany Dive）全栈解剖

Skydive 是近期新增的全局桌面悬浮 AI 助手，完整跨越 `shared` → `main` → `preload` → `renderer`：
1. **三模式与十状态机**（`src/shared/skydive/skydive-types.ts:1-160`）：
   - 模式：`DiveMode = 'guide' | 'background' | 'drive'`；
   - 相位：`DivePhase = 'idle' | 'listening' | 'observing' | 'thinking' | 'awaiting-approval' | 'acting' | 'guiding' | 'handoff' | 'paused' | 'error'`；
   - 执行引擎：`DiveActionEngine = 'local-ax' | 'fast-brain' | 'agent-handoff'`；定义 21 条 `SKYDIVE_IPC_CHANNELS`（`:138-160`）。
2. **安全红线与物理点击强确认**（`src/shared/skydive/skydive-safety.ts:32-80`）：
   - `assessDiveActionRisk` 将动作正则分类为 `safe` / `send`（需审批，允许语音确认）以及高危 `payment` / `delete` / `system`（**`requiresApproval: true, requiresPhysicalClick: true`**，禁止语音绕过，必须人类物理点击审批按钮，在 `skydive-coordinator.ts:154-174` 强制校验）；
   - `isProtectedApprovalTarget`（`:77-80`）封锁 AI 操作任何名为 `'lany agent' | 'lany dive' | 'lany-agent-desktop' | 'lany-multi-agent-desktop'` 的窗口，从根上杜绝 AI 自己点「允许」。
3. **双透明窗口 + 防截屏 + 人工接管熔断**：
   - `skydive-windows.ts:55-235`：`islandWindow`（480×512 顶中浮岛，动态切换 `setIgnoreMouseEvents`）与 `overlayWindow`（全屏 `screen-saver` 级点击穿透引导层）均开启 **`setContentProtection(true)`**；
   - `skydive-ipc.ts:19-48` 注册全局快捷键（macOS `⌘⇧Space` / `⌃⌥Space`，其他 `Ctrl+Shift+Space` / `Ctrl+Alt+Space`）；
   - `skydive-coordinator.ts:23-44` 挂载 `SkydiveTakeoverMonitor`（用户一动鼠标或按 `Esc` 立即抢断中止），并监听系统 `suspend` / `lock-screen` / 显示器插拔立即暂停；
   - `skydive-executor.ts:88-200` 优先走本地无障碍树快路径（`parseDiveLocalIntent` → `callComputerSidecarSnapshot` → `matchAxElement`），复杂步骤再落入 `runFastBrainStep()` 或 `handoffToAgent`。

---

## 5. v8 Porcelain & Obsidian Prism 设计系统（核心样式架构）

### 5.1 CSS 加载顺序与四层分工（`src/renderer/src/assets/main.css:1-11`）
按精确层叠顺序引入：
`tailwindcss` → `tw-animate-css` → `terminal.css` → `text-shimmer.css` → **`lany-theme.css`** → **`lany-optics.css`** → **`lany-surface-tokens.css`** → **`lany-prism-suite.css`** → `scrollbar-sleek.css`，并声明 `Geist-Variable.woff2` 与 `Lany Nerd Font Symbols`。

| 样式文件 | 核心职责 | 精确溯源 |
|---|---|---|
| `lany-theme.css` | v2 基础变量（`--lany-ease: cubic-bezier(0.23, 1, 0.32, 1)`、`--lany-cobalt: #2563eb`）、Porcelain 浅/深兜底、v4 Clean Mode 44px 顶栏（`:185-190`）、居中 Settings Modal（`min(1080px, 100vw-48px) × min(740px, 100vh-48px)`，`:430-474`）、Model Deck 磨砂与星河推理滑轨（`:590-700`） | `src/renderer/src/assets/lany-theme.css:1-700` |
| `lany-optics.css` | **2 对共 4 套光学基底**：冷色对 `crystal` (`#ffffff` / `#f7f8fa`) ↔ `obsidian` (`#0b0d12` / `#141923`)；暖色对 `alabaster` (`#fcfbf9` / `#f5f2eb`) ↔ `charcoal` (`#101012` / `#1a1a1e`)；搭配 5 通道动态强调色（`cobalt`/`iris`/`borealis`/`amber`/`mono`，定义于 `src/renderer/src/lib/lany-prism-presets.ts:1-61`） | `src/renderer/src/assets/lany-optics.css:39-187` |
| `lany-surface-tokens.css` | **v8 五层统一治理 Token**：Layer 1 浮层（12px 圆角 / 22–24px blur）、Layer 2 菜单行（29px 行高 + 同心圆角）、Layer 3 模态框（16px 圆角）、Layer 4 控件与中性按钮（9px 圆角 / 34px 高）、Layer 5 Porcelain 设置画布 | `src/renderer/src/assets/lany-surface-tokens.css:14-142` |
| `lany-prism-suite.css` + `lany-prism-engine-bridge.ts` | 仅当 `prismSuiteTheme !== null` 时懒加载 `./prism-suite/engine.js` 与 `themes.json`；切回基础表面时由 `destroyLanyPrismEngine()` 彻底清理全部注入 DOM 与样式属性，零残留 | `src/renderer/src/lib/lany-prism-engine-bridge.ts:55-145` |

### 5.2 无边框动态像素萌宠 & 2×2 群组拼贴
- **共享注册表**（`src/shared/bot-avatar.ts:7-110`）：定义 20 个 `BOT_MASCOT_IDS`（`A1`–`T1`，其中 `S2` 已退隐），支持 `mascot:<id>`、`upload:<version>`（512–2000px 方图 ≤ 2MB）与旧 emoji。
- **渲染管道**（`src/renderer/src/components/bots/`）：
  - `BotAvatar.tsx:100-143` 分发至 `LanySigilAvatar.tsx:34-156`（将 20 个 ID 映射到 8 种 `BotCharacterKind`：`orbit`/`layers`/`compass`/`star`/`shield`/`pulse`/`prism`/`rings`）；
  - `PorcelainBotGlyph.tsx:17-159` 用 20×20 `shapeRendering="crispEdges"` 矢量像素画呈现 8 种活体动效（`lany-px-groove` 听歌摇头、`lany-px-edge-peek` 贴边探头、`lany-px-head-sway`、`lany-px-nod`、`lany-px-hop` 与音符/睡眠 `z`/水花特效）；
  - `BotGroupFaces.tsx:10-59` 用 `grid grid-cols-2 grid-rows-2` 自动适配 1/2/3/4+ 成员，超过 4 人时 `+N` 稳落右下 4 号位。
- **标志性交互落点**：
  - Model Deck 浮层：`NativeChatSessionOptionPickers.tsx:249-309`（`data-lany-model-deck=""`）；
  - Settings Modal 挂载点：`AppWorkspaceShell.tsx:357-388`（`layout.settingsInModal`，工作区在后台持续挂载不卸载）；
  - SidebarNav：`src/renderer/src/components/sidebar/chrome/SidebarNav.tsx:79-374`（Clean Mode 下把搜索替换为 `<LanySidebarNewTaskButton />` 并挂载 `<LanyDiveSidebarEntry />`）。

---

## 6. 吃透自检题

1. **追问 1**：为什么不能在组件里写 `useAppStore(s => s.worktrees[id])`，而必须用 `useAppStoreEntry('worktrees', id)`？

    ??? tip "展开参考答案与源码核对"
        前者每次 `worktrees` 字典任意条目变动都会触发 selector 计算，且会被 `check-whole-hot-map-selector-ratchet` 拦下；后者借 `subscribeRecordEntry` 的 `readRecordChanges` 单键差分，只在该 `id` 真实变化时通知订阅者。见 `src/renderer/src/store/keyed-subscriptions/record-entry-subscriptions.ts:16-82`。

2. **追问 2**：为什么 Skydive 面对「删除/支付/系统操作」禁止用户用语音说“允许”来放行？代码在哪强制？

    ??? tip "展开参考答案与源码核对"
        语音在环境噪声下易误触发不可逆高危动作；`assessDiveActionRisk` 把 `payment`/`delete`/`system` 标为 `requiresPhysicalClick: true`（`src/shared/skydive/skydive-safety.ts:32-74`），并在 `SkydiveCoordinator.approvePending` 中硬校验必须来自人类物理点击（`src/main/skydive/skydive-coordinator.ts:154-174`）。

3. **追问 3**：切出 Prism Suite 主题回到 Porcelain 瓷白时，如何避免旧引擎残留的 CSS 变量污染界面？

    ??? tip "展开参考答案与源码核对"
        切回基础表面时调用 `destroyLanyPrismEngine()`（`src/renderer/src/lib/lany-prism-engine-bridge.ts:103-145`），彻底移除 Prism Suite 动态注入的全部 DOM 节点、样式表与属性。
