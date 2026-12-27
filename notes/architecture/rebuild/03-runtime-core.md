# 03 · 运行时核心（src/main/runtime）

> 对应图 1：② `src/main/runtime/`（35 个顶层子目录）· 相邻 `src/main/workspaces/`
> 复刻阶段：**2 核心** ｜ 前置：01、02 ｜ 被 04、05、06、07、08、09、12 依赖
> 事实来源：2026-12-20 `ls src/main/runtime`、读 `lany-runtime.ts` / `rpc/core.ts` / `rpc/dispatcher.ts` / `rpc/server/runtime-rpc.ts` 头部

## 1. 这一块解决什么

整个产品的「大脑」：`LanyRuntimeService` 组合所有领域服务（workspaces / bots / automations / terminals / sessions / integrations），并通过一套**统一 RPC** 暴露给所有客户端（桌面 Renderer、CLI、`lanyd`、手机、远程主机）。本地和远程走同一套方法，所以语义一致。

## 2. 目录与关键文件

| 路径 | 作用（实测） |
|---|---|
| `runtime/lany-runtime.ts` | `LanyRuntimeService`：服务组合入口，注入各领域服务与 RPC 依赖 |
| `runtime/construction/` | 构造拆分：`runtime-construction.ts`、`runtime-construction-dependencies.ts`、`runtime-construction-services.ts`、`lazy-bot-runtime-hosts.ts`、`lazy-runtime-host-controllers.ts`、`lazy-runtime-terminal-io.ts`、`runtime-desktop-surface.ts` |
| `runtime/rpc/core.ts` | RPC 类型声明：`RpcMethod`、`RpcAnyMethodDeclaration`、`RpcStreamingMethod`、`isStreamingMethod` |
| `runtime/rpc/dispatcher.ts` | 方法分发：`LazyRpcMethodLoader` / `LazyRpcMethodGroup` 惰性加载、`admitRpcRequest` 准入门、`rpcCallContext`、`mapDispatcherError`、`traceTrackedRpcCall` |
| `runtime/rpc/server/runtime-rpc.ts` | `LanyRuntimeRpcServer`（`extends RuntimeRpcMobilePairing`）：文件头注释写明它是 bundled CLI 的「single security boundary」——auth token 强制、metadata 发布、transport 编排 |
| `runtime/rpc/server/runtime-rpc-mobile-method-allowlist.ts` | 手机端方法白名单（mobile 只能调列出的方法） |
| `runtime/rpc/methods/` | **864 个 `.ts`（含 210 个 `*.test.ts`）**，按 domain 分：`accounts/`、`agent-conversations/`、`agent-hooks/`、`agent-launch/`、`artifacts/`、`automations/`、`bots-*.ts`… |
| `runtime/rpc/{transports,transport.ts,responses,callers,startup,orchestration,mobile,testing}` | 传输、回复、调用者身份/作用域、`startup/lanyd-readiness.ts` |
| `runtime/hosts/` | `identity/`、`management/`、`migration/`、`platform-probe/`、`runtime-status.ts` |
| `runtime/terminal/`、`runtime/workspaces/`、`runtime/workspace-layout/`、`runtime/session-*`、`runtime/agent-*`、`runtime/agent-session/`、`runtime/agent-conversations/` | 终端布局、工作区引用、会话构造/图/生命周期/tabs、agent 状态与发送 |
| `runtime/mobile-cloud-relay/`、`runtime/mobile-desktop-relay/` | 手机中继（云 relay / 桌面直连）两端逻辑 |
| `runtime/{browser,browser-host,desktop-browser-bridge,emulator,speech,push,repositories,integrations,orchestration,sidebar-inputs,window-ownership,view-facts,files,events,client,concurrency,project-context,artifacts,hosts}` | 各领域运行时 |

## 3. 复刻步骤

1. 建 `src/main/runtime/lany-runtime.ts`：定义 `LanyRuntimeService`，构造函数接收依赖对象（放 `construction/runtime-construction-dependencies.ts`），把子服务挂成字段。
2. 建 `runtime/rpc/core.ts`：写 `RpcMethod` / `RpcStreamingMethod` 声明类型和 `isStreamingMethod`。
3. 建 `runtime/rpc/dispatcher.ts`：分发器读取方法声明 → 校验 params（对应 02 的 `shared/rpc-contract`）→ 执行 handler → 统一响应；用 `LazyRpcMethodGroup` 按组 `import()`，别在顶部静态 import 全部 800+ 方法。
4. 建 `runtime/rpc/methods/<domain>/`：一个域一个目录/文件组，导出方法声明与 handler；先做 `workspaces`、`terminal`、`agent-launch` 三组最小闭环。
5. 建 `runtime/rpc/server/runtime-rpc.ts`：`LanyRuntimeRpcServer`——校验 auth token、发布 runtime metadata、起本地 socket 传输接收 dispatcher；手机端继承 `RuntimeRpcMobilePairing` 并加 `runtime-rpc-mobile-method-allowlist.ts`。
6. 建 `runtime/rpc/startup/lanyd-readiness.ts`：`resolveLanydFeatureRequirement` / `rpcMethodFeatureWait` 做 feature readiness。
7. 建 `runtime/construction/` 把构造逻辑从 `lany-runtime.ts` 拆出去（避免单文件过大，参考 16 的 `max-lines` 棘轮）。
8. 建 `runtime/hosts/`、`runtime/terminal/`、`runtime/workspaces/` 等领域子目录，按 10/11 的领域逐步追加。

## 4. 验收

- `pnpm tc:node` exit 0。
- `find src/main/runtime/rpc/methods -name '*.ts' | wc -l` → 应为 864（其中 210 个 `*.test.ts`）；具体改动跑 `pnpm test src/main/runtime/rpc/<改动文件>.test.ts --maxWorkers=2`。
- 启动桌面 backend / `lanyd` 后本地 socket 可被 12 的 CLI 连上（`lany --help` 等命令返回）。

## 5. 约束 / 坑

- **Electron-free**：`runtime/lany-runtime.ts`、`runtime/rpc/server/runtime-rpc.ts` 都在 `check-runtime-electron-ratchet.mjs` 的入口表里，引入 `electron` 即 CI 失败。
- 新增方法三件套：`shared/rpc-contract` 参数 → `runtime/rpc/methods` 实现 → 能力协商 / mobile allowlist（对手机开放时）。
- 方法数很大（864 `.ts` 含 210 测试）：保持惰性加载，不要把领域代码塞进 `dispatcher.ts` 顶部。
- 阻塞调用受 `config/main-blocking-*-baseline.txt`、`daemon-blocking-call-baseline.txt` 棘轮限制，只降不升。
- 纯逻辑测试直接用真实代码、少 mock（仓库测试反模式见 `docs/agents-md-refs/test-antipatterns.md`）。

## 6. 源码索引

- `src/main/runtime/lany-runtime.ts`
- `src/main/runtime/rpc/core.ts`
- `src/main/runtime/rpc/dispatcher.ts`
- `src/main/runtime/rpc/server/runtime-rpc.ts:20`（`class LanyRuntimeRpcServer`）
- `src/main/runtime/rpc/startup/lanyd-readiness.ts`
