# 16 · 工程治理与 CI（config/ · .github/workflows/ · tests/）

> 对应图 1：`config/`（1009 个文件）· `.github/workflows/`（59 条：58 yml + 1 yaml）· `tests/`
> 复刻阶段：**0 地基（脚本骨架）+ 5 治理（回填/CI）** ｜ 前置：01 ｜ 全程生效：把架构规则写成可执行检查
> 事实来源：2026-12-20 读 `package.json` scripts、`ls config/scripts/static-analysis`、`ls config/scripts/preflight`、`ls .github/workflows`、`ls tests/e2e`、`AGENTS.md`、`docs/agents-md-refs/test-antipatterns.md`

## 1. 这一块解决什么

这个仓库的架构**主要靠脚本强制**，不是靠目录约定：进程边界、Electron-free、process-host 导入、sandbox preload 白名单、daemon 协议跨版本、各种「只降不升」的棘轮（baseline），再加上 `check:changed` 预检与 GitHub Actions。复刻时建议**先立规则**，再按规则写代码。

## 2. 目录与关键文件

### 边界与棘轮（`config/scripts/static-analysis/`）

| 脚本 / 命令 | 作用 |
|---|---|
| `process-boundaries/check-runtime-electron-ratchet.mjs`（`pnpm check:runtime-electron-ratchet`） | runtime / CLI / 结构化 Chat / `src/shared` 等 lane 必须 Electron-free；入口含 `runtime/lany-runtime.ts`、`runtime/rpc/server/runtime-rpc.ts`、`lanyd/main.ts`、`cli/index.ts` |
| `process-boundaries/check-process-host-imports.mjs`（`pnpm check:process-host-imports`） | `@lany/process-host` 只能走公共导出；baseline `config/process-host-direct-import-baseline.txt` |
| `process-boundaries/check-compat-boundary-imports.mjs`（`pnpm check:compat-boundary-imports`） | 兼容目录（`src/shared/workspace-layout/old-client`、`src/main/remote-layout-snapshot`）只能经列出的入口/导入者 |
| `process-boundaries/check-import-boundaries.mjs`（`pnpm check:import-boundaries`，用 `bun` 跑） | 汇总上面两条 |
| `ratchet-runner/run-ratchets.mjs`（`pnpm check:ratchets`）+ `ratchets/{source-budget,renderer-state,main-startup,react-compiler,test-quality,runtime-lifecycle,native-chat}/` | 一堆「只降不升」棘轮：`max-lines`、`ts-nocheck`、`vague-module-name`、`host-list-render`、`whole-hot-map-selector`、`zod-prefer-lazy`、`memo-translate-subscription`、`react-compiler-compat`、`path-literal`、`flaky-test-pattern`、`daemon-blocking-call`、`raw-tab-list-read`、`unproven-pty-retirement`、`bot-card-field-reader`…（各命令见 `package.json` `check:*`） |
| `config/*-baseline.txt` | 棘轮基线：`max-lines-baseline.txt`、`main-blocking-{atomics,compression,crypto,helper,ipc,sqlite}-baseline.txt`、`daemon-blocking-call-baseline.txt`、`host-list-render-baseline.txt`、`path-literal-baseline.txt`、`ts-nocheck-baseline.txt`、`whole-hot-map-selector-baseline.txt`… |
| `config/scripts/daemon-protocol/admission/check-daemon-protocol-crossing.mjs`（`pnpm check:daemon-protocol-crossing`） | 新 daemon 必须能接管上一 stable release 的 daemon（协议升级兼容） |
| `config/scripts/desktop-build/output-contracts/sandbox-preload-imports.mjs` | sandbox preload 输出契约（白名单导入、禁 `import`/动态 `import`/间接 `require`） |
| `config/scripts/static-analysis/` 其它目录 | `compat-tags/`、`module-requests/`、`react-doctor/`、`reliability-policy/`、`renderer-styles/`、`repository-layout/`、`structural-scan/`、`type-assertion-budget/` |

### 预检与 CI

