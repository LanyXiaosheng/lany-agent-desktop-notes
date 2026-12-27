# 11 · 工具面 / 扩展 / 平台能力（browser · computer · plugins · mcp · network · observability …）

> 对应图 1：⑦ `browser/` `computer/` `emulator/` `notebook/` `editor/` `media/` `speech/` `text-generation/` `ai-vault/` `ai-vault-search/` `memory/` · ⑧ `plugins/` `mcp-servers/` `mcp-skills/` `skills/` `theme/` `warp-themes/` · ⑨ `network/` `filesystem/` `ports/` `system/` `wsl/` `ssh/` `windows/` `updater/` `notifications/` `observability/` `diagnostics/` `crash-reporting/` `telemetry/` `usage/` `rate-limits/` `stats/`
> 复刻阶段：**2 核心** ｜ 前置：01、02、03 ｜ 被 05/06/10 使用
> 事实来源：2026-12-20 `ls src/main/{plugins,skills,mcp-servers,mcp-skills,ai-vault,ai-vault-search,speech,computer,network,ports,telemetry,usage,stats,…}`、读 `config/build-plugins/main-build-entry-points.ts`

## 1. 这一块解决什么

运行时的「能力库」：内置浏览器、Computer Use、模拟器、AI Vault（会话搜索/记忆）、语音转写；插件 / MCP / Skill 扩展体系；以及全平台基础设施（网络、文件系统、端口、WSL/SSH/Windows、更新、通知、可观测性、遥测、用量、限流、统计）。

## 2. 目录与关键文件

### ⑦ 工具面

| 路径 | 作用（实测） |
|---|---|
| `browser/`、`runtime/browser-host/`、`runtime/desktop-browser-bridge/` | 内置浏览器宿主（`ipc/browser/`、`preload/browser-guest.ts`、`browser-extension-preload.ts`） |
| `computer/` | Computer Use；`computer/computer-sidecar.ts` → 构建入口 `computer-sidecar` |
| `emulator/` | iOS / Android 模拟器集成（`emulator/emulator-probe.ts` 被 `runtime/rpc/dispatcher.ts` 引用） |
| `notebook/`、`editor/`、`media/`、`speech/`（`speech/stt-worker.ts` → 入口 `stt-worker`）、`text-generation/` | 笔记本、编辑器、媒体、语音、文本生成 |
| `ai-vault/`、`ai-vault-search/`、`memory/` | AI Vault 与会话搜索；`ai-vault-search/worker/session-search-worker-entry.ts`、`ai-vault/scan-service/session-scanner-service-entry.ts` 是主构建入口；`memory/host-malloc-tunables-claim.ts` 被 `daemon-entry.ts` / `lanyd/main.ts` 首行导入 |

### ⑧ 扩展

| 路径 | 作用（实测） |
|---|---|
| `plugins/` | 插件宿主：`workers/plugin-host-entry.ts`（构建入口 `plugin-host-entry`）、`panels/plugin-source-transpile-worker-entry.ts`；子目录 `activation/`、`appearance/`、`artifacts/`、`bootstrap/`、`catalog/`、`cli/`、`commands/`、`consent/`、`contributions/`、`development/`、`discovery/`、`events/`、`hooks/`、`installation/`、`logging/`、`media/`、`panels/` |
| `src/shared/plugins/`（见 02） | manifest schema（`plugin-manifest.ts`、`plugin-manifest-v2-rules.ts`）+ 生成器 `plugin-json-schema.ts`；四档 `execution`：`data < declarative < sandboxed-ui < trusted-worker` |
| `warp-themes/`（`warp-theme-parser-worker.ts` → 入口 `warp-theme-parser-worker`）、`theme/` | 主题解析与内置主题 |
| `mcp-servers/`、`mcp-skills/` | MCP 服务器管理与 MCP 技能 |
| `skills/`（`src/main/skills/` 17 个子目录） | 内置 Skill 安装/发现/打包；顶层 `skills/` 是生成投影，真源在 `src/cli/skills/{guides,stubs}/`（见 19） |

### ⑨ 平台 / 观测

