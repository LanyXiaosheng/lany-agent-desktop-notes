# 06 · 常驻 Bots、持久化记忆、Automations 与多渠道连接器

> **本章吃透目标**：看透 Lany Agent 如何把「临时会话」升级为「有独立目录、人设（`SOUL.md`）、并发安全记忆（`MEMORY.md`）、群组协作、定时巡检与外部 IM/Webhook 接单能力的常驻 AI 队友（Resident Bots）」。

---

## 1. 核心工程问题（Why）

普通的 AI 聊天窗口一旦关闭就失忆，既不会按日程自动巡检，也无法在 Slack/飞书/Telegram/GitHub/Linear 里直接响应外部事件。要做「常驻 Bot」，工程上会碰上四个棘手问题：
1. **记忆并发冲突与“僵尸复活”**：用户刚在右侧记忆面板删掉一条旧偏好，此时正在跑的聊天轮次又把旧缓存里的内容写回 `MEMORY.md`，删掉的记忆凭空复活；
2. **轮询/巡检信息噪声**：每小时巡检一次代码仓或邮件，90% 的时间其实“无事发生”，如果每次都弹窗提醒用户，通知栏瞬间废掉；
3. **群组多 Bot 串行与路由**：3 个 Bot 在同一个群里互相 `@` 或转发任务时，怎么防乱序和死循环？
4. **公私渠道安全准入**：个人桌面连着飞书/Telegram/iMessage，陌生人发来一条消息绝对不能触发你本机的高权限 Agent！

---

## 2. Resident Bot 实体、目录落盘与 `SOUL.md` / `MEMORY.md`

### 2.1 Bot Schema 与控制器（`src/shared/bots/` & `src/main/bots/`）
- **`BotSchema`**（`src/shared/bots/bot-record-schemas.ts:144-250`）：
  - 核心字段：`id`、`name`（上限 `BOT_NAME_MAX_LENGTH = 64`）、`hostId: 'local'`、`folder`（slug）、`folderWorkspaceId`、`agent`（`BOT_AGENTS`）、`avatar`/`avatarColor`/`avatarOutfit`/`avatarRevision`、`paused`、`permissionMode`、`notifications`（`needsPermission`/`taskComplete`/`couldNotFinish`）、`members`（`BotMemberSchema`，上限 `BOT_MAX_MEMBERS = 200`，支持 `app | role | group`）、`shares`、连接器绑定（`slackApps`/`linearWorkspaces`/`github`/`discordServers`/`telegramBots`/`larkApps`，上限 `BOT_MAX_CONNECTOR_WORKSPACES = 8`）、`hostMcpServers`、`skillProjects`（上限 20）、`projectSecretGrants`、`chatSessionId`。
- **`BotController`**（`src/main/bots/bot-controller.ts:76-250`）：
  - 所有变更操作全部挂在单条 Promise 串行队列 `this.tail`（`:78`）上，避免并发改名/建群/更新互相覆盖；内嵌 `this.memory = hostBotMemoryRecord(deps.filesystem)`（`:91`）。

### 2.2 文件落盘与所有权自检（`src/main/bots/bot-home.ts`）
- **目录规则**（`bot-home.ts:86-88`、`profile-state-root.ts:43-58`）：标准桌面 profile（`lany` / `lany-dev` / `.lany` / `Lany`）统一落在 `~/.lany/bots/<bot.folder>/`；自定义或测试隔离 profile 落在 `<userData>/bots/<bot.folder>/`。
- **安全初始化 `writeBotHome`**（`bot-home.ts:129-234`）：
  1. 先执行 `assertBotOwnsHome`（`:217-234`）核对 `bot.json` 里的 `id`，防止两个 Bot 误撞同名目录互相覆写；
  2. **仅首次排他写入（Seed Once）**：`SOUL.md`（源自 `starterSoul`，`src/shared/bot-soul.ts:3-5`）与 `MEMORY.md`（`BOT_MEMORY_SEED`，`:186-196`）和 `memory/` 子目录；
  3. **按需覆写生成物（Generated Files）**：`AGENTS.md`、`CLAUDE.md`（内容为 `@AGENTS.md\n`）和 `bot.json` 仅在内容有变化时覆写（`:129-182`）。
