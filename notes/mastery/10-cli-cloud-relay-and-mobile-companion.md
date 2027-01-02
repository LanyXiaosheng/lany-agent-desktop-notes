# 10 · CLI、Cloud 中继拓扑与 Mobile Companion 全链路

> **本章吃透目标**：完整掌握桌面端之外的三大生态端——`lany` CLI 如何发现本地/远端运行时并防串环境、Cloud 侧 6 个微服务如何在「永不持有 E2EE 会话密钥」前提下打通 NAT 穿透与推送唤醒、以及 Mobile Expo Companion 的并发竞速配对、端到端加密、LAN/Relay 防抖迟滞状态机与 Mobile-Web Bundle 机制。

---

## 1. 核心工程问题（Why）

当你离开电脑出门，怎么在手机上安全看到家里的桌面工作台、实时看终端输出并点「允许」？
1. **桌面躲在 NAT/内网后面**：手机和桌面无法直接建立公网 TCP 连接，必须经云端中继，但**绝不能让云端中继偷看你的代码和终端明文**；
2. **手机网络反复切换（Wi-Fi ↔ 5G）**：一连上家里 Wi-Fi 就立刻切回局域网直连，稍一波动又切回 Relay，如果没做迟滞防抖（Hysteresis），终端流会疯狂重连抖动；
3. **CLI 多 Profile 与多实例防串台**：你在 Profile A 的终端里执行 `lany worktree create`，如果此时 Profile B 恰好启动了，CLI 怎么防止把命令发到 Profile B？

---

## 2. `lany` CLI：极速懒加载、发现机制与来源围栏（`src/cli/`）

### 2.1 入口与按需分发
- **极速启动路径**（`src/cli/index.ts:2-31`）：
  - 首行导入 `packaged-cli-interpreter.ts`；针对高频 `lany mcp stdio-bridge` 走零初始化快车道（`:15-18`），不加载命令表与环境库；
  - 其余命令懒加载 `cli-main.ts`（`:20-31`）；若执行 `lany serve` 等应用级命令，通过 `reenterPackagedElectron()`（`src/cli/runtime/app-launch/packaged-cli-interpreter.ts:25-58`）用 `process.execve` 重入打包的 Electron（`ELECTRON_RUN_AS_NODE=1`）以保持安装包更新身份。
- **27 组懒加载命令表**（`src/cli/dispatch/dispatch.ts:16-51`、`handler-group-manifest.ts:21-280`）：`buildRoutes(HANDLER_GROUPS)` 按 `commandPath.join(' ')` 建 Map（重名直接抛错），命中才 `await group.load()`，覆盖 `core`、`serve-service`、`worktree`、`terminal`、`browser`、`orchestration`、`computer`、`emulator`、`mcp`、`bot`、`speech` 等 27 组。
- **特殊兼容入口**（`src/cli/cli-main.ts:47-259`）：支持 `agent-teams-tmux` shim、`claude-teams`（拉起 `claude --teammate-mode auto`）、`BROWSER` URL 重写（`https?://` → `open-url`）、会话工具令牌兑换（`adoptSessionToolCaller`）与外源 `LANY_TERMINAL_HANDLE` 清洗。

### 2.2 本地发现、安全校验与 `RuntimeSourceFence`
1. **运行时元数据发现**（`src/shared/remote-runtime/bootstrap/runtime-bootstrap.ts:17-45`、`src/cli/runtime/profile/metadata.ts:12-101`）：
   - 读取 `<userData>/lany-runtime.json`（`{ runtimeId, pid, transports, authToken, startedAt }`）；
   - `probeRuntimeListener`（`runtime-listener-probe.ts:16-45`）以 **`250ms`** 超时探活返回 `'accepting' | 'not-listening' | 'unproven'`。
2. **本地 Socket 传输与防毒校验**（`src/cli/runtime/connection/transport.ts:29-278`）：
   - 连接前调用 `daemonSocketDirIsTrusted(transport.endpoint)`（`:60-68`），**直接拒绝位于共享 `/tmp` 的不可信 socket**；
   - 发送 NDJSON 携带 `authToken`、`orchestrationContractVersion` 与 `expectedRuntimeSource`，支持 keepalive 续期（`:154-157`）并强校返回帧 `response._meta.runtimeId === metadata.runtimeId`（`:187-197`）。
