# 12 · 命令行（src/cli · `lany`）

> 对应图 1：`src/cli/`（754 个源文件 / 811 个文件 · 产物 `out/cli/index.js`，`package.json` `bin.lany`）
> 复刻阶段：**4 客户端** ｜ 前置：01、02、03（Runtime RPC）
> 事实来源：2026-12-20 读 `src/cli/index.ts`、`cli-main.ts`、`dispatch/dispatch.ts` 头部、`ls src/cli`、`ls src/cli/specs`、`package.json`

## 1. 这一块解决什么

`lany` 命令行是 03 运行时的**客户端**：解析参数 → 找到命令 spec → 路由到 handler → 通过 `RuntimeClient` 连上本地 runtime（Unix socket / named pipe）或远程 server 的 Runtime RPC → 输出结果。它自己也承担 SSH bridge 与 `mcp stdio-bridge` 轻量快路径。

## 2. 目录与关键文件

| 路径 | 作用（实测） |
|---|---|
| `src/cli/index.ts` | 入口（`#!/usr/bin/env node`）：`main()` 对 `mcp stdio-bridge` 走快路径（动态 import `./mcp/mcp-stdio-bridge.js`），其余 lazy import `./cli-main.js` 的 `runCliMain` / `runCliExecutable`；`LANY_CLI_CWD` 支持 SSH bridge 改 cwd |
| `src/cli/cli-main.ts` | 总调度：`parseArgs` / `findCommandSpec` / `validateCommandAndFlags`（`./arguments/args`）、`specPaths`（`./discovery/command-spec`）、`COMMAND_SPECS`（`./specs`）、`dispatch`、`printHelp`、host 选择（`./hosts/execution-host-flag`、`host-selector-alternatives`、`remote-server-selection`）、错误输出（`./output/cli-error`、`cli-exit-code`） |
| `src/cli/arguments/`、`discovery/`、`specs/` | 参数解析、命令 spec 发现、帮助；`specs/*.ts` 每个命令组一个文件（`account.ts`、`agent-conversations.ts`、`agent-hooks.ts`、`agent-launch.ts`、`artifacts.ts`、`automations.ts`、`bot*.ts`、`browser-basic.ts`/`browser-advanced.ts` …） |
| `src/cli/dispatch/` | `dispatch.ts`：`HANDLER_GROUPS`（`handler-group-manifest.ts`）→ `buildRoutes` 建表（重复注册会抛 `Duplicate CLI handler registration`）→ 按需加载 handler group；`CommandHandler` 收到 `{ flags, client: RuntimeClient, cwd, json, rawArgs }` |
| `src/cli/runtime/` | `client.ts`（`RuntimeClient`）、`connection/types.ts`（`RuntimeClientError`）、`connection/remote-runtime-compat-gate.ts`（远程兼容性门）、`app-launch/packaged-cli-interpreter` |
| `src/cli/hosts/` | `execution-host-flag.ts`、`host-selector-alternatives.ts`、`remote-server-selection.ts` |
| `src/cli/server/`、`output/` | 命令实现与输出/退出码 |
| 领域命令目录 | `accounts/`、`agents/`、`artifacts/`、`automations/`、`bots/`、`browser/`、`computer/`、`diagnostics/`、`emulator/`、`files/`、`google/`、`jira/`、`linear/`、`mcp/`、`orchestration/`、`plugins/`、`profiles/`、`projects/`、`references/`、`screenshots/`、`session-search/`、`skills/`、`slack/`、`speech/`、`tab-reference/`、`terminals/`、`webhooks/`、`windows/`、`workspace-ports/`、`workspace-selection/`、`workspaces/` |

## 3. 复刻步骤

1. 写 `src/cli/index.ts`：shebang + `main(argv, cwd)`；`mcp stdio-bridge` 直接动态 import 快路径；其他命令懒加载 `cli-main.js`（文件注释：轻量命令不该 import 命令 spec / host 选择器 / 环境存储）。
2. 写 `src/cli/arguments/args.ts`：`parseArgs`、`findCommandSpec`、`isCommandGroup`、`normalizeCommandPositionals`、`resolveHelpPath`、`validateCommandAndFlags`。
3. 写 `src/cli/specs/*.ts` 导出命令 spec，汇总到 `specs/index.ts` 的 `COMMAND_SPECS`；`discovery/command-spec.ts` + `discovery/help.ts` 负责发现与帮助。
4. 写 `src/cli/dispatch/handler-group-manifest.ts`（`HANDLER_GROUPS`）+ `dispatch.ts`（`buildRoutes` + 惰性 `import()` handler 组）；handler 签名 `CommandHandler(ctx: HandlerContext)`。
5. 写 `src/cli/runtime/client.ts`：`RuntimeClient` 连接本地 runtime（从 runtime metadata 找 Unix socket / named pipe）或远程 server；远程时先过 `connection/remote-runtime-compat-gate.ts`；错误用 `RuntimeClientError`（`connection/types.ts`）。
6. 写 `src/cli/hosts/`：决定这次命令打哪台主机（`--host` 标志、SSH 目标、远程 server 选择）。
7. 按领域写命令实现（先用 03 已有方法做 `workspaces`、`terminals`、`agent-launch` 几组）。

## 4. 验收

- `pnpm tc:cli` exit 0。
- `pnpm build:cli` 后 `ls out/cli/index.js` 存在；`node out/cli/index.js --help` 打印命令帮助。
- 连着本地 runtime 时，跑一条只读命令（如列 workspace）返回结果；对照 `out/cli/index.js` 与 `package.json` `bin.lany`。

## 5. 约束 / 坑

- **入口冷启动**：`index.ts` 顶部只做轻量判断，重依赖一律动态 import（否则 `lany mcp stdio-bridge` 这类快命令会被拖慢）。
- **兼容性**：远程连接必须过 `remote-runtime-compat-gate.ts`；版本不匹配时给明确错误，不要硬发请求。
- **方法权限**：CLI 是 03 的 `LanyRuntimeRpcServer` 的调用方之一；新增方法要在 02 契约 + 03 实现 + 此处 spec 三处对齐。
- CLI 命令 spec 与 handler 分目录维护；新增命令先加 spec（帮助/校验自动带上）再加 handler。
- SSH bridge 下 cwd 由 `LANY_CLI_CWD` 提供（`index.ts:4-8`），不要直接假定 `process.cwd()`。
- 输出/退出码统一走 `output/cli-error.ts` 与 `output/cli-exit-code.ts`。

## 6. 源码索引

- `src/cli/index.ts:1`
- `src/cli/cli-main.ts:2`
- `src/cli/dispatch/dispatch.ts:1`
- `src/cli/runtime/connection/remote-runtime-compat-gate.ts`
- `package.json`（`bin` 与 `build:cli`）