- **`SOUL.md` 专长提取**：`soulDescription`（`src/shared/bot-soul.ts:28-32`）提取第一个非标题段落，经 `soulSpecialty`（`src/shared/bot-roster.ts:77-88`）截断至 `BOT_SPECIALTY_MAX_LENGTH = 120` 注入群组花名册。

### 2.3 并发安全的 `MEMORY.md` 引擎（CAS + 256 墓碑防复活）
- **行格式与加载上限**（`src/shared/bot-memory-lines.ts:8-134,202-246`）：
  - 会话启动加载上限为 **`BOT_MEMORY_INDEX_LINE_CAP = 200` 行**（`:8,36-42`），迫使长周期细节沉淀到 `memory/<topic>.md` 主题文件而非把主索引撑爆；
  - `parseBotMemoryFacts`（`:61-74`）自动跳过标题、表格、注释和代码块围栏（`botMemoryFenceOpeners`，`:53-58`），解析可选 `YYYY-MM-DD` 日期前缀与来源后缀 **`BOT_MEMORY_SOURCE_SEPARATOR = ' · from: '`**（`:21`）；
  - `tagBotMemoryChanges`（`:104-134`）为新增事实自动追加来源标签。
- **并发防复活核心**（`src/main/bots/bot-memory-record.ts:26-250`）：
  - 按 bot 串行化（`after`，`:85-115`），写盘采用乐观 CAS `fs.replaceText(path, current, next)`，最多重试 **`REWRITE_ATTEMPTS = 3`**（`:26,141-180`）；
  - 维护最近 **`REMOVALS_KEPT = 256`** 条删除墓碑（`removedAt`，`:28,61-72`）：当后台并发聊天轮次试图写回一条用户刚刚 `forget` 删掉的旧事实时，`removedSince` 检测会直接拦下复活，除非用户显式点击 `undo`；所有变更同时记入 `BotMemoryHistory` 可追溯。

### 2.4 多 Bot 群组与编排投递
- **寻址与花名册**（`src/shared/bot-roster.ts:22-177`）：支持 `bot:<name>` / `bot:<id>` 寻址及 CLI 命令 `lany orchestration send --to bot:<name> --type handoff|question`（跨机可加 `--on <server>` / `--on-client <id>`）。
- **群组运行时与序列化投递**（`src/main/bots/bot-group-runtime.ts:98-250`、`bot-group-store.ts:72-200`、`bot-group-delivery.ts:44-131`）：
  - 群房间、线程、消息、回复顺序意图与待执行轮次均落盘于 `OrchestrationDb`；
  - `sendBotGroupMessage`（`bot-group-delivery.ts:44-131`）用 `runKeyedSerializedOperation` 按 `groupId` 加锁：解析 `@` 接收者（`botGroupAudience`）→ 预占成员轮次（`reserveGroupTurns`）→ 远端成员走 `deliverRemoteAsks`、本地成员走 `deliverTurn`；
  - `botMailOwner`（`bot-group-runtime.ts:98-117`）接入结构化邮箱钩子（`beforeSend`、`narrowBatch`、`mailHeld`）控制群内邮件批处理。

---

## 3. Automations：定时调度、事件触发与 `NO_REPLY` 静默协议

```mermaid
flowchart LR
    subgraph Triggers["三类触发源"]
        T1["定时 Tick (每 60s)<br/>RRULE / Cron / 确定性 Spread"]
        T2["一次性等待 (automation.once)<br/>runOnceDue()"]
        T3["外部事件 (27+ 事件类型)<br/>Slack / GitHub 21 种 / Linear /<br/>Webhook / Gmail / Calendar"]
    end

    Triggers --> Gate["AutomationService<br/>(automation-service.ts:48-250)<br/>wakeGate + holdRestartCatchUp + inLane 串行"]
    Gate --> Dedup["admitEvent() (automation-trigger-runs.ts:172)<br/>按 event.key 去重 · 按 event.subject 折叠重复"]
    Dedup --> Run["执行 Bot / Agent Turn"]
    Run --> Quiet{"结果含 NO_REPLY?"}
    Quiet -- "Yes (isQuietBotResult)" --> Suppress["静默吞掉通知与冗余卡片<br/>(src/shared/bot-quiet-result.ts:4-131)"]
    Quiet -- "No" --> Persist["createAutomationRunWriter()<br/>flushPendingOrThrowAsync() 落盘后 publish"]
```

