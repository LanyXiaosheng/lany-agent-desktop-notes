# 13 · 云平面（cloud/ · relay / relay-edge / push / connector-wake …）

> 对应图 1：`cloud/`（405 files（排除 node_modules）· 独立 pnpm workspace · `cloud/apps/` 6 个 · `cloud/packages/` 5 个）
> 复刻阶段：**4 客户端（连接件）** ｜ 前置：01、02（`shared/remote-runtime/relay`） ｜ 被 14（mobile）、03（desktop relay）依赖
> 事实来源：2026-12-20 读 `cloud/README.md`、`ls cloud/apps`、`ls cloud/packages`、`cloud/package.json` scripts

## 1. 这一块解决什么

**手机和桌面从不直连**：各自向 relay 的一个 cell 开出站 WebSocket，relay 把两个会话配对并在中间拼接帧；director 负责把 host 分配到 cell 并协调迁移。推送给手机走独立的 push 网关（APNs/FCM），连接器事件走 connector-wake。整个 `cloud/` 是**可选连接件**——没有云，桌面 / CLI / `lany serve` 仍完整工作。

## 2. 目录与关键文件

| 路径 | 作用（实测） |
|---|---|
| `cloud/pnpm-workspace.yaml`、`cloud/package.json`、`cloud/pnpm-lock.yaml` | 独立 workspace；所有命令在 `cloud/` 内跑（`cloud/README.md`）；scripts：`build`（`pnpm -r build`）、`build:libs`、`typecheck`、`lint`、`test` |
| `cloud/packages/relay-contract/` | relay 线协议：frame 形状、close codes、admission budgets、splice 状态机（relay / desktop / mobile 共用） |
| `cloud/apps/relay/` | relay server（`Dockerfile` + `src/`）；同一镜像按 `LANY_RELAY_ROLE` 跑成 **director** 或 **cell** |
| `cloud/apps/relay-edge/` | Cloudflare Worker（`wrangler.jsonc`、`wrangler.alerts.jsonc`、`scripts/`） |
| `cloud/apps/relay-ingress/` | 入口代理（`Dockerfile` + `src/`；`cloud/README.md` 未单列） |
| `cloud/apps/push/` + `cloud/packages/push-contract/` | 移动推送网关（`Dockerfile`；Cloud Run）：持有 APNs key，经 APNs/FCM 发推送；桌面用同一个 X25519 key 解加密挑战换 24h 会话，注册每台手机的 native push token |
| `cloud/apps/connector-wake/` + `cloud/packages/connector-contract/` | Cloudflare Worker（`wrangler.jsonc`）：接收 Slack / Linear / GitHub 事件 → 唤醒已登录的 Lany Agent（托管服务本身不在本仓库） |
| `cloud/apps/relay-fence-broker/` | 私有、IAM-only 服务：持有 durable mutation lease、Terraform checkout 与被替代目标时的窄 Compute 变更 |
| `cloud/packages/cloud-database/`、`cloud/packages/postgres-schema/` | 云侧数据访问 + Postgres schema |
| 桌面侧对应 | `src/shared/remote-runtime/relay/`、`src/main/runtime/mobile-cloud-relay/`、`src/main/runtime/mobile-desktop-relay/`、`src/shared/remote-runtime/pairing/`、`e2ee/` |

## 3. 复刻步骤

1. 建 `cloud/` 独立 workspace：`pnpm-workspace.yaml`、`package.json`（`build` / `test` / `typecheck` / `lint`）、`tsconfig.base.json`。
2. 先写 `cloud/packages/relay-contract/`：frame 形状、close codes、admission budget、splice 状态机；桌面（`src/shared/remote-runtime/relay/`）与手机共用它。
3. 写 `cloud/apps/relay/`：WebSocket server；按 `LANY_RELAY_ROLE` 分 director / cell；cell 配对两端并 splice 帧；director 分配 host → cell 并协调迁移。
4. 写 `cloud/apps/relay-edge/`（Cloudflare Worker + `wrangler.jsonc`）与 `cloud/apps/relay-ingress/`（Dockerfile 入口代理）。
5. 写 `cloud/apps/push/` + `cloud/packages/push-contract/`：X25519 挑战 → 24 小时会话；注册/注销手机 token；per-host 配额与请求限流；APNs/FCM 发送；token 失效立即退役。
6. 写 `cloud/apps/connector-wake/` + `cloud/packages/connector-contract/`：接收 Slack/Linear/GitHub 事件 → 签名校验 → 唤醒对应 host。
7. 写 `cloud/apps/relay-fence-broker/`（IAM-only）与 `cloud/packages/{cloud-database,postgres-schema}/`。
8. 桌面侧接上：03 的 `mobile-cloud-relay/` / `mobile-desktop-relay/` + 02 的 `remote-runtime/{relay,pairing,e2ee}/`；手机侧见 14。

## 4. 验收

- 在 `cloud/` 内跑 `pnpm typecheck`、`pnpm test`（注意：在 `cloud/` 目录跑，不要在仓库根跑）。
- 5 个 app 有部署描述：`cloud/apps/relay/Dockerfile`、`cloud/apps/push/Dockerfile`、`cloud/apps/relay-ingress/Dockerfile`、`cloud/apps/relay-edge/wrangler.jsonc`、`cloud/apps/connector-wake/wrangler.jsonc`（用 `ls` 逐个确认；`relay-fence-broker/` 无 Dockerfile/wrangler，按 README 是私有 IAM-only 服务）。
- 桌面 + 手机（14）配对后能经 relay 互通；断网走 direct 仍可用（本地优先）。

## 5. 约束 / 坑

- **独立 workspace**：`cloud/` 有自己的 lockfile 与 `pnpm-workspace.yaml`；`cloud/README.md` 明确要求在 `cloud/` 跑命令。
- **契约双份**：桌面侧 `src/shared/remote-runtime/*` 与云侧 `cloud/packages/*-contract` 必须同步改（最容易漏，见架构笔记 §8）。
- 生产 Terraform / 部署在私有 `LanyXiaosheng/lany-cloud` 仓库；本仓库只有服务源码与部署描述。
- 推送只有 provider push（APNs/FCM）是普通手机 OS banner 路径；notification socket 只用于实时消除和重连托盘对账。
- `relay-ingress`、`relay-edge`、`connector-wake` 未在 `cloud/README.md` 的 Packages 列表单列（以各自目录 / `wrangler.jsonc` 为准）。

## 6. 源码索引

- `cloud/README.md`
- `cloud/apps/relay/`、`cloud/apps/push/`、`cloud/apps/relay-edge/wrangler.jsonc`、`cloud/apps/connector-wake/wrangler.jsonc`
- `cloud/packages/relay-contract/`、`push-contract/`、`connector-contract/`
- `src/shared/remote-runtime/relay/`、`src/main/runtime/mobile-cloud-relay/`