| 路径 | 作用 |
|---|---|
| `config/scripts/preflight/changed-checks/check-changed.mjs`（`pnpm check:changed`） | 本地推送前只查改动相关项；另有 `check-changed-code-quality.mjs`、`check-changed-direct-tests.mjs`、`check-changed-mobile-tests.mjs`、`check-changed-selection.mjs`、`check-changed-pass-cache.mjs` |
| `.github/workflows/` | 59 条 workflow（58 `.yml` + 1 `.yaml`）：PR/unit/e2e/平台矩阵、`cloud-verify.yml`、`docs.yml`、`mobile.yml`、`mobile-android-release.yml`、`mobile-ios-release.yml`、`mobile-native-fingerprint.yml`、`release-cut.yml`、`dependency-security.yml`、`computer-e2e.yml`… |
| `tests/` | `tests/e2e/`（`golden-journeys/`、`desktop/`、`terminal/`、`remote/`、`agents/`、`browser/`、`connectors/`、`editor/`、`layout/`、`cross-version-wire/`、`fixtures/`）、`tests/component-fixtures/`、`tests/layout-owner-e2e/`、`tests/tools/`、`tests/AGENTS.md`、`playwright.config.ts` |

### `AGENTS.md` 的硬规则（照做）

- 测试/启动应用一律 `LANY_BACKGROUND_LAUNCH=1`，不抢焦点（禁 `show()`/`showInactive()`/`bringToFront()`/`app.focus()`）。
- 本地只跑改动：`pnpm test <file> --maxWorkers=2`、`pnpm tc:node|tc:web|tc:cli`、`oxlint`/`oxfmt`；**绝不裸 `tsc`**；推送前跑一次 `pnpm check:changed`；**绝不 `--no-verify`**。
- 测试只写逻辑不变量（parser/codec/round-trip、安全边界、持久化迁移、并发/状态机、跨平台路径），不写 UI 行为/wiring/mock 调用/文案/常量/时序；关键用户流程放 `tests/e2e/golden-journeys`。
- 性能契约只放 `*.performance.test.*`。

## 3. 复刻步骤

1. 建 `config/scripts/static-analysis/process-boundaries/`：先写 `check-runtime-electron-ratchet.mjs`（lane + 入口表）和 `check-import-boundaries.mjs`（调 process-host / compat 两个子检查）。
2. 建 `config/scripts/daemon-protocol/admission/check-daemon-protocol-crossing.mjs` 的骨架，**等 08 建好协议（`PREVIOUS_DAEMON_PROTOCOL_VERSIONS`）后再启用**。
3. 建 `config/scripts/desktop-build/output-contracts/sandbox-preload-imports.mjs` 的骨架，**等 05 建好 preload 后再启用**。
4. 建 `config/scripts/static-analysis/ratchet-runner/run-ratchets.mjs` + 各 `ratchets/*` 检查与 `config/*-baseline.txt`：初始基线取当时值；**后续模块（03–14）写完后回填新基线**，之后只降不升。
5. 建 `config/scripts/preflight/changed-checks/check-changed.mjs`：根据改动文件选择要跑的检查/测试。
6. 在 `.github/workflows/` 建 CI：PR 检查、unit、e2e、cloud-verify、docs、mobile、release-cut、dependency-security。
7. 建 `tests/e2e/`（含 `golden-journeys/`）与 `tests/component-fixtures/`；写 `tests/AGENTS.md`。
8. 把 `AGENTS.md` 的规则写进仓库根（每次协作都会被读到）。

## 4. 验收

- `pnpm check:runtime-electron-ratchet`、`pnpm check:process-host-imports`、`pnpm check:compat-boundary-imports`、`pnpm check:import-boundaries`、`pnpm check:ratchets`、`pnpm check:daemon-protocol-crossing` 全部 exit 0。
- `pnpm check:changed` exit 0。
- 故意在 `src/shared` 里 `import 'electron'` → `check:runtime-electron-ratchet` 应失败（证明规则真的生效，改完记得删）。

## 5. 约束 / 坑

- 棘轮 baseline **只降不升**：新代码不能让指标变差；修掉旧问题后要同步下调 baseline。
- 本地只跑改动，CI 跑全量（`AGENTS.md`）；不要本地跑全量套件。
- 测试反模式清单：`docs/agents-md-refs/test-antipatterns.md`（不要测 UI 行为 / wiring / mock 调用 / 文案 / 常量 / timing）。
- 改 `git`/`gh`/review 相关代码前读 `docs/agents-md-refs/git-workflow.md`。
- workflow 有 59 条；改 CI 时先看现有同类 workflow 的触发条件与权限，别新造重复流水线。

## 6. 源码索引

- `package.json`（`check:*` scripts）
- `config/scripts/static-analysis/process-boundaries/check-runtime-electron-ratchet.mjs`
- `config/scripts/preflight/changed-checks/check-changed.mjs`
- `.github/workflows/`、`tests/e2e/golden-journeys/`
- `AGENTS.md`、`docs/agents-md-refs/test-antipatterns.md`