**源码溯源**：
1. **定时调度与防雪崩错峰**（`src/main/automations/automation-service.ts:46-250`、`automation-due-runs.ts:15-200`）：
   - `DEFAULT_TICK_MS = 60 * 1000`（`:46`），启动后先 `holdRestartCatchUp`（`:109`）并通过 `wakeGate.admits(store)`（`:235`）校验唤醒门禁；
   - 支持 RRULE（`HOURLY`/`DAILY`/weekdays/weekly）和 Cron 表达式（`automation-schedule-occurrences.ts:19`，最长向前扫描 `CRON_SCAN_DAYS = 9 * 366`），以及一次性等待 `automation.once`（`runOnceDue`，`automation-due-runs.ts:137-200`）；
   - 周期任务施加确定性错峰偏移 `nextRunAt + spreadMs <= now`（`automationIsDue`，`automation-due-runs.ts:70-79`）和过期宽限窗口（`missedBeyondGrace`，`automation-trigger-runs.ts:75-87`），防止整点几十个任务同时惊群打爆本机。
2. **27+ 种外部事件触发**（`src/shared/automation-event-triggers.ts:17-50`、`src/main/automations/automation-trigger-runs.ts:172-200`）：
   - 覆盖 `slack`（`mentioned`/`message`/`reaction`）、`github`（21 种事件：`issue_opened` 到 `workflow_finished`）、`linear`（4 种）、`webhook`（`call`）、`gmail`（`new_email`）、`calendar`（`starting_soon`）；
   - `admitEvent` 按 `automationId` 走 `ctx.inLane` 串行队列，按 `event.key` 幂等去重，按 `event.subject` 折叠风暴。
3. **`NO_REPLY` 静默结果协议**（`src/shared/bot-quiet-result.ts:4-131`）：
   - 定义 `BOT_QUIET_MARKER = 'NO_REPLY'`（`:4`），流式阶段用 `isGrowingMarker`（`:94-97`）拦截正在打字中的 `"NO_RE..."` 前缀避免界面闪一下又消失；最终判定 `isQuietBotResult` 时静默收口，不在自动化轮次产生垃圾通知。
4. **运行记录强一致落盘**（`src/main/automations/run-history/run-writer.ts:36-121`）：
   - 每次写入/更新/跳过/折叠后，先调用 `store.flushPendingOrThrowAsync({ drainToStableGeneration: false, trackedOnly: true })` 确保落盘再对外 `publish`。

---

## 4. 云端与本地多渠道连接器路由

### 4.1 云连接器管线（`src/main/connector-cloud/`）
- `ConnectorCloud`（`connector-cloud.ts:29-200`）组合 `ConnectorPollClient`、`ConnectorAccountTransport`、`ConnectorTurnEvents` 发件箱与 `InviteWake`；
- `connector-cloud-install.ts:163-260` 装配 `ConnectorMachine`（`connector-machine.ts:17-84`）；
- `dispatchDelivery`（`connector-deliveries.ts:99-200`）先校验 `minDeadlineLeftMs`，然后按投递类型路由：
  - `'trigger'` → `machine.runTrigger` → `runtime.runAutomationForEvent(id, event)`（`connector-cloud-install.ts:201-210`）；
  - `'start' / 'send'` → `ExternalConversationSeam` / `threadMute` / `createBotAutomationDispatcher`（`src/main/automations/bot-automation-launch.ts:161-180`）；
  - `'pr_event'`（`src/shared/connector-pr-event-contract.ts:16-35`）→ 实测 `BotPrWaker`（`src/main/bots/bot-pr-events.ts:1-13`）已降级为 no-op，因为新版 Bot 改为显式创建 `once` 等待去跟进 PR，不再靠隐式 PR 唤醒。

