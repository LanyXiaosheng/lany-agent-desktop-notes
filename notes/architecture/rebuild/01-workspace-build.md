# 01 · 仓库骨架与构建（workspace / electron-vite / CLI）

> 对应图 1：`halfbeak/` 根 · `pnpm-workspace.yaml` · `electron.vite.config.ts` · `config/build-plugins/` · `config/tsconfig.*.json`
> 复刻阶段：**0 地基** ｜ 前置：无 ｜ 被 02–17 全部依赖
> 事实来源：2026-12-20 读 `package.json`、`pnpm-workspace.yaml`、`electron.vite.config.ts`、`config/build-plugins/main-build-entry-points.ts`

## 1. 这一块解决什么

把一个大仓库组织成「一个根 pnpm workspace + 三个独立 workspace + 一套 electron-vite 三端构建（main / preload / renderer）+ 多入口主进程构建」。所有后续模块都是往这套骨架里填目录。

## 2. 目录与关键文件

| 路径 | 作用（实测） |
|---|---|
| `package.json` | 根 scripts；`bin.lany` → `out/cli/index.js`；`main` → `out/main/index.js` |
| `pnpm-workspace.yaml` | 根 workspace 只收 `native/windows-notifications`、`windows-power`、`windows-registry`、`windows-security`、`src/packages/*`；含 `minimumReleaseAge: 4320`、`shamefullyHoist: true`、`pnpmfile: config/pnpmfile.cjs`、`patchedDependencies`、`allowBuilds` |
| `electron.vite.config.ts` | main / preload / renderer 三端配置；引用 `config/build-plugins/*`；别名 `@` 与 `@renderer` → `src/renderer/src` |
| `config/build-plugins/main-build-entry-points.ts` | `MAIN_BUILD_ENTRY_POINTS`：主进程多入口映射（`index`、`backend-entry`、`daemon-entry`、`daemon-relay-entry`、`plugin-host-entry`、`computer-sidecar`、`stt-worker`、`utility-worker-host-entry`、各 `*-worker-entry`） |
| `config/tsconfig.node.json` / `tc.web.json` / `cli.json` / `e2e.json` | 各端 typecheck 工程（`pnpm tc:node` / `tc:web` / `tc:cli` 的 `--project` 参数） |
| `config/scripts/workspace/source-exports/workspace-source-exports.mjs` | 解析 `lany-source` export 条件：dev/test 直接加载 workspace 包源码 |
| `mobile/`、`cloud/`、`docs/site/` | **各自独立** workspace + 独立 lockfile（`mobile/pnpm-lock.yaml`、`cloud/README.md`、`docs/site/README.md`）|

## 3. 复刻步骤

1. 建仓库根目录，写 `package.json`：`private: true`、`main: "./out/main/index.js"`、`bin: { "lany": "./out/cli/index.js" }`。
2. 写 `pnpm-workspace.yaml`：只列 4 个 `native/windows-*` 和 `src/packages/*`（**不要**用 glob 把 `mobile/`、`cloud/`、`docs/site/` 吸进来——它们各自有 lockfile；`pnpm-workspace.yaml` 顶部注释说明原因）。
3. 写 `electron.vite.config.ts`，分 `main` / `preload` / `renderer` 三段；把主进程入口表抽到 `config/build-plugins/main-build-entry-points.ts` 的 `MAIN_BUILD_ENTRY_POINTS`（先只放 `index`，后续 04/08/11 再往里加 `backend-entry`、`daemon-entry`、`plugin-host-entry`…）。
4. 在 `config/` 下写 tsconfig：`tsconfig.node.json`、`tsconfig.web.json`、`tsconfig.cli.json`、`tsconfig.tc.web.json`。
5. 写 package.json scripts（照抄真实命令）：
   - `dev` → `config/scripts/development/launch/run-electron-vite-dev.mjs`
   - `build:electron-vite` → `build:packages` + `config/scripts/desktop-build/execution/run-electron-vite-build.mjs`
   - `build:cli` → `build:packages` + `config/scripts/cli-build/build-cli.mjs` + `prepare:cli-output`
   - `build:lanyd` / `build:lanyd:bun` / `build:lanyd:bun-aot` → `config/scripts/lanyd-distribution/...`
   - `build:packages` → `config/scripts/workspace-package-build/build-workspace-packages.mjs`
   - `tc:node` / `tc:web` / `tc:cli` → `config/scripts/typecheck/project-execution/run-typecheck-projects-in-parallel.mjs --project=...`
   - `test` → `config/scripts/test-runtime/execution-policy/run-vitest.mjs run --config config/vitest.config.ts`
6. 建空壳入口：`src/main/index.ts`、`src/preload/index.ts`、`src/renderer/index.html` + `src/renderer/src/main.tsx`、`src/cli/index.ts`。
7. 建 `src/packages/process-host/` 并写 `lany-source` 条件解析脚本（详见 17）。

## 4. 验收

- `pnpm build:packages` exit 0。
- `pnpm build:electron-vite` 后 `ls out/main/index.js out/preload out/renderer` 存在。
- `pnpm build:cli` 后 `ls out/cli/index.js` 存在。
- `pnpm tc:node`、`pnpm tc:web`、`pnpm tc:cli` 各自 exit 0。

## 5. 约束 / 坑

- **不要裸跑 `tsc`**（`AGENTS.md` 明令）；一律走 `pnpm tc:*`。
- 根 workspace 成员变化会影响 install 行为：`pnpm-workspace.yaml` 注释记录过 `mobile` 被递归发现会触发 `ERR_PNPM_UNUSED_PATCH`、Windows 上 `file:` 依赖重链会删掉 `binding.gyp`。
- `docs/site` 刻意不是根 workspace 成员（`docs/site/README.md`：安装 Electron 依赖时不该拉入 Next/Fumadocs）。
- `config/` 根目录只允许白名单条目（`pnpm-workspace.yaml` 注释）；新脚本放 `config/scripts/<域>/`。
- 跑应用/测试用 `LANY_BACKGROUND_LAUNCH=1`，不抢桌面焦点。

## 6. 源码索引

- `pnpm-workspace.yaml`（顶部注释 + `packages:` / `allowBuilds:`）
- `electron.vite.config.ts`
- `config/build-plugins/main-build-entry-points.ts:1`
- `config/scripts/workspace/source-exports/workspace-source-exports.mjs`
- `package.json`（scripts + `bin`）