3. **防串 Profile 的来源围栏 `RuntimeSourceFence`**（`src/cli/runtime/connection/runtime-source-fence.ts:40-87`、`local-runtime-send.ts:40-137`）：
   - 在 Lany 终端窗格内运行的 CLI 会对比 `status.get` 返回的 `hostDescriptor.installationId === expected.sourceId`，一旦被其他 Profile 接管立即报错 `runtime_source_mismatch`，绝不误操作隔壁项目；遇到桌面热重启则由 `RuntimeRestartWait` 排队等 `isGraphReady` 后重发。
4. **`lany serve` 宿主选择**（`src/cli/runtime/commands/cli-lifecycle-handlers.ts:132-198`、`src/cli/runtime/serve/startup/serve-lanyd-launch.ts:57-297`）：
   - 支持 `--reclaim-stale-lock`、PID-1 僵尸回收（`reexecThisServeUnderInitReaper`）与 supervisor 守护；打包的 macOS 为保留 Squirrel 自动更新交接默认走 `serveWithElectron`，其余或 Bun AOT 直接跑无 Electron 的 `serveWithLanyd`。

---

## 3. Cloud 六大微服务拓扑（`cloud/apps/*`）

> 仓库边界（`cloud/README.md:1-60`）：公开仓库放可审计的运行时代码与契约；生产 Terraform 与部署流水线放在私有仓库 `LanyXiaosheng/lany-cloud`。

```mermaid
flowchart LR
    Phone["Mobile / Remote Client"] <-- "TLS + E2EE v2 密文" --> Ing["1. relay-ingress<br/>(TLS 终结 + 签发 x-lany-ingress)"]
    Desktop["Desktop / lanyd Host"] <-- "出站 WS /v1/host/control<br/>+ /v1/host/data/:connId" --> Ing
    Ing -- "原始 WS 管道透传" --> Edge["2. relay-edge (CF Worker + 3 DO)<br/>HostRelay / SpliceRelay / UserHosts"]
    Edge <--> Relay["3. relay (Docker Node)<br/>LANY_RELAY_ROLE=director|cell"]
    Fence["4. relay-fence-broker<br/>GCS Lease + Terraform/GCE 疏散围栏"] -.-> Relay
    Desktop -- "X25519 Challenge/Session (24h)" --> Push["5. push (Cloud Run)<br/>APNs HTTP/2 + FCM v1"]
    Push --> Phone
    Webhook["Slack / GitHub / Linear Webhook"] --> Wake["6. connector-wake (CF Worker DO)<br/>ConnectorHost 无载荷唤醒帧"]
    Wake -- "出站 WS /v1/connector/wake" --> Desktop
```

### 六大应用逐一溯源
1. **`cloud/apps/relay-ingress`**（`cloud/apps/relay-ingress/src/index.ts:1-61`、`cloud/apps/relay-ingress/src/proxy.ts:47-176`）：
   - 终结公网 TLS（支持 `SIGHUP` 热重载证书），清除客户端伪造的 `x-lany-ingress*`/`x-edge-*`/`cf-*`/`x-forwarded-*` 头并注入签名 `INGRESS_HEADER`；WebSocket 升级后直接 `upstream.pipe(client); client.pipe(upstream)` 零解析透传，完整保留 E2EE 密文与 close code。
2. **`cloud/apps/relay-edge`**（Cloudflare Worker + Durable Objects，`cloud/apps/relay-edge/wrangler.jsonc:1-56`、`cloud/apps/relay-edge/src/index.ts:127-275`）：
   - 绑定 3 个 SQLite DO：**`HOST_RELAY`**（`HostRelay`）、**`SPLICE_RELAY`**（`SpliceRelay`）、**`USER_HOSTS`**（`UserHosts`），外加 `PREAUTH_LIMITER`（60 req/60s）与 `HYPERDRIVE` Postgres；
   - `HostRelay`（`host-relay.ts:27`、`host-relay-base.ts:127`、`host-relay-handshake.ts:12-182`）：用 CF WebSocket Hibernation 自动应答 keepalive 降本，校验 JWT + NaCl `box` challenge/HMAC-SHA256 绑定，并在手机连入 `WS /v1/connect/:hostId` 时挑选最闲的 `SpliceRelay` 槽位（`<relayHostId>.<slot>`）向桌面下发 `conn-open` + `connTicket`；
   - `SpliceRelay`（`splice-relay.ts:39-764`）：把手机 socket 与桌面 data socket 直接拼接转发，`e2eeHello` 仅作为不透明头透传，**中继层永远拿不到内层 E2EE 会话密钥**。