### 4.2 本地三端 IM 连接器与统一安全准入（`src/main/local-connectors/`, `lark/`, `telegram/`, `imessage/`）
- **统一准入门 `LocalConnectorAdmission`**（`src/main/local-connectors/admission.ts:36-150`）：
  - `localSenderRole`（`:65-80`）严格区分 `owner`、白名单内的 `BotMember`（`member`）与群白名单（`localGroupAllowed`，`:83-94`）；
  - 未授权或 Bot 暂停时的拒绝提示带 **`NOTICE_COOLDOWN_MS = 60 * 60 * 1_000`（1 小时冷却，`:36`）** 防止回消息放大攻击，同时缓存最多 `MAX_TEAMMATE_CONTEXT_LINES = 20` 行群聊上下文（`:37`）。
- **飞书 / Lark**（`src/main/lark/lark-router.ts:39-180`）：1:1 映射 `appId -> botId`，按话题串行队列（`topicQueues`）执行，内置配对码簿 `LarkPairingCodeBook` 与卡片动作回调 `handleCardAction`。
- **Telegram**（`src/main/telegram/telegram-router.ts:32-180`）：1:1 映射 `telegramBotId -> botId`，在 `TelegramStateStore` 做 `claimMessage` 幂等占坑，支持 `/start`、私聊论坛话题（`ANDROID_TOPIC_WINDOW_MS = 10_000`）、群 `@` 与 `callback_query`。
- **macOS iMessage 自聊引擎**（`src/main/imessage/selfchat-engine.ts:25-180`）：直读本机 `chat.db`，用 **HMAC-SHA256 回复摘要**（`digest`，`ECHO_TTL_MS = 3 * 60_000`）精准识别自己刚发出去的回复避免无限自言自语死循环，并硬限制发送速率 **`MAX_PER_MINUTE = 20` 且最小间隔 2 秒**。

---

## 5. 不变量与踩坑实录

1. **Bot 记忆修改严禁绕过 `BotMemoryRecord` 直接 `fs.writeFile`**：否则会破坏 3 次 CAS 重试与 256 墓碑防复活机制，导致并发对话覆写用户手动删除的记忆。
2. **`MEMORY.md` 超出 200 行会被截断**：`BOT_MEMORY_INDEX_LINE_CAP = 200` 是硬上限，长内容必须拆分进 `memory/<topic>.md`。
3. **iMessage 自聊绝不可去掉 HMAC 摘要校验**：因为发送者和接收者是同一个 Apple ID，失去回声识别会瞬间把消息风暴打满 `chat.db`。

---

## 6. 吃透自检题

1. **追问 1**：用户刚删除 `MEMORY.md` 里的第 5 条偏好，1 秒后一个正在跑的旧对话轮次尝试写入包含那条旧偏好的新内容，系统怎么阻止它复活？

    ??? tip "展开参考答案与源码核对"
        `BotMemoryRecord` 维护最近 `REMOVALS_KEPT = 256` 条 `removedAt` 墓碑，并发写入时经 `removedSince` 过滤拦截已忘却的事实，并配合 `replaceText` 3 次 CAS 重试保证一致性。见 `src/main/bots/bot-memory-record.ts:26-72,141-180`。

2. **追问 2**：为什么流式输出时用户不会看到屏幕闪现半截 `"NO_RE"` 又突然消失？

    ??? tip "展开参考答案与源码核对"
        `isGrowingMarker`（`src/shared/bot-quiet-result.ts:94-97`）在流式输出阶段会挂起可能是 `NO_REPLY` 前缀的文本，直到确认命中静默吞没或否定后才释放。

3. **追问 3**：新版代码里 `BotPrWaker` 为什么变成了空实现？Bot 现在怎么追踪 PR 进展？

    ??? tip "展开参考答案与源码核对"
        不再依赖隐式 PR 唤醒，Bot 改为显式创建 `automation.once` 一次性等待任务去追踪 PR。见 `src/main/bots/bot-pr-events.ts:1-13` 与 `src/main/automations/automation-due-runs.ts:137-200`。
