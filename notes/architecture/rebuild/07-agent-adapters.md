# 07 · Agent 适配层（agent-launch / agent-hooks / native-chat / 各 provider）

> 对应图 1：③ `agent-launch/` · `agent-hooks/` · `native-chat/` · `acp/` · `jsonl-rpc/` · `provider-process/` · `providers/` · `claude/` `codex/` `gemini/` `cursor/` `grok/` … + 顶层 `skills/`
> 复刻阶段：**3 宿主** ｜ 前置：01、02、03、08（终端/PTY 负责真正拉起进程）
> 事实来源：2026-12-20 `ls src/main/{agent-launch,agent-hooks,native-chat,acp,jsonl-rpc,provider-process,providers,claude,codex,gemini,cursor,grok,opencode,qwen-code,droid}`、读 `src/main/backend/core-runtime.ts` 导入、`ls skills`

## 1. 这一块解决什么

Lany 自己不内嵌模型，而是**启动并托管外部 Agent CLI**（claude / codex / gemini / cursor / grok / opencode / qwen-code / droid …）。这一层负责：启动意图（在哪里起、用什么模式）→ 执行与 pane 生命周期 → 通过 hooks 收状态 → 结构化会话（native-chat / ACP / JSONL-RPC）。

## 2. 目录与关键文件

| 路径 | 作用（实测） |
|---|---|
| `src/shared/agent-launch/` | 启动契约：`contracts/agent-launch-intent.ts`、`contracts/agent-launch-tab-publication.ts`、`contracts/agent-launch-pane-verdict.ts` 等；`catalog/`、`choices/`、`environment/`、`permissions/`、`picker/`、`plugins/`、`startup/`、`installation/` |
| `src/main/agent-launch/` | 启动实现：`agent-launch-executor.ts`、`agent-launch-execution.ts`、`agent-launch-intent-mode.ts`、`agent-launch-mode.ts`、`pane-agent-launch-lifecycle.ts`、`agent-launch-token.ts`、`agent-launch-prompt-delivery.ts`、`agent-launch-surface-factories.ts`、`preflight/`、`trust/` |
| `src/main/agent-hooks/` | `server/agent-hook-server.ts`（`AgentHookServer`，接收 agent hook 回调）、`identity/agent-identity-worker-entry.ts`（worker 入口） |
| `src/main/native-chat/` | 结构化 Agent Chat：会话采用、journal（`agent-session-journal/journal-sql-worker-entry.ts`）、transcript 文件系统等 |
| `src/main/{acp,jsonl-rpc,provider-process,provider-relay,providers}` | 通用 provider 传输/进程层：ACP、JSONL-RPC、子进程宿主、relay；`providers/shell-launch/...`、`providers/pty/...` |
| 各 provider 目录 | `claude/`（30 项，含 `transcripts/claude-conversation-fork-worker-entry.ts`）、`codex/`（11）、`gemini/`（3）、`cursor/`（8）、`grok/`（19）、`opencode/`（13）、`qwen-code/`（7）、`droid/`（7）… 一个 agent 一个目录：启动参数、trace/transcript 解析、状态、用量 |
| `src/shared/agent-status/`、`agent-session/`、`agent-usage/` | 状态/会话/用量的共享模型 |
| 顶层 `skills/`（生成投影，见 19） | 可安装到 agent 的技能包（11 个，每个只有 `SKILL.md`）：`lany-cli/`、`lany-plugin-authoring/`、`orchestration/`、`lany-computer-use/`、`lany-emulator/`、`lany-jira/`、`lany-linear/` …；真源是 `src/cli/skills/guides/*.md` + `stubs/*.md`；安装逻辑在 `src/main/skills/`（17 个子目录，见 19） |

## 3. 复刻步骤

1. 契约：`src/shared/agent-launch/contracts/agent-launch-intent.ts` 定义启动意图类型；`contracts/agent-launch-tab-publication.ts` / `contracts/agent-launch-pane-verdict.ts`；`src/shared/agent-status/` 定义状态模型。
2. 通用启动层：`src/main/agent-launch/agent-launch-executor.ts` 解析意图 → `agent-launch-mode.ts` 选模式 → 通过 08 的终端/PTY 起进程 → `pane-agent-launch-lifecycle.ts` 跟踪 pane 生命周期。
3. 选一个 provider 先做通（如 `src/main/claude/`）：组装命令行与环境、在 PTY 中启动、解析输出/transcript、上报状态与用量。
4. 加 hooks：`src/main/agent-hooks/server/agent-hook-server.ts`（`AgentHookServer`）启动本地 hook 服务，把 hook 回调写入 `agent-status`；`agent-identity-worker-entry.ts` 处理身份。
5. 加结构化会话：`src/main/native-chat/` + `acp/` + `jsonl-rpc/` + `provider-process/`（这些目录都在 Electron-free lane 内）。
6. 再加其它 provider 目录（`codex/`、`gemini/`、…），共享 `provider-process/` / `providers/`。
7. 加 Skill：写 `src/cli/skills/guides/<name>.md` + `stubs/<name>.md`，跑 `pnpm generate:bundled-skill-guides` 生成 `skills/<name>/SKILL.md` 与 `src/cli/skills/bundled-skill-guides.ts`（验证 `pnpm verify:bundled-skill-guides`）；再建 `src/main/skills/` 的发现/安装（详见 19）。

## 4. 验收

- `pnpm tc:node` exit 0。
- `ls src/main/<agent>` 下能看到该 provider 的启动与解析文件；用 08 的终端能手动起同一个 CLI（对照）。
- 改到 `agent-launch` 的测试：`pnpm test src/main/agent-launch/<file>.test.ts --maxWorkers=2`。
- `pnpm verify:bundled-skill-guides` exit 0（若动了 `src/cli/skills/{guides,stubs}/`）。

## 5. 约束 / 坑

- **Electron-free lane 覆盖**：`src/main/native-chat`、`claude`、`codex`、`provider-process`、`acp`、`jsonl-rpc`（以及 `backend`、`src/shared`）都不许 import `electron`——provider 代码要能在 headless `lanyd` 里跑。
- provider 间差异大：不要假设所有 agent 都有 hooks / JSON 流；公共部分放 `provider-process/`、`providers/`。
- hook 服务监听本地端口/端点，注意只对本机、加认证（参考现有 `agent-hooks/server`）。
- `skills/` 是生成投影（见 19）：改 `src/cli/skills/{guides,stubs}/` 后重跑生成器，别直接手改 `skills/*/SKILL.md`。
- 测试只写逻辑不变量（parser/codec 之类），不要写「按钮调用了 X」类 UI 测试。

## 6. 源码索引

- `src/shared/agent-launch/contracts/agent-launch-intent.ts`
- `src/main/agent-launch/agent-launch-executor.ts`
- `src/main/agent-hooks/server/agent-hook-server.ts`
- `src/main/backend/core-runtime.ts`（`AgentHookServer`、`AutomationService` 的导入）
- `src/cli/skills/guides/`、`src/cli/skills/stubs/`、`skills/`（生成投影，详见 19）