3. **`cloud/apps/relay`**（Docker Node，`cloud/apps/relay/src/config.ts:46`、`cloud/apps/relay/src/relay-server.ts:154-436`、`cloud/apps/relay/src/connections/splice-forwarder.ts:49-255`）：
   - 同一镜像靠 `LANY_RELAY_ROLE = 'combined' | 'director' | 'cell'` 分裂为控制面（Director：主机分片分配、负载带、区域迁移、Shadow 对账）与数据面（Cell：`HostSessionRegistry`、`wireSplice` TCP 背压高低水位 + 卡死链路 `spliceWedgedTimeoutMs` 熔断）。
4. **`cloud/apps/relay-fence-broker`**（`cloud/apps/relay-fence-broker/src/app.ts:75-163`）：
   - 仅 IAM 可调的私有 Hono 服务，持有 `GoogleStorageMutationLease`，提供 `/v1/supersede-target`（确认字 `SUPERSEDE_TARGET`）与 `/v1/fence-source`（确认字 `FENCE_SOURCE`，且校对 `fenceCommit === config.imageCommit`），安全驱动 GCE/Terraform 迁移围栏。
5. **`cloud/apps/push`**（Cloud Run，`cloud/apps/push/src/push-server.ts:60-312`、`cloud/apps/push/src/delivery/push-dispatcher.ts:18-52`、`cloud/apps/push/src/providers/apns/apns-client.ts:43-95`、`cloud/apps/push/src/providers/fcm/fcm-client.ts:40-120`）：
   - 桌面以 X25519 密钥走 `/v1/host/challenge` → `/v1/host/session` 换取 24h Bearer 令牌；
   - `/v1/send` 先写入 `DurablePushStore` 再唤醒投递 Worker；
   - iOS 走 HTTP/2 APNs（`dismiss` 发后台 priority 5，提醒发 priority 10 + `apns-collapse-id`，遇 `410` 或 `BadDeviceToken` 立即 `markDead`）；Android 走 FCM v1 `HIGH` 优先级纯 **`data` 消息**（避免系统离线折叠 notification，交由 Expo 原生渲染）。
6. **`cloud/apps/connector-wake`**（CF Worker DO，`cloud/apps/connector-wake/wrangler.jsonc:1-23`、`cloud/apps/connector-wake/src/index.ts:46-179`、`cloud/apps/connector-wake/src/connector-host.ts:30-126`）：
   - `ConnectorHost` DO 零存储、零定时器，仅挂一条桌面出站 WebSocket（自动应答 keepalive）；外部 Webhook 经 `/__admin/wake` 以 `WAKE_FANOUT = 50` 并发向桌面推一条**不含业务内容**的唤醒帧，触发桌面端主动回拉事件。

---

## 4. Mobile Companion 全解析（`mobile/`）

- **技术底座**（`mobile/package.json:27-88`、`mobile/app.json:2-160`）：Expo `~58.1.3` + React `19.3.1` + React Native `0.88.2`（`newArchEnabled: true`、`reactCompiler: true`）+ `expo-router` + `react-native-libsodium` + `@tanstack/react-query` + `@xterm/xterm` + `react-native-webview`；iOS 16.4+（`com.lany.mobile`），Android 启用 `usesCleartextTraffic: true` 支持局域网直连。

### 4.1 QR 配对与并发竞速（`mobile/src/pairing/`）
1. `parsePairingCode`（`pairing.ts:10-77`）解析 `lany://pair?code=<base64url>` 并经 `PairingOfferSchema` 校验；
2. `startPreProfilePairing`（`pre-profile-pairing-coordinator.ts:154-315`）：先用 `offer.publicKeyB64` 推导稳定 `hostId`，落盘恢复日志 `MobileRelayPairingJournal`，随后**同时拉起 LAN 直连候选与 Cloud Relay 候选并发竞速**；
3. `racePairingCandidates`（`pairing-candidate-race.ts:41-99`）：通过 `queueMicrotask` 实现确定性平局规则——若两者同时成功，`'direct'` 必胜，并立即关闭落败连接；
4. 胜出后交换 `relayCredentialProvision` / `relayPairingEndpointsRead`，签发并激活每主机独立设备密钥（`pre-profile-pairing-commit.ts:57-149`），最后清理恢复日志。