| 路径 | 作用（实测） |
|---|---|
| `network/`（`http-client`）、`filesystem/`、`ports/`（`port-scan-command-worker-entry.ts`）、`system/` | 基础设施 |
| `wsl/`、`ssh/`、`windows/` | 平台宿主：WSL hosts、SSH 远端、Windows 特有逻辑（`startup/windows-startup/` 另见） |
| `updater/`、`notifications/` | 自动更新、系统通知（原生在 `native/windows-notifications` 等） |
| `observability/`（`slow-rpc-trace`）、`diagnostics/`、`crash-reporting/`、`telemetry/`、`usage/`（`usage-store-host.ts`）+ `backend/usage-service.ts`（`createUsageService`）、`rate-limits/`、`stats/`（`StatsCollector`，`core-runtime.ts` 暴露） | 追踪、诊断、崩溃、遥测、用量、限流、统计 |
| `foreign-sqlite-readers/foreign-sqlite-reader-entry.ts`、`imessage/`、`native-chat/.../journal-*-entry.ts` | 其它主构建入口（见 01 的 `MAIN_BUILD_ENTRY_POINTS`） |

## 3. 复刻步骤

1. **平台基础**：`network/http-client.ts`（统一 HTTP 客户端）→ `filesystem/` → `ports/` → `observability/`（`slow-rpc-trace`）→ `telemetry/` / `diagnostics/` / `crash-reporting/` → `usage/` + `stats/collector.ts`（`StatsCollector`）→ `rate-limits/`。
2. **扩展体系**：先做 02 的 manifest → `plugins/catalog/`、`discovery/`、`installation/` → `plugins/workers/plugin-host-entry.ts`（独立 worker 宿主，按四档 `execution` 执行）→ `contributions/`、`commands/`、`panels/`、`hooks/`。
3. **MCP / Skills**：`mcp-servers/`、`mcp-skills/`、`skills/` 安装管线（`package-download` → `package-archive` → `install` → `bundled-skill-install`）。
4. **工具面**：按需做 `browser/`（`runtime/browser-host/`）、`computer/`（`computer-sidecar.ts`）、`emulator/`、`ai-vault/` + `ai-vault-search/`（worker 入口）、`speech/`（`stt-worker.ts`）、`memory/`。
5. **宿主平台**：`wsl/`、`ssh/`、`windows/`、`updater/`、`notifications/`。
6. 所有重活按 01 的机制登记成 `*-worker-entry` 或 `*-sidecar` 入口（`computer-sidecar`、`stt-worker`、`session-search-worker-entry`、`port-scan-command-worker-entry`…）。

## 4. 验收

- `pnpm tc:node` exit 0。
- `pnpm generate:plugin-schemas` 后 schema 与 4 个生成文档更新且无多余 diff。
- `pnpm build:electron-vite` 后对应入口文件出现在 `out/main/`（如 `plugin-host-entry.js`、`computer-sidecar.js`、`stt-worker.js`）。
- 平台相关改动跑 `pnpm test:rust`（若动 `native/`）。

## 5. 约束 / 坑

- 插件四档执行权限不可混淆：`sandboxed-ui` 插件跑在隔离 frame；`trusted-worker` 才能跑 Node worker 命令。
- 平台分支必须**运行时 guard**（跨平台一等公民），改动前读 `docs/agents-md-refs/cross-platform-support.md`。
- 主进程阻塞调用棘轮：端口扫描、STT、搜索等重活放 worker/sidecar（见上）。
- `memory/host-malloc-tunables-claim.ts` 必须在入口首行导入（`daemon-entry.ts`、`lanyd/main.ts` 都是第一行）——它在其他模块加载前设 malloc 参数。
- 改 Skill 要改 `src/cli/skills/guides/`（与 `stubs/`），再跑 `pnpm generate:bundled-skill-guides` / `verify:bundled-skill-guides`；`skills/` 是生成物（见 19）。

## 6. 源码索引

- `src/main/plugins/workers/plugin-host-entry.ts`
- `src/shared/plugins/manifest/plugin-manifest.ts`、`plugin-json-schema.ts`
- `config/build-plugins/main-build-entry-points.ts`（`computer-sidecar`、`stt-worker`、`warp-theme-parser-worker`、`session-search-worker-entry`、`utility-worker-host-entry`）
- `src/main/stats/collector.ts`、`src/main/backend/usage-service.ts`、`src/main/usage/usage-store-host.ts`
