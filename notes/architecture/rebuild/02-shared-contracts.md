# 02 · 共享契约层（src/shared）

> 对应图 1：`src/shared/`（5,682 files · 141 个顶层目录 · Electron-free）
> 复刻阶段：**1 契约** ｜ 前置：01 ｜ 被 03–14、17 全部依赖
> 事实来源：2026-12-20 `ls src/shared`、`ls src/shared/{rpc-contract,remote-runtime,plugins,remote-runtime/protocol}`、读 `check-runtime-electron-ratchet.mjs`

## 1. 这一块解决什么

放**所有端共享的东西**：RPC 参数/结果契约、远程协议版本与能力协商、插件 manifest schema、worktree/agent/orchestration 等纯领域类型。它**不依赖 Electron**，所以桌面 runtime、headless `lanyd`、CLI、worker、手机端都能加载同一份定义——这是「一个核心 + 多客户端」能成立的前提。

## 2. 目录与关键文件

| 路径 | 作用（实测） |
|---|---|
| `src/shared/rpc-contract/` | 按 domain 分组的 RPC 参数契约：`agent-launch/`、`accounts/`、`ai-vault/`、`artifacts/`、`automations/`、`browser/`、`client-ui/`、`clipboard/`、`computer/`、`connectors/`、`emulator/`、`filesystem/`、`github/`、`host-management/`、`jira/`、`linear/`… 及 `*-params.ts` |
| `src/shared/remote-runtime/protocol/` | 协议版本与能力：`protocol-version.ts`（`RUNTIME_PROTOCOL_VERSION`、`RuntimeCapability`）、`runtime-capability-degradation.ts`、`*-runtime-capabilities.ts`（`mobile-`、`host-`、`lanyd-`、`web-runtime-client-`、`account-`、`worktree-`、`emulator-`…） |
| `src/shared/remote-runtime/` | 远程/手机协议全量：`relay/`、`pairing/`、`e2ee/`、`rpc/`、`host-store/`、`host-catalog/`、`host-metadata/`、`host-updates/`、`lanyd-lifecycle/`、`lanyd-distribution/`、`serve-supervisor/`、`session-graph/`、`ssh/`、`wsl-hosts/`、`requests/`、`bootstrap/`、`control/` |
| `src/shared/plugins/` | 插件系统契约：`manifest/plugin-manifest.ts`、`manifest/plugin-manifest-v2-rules.ts`、`manifest/plugin-json-schema.ts`（`pluginSchemaGeneratedFiles()` 产出 `docs/schemas/plugins/*.json` 与 4 个 `docs/reference/plugin-*.md`）；四档 `execution` 权限：`data < declarative < sandboxed-ui < trusted-worker` |
| `src/shared/agent-launch/`、`agent-status/`、`agent-session/`、`native-chat/` | Agent 启动 / 状态 / 会话 / 结构化 Chat 契约 |
| `src/shared/backend/` | 桌面 Main ↔ Backend utility process 的契约：`backend-service-contract.ts`（`BackendBootstrapSchema`、`BACKEND_CAPABILITIES`、`BACKEND_PORT_REQUEST`…）、`backend-port-rpc.ts`（`BackendPortRpc`）、`backend-runtime-contract.ts`（`BACKEND_RUNTIME_RPC_LIMITS`） |
| `src/shared/worktree/`、`workspace-layout/`、`orchestration/`、`terminal/`、`app-lifecycle/`、`telemetry/`、`sidebar-list/`… | 领域共享类型 |
| 兼容目录 | `src/shared/workspace-layout/old-client` 只能经列出的入口导入（`check-compat-boundary-imports.mjs`） |

## 3. 复刻步骤

1. 建 `src/shared/`，立规矩：**本目录永远不 import `electron`**（由 16 的 `check-runtime-electron-ratchet.mjs` 强制，lane 含 `src/shared`）。
2. 先建 `src/shared/backend/`：写 `backend-service-contract.ts`（bootstrap schema、capabilities、port RPC 常量）与 `backend-port-rpc.ts`——这是 04 宿主通信的契约。
3. 建 `src/shared/rpc-contract/`：按 domain 建子目录/文件，只放参数与结果类型（zod 或 TS 类型）；方法实现放 03 的 `runtime/rpc/methods/`。
4. 建 `src/shared/remote-runtime/protocol/`：`protocol-version.ts` 导出 `RUNTIME_PROTOCOL_VERSION` 与 `RuntimeCapability`；写 `runtime-capability-degradation.ts`；按需加 `<domain>-runtime-capabilities.ts`。
5. 建 `src/shared/plugins/manifest/`：Zod manifest schema + `plugin-json-schema.ts` 的 `pluginSchemaGeneratedFiles()`；生成 schema 命令 `pnpm generate:plugin-schemas`（`config/scripts/plugin-authoring/generated-contracts/generate-plugin-schemas.mjs`）。
6. 按 05/06/07/08 的需要补 `worktree/`、`agent-launch/`、`terminal/`、`orchestration/` 契约。

## 4. 验收

- `pnpm check:runtime-electron-ratchet` exit 0（证明 shared 里没有 Electron 依赖）。
- `pnpm generate:plugin-schemas` 后 `ls docs/schemas/plugins/*.json docs/reference/plugin-manifest.md` 存在。
- `pnpm tc:node` exit 0。

## 5. 约束 / 坑

- **方向单一**：`src/shared` 被所有人引用，但它不能反向引用 `src/main` 或 `src/renderer`。
- 新增 RPC 方法 = 先改这里的契约，再改 03 的方法实现；若对手机/远程可见，还要同步能力协商（`*-runtime-capabilities.ts` + `runtime-capability-degradation.ts`）和 03 的 mobile allowlist。
- `docs/schemas/plugins/*.json` 与 4 个 `plugin-*.md` 是生成物，别手改；其余 `docs/reference/plugin-*.md` 是手写。
- 兼容目录（`workspace-layout/old-client` 等）只允许列出的入口/导入者使用（`check-compat-boundary-imports.mjs`）。

## 6. 源码索引

- `src/main/runtime/rpc/core.ts`（`RuntimeCapability` 的导入来源）
- `config/scripts/static-analysis/process-boundaries/check-runtime-electron-ratchet.mjs`（lane 列表与入口）
- `src/shared/plugins/manifest/plugin-json-schema.ts:65-80`（4 个生成文档路径）
- `src/shared/remote-runtime/protocol/protocol-version.ts:113`（`RuntimeCapability`）