### 4.2 E2EE v2 与 LAN/Relay 防抖迟滞状态机（`mobile/src/transport/`）
- **加密原语**（`encryption/e2ee.ts:1-82`、`mobile-paired-e2ee-primitives.ts:19-54`）：优先走原生 C 绑定 `react-native-libsodium`（降级 `tweetnacl`），经 `derivePairedE2EEV2KeySchedule` 派生 E2EE v2 双向会话密钥。
- **单主机单连接复用**：`RpcClientProvider`（`connection/client-context.tsx:50-200`）借 `HostClientAcquisitionRegistry` 引用计数保证多页面共享同一条 socket，绝不随路由跳转翻倍建连。
- **防抖迟滞状态机 `MobileEndpointHysteresis`**（`mobile/src/transport/connection/mobile-endpoint-hysteresis.ts:1-136`、`mobile/src/transport/connection/mobile-endpoint-supervisor.ts:36-250`）：

| 触发场景 | 驻留期要求 | 连续成功探测门槛 | 失败 / 变慢惩罚 |
|---|---|---|---|
| **常规探测升级（Relay → Direct）** | `FALLBACK_DWELL_MS = 60_000` ms | `TIMER_SUCCESSES_REQUIRED = 3` 次 / `10_000` ms（间隔 `5s`） | `FAILURE_COOLDOWN_MS = 60_000` ms / `NOT_FASTER_COOLDOWN_MS = 60_000` ms |
| **新网络到达（如连上家用 Wi-Fi）** | 豁免 60s 驻留（`recordNetworkArrival`） | `ARRIVAL_SUCCESSES_REQUIRED = 2` 次 / `3_000` ms | 同左（防止弱 Wi-Fi 边缘乒乓震荡） |

### 4.3 桌面真相源与 Mobile-Web Bundle 架构
- **桌面端是唯一真相源**：移动端甚至连部分复杂页面 UI 代码都直接从配对的桌面端动态同步！
- **打包管线**（`config/scripts/build/mobile-web-app/build-mobile-web-app-bundle.mjs:68-150`）：用 `esbuild` 把 `mobile/web-entry/index.tsx`（将 `react-native` 别名到 `react-native-web`）打成 Web Bundle 随桌面安装包分发；
- **校验分片拉取与桥接**（`mobile/src/transport/web-bundle/mobile-web-bundle-fetch.ts:86-200`、`mobile/src/mobile-web-shell/MobileWebShellScreen.tsx:89-250`、`bridge-rpc-client.ts:62-200`）：手机连上桌面后以 `MAX_CONCURRENT_WINDOW_READS = 4` 分片拉取 manifest 与变更资源（复用哈希未变的本地缓存），加载进原生 WebView `LanyMobileWebShellView`，再经 `createBridgeRpcClient`（含 UTF-8 帧大小帽与订阅数上限保护）把所有 RPC、存储与音视频能力桥接回原生层。

---

## 5. 吃透自检题

1. **追问 1**：手机通过 `cloud/apps/relay-edge` 远程查看桌面终端和代码时，Cloudflare Worker 或 Docker Relay 能看到明文吗？代码如何证明？

    ??? tip "展开参考答案与源码核对"
        看不到。`cloud/apps/relay/src/connections/splice-forwarder.ts:49-255` 与 `cloud/apps/relay-edge/src/splice-relay.ts:76-80,144-149` 仅做原始 WebSocket 帧与不透明 `e2eeHello` 头透传，E2EE v2 会话密钥只在桌面与手机 `mobile/src/transport/encryption/mobile-paired-e2ee-primitives.ts:19-54` 两端派生。

2. **追问 2**：回到家手机刚连上 Wi-Fi，为什么只需 3 秒就能从 Cloud Relay 切回局域网直连，而平时在外面不会每隔几秒来回抖动？

    ??? tip "展开参考答案与源码核对"
        `MobileEndpointHysteresis`（`mobile/src/transport/connection/mobile-endpoint-hysteresis.ts:1-136`）对 `recordNetworkArrival` 豁免 60s 驻留并走 `2` 次/3s 快路径，而常规切回必须守满 60s 且连续 `3` 次/10s 更优，失败还会冷却 60s。

3. **追问 3**：`lany` CLI 为什么在连接本地 Unix Socket 前要跑 `daemonSocketDirIsTrusted`？

    ??? tip "展开参考答案与源码核对"
        见 `src/cli/runtime/connection/transport.ts:60-68`：拒绝位于共享 `/tmp` 等公共目录的不可信 socket，防止多用户环境下本地 socket 劫持与凭据钓鱼。
